# Aplikacija

PC aplikacija (Java + JavaFX) za upravljanje borbenim vozilom: komande START i STOP, prikaz stanja vozila i logova.

- [Interfejs i poruke](#interfejs-i-poruke): konekcija, komande, format log poruka (#73)
- [Dizajn GUI-ja](#dizajn-gui-ja): izgled prozora i ponašanje po stanjima (#74)
- [Projektovanje](#projektovanje): klase, niti, dijagrami toka, biblioteke i verzije (#78)
- [Instalacija i pokretanje](#instalacija-i-pokretanje): korak po korak za Windows, Linux i macOS (#78)
- [Testiranje](#testiranje): testiranje bez vozila sa lažnim vozilom (#76), tabela testova (#77)

Izvorni dokumenti su u repozitoriju: `docs/architecture/app-interface.md` i `docs/architecture/app-gui.md`.

---

## Interfejs i poruke

### 1. Zašto PC aplikacija, Java + JavaFX i TCP server na PC-u

| Odluka | Razlog |
|---|---|
| PC, a ne mobilna aplikacija | Specifikacija traži samo START, STOP i prikaz logova (NFR-08). Na PC-u se logovi lakše prate i čuvaju, a razvoj i testiranje ne traže telefon ni Android/iOS alate. |
| Java + JavaFX | Radi na Windowsu, Linuxu i macOS-u iz istog koda. Java nam je poznata sa predmeta. JavaFX ima tabelu (`TableView`) za logove, a Maven sa wrapperom (`mvnw`) omogućava pokretanje bez ručne instalacije biblioteka. |
| PC je TCP server, vozilo je klijent | Sa AT firmverom ESP-01 je klijent najjednostavniji (`AT+CIPSTART`, jedna veza). Za server na ESP-u aplikacija bi morala znati IP vozila, a on se mijenja (DHCP). IP računara je poznat i upisan u `firmware/lib/wifi_secrets.h`. Ovako je već ispitano na EasyPIC-u ([[HW SW interfejs]], 7.0). |
| TCP, a ne UDP | TCP garantuje redosljed i isporuku, pa se START i STOP ne mogu izgubiti, a prekid veze se može otkriti. |

Cijena ovog rješenja: IP računara mora biti upisan u `firmware/lib/wifi_secrets.h` (zajedno sa SSID-om i lozinkom; fajl nije u repou, naveden je u `.gitignore`), a firewall na računaru mora propustiti port 8084.

---

### 2. Opšta pravila

| Pravilo | Vrijednost |
|---|---|
| Veza | TCP, aplikacija sluša na portu **8084** |
| Kodiranje | Samo ASCII (znakovi 32–126), **bez č, ć, š, đ, ž**. `AT+CIPSEND` broji bajtove, a ovi znakovi u UTF-8 imaju po dva bajta. |
| Kraj reda | Pošiljalac šalje `\n`. Primalac prihvata i `\n` i `\r\n`, a `\r` ignoriše. |
| Najveća dužina reda | **100 bajtova** uključujući `\n`. Duži red primalac skraćuje i prijavljuje kao neispravan. |
| Razdvajanje | Tačno jedan razmak između polja. Vrijednost u `KLJUČ=vrijednost` nema razmaka. |
| Ključevi | Velika slova, engleski, kratki (`STATE`, `DIST`, `VBAT`). Vrijednosti su brojevi bez jedinica, a jedinica je određena ključem (tabela u 4.3). |

**Propusni opseg.** UART prema ESP-u radi na 9600 baud, što je oko 960 B/s. Zato vozilo ne šalje mjerenja kontinuirano, nego samo:
- jednu poruku stanja u sekundi (`STAT`, 4.2);
- događaje kad se nešto promijeni (4.3).

To je oko 100–200 B/s, ispod 20 % kanala.

---

### 3. Komande (aplikacija → vozilo)

| Komanda | Značenje | Odgovor vozila |
|---|---|---|
| `START\n` | Pokreće obje mašine stanja | `INFO SYS: CMD=START RES=OK` (ili `RES=IGNORED` ako već radi, `RES=REJECTED` ako ne smije) |
| `STOP\n` | Zaustavlja motore, razoružava top, obje mašine u IDLE | `INFO SYS: CMD=STOP RES=OK`. STOP se uvijek prihvata, i kad vozilo već miruje. |
| `PING\n` | Provjera veze, aplikacija je šalje **svake sekunde** | Bez odgovora. Kao potvrda veze služi `STAT` (4.2). |

- Komande se porede tačno, velikim slovima.
- Na nepoznatu komandu vozilo odgovara sa `WARN SYS: CMD=UNKNOWN` i ništa ne mijenja.
- START se odbija (`RES=REJECTED REASON=BAT`) dok je baterija u kritičnom stanju (FR-13). Razlog je isti kao kod `FAILSAFE REASON=BAT`.

**Dugme SW1 na ploči** radi isto što i komande, a odgovor ima i `SRC=BTN`. Za komande iz aplikacije je `SRC=APP`, ili se `SRC` izostavlja.
- STOP sa dugmeta radi uvijek.
- START sa dugmeta radi samo dok postoji veza sa aplikacijom, jer bez veze vozilo ne smije da vozi (NFR-04).

---

### 4. Poruke (vozilo → aplikacija)

#### 4.1 Format reda

```
[vrijeme s] NIVO MODUL: tijelo\n
```

| Polje | Pravilo |
|---|---|
| vrijeme | Sekunde **od uključenja vozila**, sa tačno jednom decimalom, npr. `[12.4s]`. Ne vraća se na nulu pri START-u, pa se redosljed logova uvijek vidi. Aplikacija uz svaki red bilježi i svoje vrijeme prijema. |
| NIVO | `INFO`, `WARN` ili `ERROR`, bez dodatnih razmaka (poravnanje radi aplikacija pri prikazu) |
| MODUL | **Obavezan**, tačno tri slova sa liste ispod |
| tijelo | Riječi odvojene razmakom: prva je obično naziv događaja (`STAT`, `FIRE`, `LOW`...), a ostalo su `KLJUČ=vrijednost` parovi. Na kraju može doći kratak slobodan tekst (ASCII). |

**Moduli.** Lista odgovara bibliotekama u `firmware/lib/`.

| Modul | Šta pokriva |
|---|---|
| `SYS` | Sistem: komande, FAILSAFE, reset, stanje (`STAT`) |
| `NET` | WiFi i TCP (ESP-01) |
| `NAV` | Mašina stanja vozila |
| `MOT` | Motori (JoyCar, I2C) |
| `OBS` | HC-SR04, senzor prepreka |
| `TUR` | Mašina stanja mete: kula, servo, IR senzor |
| `GUN` | Top (coilgun) |
| `BAT` | Baterija |

**Kako aplikacija čita red.** Šalje se samo tekst, jedan red po poruci, bez posebnog separatora. Polja se prepoznaju po fiksnoj interpunkciji:

```
[30.0s] WARN BAT: LOW BAT=29 VBAT=5.06
   |      |   |    |
   |      |   |    tijelo: sve poslije ": " do kraja reda
   |      |   modul: tri slova, iza njih ": "
   |      nivo: iza njega jedan razmak
   vrijeme: između [ i s]
```

Aplikacija red dijeli jednim regularnim izrazom:

```
^\[(\d+\.\d)s\] (INFO|WARN|ERROR) ([A-Z]{3}): (.*)$
```

- Grupe 1–4 su vrijeme, nivo, modul i tijelo.
- **Zaglavlje** (vrijeme, nivo, modul) mora imati tačno ovaj oblik, inače je red neispravan (6).
- **Tijelo** aplikacija ne mora razumjeti: prikaže ga cijelo u koloni "poruka", a za panel stanja izvuče samo ključeve koje poznaje (npr. `BAT=29`). Nepoznati ključevi i moduli se prikazuju normalno i ne prave grešku. Tako nova poruka u firmveru ne traži izmjenu aplikacije.

#### 4.2 Poruka stanja `STAT` (svake sekunde)

```
[57.0s] INFO SYS: STAT MODE=RUN NAV=NAV_CRUISE TUR=SEARCH BAT=72 VBAT=5.82 VCAP=12.3
```

| Ključ | Vrijednosti |
|---|---|
| `MODE` | `IDLE` (čeka START), `RUN`, `FAILSAFE` (zaustavljeno zbog baterije ili veze) |
| `NAV` | `NAV_IDLE`, `NAV_CRUISE`, `NAV_SLOW`, `NAV_AVOID` |
| `TUR` | `IDLE`, `SEARCH`, `TRACK`, `AIM`, `FIRE`, `COOLDOWN` |
| `BAT` | Nivo baterije u % (0–100) |
| `VBAT` | Napon baterije u V, dvije decimale |
| `VCAP` | Napon kondenzatora topa u V, jedna decimala |

`STAT` ima dvije uloge:
- puni panel stanja u aplikaciji (#74);
- služi kao "otkucaj srca" vozila (5).

U tabeli logova ga aplikacija po defaultu ne prikazuje, da ne zatrpava ostale poruke.

U firmveru `STAT` **ne ide u red za slanje**, nego ima jedno svoje mjesto. Novi `STAT` zamijeni stari ako stari još nije poslan. Tako se `STAT` nikad ne odbacuje zbog punog reda, a uvijek ide najsvježije stanje (7).

#### 4.3 Događaji (šalju se samo kad se nešto desi)

| Primjer | Kada |
|---|---|
| `[0.8s] INFO SYS: HELLO DEV=VIHOR FW=0.1 CONN=1` | **Prvi red** poslije svakog spajanja. `CONN` broji spajanja od uključenja: 1 znači prvo spajanje, a više od 1 znači ponovno spajanje. |
| `[0.8s] WARN SYS: RESET CAUSE=WDT` | Poslije HELLO, ako je prethodni reset izazvao watchdog (NFR-05) |
| `[3.1s] INFO SYS: CMD=START RES=OK` | Odgovor na komandu (3) |
| `[40.2s] ERROR SYS: FAILSAFE REASON=BAT` | Ulazak u FAILSAFE. `REASON`: `BAT`, `LINK` |
| `[45.1s] WARN SYS: LOG_DROPPED N=5` | Red za slanje je bio pun, pa je toliko poruka odbačeno (7) |
| `[3.2s] INFO NAV: STATE=NAV_CRUISE` | Svaka promjena stanja vozila |
| `[9.7s] INFO NAV: STATE=NAV_SLOW REASON=OBSTACLE DIST=620` | `REASON`: `OBSTACLE`, `BAT`. `DIST` je u mm. |
| `[10.1s] INFO NAV: STATE=NAV_AVOID DIST=240` | |
| `[11.0s] INFO TUR: STATE=TRACK DIST=830 ANGLE=-20` | Svaka promjena stanja mete. `DIST` je u mm (IR), `ANGLE` u stepenima od sredine (−90 do 90). |
| `[14.2s] INFO GUN: CHARGE VCAP=3.1` | Počelo punjenje |
| `[52.6s] INFO GUN: READY VCAP=40.0` | Napunjen i spreman |
| `[53.0s] INFO GUN: FIRE VCAP=39.8` | Ispaljivanje |
| `[60.0s] ERROR GUN: FAULT REASON=NO_RISE` | `REASON`: `NO_RISE`, `TIMEOUT`, `OVERVOLTAGE`, `MISFIRE`, `ADC` (isto kao `coilgun_error_t`) |
| `[30.0s] WARN BAT: LOW BAT=29 VBAT=5.06` | Ispod 30 % (FR-13), ograničenje PWM na 50 % |
| `[31.5s] INFO BAT: OK BAT=34` | Upozorenje prestalo (histereza 33 %) |
| `[40.2s] ERROR BAT: CRITICAL BAT=5 VBAT=3.98` | Kritično (FR-13). Odmah iza ide `SYS: FAILSAFE REASON=BAT`. |
| `[5.0s] ERROR MOT: I2C_FAIL` | JoyCar ploča ne odgovara |
| `[5.0s] WARN OBS: NO_ECHO` | HC-SR04 ne vraća ECHO |
| `[70.4s] INFO NET: LINK_RESTORED DOWN=12.3` | Poslije ponovnog spajanja: koliko je sekundi veza bila prekinuta |

Najduži red, `STAT` sa najdužim vrijednostima, ima oko 96 bajtova, unutar granice od 100.

---

### 5. Tok veze

```
Aplikacija                                Vozilo
   | sluša na 8084                          | uključenje, spajanje na WiFi
   |<---------------- TCP spajanje ---------| (pokušava svakih 5 s dok ne uspije)
   |<-- HELLO ... CONN=1 -------------------|
   |<-- STAT ... (svake 1 s) ---------------|
   |--- PING (svake 1 s) ------------------>|
   |--- START ----------------------------->|
   |<-- SYS: CMD=START RES=OK --------------|
   |<-- NAV/TUR/GUN/BAT događaji -----------|
   |--- STOP ------------------------------>|
   |<-- SYS: CMD=STOP RES=OK ---------------|
```

1. **Aplikacija** se pokreće, otvara port 8084 i prikazuje "Konekcija nije uspostavljena". START i STOP su onemogućeni. Izgled i ponašanje ekrana u svakom stanju su u [Dizajn GUI-ja](#dizajn-gui-ja).
2. **Vozilo** se po uključenju spaja na WiFi, pa otvara TCP vezu prema računaru. Ako ne uspije, pokušava ponovo svakih 5 s. **Bez veze vozilo ostaje u IDLE.**
3. Prvi red poslije spajanja je `HELLO`, a odmah iza njega `STAT`. Aplikacija prikazuje "Konekcija uspostavljena" tek kad stigne `HELLO`. Ako `HELLO` ne stigne za 5 s, aplikacija zatvara vezu, jer se spojio neko drugi.
4. Aplikacija prima **jedno vozilo**. Ako stigne nova veza dok postoji stara, nova zamjenjuje staru. Ovo pokriva slučaj kad je vozilo već ponovo spojeno, a aplikacija još nije primijetila da je stara veza pukla.

**Prekid veze**

| Strana | Kako otkriva | Šta radi |
|---|---|---|
| Vozilo | Ništa ne stigne (ni `PING`) **3 s**, ili ESP javi `CLOSED` / `WIFI DISCONNECT` | Ako radi: **FAILSAFE** (motori stanu, top razoružan, obje mašine u IDLE, NFR-04). Zatim ponovo spajanje. |
| Aplikacija | Ništa ne stigne (ni `STAT`) **3 s**, ili se socket zatvori | Prikazuje "Konekcija prekinuta", onemogući dugmad, zatvori socket i nastavi da čeka vozilo na portu 8084. Log ostaje u tabeli. |

**Ponovno spajanje**
- Vozilo šalje `HELLO CONN=2` (3, 4...), zatim `ERROR SYS: FAILSAFE REASON=LINK` (ako se desio), `NET: LINK_RESTORED` i `STAT`.
- **Vozilo ne nastavlja samo od sebe.** Ostaje u IDLE, a operater mora ponovo pritisnuti START.
- Logovi nastali dok veza ne postoji se ne čuvaju (PIC nema mjesta za bafer). Jedino se pamti razlog FAILSAFE-a.

**Vremena na jednom mjestu**

| Vrijeme | Vrijednost |
|---|---|
| Period `PING` (aplikacija) i `STAT` (vozilo) | 1 s |
| Prekid veze ako ništa ne stigne | 3 s |
| Čekanje na `HELLO` poslije spajanja | 5 s |
| Ponovni pokušaj spajanja vozila | 5 s |

---

### 6. Neispravne poruke

**Aplikacija**
- Red koji ne odgovara regularnom izrazu (4.1) prikazuje kao nivo `?` sa cijelim tekstom i broji ga.
- Nikad ne prekida vezu niti se ruši zbog neispravnog reda.
- Red duži od 100 bajtova skraćuje i prikazuje isto tako.

**Vozilo**
- Nepoznatu komandu prijavljuje sa `CMD=UNKNOWN` (3).
- Prazne redove ignoriše.

---

### 7. Napomene za biblioteku ESP-01 (#65)

- Podaci stižu kao `+IPD,<n>:<podaci>`. Jedan `+IPD` može sadržati dio reda ili više redova, pa WiFi modul sklapa redove do `\n` i tek tada ih predaje kao komandu.
- Jedan red loga ide kao jedan `AT+CIPSEND=<n>`. Šalje se tek poslije `>`, a sljedeći red tek poslije `SEND OK`.
- **Red za slanje**:
  - `STAT` nije u redu nego ima svoje mjesto (4.2).
  - Ostale poruke čekaju u redu. Kad je red pun, nova poruka se odbacuje ako je `INFO`. Ako je nova poruka `WARN` ili `ERROR`, umjesto nje se izbaci najstarija `INFO` iz reda.
  - Ako u redu nema `INFO`, odbacuje se **nova** poruka, a stare ostaju. Prva greška je obično uzrok, a ostale su posljedice, a trenutno stanje ionako stiže preko `STAT`-a.
  - Vozilo broji odbačene poruke. Čim se oslobodi mjesto, šalje `WARN SYS: LOG_DROPPED N=<broj>`.
  - Greške se šalju samo kad nastanu, a ne u svakom prolazu petlje, pa se red u normalnom radu ne puni.
- WiFi modul ne zaustavlja glavnu petlju dok čeka ESP. Svaka AT komanda ima svoj timeout, a ako ESP prestane da odgovara, resetuje se preko `ESP_RST`.
- `+IPD`, `CLOSED` i `WIFI DISCONNECT` mogu stići u bilo kom trenutku, čak i dok se čeka `>` ili `SEND OK`. Biblioteka ih zato prepoznaje uvijek, a ne samo kad ih očekuje.
- Vrijeme i naponi se formatiraju cjelobrojno (npr. `%lu.%u` iz `tick` u ms i napona u mV / 0.1 V), bez `float` i `printf("%f")`.
- `PING` se ne prosljeđuje mašinama stanja. Samo osvježava vrijeme posljednjeg prijema.

---

## Dizajn GUI-ja

### 1. Prozor

- **Traka statusa:** lampica i stanje konekcije, IP vozila, verzija firmvera i `CONN` iz `HELLO`, broj neispravnih redova.
- **START i STOP:** STOP šalje komandu **odmah, bez potvrde**, i radi i na taster SPACE.
- **Panel stanja:** Mod, stanja mašina (NAV, TUR), baterija i napon topa, iz poruke `STAT` (svake 1 s). Baterija je zelena od 30 %, žuta ispod 30 %, crvena na 5 % i niže.
- **Filter:** INFO, WARN, ERROR i STAT (STAT je po defaultu sakriven), auto-skrol, Obriši i Sačuvaj log.
- **Tabela logova:** vrijeme vozila, vrijeme prijema, nivo, modul, poruka. WARN redovi su žuti, ERROR crveni, a neispravni redovi imaju nivo `?`.

Izvorni fajl skica: [app-gui.drawio](https://github.com/lukavidic/Vihor/blob/dev/docs/resources/app-gui.drawio).

### 2. Stanja i ponašanje

#### Konekcija nije uspostavljena

![Konekcija nije uspostavljena](https://raw.githubusercontent.com/lukavidic/Vihor/dev/docs/resources/app-gui-1-nije-uspostavljena.png)

- Stanje po pokretanju aplikacije. Aplikacija čeka vozilo na portu 8084.
- **START i STOP su onemogućeni.** Panel stanja je prazan.
- Kad se vozilo spoji i pošalje `HELLO`, prelazi se u "Konekcija uspostavljena".

#### Konekcija uspostavljena – čeka START

![Konekcija uspostavljena – čeka START](https://raw.githubusercontent.com/lukavidic/Vihor/dev/docs/resources/app-gui-2-ceka-start.png)

- Vozilo je spojeno i miruje (Mod `IDLE` ili `FAILSAFE`).
- **START i STOP su omogućeni.** Dok ne stigne odgovor na START, START je onemogućen, da se ne pošalje dva puta.
- Ako vozilo odbije START (npr. zbog baterije), odgovor se vidi u logu.

#### Konekcija uspostavljena – vozi

![Konekcija uspostavljena – vozi](https://raw.githubusercontent.com/lukavidic/Vihor/dev/docs/resources/app-gui-3-vozi.png)

- Vozilo radi (Mod `RUN`).
- **STOP je omogućen, START nije.**
- Kad Mod pređe u `IDLE` ili `FAILSAFE`, vraća se u "čeka START".

#### Konekcija prekinuta

![Konekcija prekinuta](https://raw.githubusercontent.com/lukavidic/Vihor/dev/docs/resources/app-gui-4-prekinuta.png)

- Nastaje kad 3 s ne stigne nijedna poruka ili se socket zatvori.
- **START i STOP su onemogućeni.** Vozilo samo staje (FAILSAFE, NFR-04).
- Panel pokazuje zadnje poznato stanje, posivljeno. Log ostaje, a aplikacija dodaje red `APP` o prekidu.
- Kad vozilo ponovo pošalje `HELLO`, prelazi se u "čeka START". Vozilo ne nastavlja samo, START treba ponovo pritisnuti.

#### Pregled

| Stanje | START | STOP |
|---|---|---|
| Konekcija nije uspostavljena | — | — |
| Konekcija uspostavljena | da | da |
| Konekcija uspostavljena | — | da |
| Konekcija prekinuta | — | — |

Filter, Obriši i Sačuvaj log rade u svim stanjima.


---

## Projektovanje

Kod aplikacije je u folderu `app/` na grani `dev`. Ovaj dio opisuje kako je aplikacija napravljena: klase, niti, tok glavnih radnji i korištene biblioteke. Ponašanje prema vozilu je u dijelu [Interfejs i poruke](#interfejs-i-poruke) (#73), a izgled prozora u dijelu [Dizajn GUI-ja](#dizajn-gui-ja) (#74).

### 1. Struktura klasa i paketa

Sve klase su u jednom paketu, `vihor.app`. Aplikacija je mala (oko 1 250 linija Jave), pa više paketa ne bi donijelo ništa osim dužih importa.

```
app/
├── pom.xml                         Maven projekat: verzije Jave, JavaFX-a i pluginova
├── mvnw, mvnw.cmd, .mvn/           Maven wrapper (Maven se ne instalira posebno)
├── src/main/java/vihor/app/        izvorni kod (tabela ispod)
├── src/main/resources/vihor/app/
│   ├── main.fxml                   izgled prozora (može se otvoriti u Scene Builderu)
│   └── app.css                     boje i stilovi
└── tools/lazno_vozilo.py           lažno vozilo za testiranje (#76)
```

Klase su podijeljene u tri sloja. Mreža ne zna ništa o ekranu, a pravila stanja ne zavise od JavaFX-a, pa se mogu provjeriti i bez prozora.

| Sloj | Klasa | Zadatak |
|---|---|---|
| Ulaz | `App` | Ulazna tačka (`main`). Učitava `main.fxml`, otvara prozor, prilagođava ga veličini ekrana i pokreće server. Pri zatvaranju prozora gasi server. |
| Ekran | `MainController` | Kontroler prozora. Prima događaje servera, predaje ih `AppState`-u i poslije svakog događaja osvježi ekran. Obrađuje dugmad (START, STOP, Obriši, Sačuvaj log), SPACE, filtere i auto-skrol. |
| Pravila | `AppState` | Stanje aplikacije i pravila iz Dizajna GUI-ja: u kojem je stanju konekcija, šta piše u traci statusa, koja su dugmad omogućena, praćenje odgovora na START. Nema JavaFX koda. |
| Pravila | `ConnectionState` | Četiri stanja aplikacije: `NOT_CONNECTED`, `WAITING_START`, `RUNNING`, `LOST`. |
| Mreža | `VehicleServer` | TCP server na portu 8084. Prima jedno vozilo, čeka HELLO, šalje PING i komande, otkriva prekid veze (3 s) i HELLO timeout (5 s). |
| Poruke | `LogParser` | Dijeli primljeni red regularnim izrazom iz [4.1](#41-format-reda) na vrijeme, nivo, modul i tijelo. Neispravan red ne baca izuzetak nego se vraća sa nivoom `?`. |
| Poruke | `LogLine` | Jedan red u tabeli logova (record): vrijeme vozila, vrijeme prijema, nivo, modul, tijelo i originalni tekst. Redovi koje dodaje aplikacija imaju modul `APP`. |
| Poruke | `Level` | Nivo poruke: `INFO`, `WARN`, `ERROR` i `INVALID` (prikazuje se kao `?`). |
| Poruke | `VehicleStatus` | Stanje vozila iz poruke `STAT` (record): MODE, NAV, TUR, BAT, VBAT, VCAP. Puni panel stanja. |
| Fajl | `LogFile` | Dugme Sačuvaj log: upisuje sve primljene redove u `.txt` fajl (UTF-8), bez obzira na filter. |

```mermaid
classDiagram
    direction LR
    class App {
        +start(Stage)
        +stop()
        +main(String[])
    }
    class MainController {
        -AppState state
        -VehicleServer server
        -ObservableList~LogLine~ lines
        +startServer(InetSocketAddress)
        +installShortcuts(Scene)
        +shutdown()
        -onStart()
        -onStop()
        -refresh()
    }
    class AppState {
        +line(LogLine)
        +vehicleConnected(...)
        +connectionLost(...)
        +startSent()
        +state() ConnectionState
        +canStart() boolean
        +canStop() boolean
    }
    class VehicleServer {
        +start()
        +stop()
        +sendCommand(String) boolean
    }
    class Listener {
        <<interface>>
        +onListening(int)
        +onLine(LogLine)
        +onVehicleConnected(...)
        +onHelloTimeout(String)
        +onConnectionLost(String)
        +onServerError(String)
    }
    class LogParser {
        +parse(String, LocalTime)$ LogLine
        +keyValues(String)$ Map
    }
    class LogLine {
        <<record>>
    }
    class VehicleStatus {
        <<record>>
        +fromStat(String)$ VehicleStatus
    }
    class ConnectionState {
        <<enum>>
    }
    class Level {
        <<enum>>
    }
    class LogFile {
        +write(Path, List, LocalDateTime)$
    }

    App --> MainController : učitava iz main.fxml
    MainController --> AppState
    MainController --> VehicleServer : pokreće, šalje komande
    MainController ..|> Listener : ServerEvents
    VehicleServer --> Listener : događaji (Platform.runLater)
    VehicleServer --> LogParser
    MainController --> LogFile
    AppState --> VehicleStatus
    AppState --> ConnectionState
    LogParser --> LogLine
    LogLine --> Level
```

### 2. Niti (mreža i GUI)

Mreža radi u svojim nitima, pa prozor nikad ne čeka na vozilo. Ni spora ni prekinuta veza ne zamrzava ekran.

| Nit | Ko je pravi | Šta radi |
|---|---|---|
| **JavaFX Application Thread** | JavaFX | Sve na ekranu: dugmad, tabela, panel stanja. Samo ova nit mijenja `AppState` i ekran. |
| `vihor-net-accept` | `VehicleServer.start()` | Otvara port 8084 i čeka da se vozilo spoji (`accept`). Za svaku konekciju pokreće nit za čitanje. |
| `vihor-net-reader` | jedna po konekciji | Čita redove od vozila do kraja reda (najviše 100 znakova), parsira ih i prepoznaje HELLO. Kad vozilo zatvori vezu, javlja prekid. |
| `vihor-net-timer` | `ScheduledExecutorService` | Svakih 100 ms provjerava rokove (HELLO za 5 s, prekid poslije 3 s tišine) i šalje PING svake sekunde. **Sve slanje** (PING, START, STOP) ide kroz ovu nit, pa se dva reda nikad ne izmiješaju. |

Sve mrežne niti su *daemon* niti, pa ne drže aplikaciju živom kad se prozor zatvori.

**Pravilo:** mrežne niti nikad ne diraju ekran. Svaki događaj (`onLine`, `onVehicleConnected`, `onConnectionLost`...) `VehicleServer` predaje kroz `Platform.runLater`, pa se izvršava u JavaFX niti. Zbog toga `AppState` i lista redova ne trebaju nikakvu sinhronizaciju. Jedini dijeljeni podatak između mrežnih niti je trenutna konekcija, i on je zaštićen sa `synchronized`.

```mermaid
flowchart LR
    V(["Vozilo<br/>(ESP-01)"])
    subgraph NET["Mrežne niti (VehicleServer)"]
        A["vihor-net-accept<br/>čeka konekciju"]
        R["vihor-net-reader<br/>čita i parsira redove"]
        T["vihor-net-timer<br/>PING, rokovi, slanje"]
    end
    subgraph FX["JavaFX Application Thread"]
        C["MainController<br/>+ AppState"]
        E["Ekran"]
    end
    V -- "TCP spajanje" --> A
    A -- "pokreće" --> R
    V -- "redovi" --> R
    T -- "PING, START, STOP" --> V
    R -- "Platform.runLater" --> C
    T -- "Platform.runLater<br/>(prekid, HELLO timeout)" --> C
    C -- "sendCommand" --> T
    C --> E
```

### 3. Dijagrami toka

#### 3.1 Pokretanje aplikacije

```mermaid
flowchart TD
    S(["./mvnw javafx:run"]) --> M["App.main → JavaFX pokreće App.start"]
    M --> F["Učitava main.fxml i app.css<br/>pravi MainController"]
    F --> I["MainController.initialize:<br/>kolone tabele, filteri, auto-skrol"]
    I --> K["installShortcuts: SPACE = STOP"]
    K --> W["Prikazuje prozor (najmanje 900 × 600)<br/>i smanjuje ga ako je veći od ekrana"]
    W --> SS["startServer: pravi VehicleServer"]
    SS --> AT["Pokreće nit vihor-net-accept<br/>i tajmer od 100 ms"]
    AT --> P{"Port 8084 slobodan?"}
    P -- da --> L["onListening → traka statusa:<br/>Čeka se vozilo na portu 8084"]
    P -- ne --> E["onServerError → crveni red u logu<br/>i poruka u traci statusa"]
    L --> WAIT(["Konekcija nije uspostavljena,<br/>START i STOP onemogućeni"])
```

#### 3.2 Prijem poruke

```mermaid
flowchart TD
    R(["Nit vihor-net-reader:<br/>stigli su bajtovi od vozila"]) --> RL["readLine: čita do kraja reda,<br/>čuva najviše 100 znakova"]
    RL --> EOF{"Konekcija zatvorena?"}
    EOF -- da --> LOST(["Prekid veze (3.4)"])
    EOF -- ne --> TS["Pamti vrijeme zadnjeg reda<br/>(za provjeru prekida)"]
    TS --> PA["LogParser.parse"]
    PA --> EM{"Prazan red?"}
    EM -- da --> RL
    EM -- ne --> RX{"Odgovara formatu<br/>[t s] NIVO MOD: tijelo?"}
    RX -- ne --> INV["LogLine sa nivoom ?"]
    RX -- da --> OK["LogLine: vrijeme, nivo, modul, tijelo"]
    OK --> HE{"Prvi HELLO<br/>na ovoj konekciji?"}
    HE -- da --> CON["onVehicleConnected:<br/>Konekcija uspostavljena"]
    HE -- ne --> ON
    CON --> ON
    INV --> ON["onLine → Platform.runLater"]
    ON --> AS["JavaFX nit: AppState.line"]
    AS --> T1{"Vrsta reda"}
    T1 -- neispravan --> CNT["Neispravnih redova + 1"]
    T1 -- STAT --> ST["VehicleStatus.fromStat:<br/>puni panel stanja"]
    T1 -- "CMD=START RES=..." --> SR["Ažurira čekanje odgovora na START"]
    T1 -- ostalo --> ADD
    CNT --> ADD
    ST --> ADD
    SR --> ADD["Dodaje red u listu"]
    ADD --> FIL["Filter (INFO, WARN, ERROR, STAT)<br/>i auto-skrol"]
    FIL --> REF["refresh: traka statusa, dugmad, panel"]
    REF --> RL
```

#### 3.3 Slanje komande

```mermaid
flowchart TD
    B(["Klik na START"]) --> CS{"canStart?<br/>spojeno, Mod nije RUN,<br/>prethodni START nije u toku"}
    CS -- ne --> X(["Ništa se ne šalje"])
    CS -- da --> SC["server.sendCommand(START)"]
    SC --> EST{"Konekcija uspostavljena?"}
    EST -- ne --> X
    EST -- da --> Q["Komanda ide u nit vihor-net-timer<br/>i šalje se kao red START"]
    Q --> SS["AppState.startSent:<br/>START onemogućen dok ne stigne odgovor"]
    SS --> RES{"Odgovor vozila"}
    RES -- "RES=REJECTED / IGNORED" --> EN(["START ponovo omogućen"])
    RES -- "RES=OK" --> WS["Čeka prvi sljedeći STAT"]
    WS --> MR{"STAT MODE=RUN?"}
    MR -- da --> RUN(["Konekcija uspostavljena – vozi"])
    MR -- ne --> EN

    S2(["Klik na STOP ili SPACE"]) --> CP{"canStop? (vozilo spojeno)"}
    CP -- ne --> X
    CP -- da --> Q2["sendCommand(STOP), odmah, bez potvrde"]
    Q2 --> R2(["Vozilo: CMD=STOP RES=OK,<br/>STAT MODE=IDLE"])
```

#### 3.4 Prekid veze

```mermaid
flowchart TD
    T(["Tajmer, svakih 100 ms"]) --> C{"Postoji konekcija?"}
    C -- ne --> T
    C -- da --> H{"HELLO stigao?"}
    H -- ne --> H5{"Prošlo više od 5 s<br/>od spajanja?"}
    H5 -- ne --> T
    H5 -- da --> HT["Zatvara konekciju<br/>onHelloTimeout: WARN APP u logu"]
    HT --> T
    H -- da --> S3{"Više od 3 s<br/>bez ijednog reda?"}
    S3 -- da --> DROP
    S3 -- ne --> PG{"Prošla 1 s od<br/>zadnjeg PING-a?"}
    PG -- da --> PING["Šalje PING"] --> T
    PG -- ne --> T

    RD(["Reader: vozilo zatvorilo vezu"]) --> DROP
    SE(["Greška pri slanju"]) --> DROP
    NC(["Nova konekcija dok postoji stara"]) --> DROP

    DROP["Zatvara socket<br/>onConnectionLost(razlog)"] --> UI["JavaFX nit: WARN APP u logu,<br/>Konekcija prekinuta, dugmad onemogućena,<br/>panel prikazuje zadnje poznato stanje"]
    UI --> AC(["Server i dalje čeka na portu 8084.<br/>Novi HELLO → Konekcija uspostavljena"])
```

### 4. Korištene biblioteke i zavisnosti

Aplikacija nema drugih zavisnosti osim JavaFX-a. Maven sam preuzme sve što treba pri prvom pokretanju (potreban je internet).

| Šta | Verzija | Gdje je zadano | Napomena |
|---|---|---|---|
| Java (JDK) | **21** ili noviji | `pom.xml`: `maven.compiler.release` = 21 | Kod se kompajlira za Javu 21 (LTS). Treba JDK, ne samo JRE, jer se kod kompajlira. |
| JavaFX (`javafx-controls`, `javafx-fxml`) | 21.0.13 | `pom.xml`: `javafx.version` | Maven sam bira biblioteke za Windows, Linux ili macOS. JavaFX se ne instalira posebno. |
| Maven | 3.9.16 | `.mvn/wrapper/maven-wrapper.properties` | Ne instalira se: `mvnw` ga preuzme pri prvom pokretanju. |
| Maven wrapper | 3.3.4 | `.mvn/wrapper/maven-wrapper.properties` | Skripte `mvnw` (Linux, macOS) i `mvnw.cmd` (Windows). |
| `maven-compiler-plugin` | 3.14.1 | `pom.xml` | Kompajliranje. |
| `javafx-maven-plugin` | 0.0.8 | `pom.xml` | Komanda `javafx:run`. Glavna klasa: `vihor.app.App`. |
| Python (samo za lažno vozilo) | 3.8 ili noviji | `app/tools/lazno_vozilo.py` | Nije potreban za samu aplikaciju. Bez dodatnih paketa. |

### 5. Interfejs i format poruka

Komande, format log poruka, poruka stanja `STAT`, tok veze i neispravne poruke su opisani u dijelu [Interfejs i poruke](#interfejs-i-poruke) na ovoj stranici (#73). Izvorni dokument je `docs/architecture/app-interface.md`.

---

## Instalacija i pokretanje

Uputstvo korak po korak, za računar na kojem aplikacija nikad nije pokretana. Za svaki korak su komande za Windows, Linux (Ubuntu/Debian) i macOS.

### 1. Instalacija JDK 21

| Sistem | Kako |
|---|---|
| **Windows** | Na [adoptium.net](https://adoptium.net/temurin/releases/?version=21) preuzeti **Temurin 21 (LTS)**, Windows x64, `.msi`. Pri instalaciji uključiti **Set JAVA_HOME variable** (po defaultu je isključeno) i **Modify PATH variable**. |
| **Linux** (Ubuntu/Debian) | `sudo apt update` pa `sudo apt install openjdk-21-jdk` |
| **macOS** | Na [adoptium.net](https://adoptium.net/temurin/releases/?version=21) preuzeti **Temurin 21 (LTS)**, `.pkg` (aarch64 za Apple Silicon M1/M2/M3, x64 za Intel). Ili sa Homebrew-om: `brew install --cask temurin@21` |

Provjera, u **novom** terminalu (Windows: PowerShell):

```
java -version
```

Treba da piše `21` ili veći broj, npr. `openjdk version "21.0.x"`.

### 2. Instalacija Gita i kloniranje repozitorija

Git: Windows sa [git-scm.com](https://git-scm.com/download/win), Linux `sudo apt install git`, macOS `xcode-select --install`.

```
git clone https://github.com/lukavidic/Vihor.git
cd Vihor
git checkout dev
```

Aplikacija je na grani `dev` (na `main` dolazi pri izdavanju verzije).

### 3. Kompajliranje i pokretanje

Iz foldera `app`:

| | Linux / macOS | Windows (PowerShell) |
|---|---|---|
| Ulazak u folder | `cd app` | `cd app` |
| Samo kompajliranje | `./mvnw compile` | `.\mvnw.cmd compile` |
| Pokretanje | `./mvnw javafx:run` | `.\mvnw.cmd javafx:run` |

`javafx:run` sam i kompajlira, pa je dovoljno samo pokretanje. Prvo pokretanje traje nekoliko minuta, jer se preuzimaju Maven i JavaFX (u `~/.m2`). Sljedeća traju nekoliko sekundi.

Kad se otvori prozor **„Vihor – upravljanje borbenim vozilom“** sa porukom „Čeka se vozilo na portu 8084“, aplikacija radi. Isprobati je bez vozila: [Testiranje bez vozila](#1-testiranje-bez-vozila).

### 4. Mreža (za pravo vozilo)

- Računar i vozilo moraju biti na **istoj WiFi mreži**, a u firmveru vozila mora biti upisana IP adresa računara (Windows: `ipconfig`, Linux: `ip a`, macOS: `ipconfig getifaddr en0`).
- Firewall mora propustiti port **8084**. Windows pri prvom pokretanju pita da li Java smije koristiti mrežu: dozvoliti bar za **privatne mreže**.

### 5. Česti problemi

| Problem | Rješenje |
|---|---|
| `java: command not found` / `'java' is not recognized` | JDK nije instaliran ili nije u PATH-u. Ponoviti korak 1 i otvoriti **novi** terminal. |
| `The JAVA_HOME environment variable is not defined correctly` | `JAVA_HOME` pokazuje na pogrešan folder. Windows: ponovo instalirati Temurin sa opcijom Set JAVA_HOME. Linux/macOS: `unset JAVA_HOME` ili ga postaviti na folder JDK-a. |
| `./mvnw: Permission denied` (Linux, macOS) | `chmod +x mvnw` |
| `mvnw` se ne izvrši u PowerShellu | Kucati `.\mvnw.cmd javafx:run` (sa `.\` na početku). |
| Greška pri prvom pokretanju pri preuzimanju | Potreban je internet. Pokušati ponovo. |
| U traci statusa: „Port 8084 nije moguće otvoriti“ | Port je zauzet, najčešće je aplikacija već pokrenuta u drugom prozoru. Zatvoriti je. |
| Na Javi 24+ upozorenje `sun.misc.Unsafe ... will be removed` | Bezopasno, dolazi iz JavaFX 21. |
| Vozilo se ne spaja | Provjeriti da su na istoj mreži, IP adresu u firmveru i firewall (korak 4). Prvo probati sa lažnim vozilom na istom računaru. |

### 6. Provjera uputstva

Uputstvo se provjerava na računaru koji nije korišten za razvoj aplikacije.

| Sistem | JDK | Izvršio/la | Datum | Rezultat |
|---|---|---|---|---|
| Linux (Ubuntu) | OpenJDK 21 (`openjdk-21-jdk`) | Luka | 21.12.2026 | ✅ Radi: svjež `git clone`, `./mvnw javafx:run`, lažno vozilo spojeno |
| Windows 11 | Temurin 21.0.13 | Luka | 21.12.2026 | ✅ Radi: `.\mvnw.cmd javafx:run`, lažno vozilo i pravo vozilo (ESP-01) spojeni |

---



## Testiranje

### 1. Testiranje bez vozila

Aplikacija se može testirati bez vozila, pomoću lažnog vozila `app/tools/lazno_vozilo.py` (Python 3.8+, bez dodatnih paketa). Skripta se spaja na aplikaciju kao pravo vozilo i šalje iste poruke kao firmver (`docs/architecture/app-interface.md`): HELLO, STAT svake sekunde, odgovore na START i STOP i događaje svih modula.

**Pokretanje** (iz foldera `app`, u dva terminala):

| | Linux / macOS | Windows |
|---|---|---|
| 1. Aplikacija | `./mvnw javafx:run` | `.\mvnw.cmd javafx:run` |
| 2. Lažno vozilo | `python3 tools/lazno_vozilo.py` | `python tools\lazno_vozilo.py` |

Aplikacija mora biti pokrenuta prva, jer čeka vozilo na portu 8084. Ako je aplikacija na drugom računaru: `python3 tools/lazno_vozilo.py 192.168.1.10 8084`.

**Šta vozilo radi samo od sebe** (poslije START-a, dok je automatika uključena):

| Dio | Tok | U aplikaciji |
|---|---|---|
| Kula (TUR) | SEARCH (5 s) → TRACK → AIM → FIRE → COOLDOWN (3 s) → SEARCH. AIM čeka da top bude napunjen. | „Meta (TUR)“ prati stanje, u logu `TUR: STATE=...` |
| Top (GUN) | CHARGE → READY kod 40 V (oko 11 s) → FIRE → CHARGE | „Top (VCAP)“ raste do 40.0 V i padne na 0 poslije FIRE |
| Vozilo (NAV) | Otprilike svakih 12 s prepreka: NAV_SLOW (`REASON=OBSTACLE`) → NAV_AVOID → NAV_CRUISE | „Vozilo (NAV)“ prati stanje |
| Baterija | Ispod 30 % vozilo vozi sporije: NAV_SLOW (`REASON=BAT`) | Baterija žuta, Vozilo NAV_SLOW |
| STOP / FAILSAFE | NAV_IDLE i TUR IDLE | Mod IDLE ili FAILSAFE |

**Komande** (u terminalu lažnog vozila, slovo pa Enter):

| Komanda | Šta vozilo radi | Šta se očekuje u aplikaciji |
|---|---|---|
| `w` | Šalje upozorenje baterije (29 %) | Žuti red `WARN BAT: LOW`, baterija žuta; dok vozi i Vozilo prelazi u NAV_SLOW (`REASON=BAT`) |
| `e` | Šalje grešku topa | Crveni red `ERROR GUN: FAULT REASON=NO_RISE` |
| `n` | Šalje red koji nije u dogovorenom formatu | Red sa nivoom `?`, „Neispravnih redova“ raste za 1, veza ostaje |
| `b` | Baterija −10 % (ispod 30 % kao `w`, na 5 % i manje kao `f`) | Baterija opada u panelu |
| `f` | Kritična baterija (4 %) | `ERROR BAT: CRITICAL` i `ERROR SYS: FAILSAFE REASON=BAT`, Mod FAILSAFE, START odbijen (`RES=REJECTED REASON=BAT`) |
| `p` | Pauza: vozilo ništa ne šalje | Poslije 3 s „Konekcija prekinuta“. Vozilo se za 5 s samo ponovo spoji (`HELLO CONN=2`, `FAILSAFE REASON=LINK`, `LINK_RESTORED`). Ponovo `p` prije prekida = nastavi bez prekida. |
| `s` | Spori start: prvi STAT poslije `RES=OK` kasni 2 s (ponovo `s` = isključi) | START zatamnjen dok ne stigne Mod RUN, veza se ne prekida |
| `t` | Meta: top se odmah napuni, kula odmah ide TRACK → AIM → FIRE → COOLDOWN (samo dok vozi i dok je kula u SEARCH) | `GUN: READY`, pa cijeli ciklus kule i `GUN: FIRE` u logu i panelu |
| `o` | Prepreka odmah: NAV_SLOW → NAV_AVOID → nazad (samo dok vozi) | Vozilo (NAV) prolazi kroz ta stanja |
| `a` | Isključi automatiku (meta i prepreke samo na `t` i `o`); ponovo `a` = uključi | Ništa se ne dešava samo od sebe, korisno za miran test jedne stvari |
| `q` | Vozilo zatvara konekciju | „Konekcija prekinuta“, dugmad onemogućena, zadnje poznato stanje ostaje |

U aplikaciji probati i START, STOP (i SPACE), filtere nivoa i STAT, Obriši i Sačuvaj log.

### 2. Test sa simulatorom

Aplikacija je pokrenuta sa `./mvnw javafx:run` iz foldera `app`, a vozilo je glumio `app/tools/lazno_vozilo.py` na istom računaru (127.0.0.1:8084).

Okruženje: Ubuntu 24.04, OpenJDK 21, Python 3 

| # | Slučaj | Očekivano | Rezultat | Datum |
|---|---|---|---|---|
| 1 | Spajanje vozila | HELLO stiže, status „Konekcija uspostavljena“, prikazani FW i CONN=1 | ✅ Prošlo | 21.12.2026 |
| 2 | START | `CMD=START RES=OK`, mod RUN, NAV_CRUISE i SEARCH, START onemogućen, STOP aktivan | ✅ Prošlo | 21.12.2026 |
| 3 | STOP | `CMD=STOP RES=OK`, mod IDLE | ✅ Prošlo | 21.12.2026 |
| 4 | Log INFO | INFO redovi (SYS, NAV, TUR) prikazani normalno | ✅ Prošlo | 21.12.2026 |
| 5 | Log WARN (`w`) | `LOW BAT` prikazan žutim redom | ✅ Prošlo | 21.12.2026 |
| 6 | Log ERROR (`e`) | `FAULT REASON=NO_RISE` prikazan crvenim redom | ✅ Prošlo | 21.12.2026 |
| 7 | Pad baterije (`b`) | Baterija i VBAT se ažuriraju u prikazu | ✅ Prošlo | 21.12.2026 |
| 8 | Prekid veze (`p`) | Nakon 3 s bez poruka aplikacija prekida vezu i upisuje WARN APP | ✅ Prošlo | 21.12.2026 |
| 9 | Ponovno spajanje | HELLO CONN=2, `FAILSAFE REASON=LINK`, `LINK_RESTORED`, status ponovo zelen | ✅ Prošlo | 21.12.2026 |
| 10 | Kritična baterija (`f`) | `CRITICAL`, `FAILSAFE REASON=BAT`, mod FAILSAFE | ✅ Prošlo | 21.12.2026 |
| 11 | Neispravna poruka (`n`) | Red prikazan sa nivoom `?`, brojač „Neispravnih redova“ = 1, veza ostaje | ✅ Prošlo | 21.12.2026 |
| 12 | Spori start (`s`) | STAT kasni 2 s poslije START-a, veza se ne prekida, mod prelazi u RUN | ✅ Prošlo | 21.12.2026 |
| 13 | Vozilo zatvara vezu (`q`) | „Konekcija prekinuta, čeka ponovnu konekciju“, dugmad onemogućena, prikazano zadnje poznato stanje | ✅ Prošlo | 21.12.2026 |
| 14 | STOP na tipku SPACE | Razmak u modu RUN šalje STOP: `CMD=STOP RES=OK`, mod IDLE | ✅ Prošlo | 21.12.2026 |
| 15 | START u FAILSAFE (veza aktivna) | `CMD=START RES=REJECTED REASON=BAT`, mod ostaje FAILSAFE, START ponovo dostupan | ✅ Prošlo | 21.12.2026 |
| 16 | Automatski ciklus kule i topa | SEARCH → TRACK → AIM → FIRE → COOLDOWN → SEARCH; GUN CHARGE → READY (40 V) → FIRE; AIM čeka READY | ✅ Prošlo | 21.12.2026 |
| 17 | Automatska prepreka | NAV_SLOW (`REASON=OBSTACLE`) → NAV_AVOID → NAV_CRUISE, panel prati stanja | ✅ Prošlo | 21.12.2026 |
| 18 | Isključena automatika (`a`) | Započeta prepreka se završi, poslije toga nema novih prepreka ni mete | ✅ Prošlo | 21.12.2026 |
| 19 | Meta (`t`) | Top se odmah napuni (READY ako nije bio pun), kula odmah prolazi cijeli ciklus | ✅ Prošlo | 21.12.2026 |
| 20 | Prepreka (`o`) | Odmah NAV_SLOW → NAV_AVOID → NAV_CRUISE | ✅ Prošlo | 21.12.2026 |
| 21 | Slaba baterija dok vozi (`w`) | `WARN BAT: LOW` i `NAV: STATE=NAV_SLOW REASON=BAT` | ✅ Prošlo | 21.12.2026 |
| 22 | STOP dok vozi | `CMD=STOP RES=OK`, pa `NAV_IDLE` i `TUR IDLE`, Mod IDLE | ✅ Prošlo | 21.12.2026 |

### 3. Test sa pravim vozilom (ESP-01)

Ploča EasyPIC Fusion v7 sa JoyCar-om (motori, HC-SR04, baterija), servom, IR Distance Click-om i ESP-01 (biblioteka iz #65), program `firmware/tests/demo_misija.c` (#95). Aplikacija na Windowsu 11, ista WiFi mreža (2.4 GHz).

| # | Slučaj | Očekivano | Rezultat | Datum |
|---|---|---|---|---|
| 1 | Spajanje vozila preko WiFi-ja | HELLO CONN=1, status „Konekcija uspostavljena“, IP ploče i FW 0.1 | ✅ Prošlo | 21.12.2026 |
| 2 | STAT svake sekunde | Panel prati MODE, NAV, TUR i stvarni napon baterije (VBAT) | ✅ Prošlo | 21.12.2026 |
| 3 | START iz aplikacije | `CMD=START RES=OK`, NAV_CRUISE, SEARCH, motori se vrte | ✅ Prošlo | 21.12.2026 |
| 4 | Prepreka (HC-SR04) | `NAV_SLOW REASON=OBSTACLE DIST=...` u logu i panelu | ✅ Prošlo | 21.12.2026 |
| 5 | Meta (IR + servo) | `TUR: TRACK → AIM → FIRE → COOLDOWN` | ✅ Prošlo | 21.12.2026 |
| 6 | STOP i SPACE | `CMD=STOP RES=OK`, motori stanu | ✅ Prošlo | 21.12.2026 |
| 7 | Reset ploče dok radi | Aplikacija za 3 s javi prekid, ploča se sama ponovo spoji (HELLO CONN=1) | ✅ Prošlo | 21.12.2026 |
| 8 | Prekid WiFi-ja dok ploča radi | HELLO CONN=2, `FAILSAFE REASON=LINK`, `LINK_RESTORED` | TBD (nije testirano) | |

Napomena: reset u slučaju 7 izazvao je pad napona (`reset: BOR`) kad je servo, napajan sa EasyPIC-a, naglo trznuo. Zato je u demu trzaj isključen (`FIRE_KICK_DEG 0`).

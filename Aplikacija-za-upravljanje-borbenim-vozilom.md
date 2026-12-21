# Aplikacija

PC aplikacija (Java + JavaFX) za upravljanje borbenim vozilom: komande START i STOP, prikaz stanja vozila i logova.

- [Interfejs i poruke](#interfejs-i-poruke): konekcija, komande, format log poruka (#73)
- [Dizajn GUI-ja](#dizajn-gui-ja): izgled prozora i ponašanje po stanjima (#74)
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

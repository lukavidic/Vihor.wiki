# Specifikacija zahtjeva (Requirements specification)
 
**Projekat:** Autonomna mobilna platforma sa integrisanim elektromagnetskim topom
**Verzija:** 0.15 (nacrt)
**Napomena:** Vrijednosti označene sa **TBD** treba potvrditi sa profesorom ili mjerenjem.
 
---
 
## 1. Uvod
 
### 1.1 Svrha dokumenta
Dokument opisuje šta autonomno vozilo na JoyCar platformi mora da radi i koja ograničenja ima. Služi kao polazna tačka za projektovanje hardvera, firmvera i aplikacije.
 
### 1.2 Opis sistema
Sistem se sastoji od:
- **vozila** na JoyCar platformi (motori i JoyCar ploča sa drajverima motora) i naše upravljačke ploče (PCB) koja JoyCar ploči zadaje komande kretanja,
- **okretne kule (turret)** sa servo motorom SG90, na kojoj su **elektromagnetski top**, **meta** i **senzor udaljenosti za metu**,
- **senzora udaljenosti za prepreke** (ultrazvučni HC-SR04), fiksiranog nisko na šasiji,
- **WiFi modula** za komunikaciju,
- **PC aplikacije** za pokretanje, zaustavljanje i prijem log poruka.
Vozilo autonomno traži i gađa **pokretnu metu** na suparničkom vozilu istog tipa.
 
### 1.3 Definicije
| Pojam | Značenje |
|---|---|
| Senzor udaljenosti | Senzor za mjerenje udaljenosti (HC-SR04 ili IR modul; u zadatku se naziva ToF senzor) |
| Kula (turret) | Okretni dio na vozilu sa topom, metom i senzorom za metu |
| Coilgun | Elektromagnetski top |
| Meta | Površina na suparničkom vozilu koja se gađa, viša od prepreka na polju |
| Log poruka | Tekstualna poruka koju vozilo šalje aplikaciji |
| MCU | Mikrokontroler |
 
### 1.4 Učesnici
- **Operater:** pokreće i zaustavlja vozilo i prati logove.
- **Vozilo:** autonomno izvršava zadatak.
- **Suparničko vozilo:** pokretna meta i prepreka.
---
 
## 2. Funkcionalni zahtjevi
 
### 2.1 Upravljanje vozilom i kretanje
| ID | Zahtjev |
|---|---|
| FR-01 | Vozilo se kreće autonomno nakon komande START i zaustavlja se na komandu STOP. |
| FR-02 | Ploča upravlja kretanjem (naprijed, nazad, skretanje, zaustavljanje) slanjem komandi JoyCar ploči, koja sadrži drajvere motora. |
 
### 2.2 Detekcija prepreka i kontrola kolizije
| ID | Zahtjev |
|---|---|
| FR-03 | Vozilo ima dva senzora udaljenosti: **nisko postavljen na šasiji** za prepreke i **na kuli** za metu. Meta je viša od prepreka, pa senzor na kuli ne reaguje na prepreke. |
| FR-04 | Kada senzor na šasiji detektuje prepreku bližu od praga (**TBD** mm), vozilo se zaustavlja ili je zaobilazi. Izbjegavanje prepreke ima prioritet nad drugim komandama kretanja. |
 
### 2.3 Detekcija i praćenje mete
| ID | Zahtjev |
|---|---|
| FR-05 | Vozilo traži metu okretanjem kule i detektuje je senzorom na kuli. Ako meta nije u opsegu okretanja kule, vozilo se kreće dok je senzor ne otkrije. |
| FR-06 | Kada je meta detektovana, kula se okreće dok meta nije u liniji topa. Top i senzor su na kuli u istom smjeru, pa je poravnanje senzora ujedno i poravnanje topa. |
| FR-12 | Kulu okreće servo motor SG90, a ploča zadaje željeni ugao. Izmjereni opseg servo motora je 180°, odnosno 90° lijevo i desno od sredine (`hwsw-interface.md`, 3.2). Van tog opsega meta se traži i kretanjem vozila (FR-05). |
 
### 2.4 Elektromagnetski top
| ID | Zahtjev |
|---|---|
| FR-07 | Ploča puni kondenzator topa do radnog napona od oko **40 V** i mjeri njegov napon (kit HU-064A puni najviše ~51 V, izmjereno 1.12.2026). |
| FR-08 | Top ispaljuje projektil kada je meta poravnata i kondenzator napunjen, uz minimalni razmak između ispaljivanja od oko **40 s** (vrijeme punjenja do radnog napona). |
 
### 2.5 Komunikacija i aplikacija
| ID | Zahtjev |
|---|---|
| FR-09 | Vozilo se povezuje na WiFi mrežu i uspostavlja vezu sa aplikacijom. |
| FR-10 | Aplikacija ima komande **START** i **STOP**. |
| FR-11 | Vozilo šalje log poruke (stanje, udaljenost, ispaljivanje, greške), a aplikacija ih prikazuje u realnom vremenu. |
| FR-13 |  Vozilo kontinuirano prati nivo baterije. Kada nivo padne ispod 30%, vozilo šalje WARN log poruku i ograničava PWM signal motora na najviše 50%. Kada nivo padne na 5% ili niže, ili napon baterije padne ispod 4.0 V, vozilo šalje ERROR log poruku i aktivira FAILSAFE: motori se zaustavljaju, top se razoružava, a obje mašine stanja prelaze u IDLE. |
 
### 2.6 Stanja sistema
Sistem radi kao **dvije nezavisne mašine stanja**, koje rade istovremeno. Komanda START pokreće obje, a STOP ih vraća u stanje IDLE.
 
**Vozilo (šasija)**, koristi senzor na šasiji i upravlja motorima:
 
`IDLE → NAV_CRUISE → NAV_SLOW ⇄ NAV_AVOID`
 
- NAV_CRUISE: vozilo se kreće.
- NAV_SLOW: detektovana je prepreka ili je nivo baterije ispod 30%, pa vozilo automatski usporava radi uštede energije.
- NAV_AVOID: prepreka je bliža od praga koji govori da li vozilo treba da se kreće, pa se vozilo zaustavlja, okreće i na taj način zaobilazi prepreku čime se vraća u stanje NAV_CRUISE.
**Meta i top**, koristi senzor na kuli i upravlja kulom i topom:
 
`IDLE → SEARCH → TRACK → AIM → FIRE → COOLDOWN → SEARCH`
 
- SEARCH: kula se okreće i traži metu.
- TRACK: meta je pronađena, vozilo staje, kula prati metu i počinje punjenje kondenzatora. Ako se meta izgubi, vraća se u SEARCH.
- AIM: meta je u liniji topa, kula fino poravnava, a punjenje se nastavlja. Ako meta izađe iz linije topa, ali je i dalje vidljiva, vraća se u TRACK.
- FIRE: meta je zaključana, kondenzator napunjen i protekao je minimalni razmak između ispaljivanja (FR-08), pa top ispaljuje projektil i prelazi u COOLDOWN.

`AIM → TRACK`
- Ukoliko meta izađe iz linije topa, ali je i dalje vidljiva, vraća se u stanje TRACK.

`TRACK → SEARCH`, `AIM → SEARCH`
- Ukoliko je meta izgubljena, prelazi se u stanje SEARCH.   

`COOLDOWN → SEARCH`
- Nakon hladjenja prelazi se u stanje SEARCH.

Ukoliko se pritisne taster STOP, kod obe mašine stanja se prelazi u stanje IDLE bez obzira u kojem se stanju trenutno nalazi sistem.
Mašine su nezavisne jer upravljaju različitim dijelovima (motori i kula). Kad mašina mete traži metu kretanjem vozila (FR-05), stanje AVOID ima prioritet nad tom komandom. Kondenzator se puni tokom stanja TRACK i AIM dok vozilo stoji, a minimalni razmak između ispaljivanja je uslov u zahtjevu FR-08.
 
---
 
## 3. Nefunkcionalni zahtjevi
 
### 3.1 Performanse
| ID | Zahtjev |
|---|---|
| NFR-01 | **Odziv:** reakcija na prepreku u roku od **TBD** ms, izvršenje STOP komande u roku od **TBD** ms, a vrijeme od detekcije mete do ispaljivanja je najviše **TBD** s. |
| NFR-02 | **Tačnost:** efektivni domet i procenat pogodaka određuju se mjerenjem (**TBD**). |
 
### 3.2 Sigurnost
| ID | Zahtjev |
|---|---|
| NFR-03 | **Sigurnost:** napon kondenzatora ograničava sam kit (najviše ~51 V, kondenzator 1000 µF / 100 V). Kondenzator se sam prazni kroz otpornike kita, a prekidač K1 isključuje punjenje. Ispaljivanje nije moguće bez potvrđenog punjenja. |
 
### 3.3 Pouzdanost i otpornost na greške
| ID | Zahtjev |
|---|---|
| NFR-04 | **Failsafe:**  pri gubitku WiFi veze ili kritičnom nivou baterije (FR-13) vozilo se zaustavlja, top se razoružava, a obje mašine stanja prelaze u IDLE.  |
| NFR-05 | **Pouzdanost:** greške se bilježe i šalju kao log poruke, a firmver koristi watchdog timer. |
 
### 3.4 Hardverska ograničenja
| ID | Zahtjev |
|---|---|
| NFR-06 | **Hardver:** ploča se uklapa u JoyCar platformu (dimenzije, konektori), dvoslojna je i izrađena u KiCadu. Vozilo se napaja iz 4 × AA baterija JoyCar-a, a top iz vlastitih 2 × AA. Ploča koristi napone 3v3, 5V i V_BAT sa zaglavlja JoyCar ploče, bez vlastitih regulatora. Komunikacija sa JoyCar pločom i nivoi signala usklađuju se prema njenoj dokumentaciji (**TBD**). |
 
### 3.5 Softverska ograničenja i održivost
| ID | Zahtjev |
|---|---|
| NFR-07 | **Firmver:** modularan (WiFi, senzori udaljenosti, motori, kula, top, mašine stanja), dokumentovan Doxygen komentarima. |
| NFR-08 | **Aplikacija:** radi na standardnom PC-u (**TBD**) i prikazuje START, STOP, osnovno stanje vozila (mod, stanja mašina, baterija) i prozor sa logovima. |
| NFR-09 | **Održivost:** projekat je u Git repozitoriju, a podešavanja (WiFi, IP, pragovi) u jednoj konfiguracionoj datoteci. |
 
### 3.6 Okruženje
| ID | Zahtjev |
|---|---|
| NFR-10 | **Okruženje:** rad u zatvorenom prostoru, na ravnoj podlozi, uz stabilnu WiFi mrežu. |
 
---
 
## 4. Format log poruka
 
```
[vrijeme s] NIVO MODUL: tijelo
[11.0s] INFO TUR: STATE=TRACK DIST=830 ANGLE=-20
[53.0s] INFO GUN: FIRE VCAP=39.8
[60.0s] ERROR GUN: FAULT REASON=NO_RISE
```
 
Komande aplikacije: `START\n`, `STOP\n` i `PING\n` (provjera veze). Poruke se završavaju znakom novog reda.
 
Tačan format, sve poruke i tok veze su u dokumentu [[Aplikacija za upravljanje borbenim vozilom]].
 
---
 
## 5. Use-case dijagram
 
```mermaid
flowchart LR
    Op([Operater])
    Veh([Vozilo])
    Opp([Suparničko vozilo])
 
    subgraph Sistem["Aplikacija i vozilo"]
        UC1(Pokreni vozilo - START)
        UC2(Zaustavi vozilo - STOP)
        UC3(Pregledaj log poruke)
        UC4(Autonomno se kreći)
        UC5(Izbjegni koliziju)
        UC6(Traži i prati metu kulom)
        UC7(Napuni top)
        UC8(Ispali projektil)
    end
 
    Op --> UC1
    Op --> UC2
    Op --> UC3
    Veh --> UC4
    Veh --> UC5
    Veh --> UC6
    Veh --> UC7
    Veh --> UC8
    Opp -.-> UC6
    UC4 -. uključuje .-> UC5
    UC8 -. uključuje .-> UC7
    UC8 -. uključuje .-> UC6
```
 
---
 
 
## 6. Praćenje (traceability)
 
| Funkcionalnost iz zadatka | Zahtjevi |
|---|---|
| Autonomno vozilo na JoyCar platformi | FR-01, FR-02 |
| Pozicioniranje i gađanje pokretne mete | FR-05, FR-06, FR-08, FR-12 |
| Elektromagnetski top | FR-07, FR-08 |
| Upravljanje vozilom, kontrola kolizije, senzori udaljenosti | FR-02, FR-03, FR-04 |
| WiFi: START/STOP i log poruke | FR-09, FR-10, FR-11 |

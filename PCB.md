Štampana ploča „Vihor“ je projektovana u **KiCad 10** i nalazi se u repou: [`hardware/Vihor/Vihor.kicad_pcb`](https://github.com/lukavidic/Vihor/blob/dev/hardware/Vihor/Vihor.kicad_pcb). Ploča ulazi u micro:bit utor JoyCar ploče umjesto micro:bita, a napajanje dobija sa zaglavlja JoyCar ploče.
 
Ploča je projektovana u KiCadu 10 (`hardware/Vihor/Vihor.kicad_pcb`). Ulazi u micro:bit utor JoyCar ploče umjesto micro:bita, a napajanje dobija sa zaglavlja JoyCar ploče.
 
## Osnovni podaci
 
| Stavka | Vrijednost |
|---|---|
| Dimenzije | 51.6 × 51.6 mm (donja ivica je jezičak za utor) |
| Broj slojeva | 2 (F.Cu gore, B.Cu dolje) |
| Debljina ploče | 1.6 mm (FR4), bakar 35 µm (1 oz) |
| Završna obrada | ENIG (i na zlatnim prstima) |
| Maska / natpisi | zelena / bijeli |
| Proizvođač | JLCPCB (Kina) |
| Verzija ploče | v1.0 |
| Natpis (gore) | „VIHOR v1.0 RE/MKS 26/27“ i imena autora, iznad jezička |
| Natpis (dolje) | „Designed in Republika Srpska“ |
 
![Ploča odozgo](https://raw.githubusercontent.com/lukavidic/Vihor/dev/docs/images/pcb-gore.jpg)
 
![Ploča odozdo](https://raw.githubusercontent.com/lukavidic/Vihor/dev/docs/images/pcb-dolje.jpg)
 
![3D prikaz : ukoso](https://raw.githubusercontent.com/lukavidic/Vihor/dev/docs/images/pcb-strana.jpg)
 
## Slojevi
 
| Sloj | Šta je na njemu |
|---|---|
| Gornji (F.Cu) | Svi dijelovi, većina signalnih vodova i bakarna površina spojena na +3.3V |
| Donji (B.Cu) | Bakarna površina spojena na GND i kratki prelazi vodova preko vija |
 
Svaka SMD masa (kondenzatori, IC1, otpornici prema GND) ima kratak vod do vije, koja je spaja sa GND površinom na donjoj strani.
 
## Pravila izrade
 
Pravila su prilagođena mogućnostima JLCPCB-a, uz rezervu.
 
| Pravilo | Vrijednost |
|---|---|
| Najmanji razmak bakra | 0.2 mm |
| Najmanja širina voda | 0.2 mm |
| Najmanja vija | 0.7 mm (rupa 0.35 mm) |
| Bakar do ivice ploče | 0.5 mm (osim prstiju J5, koji idu do ivice) |
| Vija do voda | 0.3 mm |
 
| Klasa vodova | Mreže | Širina voda | Vija |
|---|---|---|---|
| Default | svi signali | 0.25 mm | 0.8 / 0.4 mm |
| Power | +3.3V, +5V, GND | 0.6 mm | 0.8 / 0.4 mm |
| VBAT_TOP | VBAT, VBAT_F, VBAT_TOP | 1.0 mm | 1.0 / 0.5 mm |
 
Dodatna pravila su u `hardware/Vihor/Vihor.kicad_dru`: prsti J5 smiju ići do ivice ploče i dijele jedan otvor u masci.
 
## Raspored blokova
 
Gledano odozgo, sa jezičkom J5 dolje:
 
| Dio ploče | Šta je tu |
|---|---|
| Gore lijevo | ESP-01 (U1) u utičnici 2 × 4, sa C2, C3 i pull-up otpornicima R1, R2, R6 i R8. Antena modula izlazi preko gornje ivice ploče. |
| Gore u sredini | Programski konektor J3 i test tačke TP2, TP3, TP6 i TP7 (GND) |
| Gore desno | Debug konektor J4, dugme SW1, LED D2, konektor napajanja J6 |
| Sredina | PIC24FJ64GA702 (IC1) sa C4, C5 i C6 uz pinove napajanja i C1 (100 µF) |
| Desno | Konektor topa J2, osigurač F1, kratkospojnik JP1, R3, R4, R5, R7 i D1 |
| Lijevo | Konektor IR senzora J1 |
| Dolje | Red otpornika prema J5 (R11–R18) i zlatni prsti J5 |
 
Raspored pinova ESP-01 provjeren je papirnom probom 1:1 sa stvarnim modulom (#46).
 
Odluke pri projektovanju:
- **ESP-01 na gornjoj ivici:** antena je izvan ploče i što dalje od motora i baterija, a ispod antene nema bakra.
- **Kondenzatori uz PIC:** C6 (100 nF) je uz AVDD/AVSS (pinovi 28 i 27), C5 (10 µF) uz VCAP (pin 20), C4 (100 nF) uz VDD (pin 13). Kod pina 27 masa ide redom: pin → C6 → vija.
- **Širi vodovi za VBAT:** napajanje topa ide vodovima od 1.0 mm (J6 → F1 → JP1 → J2).
- **Otpornici uz J5:** serijski otpornici R13 (ECHO) i R18 (TRIG) i R11 (VBAT_SENSE) su odmah iznad prstiju, pa su vodovi prema JoyCar-u kratki.
- **Na jezičku nema vija ni bakarnih površina,** samo prsti i kratki vodovi od njih.
## Ivični konektor J5
 
| Stavka | Vrijednost |
|---|---|
| Širina jezička | 51.6 mm (utor 52.06 mm) |
| Dubina jezička | 7.62 mm (do te linije nema dijelova) |
| Prsti | 9 prstiju 1.0 × 7.0 mm, samo na gornjoj strani (F.Cu) |
| Footprint | `vihor:MicroBit_EdgeFingers_9` |
| Zazor u utoru | oko 1 mm (papirna proba) |
| Strana prstiju u utoru | gornja (F.Cu); kontakti u JoyCar utoru su samo s gornje strane (provjereno u #46) |
 
Raspored signala na prstima je na stranici [Električna šema](Električna-šema) (konektor J5), a pozicije prema JoyCar kontaktima na stranici [HW SW interfejs](HW-SW-interfejs).
 
## Konektori
 
| Oznaka | Namjena | Pin 1 → zadnji pin | Položaj |
|---|---|---|---|
| J1 | IR Distance Click | +3.3V, GND, IR_OUT, IR_EN | lijeva ivica |
| J2 | Top | VBAT_TOP, GND, TOP_CHARGE, TOP_FIRE, CAP_V, TOP_RESERVE | desna ivica, dolje |
| J3 | PICkit 3 | MCLR, +3.3V, GND, PGD1, PGC1 | gornja ivica, sredina |
| J4 | Debug UART | DEBUG_TX, GND | gornja ivica, desno |
| J5 | JoyCar utor | GND, SDA, SCL, EDGE_3V, BUZZER, VBAT_SENSE, ECHO, TRIG, SERVO_PWM | donja ivica |
| J6 | Napajanje sa JoyCar zaglavlja | +3.3V, +5V, VBAT, GND | desna ivica, gore |
| U1 | ESP-01 | utičnica 2 × 4 | gore lijevo |
 
Pin 1 svakog konektora je označen na natpisu ploče (oznaka iz footprinta). Nazivi na ploči: ESP-01 (U1), IR (J1), TOP (J2), PICKIT (J3), DEBUG (J4), PWR (J6).
 
## Test tačke
 
| Oznaka | Signal | Očekivano |
|---|---|---|
| TP1 | VBAT | oko 6.4 V sa punim baterijama (izmjereno 6.45 V) |
| TP2 | UART_TX (PIC → ESP) | 3.3 V u mirovanju |
| TP3 | UART_RX (ESP → PIC) | 3.3 V u mirovanju (samo sa ESP-01 u utičnici) |
| TP4 | SDA | 3.3 V u mirovanju (pull-up na JoyCar ploči) |
| TP5 | SCL | 3.3 V u mirovanju (pull-up na JoyCar ploči) |
| TP6 | +3.3V | 3.3 V |
| TP7 | GND | masa: tu se kači crna sonda (veća pločica sa rupom 1.0 mm) |
 
## Kratkospojnik JP1
 
JP1 spaja napajanje topa (VBAT iza osigurača F1) sa konektorom J2. Bez kratkospojnika top nema napajanje, a ostatak ploče radi normalno.
 
JP1 se **skida**:
- kad top nije priključen,
- pri programiranju i prvom uključenju,
- pri bilo kakvom radu na topu (kondenzator topa može biti napunjen).
## Sastavljanje
 
Redoslijed lemljenja:
1. IC1 (SOIC-28), pazeći na pin 1.
2. Otpornici i kondenzatori 0805, D2 (LED), F1 (1206).
3. Provjera kratkog spoja između +3.3V i GND (prije daljeg lemljenja).
4. SW1, konektori J1, J2, J3, J4, J6, JP1.
5. C1 (100 µF, radijalni).
6. Ženska letvica 2 × 4 za ESP-01.
Ne ugrađuju se (DNP): R12, R14, R16 i R17 (razlozi na stranici [Hardverska arhitektura](Hardverska-arhitektura), odjeljak 9.3). Dijelovi za top (F1, R5, R7, D1) ugrađuju se kad se odrede vrijednosti (**TBD**).
 
Polaritet:
| Dio | Oznaka |
|---|---|
| IC1 | tačka ili zarez na kućištu = pin 1 (MCLR) |
| C1 | + na +3.3V (duža nožica) |
| D2 | katoda prema GND |
| D1 | katoda (traka) na VCAP_SENSE, anoda na GND |
 
## Puštanje u rad
 
**Prije prvog napajanja** (multimetrom, ploča nije u JoyCar-u):
1. Nema kratkog spoja između +3.3V (TP6) i GND (TP7).
2. Nema kratkog spoja između VBAT (TP1) i GND (TP7).
3. Nema kratkog spoja između +5V (J6, pin 2) i GND.
**Prvo uključenje:**
1. ESP-01 nije u utičnici, JP1 je skinut.
2. Ploča u utoru JoyCar-a, kabl sa JoyCar zaglavlja na J6.
3. Uključiti JoyCar i izmjeriti TP6 (3.3 V) i TP1 (napon baterije) prema TP7 (GND).
**Programiranje:**
- PICkit 3 na J3. Pin 1 (MCLR) je označen strelicom na PICkit-u; raspored J3 odgovara PICkit-u 3 (pinovi 1–5).
- Ploča se napaja sa JoyCar-a, ne iz programatora (u MPLAB IPE isključiti napajanje iz alata).
- Program se upisuje iz MPLAB IPE.
**Priprema ESP-01** (prije stavljanja u utičnicu):
- AT firmver (ESP8266 NonOS AT Bin V1.7.4) i brzina 9600 baud (`AT+UART_DEF=9600,8,1,0,0`).
- Postupak je opisan na stranici [HW SW interfejs](HW-SW-interfejs) (odjeljak o ESP-01).
**Prvi testovi:**
1. LED D2 (RA2) trepće.
2. Dugme SW1 (RB5) mijenja stanje LED-a.
3. I2C prema JoyCar-u: motori se okreću.
4. WiFi: ESP-01 se spaja na mrežu i šalje poruku TCP serveru.
Test programi u `firmware/tests/` su pisani za razvojnu ploču (dsPIC33), pa ih za PIC24 treba prilagoditi (**TBD**).
 
## Proizvodnja
 
| Stavka | Vrijednost |
|---|---|
| Gerber i drill fajlovi | [`hardware/fab/`](https://github.com/lukavidic/Vihor/blob/dev/hardware/fab/README.md) (`vihor-gerber-v1.0.zip`) |
| BOM | [`hardware/bom/README.md`](https://github.com/lukavidic/Vihor/blob/dev/hardware/bom/README.md) (Mouser, procjena oko 14 € + dostava) |
| Pozicije dijelova | nisu potrebne, ploča se lemi ručno |
| Postavke narudžbe | 2 sloja, 1.6 mm, ENIG, zelena maska, bijeli natpisi, bez broja narudžbe; detaljno u [`hardware/fab/README.md`](https://github.com/lukavidic/Vihor/blob/dev/hardware/fab/README.md) |
| Cijena ploča | oko 33 USD za 5 ploča sa dostavom (JLCPCB, 30.11.2026) |
 
## Povezane stranice
 
- [Električna šema](Električna-šema): listovi šeme, blokovi i konektori
- [Hardverska arhitektura](Hardverska-arhitektura): blokovi, napajanje i DNP dijelovi
- [Spisak komponenti](Spisak-komponenti): svi dijelovi sa vrijednostima i footprintima
- [HW SW interfejs](HW-SW-interfejs): pinovi mikrokontrolera, JoyCar kontakti i priprema ESP-01
- [Release v0.2-pcb](https://github.com/lukavidic/Vihor/releases/tag/v0.2-pcb): Gerber ZIP, PDF šeme i BOM za narudžbu
## Ažuriranje
 
Izvor ove stranice je odjeljak 10 dokumenta `docs/architecture/hardware.md`. Nakon izmjene ploče ažurirati taj odjeljak, slike u `docs/images/` (`pcb-gore.jpg`, `pcb-dolje.jpg`, `pcb-strana.jpg`) i ovu stranicu.

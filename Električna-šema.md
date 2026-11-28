Šema ploče „Vihor“ je nacrtana u **KiCad 10** i nalazi se u repou, u folderu `hardware/Vihor`.
 
**PDF šeme (svi listovi):** [docs/Vihor.pdf](https://github.com/lukavidic/Vihor/blob/dev/docs/Vihor.pdf)
 
PDF se otvara bez KiCad-a. Klikom na blok na naslovnom listu prelazi se na odgovarajući list.
 
## Listovi
 
| List | Fajl | Sadržaj |
|---|---|---|
| Korijenski list | `Vihor.kicad_sch` | Naslovni list sa nazivom, revizijom i datumom; vodi na listove „Blok šema“ i „Moduli“ |
| Blok šema | `blok_sema.kicad_sch` | Blok dijagram: četiri bloka ploče, vanjski dijelovi (PC aplikacija, okretna kula, JoyCar ploča) i signali između njih |
| Moduli | `moduli.kicad_sch` | Cijela električna šema, podijeljena na četiri bloka |
 
## Blokovi na listu „Moduli“
 
| Blok | Glavni dijelovi |
|---|---|
| MCU i napajanje | PIC24FJ64GA702 (IC1), ulaz napajanja sa JoyCar zaglavlja (J6) sa kondenzatorom C7, programski konektor (J3), debug konektor (J4), dugme START/STOP (SW1), statusna LED (D2), test tačke (TP1–TP7) |
| Ivični konektor | Zlatni prsti za micro:bit utor JoyCar ploče (J5), serijski otpornici na ECHO (R13) i TRIG (R18), neugrađena mjesta za I2C pull-up (R14, R16), djelitelj baterije (R12) i premosnicu 3V (R17) |
| WiFi modul | ESP-01 (U1), pull-up otpornici za EN, RST, IO0 i IO2 (R1, R2, R6, R8), kondenzatori uz napajanje modula (C1 elektrolitski, C2, C3) |
| Senzori i top | Konektor IR Distance Click (J1), konektor topa (J2), osigurač (F1) i kratkospojnik (JP1) na napajanju topa, pull-down na TOP_CHARGE i TOP_FIRE, djelitelj napona kondenzatora (R5, R7) sa zener diodom (D1) |
 
## Konektori
 
| Oznaka | Namjena | Pinovi |
|---|---|---|
| J5 | Ivični konektor (micro:bit utor) | 1 GND, 2 SDA, 3 SCL, 4 EDGE_3V, 5 BUZZER, 6 VBAT_SENSE, 7 ECHO, 8 TRIG, 9 SERVO_PWM |
| J6 | Napajanje sa JoyCar zaglavlja | 1 +3.3V, 2 +5V, 3 VBAT, 4 GND |
| J3 | Programski konektor (ICSP) | 1 MCLR, 2 +3.3V, 3 GND, 4 PGD1, 5 PGC1 |
| J4 | Debug UART | 1 DEBUG_TX, 2 GND |
| J1 | IR Distance Click | 1 +3.3V, 2 GND, 3 IR_OUT, 4 IR_EN |
| J2 | Top | 1 VBAT, 2 GND, 3 TOP_CHARGE, 4 TOP_FIRE, 5 CAP_V, 6 TOP_RESERVE |
 
## Povezane stranice
 
- [PCB](PCB): štampana ploča, raspored, sastavljanje i puštanje u rad
- [Hardverska arhitektura](Hardverska-arhitektura): opis blokova, napajanja i organizacije šeme
- [Spisak komponenti](Spisak-komponenti): svi dijelovi sa vrijednostima i footprintima
- [HW SW interfejs](HW-SW-interfejs): pinovi mikrokontrolera, konektori i protokol
## Ažuriranje
 
Nakon svake izmjene šeme ponovo izvesti PDF (*File → Plot → Plot All Pages*, folder `docs/`) i uskladiti dokumente. Oznake dijelova u dokumentima provjeravaju se skriptom `provjeri_oznake.py` uz izvoz liste dijelova iz KiCad-a.

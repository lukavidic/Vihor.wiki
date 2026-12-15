**Issue:** #66 · **Biblioteka:** `firmware/lib/motors.h`, `motors.c` · **Test:** `firmware/tests/test_motors.c`

## 1. Opis komponente

Vozilo pokreću dva DC motora sa reduktorom na JoyCar platformi (Joy-IT). Motore ne napaja naš mikrokontroler direktno: na JoyCar ploči je **4-kanalni PWM kontroler** na I2C adresi **0x70** koji upravlja drajverima motora. PIC samo šalje I2C poruke sa željenom brzinom.

| Podatak | Vrijednost |
|---|---|
| Broj motora | 2 (lijevi i desni) |
| Napajanje motora | sa baterija JoyCar-a (4 × AA, V_BAT oko 6.4 V), preko drajvera na JoyCar ploči |
| Upravljanje | PWM kontroler na I2C adresi 0x70 (vjerovatno PCA9633, oznaka čipa nije provjerena) |
| Kanala po motoru | 2 (jedan za naprijed, jedan za nazad) |
| Vrijednost PWM-a | 0–255 po kanalu |

## 2. Princip rada

PWM kontroler ima četiri izlaza. Svaki izlaz daje PWM signal čiji odnos impuls/pauza (0–255) određuje registar. Izlazi vode na ulaze drajvera motora (H-most): za svaki motor jedan ulaz okreće motor naprijed, a drugi nazad. Veći PWM znači veći srednji napon na motoru, pa i veću brzinu.

| Stanje ulaza motora | Rezultat (izmjereno) |
|---|---|
| naprijed = PWM, nazad = 0 | motor se vrti naprijed |
| naprijed = 0, nazad = PWM | motor se vrti nazad |
| oba 0 | motor staje brže |
| oba 255 | motor staje sporije („meko kočenje“ iz JoyCar uputstva) |

## 3. Interfejs

| Signal | Smjer (iz MCU) | Napon | Opis |
|---|---|---|---|
| SCL | izlaz (open-drain) | 3.3 V | I2C takt, pull-up na JoyCar ploči |
| SDA | ulaz/izlaz (open-drain) | 3.3 V | I2C podaci, pull-up na JoyCar ploči |
| GND | | | zajednička masa |

Protokol: I2C, 7-bitna adresa **0x70**, brzina 100 kHz (testirano) ili 400 kHz (JoyCar primjer). Svaka poruka je `[registar, vrijednost]`.

| Registar | Namjena |
|---|---|
| 0x00 (MODE1) | 0x01 = normalan rad (bez sleep moda) |
| 0xE8 (LEDOUT 0x08 uz auto-inkrement) | 0xAA = sva 4 izlaza pod PWM kontrolom |
| 0x02 (PWM0) | desni motor nazad |
| 0x03 (PWM1) | desni motor naprijed |
| 0x04 (PWM2) | lijevi motor nazad |
| 0x05 (PWM3) | lijevi motor naprijed |

Raspored kanala je provjeren testom na vozilu (`hwsw-interface.md`, odjeljak 4.2).

I2C skeniranje (test osnovnih drajvera, 15.12.2026) na JoyCar magistrali nalazi `0x38 0x60 0x70`. Vjerovatno je 0x60 vlastita adresa PWM kontrolera, a 0x70 njegova zajednička ("All Call") adresa, koja je kod čipa PCA9633 podrazumijevano 0x70. Biblioteka koristi 0x70, kao JoyCar primjer koda, i upravljanje radi.

## 4. Povezivanje sa MCU

| Signal komponente | Ploča Vihor (PIC24) | EasyPIC (dsPIC33, test) | Napomena |
|---|---|---|---|
| SCL | RB8 (SCL1) → J5 → P19 | RG2 (SCL1) → P19 na JoyCar zaglavlju | |
| SDA | RB9 (SDA1) → J5 → P20 | RG3 (SDA1) → P20 na JoyCar zaglavlju | |
| GND | J5, GND | GND EasyPIC-a → GND JoyCar-a | obavezno |

Za test na EasyPIC-u: micro:bit nije u utoru JoyCar-a, **vozilo je podignuto (točkovi u zraku)**, SW12 prekidači 1 i 2 ON i terminal na USB UART A (9600 8N1, bez kontrole toka). Dodatni pull-up otpornici nisu potrebni: pull-up otpornici su na JoyCar ploči i rade samo kad je JoyCar uključen.

## 5. Upravljanje sa strane MCU

- Periferija: **I2C1** kao master (drajver `i2c`), sa vremenskim ograničenjem od 5 ms za svaku operaciju: ako JoyCar nije uključen, funkcija vraća grešku i program radi dalje.
- `motors_init()` šalje dvije inicijalizacione poruke (MODE1 i LEDOUT) i zaustavlja motore.
- Brzina se zadaje u procentima (-100..100). Svaka vrijednost različita od 0 pretvara se u PWM od **120** (1 %) do **255** (100 %), jer motori ispod ~90–110 ne kreću (izmjereno). Tako i mala brzina pokreće motor.
- Za svaki motor se šalje vrijednost na kanal naprijed ili nazad, a drugi kanal tog motora je 0.
- Ograničenje brzine (`motors_set_limit`) služi za FR-13: pri slaboj bateriji najviše 50 %.
- Kompenzacija razlike motora (`MOTORS_BIAS_L`, `MOTORS_BIAS_R` u `motors.h`) usporava jedan motor u procentima. Vrijednost se određuje testom.
- Ako se zada ista brzina kao prošli put, I2C poruke se ne šalju ponovo (glavna petlja može pozivati `motors_drive()` stalno).
- Jedna promjena brzine su 4 I2C poruke, oko 1.5 ms na 100 kHz.

## 6. Biblioteka (API)

| Funkcija | Opis | Povratna vrijednost |
|---|---|---|
| `motors_init()` | inicijalizacija PWM kontrolera, motori stoje | 0 ili I2C greška |
| `motors_drive(speed_l, speed_r)` | brzina lijevog i desnog motora, -100..100 % | 0 ili I2C greška |
| `motors_stop()` | svi kanali 0 (najbrže zaustavljanje) | 0 ili I2C greška |
| `motors_brake()` | svi kanali 255 (meko kočenje) | 0 ili I2C greška |
| `motors_set_limit(max)` / `motors_get_limit()` | najveća dozvoljena brzina u % | |
| `motors_get_speed(&l, &r)` | zadnja zadata brzina (poslije ograničenja) | |
| `motors_last_error()` | rezultat zadnje I2C komunikacije | 0 ili I2C greška |
| `motors_set_raw(p0, p1, p2, p3)` | direktan upis PWM kanala, samo za testove | 0 ili I2C greška |

Greške: `I2C_ERR_NACK` (-1, uređaj 0x70 ne odgovara), `I2C_ERR_TIMEOUT` (-2), `I2C_ERR_BUS` (-3).

Primjer upotrebe:

```c
board_init();
tick_init();
i2c_init(I2C_HZ);
if (motors_init() != 0) { /* JoyCar nije uključen ili I2C nije spojen */ }

motors_drive(60, 60);     /* naprijed 60 % */
motors_drive(-60, 60);    /* okret ulijevo u mjestu */
motors_set_limit(50);     /* slaba baterija (FR-13) */
motors_stop();
```

## 7. Jedinični test

Program: `firmware/tests/test_motors.c` (komande preko terminala, vozilo podignuto).

| Provjera | Postupak | Očekivano | Rezultat |
|---|---|---|---|
| Inicijalizacija | uključiti, pa pokrenuti program | `Init: ... I2C: OK` | OK |
| Bez JoyCar-a | isključiti JoyCar, komanda `i` | greška (NACK ili greška magistrale), program radi dalje | OK: `greska magistrale` (bez napajanja JoyCar-a nema pull-up otpornika, pa su linije na nuli); program radi dalje, a poslije uključivanja JoyCar-a komande opet rade |
| Naprijed | `w` | oba točka naprijed | OK |
| Nazad | `s` | oba točka nazad | OK |
| Okret lijevo / desno | `a`, `d` | točkovi u suprotnim smjerovima | OK |
| Skretanje | `q`, `e` | unutrašnji točak sporije | OK |
| Stop / kočenje | razmak, `b` | razmak: brže staje; `b`: sporije staje | OK: razmak zaustavlja brže |
| Ograničenje | `l`, pa `w` sa brzinom 100 % | ispis `L=50% D=50%` | OK (i u automatskom testu: zadato 100 %, poslano 50 %) |
| Automatski test | `t` | 13 koraka po 2 s, svi `I2C: OK` | OK |
| Prag pokretanja | `k`, zapisati PWM kad krene svaki točak | lijevi ~80–90, desni ~90–110 (raniji test) | oba kreću oko 100, nekad jedan prije, nekad drugi |
| Kompenzacija | `w` na 60 %, uporediti točkove | približno jednako; ako ne, podesiti `MOTORS_BIAS_L/R` | nijedan motor nije stalno brži, `MOTORS_BIAS_L/R` ostaju 0 |

Datum testa: 15.12.2026 · Ploča: EasyPIC Fusion v7 (FRC takt, I2C ~100 kHz) · Izvršio: Luka

## 8. Ograničenja i napomene

- Oznaka čipa PWM kontrolera nije provjerena (vjerovatno PCA9633); inicijalizacija i registri su potvrđeni testom.
- Prag pokretanja zavisi od baterija i podloge: na podu i sa slabijim baterijama je viši, pa `MOTORS_PWM_MIN` (120) i kompenzaciju treba provjeriti na prototipu, sa vozilom na podu.
- Kad JoyCar nije uključen, I2C javlja grešku magistrale, jer su pull-up otpornici na JoyCar ploči.
- Nema povratne informacije o stvarnoj brzini (nema enkodera): brzina je samo zadata vrijednost PWM-a.
- Kompenzacija motora je konstanta, ne mijenja se u radu.

## 9. Izvori

- Datasheet: **TBD** (oznaka čipa PWM kontrolera nije provjerena; ako je PCA9633, datasheet NXP PCA9633)
- JoyCar uputstvo i primjer koda za micro:bit (Joy-IT)
- `docs/architecture/hwsw-interface.md`, odjeljak 4 (interfejs prema JoyCar ploči, izmjereni pragovi)
- `docs/architecture/software.md`, odjeljak 3.1 (modul Motors)
- Raniji test: `firmware/legacy/motor_test.c`

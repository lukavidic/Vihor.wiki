**Issue:** #69 · **Biblioteka:** `firmware/lib/turret.h`, `turret.c` · **Test:** `firmware/tests/test_turret.c`

## 1. Opis komponente

SG90 je mali servo motor (9 g) sa plastičnim zupčanicima. U vozilu okreće **kulu**, na kojoj su kalem topa sa cijevi, senzor za metu (IR Distance Click) i meta. Kula se okreće lijevo-desno da bi senzor pretražio prostor ispred vozila, a top se usmjerio prema meti.

| Podatak | Vrijednost (datasheet) |
|---|---|
| Napajanje | 4.8 V (radi od oko 4 V do 6 V) |
| Brzina | 0.1 s za 60° pri 4.8 V, bez opterećenja |
| Obrtni moment | 1.8 kg·cm pri 4.8 V |
| Upravljanje | PWM, perioda 20 ms (50 Hz), impuls 0.5–2.4 ms |
| Mrtva zona | 10 µs (manja promjena impulsa ne pomjera servo) |
| Ugao | do oko 180° po datasheetu; na našem servou izmjereno **180°** za impulse 0.5–2.5 ms (odjeljak 7) |

## 2. Princip rada

Servo ima mali DC motor, zupčanike i potenciometar na izlaznoj osovini. Elektronika u servou poredi širinu primljenog impulsa sa položajem potenciometra i okreće motor dok se oni ne poklope. Zato servo sam drži zadati položaj i nije mu potrebna povratna veza prema mikrokontroleru.

- Impuls se ponavlja svakih **20 ms**.
- **Širina impulsa** određuje položaj: 1.5 ms je sredina, kraći impuls je jedna strana, a duži druga.
- Dok stižu impulsi, servo drži položaj. Bez impulsa servo popušta.

## 3. Interfejs

| Signal | Smjer (iz MCU) | Napon | Opis |
|---|---|---|---|
| Signal (narandžasta žica) | izlaz | 3.3 V logika | PWM 50 Hz, impuls 0.5–2.5 ms |
| + (crvena žica) | — | 5 V (JoyCar) | napajanje servoa, **ne** sa 3.3 V |
| − (smeđa žica) | — | GND | zajednička masa sa mikrokontrolerom |

Tajming: perioda 20 ms. Sredina 1.5 ms, krajevi 0.5 ms i 2.5 ms. Servo reaguje na signal od 3.3 V bez pretvarača nivoa (ispitano, `hwsw-interface.md` 3.2).

## 4. Povezivanje sa MCU

| Signal komponente | Ploča Vihor (PIC24) | EasyPIC (dsPIC33, test) | Napomena |
|---|---|---|---|
| Signal | RB14 → J5 pin 9 → JoyCar P1 (Servo 1) | **RD5** (OC6) | RD0–RD4 su zauzeti (HC-SR04, top) |
| + | Servo 1 zaglavlje JoyCar-a | pin 5V na mikroBUS 1 | sa JoyCar-om: +5V sa njegovog zaglavlja |
| − | GND | GND (mikroBUS ili konektor PORTD) | sa JoyCar-om: GND JoyCar-a spojiti sa GND EasyPIC-a |

Za test na EasyPIC-u:
- servo: narandžasta → RD5, crvena → pin 5V na mikroBUS 1, smeđa → GND (žice muško-žensko)
- prije spajanja crvene žice izmjeriti napon na pinu 5V (oko 5 V)
- prekidač pull-up/pull-down za PORTD u srednjem položaju (isključen)
- SW12 prekidači 1 i 2 ON (USB UART A), terminal 9600 8N1

![Povezivanje servoa na EasyPIC](https://raw.githubusercontent.com/lukavidic/Vihor/dev/docs/images/servo-povezivanje.jpeg)

## 5. Upravljanje sa strane MCU

PWM se pravi **hardverski**, bez učešća procesora:
- **Timer2** broji periodu: Fcy = 3.685 MHz (unutrašnji oscilator FRC), djelitelj 1:8, pa je jedan korak 2.17 µs. `PR2 = 9212` daje periodu 20 ms.
- **Output Compare 6** (OC6, pin RD5) u PWM modu (`OCM = 110`) drži pin na 1 od početka periode dok Timer2 ne dostigne `OC6R`. Širina impulsa je `OC6RS × 2.17 µs`, npr. 1.5 ms → `OC6RS = 691`.
- Nova širina se upisuje u `OC6RS`, a modul je preuzima tek na početku sljedeće periode. Zato promjena ugla nikad ne napravi skraćen impuls.
- Svi brojevi se računaju iz `FCY` u `board.h`, pa vrijede i ako se takt promijeni.
- OC6 je izabran jer su pinovi RD0–RD4 (moduli OC1–OC5) zauzeti za HC-SR04 i top. Timer3 koristi HC-SR04, pa servo koristi Timer2.

Zašto ovako: impuls je tačan do 2.17 µs (servo ne vidi promjene ispod 10 µs), procesor ne čeka, a glavna petlja može raditi druge stvari. Stari test (`legacy/servo_test.c`) je pravio impuls sa `Delay_us()` i blokirao cijeli program.

Biblioteka pamti kad je servo zadnji put pomjeren i procjenjuje koliko mu treba da stigne: 3 ms po stepenu + 30 ms. `turret_is_settled()` javlja kad je to vrijeme prošlo, pa se tek tada mjeri udaljenost do mete.

## 6. Biblioteka (API)

| Funkcija | Opis | Povratna vrijednost |
|---|---|---|
| `turret_init()` | Timer2 + OC6, servo na sredinu | — |
| `turret_set_angle(deg)` | ugao od −90 do +90 (0 = sredina) | `TURRET_OK`, ili `TURRET_ERR_RANGE` ako je ugao van opsega (postavlja se krajnji) |
| `turret_get_angle()` | zadnji zadati ugao | stepeni |
| `turret_scan_step(direction)` | pomjera za 5° (+1 ili −1) | `TURRET_OK` ili `TURRET_AT_LIMIT` (došao do kraja) |
| `turret_is_settled()` | da li je servo stigao | `true` / `false` |
| `turret_set_pulse_us(us)` | direktno širina impulsa 500–2500 µs (kalibracija) | — |
| `turret_get_pulse_us()` | trenutna širina impulsa | µs |

`turret_is_settled()`, `turret_set_pulse_us()` i `turret_get_pulse_us()` su dodate uz funkcije iz `software.md` (3.1).

Primjer upotrebe (pretraga):

```c
turret_init();
int8_t smjer = 1;
while (1) {
    if (turret_is_settled()) {
        if (turret_scan_step(smjer) == TURRET_AT_LIMIT) smjer = -smjer;
    }
    /* ostatak glavne petlje */
}
```

## 7. Jedinični test

Program: `firmware/tests/test_turret.c`. Komande u terminalu: `c` sredina, `l`/`r` krajevi, `a`/`d` korak ±5°, `s` automatska pretraga, `1`–`5` impuls 0.5/1.0/1.5/2.0/2.5 ms, `+`/`−` impuls ±50 µs, `p` stanje.

| Provjera | Postupak | Očekivano | Rezultat |
|---|---|---|---|
| Srednja vrijednost signala | multimetar DC na RD5 prema GND, komande `1`, `3`, `5` | ~83 / ~248 / ~413 mV (3.3 V × impuls / 20 ms) | 82.2 / 246 / 410 mV (odstupanje < 1 %) |
| Perioda i širina impulsa (opciono) | osciloskop na RD5, komande `1`, `3`, `5` | 20.0 ms; 0.5 / 1.5 / 2.5 ms | nije mjereno (nema osciloskopa); srednji napon potvrđuje odnos impulsa i periode |
| Sredina | komanda `c` | servo ide na sredinu | radi |
| Ukupan ugao | uglomjer, komande `1` pa `5` | oko 90° (ranije procjena); po datasheetu do 180° | **180°**: krajevi kod `1` i `5` su na istoj liniji, suprotno okrenuti, a `c` je pod pravim uglom na nju; konstanta `TURRET_US_PER_DEG_X10` postavljena na 111 |
| Komande `+` / `−` | impuls ±50 µs | od kraja do kraja 40 koraka (2000 µs / 50 µs) | radi, 40 koraka; na krajevima (500 i 2500 µs) servo ne zuji, a biblioteka ne dozvoljava impuls van tog opsega |
| Pretraga | komanda `s` | servo ide −90° … +90° i nazad, korak 5° (36 koraka od kraja do kraja) | radi |
| Bez blokiranja | ispis "petlji u sekundi" | veliki broj i dok se servo kreće | mirovanje 28 857; pretraga 15 839–15 862 (manje zbog ispisa stanja pri svakom koraku) |
| Komande `a`, `d`, `l`, `r` | korak ±5°, krajevi | `l` = `1`, `r` = `5`; od kraja do kraja 36 koraka (180° / 5°) | rade; `l` i `r` se poklapaju sa `1` i `5`, 36 koraka |
| Napajanje | servo sa pina 5V na mikroBUS 1 EasyPIC-a | ploča se ne resetuje dok se servo kreće | nije primijećen reset |

Datum testa: 17.12.2026 · Ploča: EasyPIC Fusion v7, na servou nosač sa IR Distance Click modulom (bez kalema topa) · Izvršila: Anđela Laketa

## 8. Ograničenja i napomene

- Ugao u stepenima je izračunat iz izmjerenog opsega od 180° za 0.5–2.5 ms (11.1 µs po stepenu), što odgovara datasheetu. Raniji zapis u `hwsw-interface.md` (oko 90°) bio je procjena odoka. Ako se na drugom servou izmjeri drugi opseg, mijenja se samo konstanta `TURRET_US_PER_DEG_X10` u `turret.h` (= 20000 / ugao u stepenima).
- Test je urađen sa nosačem i IR Distance Click modulom na servou, ali bez kalema topa sa cijevi (oko 30 g) i bez JoyCar-a: servo je napajan sa pina 5V na mikroBUS 1 EasyPIC-a. Sa kalemom na kuli treba ponovo provjeriti vrijeme smirivanja (`TURRET_MS_PER_DEG`).
- `turret_get_angle()` vraća **zadati** ugao, a ne stvarni: servo nema povratnu vezu prema MCU.
- Servo zuji kad je zadat položaj iza mehaničkog kraja. Granice 500 µs i 2500 µs u biblioteci štite servo; ako test pokaže da kraj dolazi ranije, smanjiti `TURRET_MIN_US`/`TURRET_MAX_US`.
- Rad na 6.4 V (Servo 1 zaglavlje JoyCar-a) nije ispitan (**TBD**, vidi `hwsw-interface.md` 3.2).
- **Ploča Vihor:** PIC24FJ64GA702 nema klasične OC module, nego MCCP/SCCP module. Servo je na RB14, pa treba podesiti SCCP u PWM modu i PPS. Biblioteka za sada javlja grešku pri kompajliranju za ploču Vihor (`#error`).

## 9. Izvori

- Datasheet: TowerPro SG90 (9 g Micro Servo)
- dsPIC33FJ256GP710A datasheet, poglavlja Timer2 i Output Compare (OC6 na RD5)
- `docs/architecture/hwsw-interface.md` (3.2 Servo kule), `software.md` (3.1, modul Turret)
- `firmware/legacy/servo_test.c`, `servo_test2.c` (raniji test sa mikroC-om)

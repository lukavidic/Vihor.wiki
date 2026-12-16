**Issue:** #67 · **Biblioteka:** `firmware/lib/obstacle.h`, `obstacle.c` · **Test:** `firmware/tests/test_obstacle.c`

## 1. Opis komponente

**HC-SR04** je ultrazvučni senzor udaljenosti. Na vozilu je nisko na šasiji (US zaglavlje JoyCar ploče) i služi za prepreke (FR-03, FR-04). Za metu se koristi IR Distance Click na kuli.

| Podatak | Vrijednost |
|---|---|
| Napajanje | 5 V, sa JoyCar ploče (US zaglavlje) |
| Domet | 2 cm – 4 m (datasheet) |
| Frekvencija ultrazvuka | 40 kHz |
| Ugao snopa | oko 15° (datasheet) |
| Na JoyCar-u | jedno US zaglavlje: TRIG na kontaktu P8, ECHO na kontaktu P12 |

## 2. Princip rada

1. MCU drži TRIG na 1 najmanje **10 µs**.
2. Senzor pošalje 8 ultrazvučnih impulsa (40 kHz) i postavi ECHO na 1.
3. Kad se zvuk odbije od prepreke i vrati, ECHO pada na 0.
4. Trajanje ECHO impulsa je vrijeme puta zvuka tamo i nazad: **udaljenost = vrijeme × 343 m/s / 2**, odnosno oko **58 µs po cm**.

Ako u dometu nema prepreke, ECHO traje oko 38 ms. Datasheet preporučuje bar **60 ms** između dva mjerenja, da se odjek prethodnog ne pomiješa sa sljedećim.

## 3. Interfejs

| Signal | Smjer (iz MCU) | Napon | Opis |
|---|---|---|---|
| TRIG (P8) | izlaz | MCU daje 3.3 V; u mirovanju linija je na ~5 V (izmjereno) | impuls 10 µs pokreće mjerenje |
| ECHO (P12) | ulaz | ~3.3 V (prolazi kroz čip W1 na JoyCar ploči, procjena iz mjerenja) | trajanje impulsa = vrijeme puta zvuka |
| GND | | | zajednička masa |

Tajming: TRIG ≥ 10 µs; ECHO od ~116 µs (2 cm) do ~23 ms (4 m), ~38 ms bez prepreke; razmak između mjerenja ≥ 60 ms.

## 4. Povezivanje sa MCU

| Signal komponente | Ploča Vihor (PIC24) | EasyPIC (dsPIC33, test) | Napomena |
|---|---|---|---|
| TRIG (P8) | RB6, J5 pin 8, preko R18 (1k) | RD0, preko otpornika 1k | samo digitalni pin, podnosi 5 V |
| ECHO (P12) | RB7 (INT0), J5 pin 7, preko R13 (1k) | RD4, preko otpornika 1k | pin sa prekidom: na ploči INT0, na EasyPIC-u promjena stanja (CN13) |
| GND | J5 | GND EasyPIC-a → GND JoyCar-a | obavezno |

Za test na EasyPIC-u izabrani su **samo digitalni pinovi**, jer na dsPIC33 samo oni podnose 5 V, a TRIG linija miruje na ~5 V. Otpornici 1k odgovaraju R18 i R13 na našoj ploči.

Pin i vrsta prekida za ECHO biraju se u `board.h`:
- **Ploča Vihor:** vanjski prekid **INT0** na RB7 (tako je napravljen PCB).
- **EasyPIC:** prekid **promjene stanja (Change Notification, CN13) na RD4**. Probani su i RA14 (INT3), RA15 (INT4) i RD13 (CN19): pinovi rade kao izlazi, ali kao ulaz sa spojenim P12 linija stoji na ~1 V (izmjereno ~1.1 V uz 1k prema masi), pa nema čistih ivica. Stari test (`firmware/legacy/hcsr04_test.c`, ECHO na RD1) na istom hardveru radi, pa je izabran pin iz iste, donje polovine PORTD. INT0 (RF6) nije dostupan na zaglavlju.

TRIG se može uzeti i na pinu **T** US zaglavlja (izmjereno: P8 je direktno spojen na T). ECHO se uzima na **P12**, ne na pinu E, jer između njih je čip W1 (na pinu E je signal od 5 V).

Na EasyPIC-u: micro:bit nije u utoru, HC-SR04 je na US zaglavlju, JoyCar uključen. LED-ove i pull-up/pull-down prekidače za PORTD isključiti. SW12 prekidači 1 i 2 ON, terminal na USB UART A (9600 8N1).

## 5. Upravljanje sa strane MCU

- **Timer3** slobodno broji sa Fcy/8 (na EasyPIC-u 460.6 kHz, 2.17 µs po koraku, prelaz preko nule svakih 142 ms). Timer1 koristi `tick`, a Timer2 ostaje slobodan za servo.
- **Prekid** na ECHO: na rastućoj ivici zapamti se Timer3, na silaznoj se izračuna trajanje. Ploča Vihor koristi INT0 (bira se ivica), a EasyPIC prekid promjene stanja (pin se pročita u prekidu da se zna koja je ivica). Prioritet 5, iznad tick-a (4), da ivice budu tačne.
- `obstacle_update()` se poziva u glavnoj petlji i radi kao mašina stanja: **IDLE** (čeka 60 ms od prošlog mjerenja) → impuls na TRIG → **WAIT** (čeka da prekid javi kraj impulsa, najviše 50 ms).
- Jedino aktivno čekanje je impuls na TRIG (20 µs; datasheet traži najmanje 10 µs).
- Ako ECHO ne stigne za 50 ms (senzor nije spojen, nema napajanja), mjerenje se broji kao greška, a `obstacle_is_ok()` postaje false.
- Udaljenost veća od 4 m (ECHO ~38 ms) znači "nema prepreke" (`OBSTACLE_NO_ECHO`).
- Udaljenost je **medijan zadnja 3 mjerenja**. Tako jedno pogrešno očitavanje (odjek od poda, druga prepreka) ne pokreće izbjegavanje.
- Brzina zvuka je uzeta za ~20 °C (343 m/s). Na 0 °C je ~331 m/s, pa bi greška bila oko 3.5 %.

Zašto prekid, a ne čekanje u petlji: ECHO traje do 38 ms, a za to vrijeme program mora i dalje primati komande i upravljati motorima.

## 6. Biblioteka (API)

| Funkcija | Opis | Povratna vrijednost |
|---|---|---|
| `obstacle_init()` | pinovi, Timer3, vanjski prekid | |
| `obstacle_update()` | zvati stalno u petlji; novo mjerenje svakih 60 ms | 0 ili `OBSTACLE_ERR_TIMEOUT` |
| `obstacle_get_distance_mm()` | medijan zadnja 3 mjerenja | mm ili `OBSTACLE_NO_ECHO` |
| `obstacle_get_raw_mm()` | zadnje pojedinačno mjerenje | mm ili `OBSTACLE_NO_ECHO` |
| `obstacle_is_triggered(prag_mm)` | prepreka bliža od praga | true/false (false ako senzor ne radi) |
| `obstacle_is_ok()` | da li je zadnje mjerenje dobilo ECHO | true/false |
| `obstacle_get_error_count()` | broj mjerenja bez ECHO | broj |

Primjer upotrebe (FR-04, prag je TBD u specifikaciji):

```c
obstacle_init();
while (1) {
    obstacle_update();
    if (obstacle_is_triggered(200)) {      /* prepreka bliža od 20 cm */
        motors_stop();                      /* pa izbjegavanje (NAV_AVOID) */
    }
}
```

## 7. Jedinični test

Program: `firmware/tests/test_obstacle.c` (ispis svakih 250 ms: zadnje mjerenje, medijan, `PREPREKA` ispod praga).

| Provjera | Postupak | Očekivano | Rezultat |
|---|---|---|---|
| Mjerenje | ravna prepreka (knjiga, kutija) ispred senzora | ispis se mijenja kad se prepreka pomjera | OK; prepreka na ~133 cm: mjerenja 131.9–135.3 cm, medijan stabilan |
| Tačnost | prepreka na 10, 20, 50 i 100 cm (metar od ivice senzora) | odstupanje do ~1 cm | OK prema metru (pojedinačne vrijednosti nisu zapisane) |
| Bez prepreke | senzor okrenut prema praznom prostoru (> 4 m) | `nema` | u prostoriji najviše ~250 cm (vjerovatno odjek od zida ili poda); prostor bez prepreke duži od 4 m nije bio dostupan, pa `nema` nije viđen |
| Prag | prepreka bliža od 20 cm | `PREPREKA`; `+`/`-` mijenja prag | OK |
| Bez senzora | izvaditi HC-SR04 ili isključiti JoyCar | `ECHO nije stigao`, program radi dalje | OK |
| Ponovo spojen | vratiti senzor | mjerenja se nastavljaju sama | OK |

| Brojači (komanda `s`) | posmatrati 85 mjerenja | svako pokrenuto mjerenje završeno, 2 prekida po mjerenju | OK: 85 pokrenuto, 85 uspješnih, 0 grešaka, 170 prekida |

Datum testa: 16.12.2026 · Ploča: EasyPIC Fusion v7 (FRC takt) · Izvršio: Luka

Napomena: na pinovima RA14, RA15 i RD13 mjerenje nije radilo (linija ECHO na ~1 V, nema ivica), iako su pinovi kao izlazi ispravni (komande `h`/`l`). Stari mikroC test (ECHO na RD1) na istom hardveru je radio, pa je ECHO prebačen na RD4 i tada sve radi. Uzrok na EasyPIC-u (vjerovatno otpornici na gornjoj polovini portova) nije utvrđen (**TBD**). Na ploči Vihor ECHO ide na RB7 (INT0).

## 8. Ograničenja i napomene

- Meke i kose površine slabo odbijaju ultrazvuk, pa ih senzor može "promašiti".
- Ispod ~2 cm mjerenje nije pouzdano (biblioteka tada vraća 20 mm).
- U prostoriji je najveće izmjereno ~250 cm; dalje senzor vidi zid, pod ili namještaj. Za prepreke (FR-04) je bitan opseg do ~1 m, koji radi.
- Brzina zvuka zavisi od temperature (bez kompenzacije, greška do ~3.5 % na 0 °C).
- Nivo ECHO signala na P12 nije izmjeren direktno (procjena ~3.3 V, `hwsw-interface.md`). Na liniju ECHO se ne stavlja djelitelj napona.
- Da li je RB6 na PIC24 stvarno 5 V tolerantan nije provjereno u datasheetu (**TBD**), pa ploča ima R18 (1k).
- Prag za FR-04 je u specifikaciji još **TBD**.

## 9. Izvori

- Datasheet: HC-SR04 Ultrasonic Ranging Module (ElecFreaks)
- dsPIC33FJ256GP710A datasheet: vanjski prekidi INT0–INT4, Timer3, 5 V tolerantni (samo digitalni) pinovi
- `docs/architecture/hwsw-interface.md`: tabela pinova (RB6, RB7) i kontakti P8/P12 (mjerenja)
- `docs/architecture/software.md` (3.1): modul ObstacleSensor
- Specifikacija zahtjeva: FR-03, FR-04

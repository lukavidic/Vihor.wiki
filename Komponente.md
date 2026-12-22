Ova stranica opisuje biblioteke za komponente vozila Vihor, jedinične testove i način provjere na razvojnoj ploči **EasyPIC Fusion v7**. Za svaku komponentu postoji posebna stranica (spisak ispod) sa opisom rada, povezivanja i upravljanja sa strane mikrokontrolera.

## Komponente

| Komponenta | Interfejs prema MCU | Stranica | Stanje |
|---|---|---|---|
| ESP-01 (ESP8266) | UART, AT komande | [ESP-01](Komponenta-ESP-01) | testirano (#65) |
| JoyCar motori (PWM kontroler 0x70) | I2C | [JoyCar motori](Komponenta-JoyCar-motori) | testirano (#66) |
| HC-SR04 | GPIO + tajmer | [HC-SR04](Komponenta-HC-SR04) | testirano (#67) |
| IR Distance Click | ADC + GPIO | [IR Distance Click](Komponenta-IR-Distance-Click) | testirano (#68) |
| SG90 servo | PWM 50 Hz | [SG90 servo](Komponenta-SG90-servo) | testirano (#69) |
| Napon baterije | ADC | [Napon baterije](Komponenta-napon-baterije) | testirano (#70) |
| Top HU-064A | GPIO + ADC | [Top HU-064A](Komponenta-top-HU-064A) | testirano bez kita (#71) |

## Razvojna platforma

| Stavka | Vrijednost |
|---|---|
| Ploča | EasyPIC Fusion v7 (MikroElektronika) |
| Mikrokontroler | dsPIC33FJ256GP710A |
| Takt | unutrašnji oscilator FRC 7.37 MHz bez PLL-a: Fosc = 7.37 MHz, **Fcy = 3.685 MHz** (isto kao raniji mikroC testovi). Sa kristalom UART na 9600 nije radio, pa frekvencija kristala nije potvrđena. |
| Razvojno okruženje | MPLAB X IDE |
| Kompajler | MPLAB **XC-DSC** (za dsPIC). Za ploču Vihor (PIC24FJ64GA702) kasnije XC16 |
| Programiranje | `.hex` fajl preko **mikroProg Suite** (programator ugrađen na EasyPIC) |
| Debug ispis | UART2 (RF4 = RX, RF5 = TX) → USB UART A, 9600 8N1; SW12 prekidači 1 i 2 ON |

## Struktura biblioteka

```
firmware/
├── vihor.X/            MPLAB X projekat
├── lib/                biblioteke (.h i .c)
│   ├── board.h/.c      pinovi, takt, konfiguracioni bitovi
│   ├── tick.h/.c       vrijeme u ms (Timer1, prekid 1 ms)
│   ├── uart.h/.c       UART1/UART2, prijem i slanje u prekidu (kružni baferi)
│   ├── i2c.h/.c        I2C1 master sa vremenskim ograničenjem i oporavkom magistrale
│   ├── adc.h/.c        ADC1, 12 bita, mjerenje u mV
│   └── <komponenta>.h/.c
├── tests/              jedinični test za svaku komponentu (svaki ima svoj main)
└── legacy/             stari testovi pisani u mikroC-u (samo referenca)
```

Slojevi:
- **board.h** jedini zna pinove i takt ploče. Za ploču Vihor se mijenja samo on (i osnovni drajveri gdje se periferije razlikuju).
- **Osnovni drajveri** (tick, uart, i2c, adc) rade direktno sa registrima.
- **Biblioteke komponenti** koriste samo osnovne drajvere i `board.h`. Glavni program ih kasnije poziva preko funkcija iz `software.md` (odjeljak 3.1).

## Pravila za biblioteke

1. **Bez čekanja.** U bibliotekama nema `__delay_ms()` ni petlji koje čekaju događaj. Vrijeme se mjeri preko `tick_ms()` i `tick_elapsed()`, a duže radnje se rade kao mašina stanja koja se poziva iz glavne petlje.
2. **Svaka komunikacija ima vremensko ograničenje.** Funkcija vraća grešku umjesto da zaglavi program (npr. I2C kad JoyCar nije uključen).
3. **Povratne vrijednosti:** `0` = uspjeh, negativan broj = greška (konstante u `.h` fajlu).
4. **Imena funkcija** počinju imenom modula: `motors_init()`, `obstacle_get_distance_mm()`.
5. **Svaka biblioteka ima** `<modul>_init()` i jedinični test `tests/test_<modul>.c`.

## Osnovni drajveri

| Drajver | Funkcije | Napomena |
|---|---|---|
| tick | `tick_init()`, `tick_ms()`, `tick_elapsed(start, ms)`, `tick_wait_ms(ms)` | `tick_wait_ms` blokira, koristi se samo u testovima |
| uart | `uart_init(id, baud)`, `uart_getc(id)`, `uart_putc(id, c)`, `uart_puts(id, s)`, `uart_put_u32`, `uart_put_i32`, `uart_put_hex8`, `uart_rx_count`, `uart_rx_overflows`, `uart_tx_idle` | id 1 = ESP-01 (RF2/RF3), id 2 = debug (RF4/RF5); `uart_getc` vraća -1 kad nema znaka |
| i2c | `i2c_init(hz)`, `i2c_write`, `i2c_read`, `i2c_write_read`, `i2c_probe(addr)`, `i2c_bus_clear()` | 7-bitne adrese; greške `I2C_ERR_NACK`, `I2C_ERR_TIMEOUT`, `I2C_ERR_BUS`. Oporavak magistrale (#82): uvijek 9 impulsa na SCL pa STOP (uređaj usred slanja završi bajt i vidi NACK); provjera slobodne magistrale prije svakog START-a; radi se sam u `i2c_init()` i poslije svake greške |
| adc | `adc_init()`, `adc_enable_pin(ch)`, `adc_read_raw(ch)`, `adc_read_mv(ch)` | referenca AVDD = 3.3 V; `ADC_ERR` ako mjerenje ne završi |

## Kako se kompajlira i pokreće test

1. Instalirati **MPLAB X IDE** i kompajler **XC-DSC** (besplatna licenca).
2. MPLAB X → **File → Open Project** → `firmware/vihor.X`.
3. U projektu je uključen samo jedan test (desni klik na ostale `tests/*.c` → **Exclude file(s) from current configuration**).
4. **WiFi podaci (jednom, prije prvog builda):** kopirati `firmware/lib/wifi_secrets.example.h` u `firmware/lib/wifi_secrets.h` i upisati ime mreže (2.4 GHz), lozinku i IP računara (`ipconfig`). Fajl je u `.gitignore` i **ne ide u repo**. Bez njega `test_wifi.c` ne može da se prevede.
5. **Production → Build Main Project** (čekić). Rezultat: `firmware/vihor.X/dist/default/production/vihor.X.production.hex`.
6. EasyPIC: USB kabl na programator, uključiti ploču, otvoriti **mikroProg Suite**, izabrati **dsPIC33FJ256GP710A**, **Load** `.hex`, **Write**. Poslije novog builda dovoljno je **Reload HEX** pa **Write**.
7. USB kabl na USB UART A (SW12 prekidači 1 i 2 ON), terminal 9600 8N1 bez kontrole toka (u PuTTY-ju **Connection → Serial → Flow control: None**), posmatrati ispis.

Napomena: ako se mikroProg Suite ne otvara (prozor ostane samo na taskbaru), ugasiti sve njegove procese u Task Manageru i pokrenuti `mikroProg Suite For PIC.exe` direktno iz njegovog instalacionog foldera.

## Jedinični test osnovnih drajvera

Program: `firmware/tests/test_osnova.c`

| Provjera | Postupak | Očekivano | Rezultat |
|---|---|---|---|
| tick | posmatrati LED RB0 | mijenja stanje svakih 500 ms; ispis `t = 10 s`, `t = 20 s`... u korak sa satom | OK: LED trepće, `t = 60 s` u korak sa štopericom |
| uart | otkucati znakove u terminalu | svaki znak se vrati (eho), bez gubitaka | OK: ispis čitljiv, komande `s` i `a` primljene, eho radi |
| i2c | JoyCar spojen (RG2 → P19, RG3 → P20, GND), poslati `s` | `0x38 0x70` | OK: `0x38 0x60 0x70` (vidi napomenu) |
| i2c bez JoyCar-a | odspojiti JoyCar, poslati `s` | `nijedan uredjaj`, program radi dalje | OK |
| i2c oporavak (#82, `test_i2c.c`) | `z` (čitanje prekinuto usred bajta), `l`, pa `s` | `SDA = 0` poslije `z`; `s` sam oporavi magistralu i nađe uređaje | OK (16.12.2026): `SDA = 0`, pa `s` nalazi `0x38 0x60 0x70`, `l` pokazuje `SDA = 1` |
| i2c oporavak poslije reseta (#82) | `c` (stalno čitanje), RESET na ploči usred čitanja | `s` poslije reseta nalazi uređaje | OK: poslije svakog reseta `s` nalazi `0x38 0x60 0x70` (reset nije pogodio trenutak kad uređaj drži SDA, pa je SDA bio na 1) |
| i2c oporavak pri pokretanju (#82) | `z`, odmah RESET, pa `s` | pri pokretanju `SDA je bio na 0 ... oslobodjen`; `s` nalazi uređaje | OK: `SDA je bio na 0 (zaglavljena) i oslobodjen`, pa `s` nalazi `0x38 0x60 0x70`. Prva verzija (klikanje dok SDA ne postane 1) ovdje nije prolazila, pa je promijenjena na uvijek 9 impulsa |
| adc | RB15 na GND, pa na 3.3V, poslati `a` | ~0 mV, pa ~3300 mV | OK |

Datum testa: 15.12.2026 · Ploča: EasyPIC Fusion v7 · Izvršio: Luka

Napomene uz test:
- **Takt:** prvi pokušaj sa kristalom (Fcy 4 MHz) dao je nečitljiv ispis na 9600. Sa FRC oscilatorom (Fcy 3.685 MHz) sve radi, pa je projekat prebačen na FRC.
- **Adresa 0x60:** pored očekivanih 0x38 i 0x70 javlja se i 0x60. Vjerovatno je to vlastita adresa PWM kontrolera motora, a 0x70 njegova zajednička ("All Call") adresa, koja je kod čipa PCA9633 podrazumijevano 0x70. Oznaka čipa nije provjerena. Upravljanje motorima preko 0x70 radi (raniji test).
- **Eho:** kontrolni znakovi (npr. ESC) se više ne vraćaju. Kad su se vraćali, PuTTY je na njih odgovarao i nastala je beskonačna petlja znakova.

## Demonstracija: mini misija

Program `firmware/tests/demo_misija.c` (#95) spaja sve biblioteke u jedan scenario, kao umanjena verzija vozila: START i STOP iz aplikacije preko ESP-01 (ili u terminalu), vožnja i izbjegavanje prepreka (HC-SR04), traženje mete kulom (servo i IR), nadzor baterije i FAILSAFE pri gubitku veze. Top nije spojen: FIRE je samo stanje.

**Povezivanje:** isto kao za pojedinačne komponente. Razlike: HC-SR04 TRIG i ECHO preko ~1k (ECHO preko 10k ne radi), servo napajanje sa servo-headera JoyCar-a (sa EasyPIC-a trzaj servoa izazove reset BOR), ESP-01 i IR dobijaju 3.3 V sa mikroBUS-a. Prije prevođenja upisati mrežu i IP računara u `wifi_secrets.h`.

**Komande u terminalu:** START, STOP (ili SPACE), STAT, WIFI, OBS (dijagnostika HC-SR04), IR (dijagnostika IR senzora).

**Podešavanja na vrhu fajla:** `USE_OBSTACLE`, `USE_VCAP`, `FIRE_KICK_DEG`, `SCAN_LIMIT_DEG`, brzine i pragovi.

| # | Slučaj | Rezultat | Datum |
|---|---|---|---|
| 1 | Spajanje na aplikaciju (HELLO, STAT svake sekunde) | ✅ | 21.12.2026 |
| 2 | START i STOP iz aplikacije, SPACE | ✅ | 21.12.2026 |
| 3 | Prepreka: NAV_SLOW | ✅ | 21.12.2026 |
| 4 | Meta: TRACK → AIM → FIRE → COOLDOWN, vozilo stoji dok prati | ✅ | 22.12.2026 |
| 5 | Baterija: WARN, CRITICAL, FAILSAFE | ✅ | 21.12.2026 |
| 6 | Uzrok reseta (`reset: BOR` pri trzaju servoa) | ✅ | 21.12.2026 |
| 7 | NAV_AVOID i BLOCKED na postolju | TBD | |
| 8 | Prekid WiFi-ja dok vozilo radi (FAILSAFE REASON=LINK) | TBD | |
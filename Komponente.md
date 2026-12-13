Ova stranica opisuje biblioteke za komponente vozila Vihor, jedinične testove i način provjere na razvojnoj ploči **EasyPIC Fusion v7**. Za svaku komponentu postoji posebna stranica (spisak ispod) sa opisom rada, povezivanja i upravljanja sa strane mikrokontrolera.

## Komponente

| Komponenta | Interfejs prema MCU | Stranica | Stanje |
|---|---|---|---|
| ESP-01 (ESP8266) | UART, AT komande | [ESP-01](Komponenta-ESP-01) | u izradi (#65) |
| JoyCar motori (PWM kontroler 0x70) | I2C | [JoyCar motori](Komponenta-JoyCar-motori) | u izradi (#66) |
| HC-SR04 | GPIO + tajmer | [HC-SR04](Komponenta-HC-SR04) | u izradi (#67) |
| IR Distance Click | ADC + GPIO | [IR Distance Click](Komponenta-IR-Distance-Click) | u izradi (#68) |
| SG90 servo | PWM 50 Hz | [SG90 servo](Komponenta-SG90-servo) | u izradi (#69) |
| Napon baterije | ADC | [Napon baterije](Komponenta-napon-baterije) | u izradi (#70) |
| Top HU-064A | GPIO + ADC | [Top HU-064A](Komponenta-top-HU-064A) | u izradi (#71) |

## Razvojna platforma

| Stavka | Vrijednost |
|---|---|
| Ploča | EasyPIC Fusion v7 (MikroElektronika) |
| Mikrokontroler | dsPIC33FJ256GP710A |
| Takt | kristal 8 MHz bez PLL-a: Fosc = 8 MHz, **Fcy = 4 MHz** |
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
│   ├── i2c.h/.c        I2C1 master sa vremenskim ograničenjem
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
| i2c | `i2c_init(hz)`, `i2c_write`, `i2c_read`, `i2c_write_read`, `i2c_probe(addr)` | 7-bitne adrese; greške `I2C_ERR_NACK`, `I2C_ERR_TIMEOUT`, `I2C_ERR_BUS` |
| adc | `adc_init()`, `adc_enable_pin(ch)`, `adc_read_raw(ch)`, `adc_read_mv(ch)` | referenca AVDD = 3.3 V; `ADC_ERR` ako mjerenje ne završi |

## Kako se kompajlira i pokreće test

1. Instalirati **MPLAB X IDE** i kompajler **XC-DSC** (besplatna licenca).
2. MPLAB X → **File → Open Project** → `firmware/vihor.X`.
3. U projektu je uključen samo jedan test (desni klik na ostale `tests/*.c` → **Exclude file(s) from current configuration**).
4. **Production → Build Main Project** (čekić). Rezultat: `firmware/vihor.X/dist/default/production/vihor.X.production.hex`.
5. EasyPIC: USB kabl na programator, uključiti ploču, otvoriti **mikroProg Suite**, izabrati **dsPIC33FJ256GP710A**, **Load** `.hex`, **Write**.
6. USB kabl na USB UART A, terminal 9600 8N1, posmatrati ispis.

## Jedinični test osnovnih drajvera

Program: `firmware/tests/test_osnova.c`

| Provjera | Postupak | Očekivano | Rezultat |
|---|---|---|---|
| tick | posmatrati LED RB0 | mijenja stanje svakih 500 ms; ispis `t = 10 s`, `t = 20 s`... u korak sa satom | TBD |
| uart | otkucati znakove u terminalu | svaki znak se vrati (eho), bez gubitaka | TBD |
| i2c | JoyCar spojen (RG2 → P19, RG3 → P20, GND), poslati `s` | `0x38 0x70` | TBD |
| i2c bez JoyCar-a | odspojiti JoyCar, poslati `s` | `nijedan uredjaj`, program radi dalje | TBD |
| adc | RB15 na GND, pa na 3.3V, poslati `a` | ~0 mV, pa ~3300 mV | TBD |

Datum testa: TBD · Ploča: EasyPIC Fusion v7 · Izvršio: TBD

## Predložak stranice za komponentu

Stranica svake komponente prati [Predložak komponente](Predlozak-komponente).

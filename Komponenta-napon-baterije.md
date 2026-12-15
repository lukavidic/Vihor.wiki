**Issue:** #70 · **Biblioteka:** `firmware/lib/battery.h`, `battery.c` · **Test:** `firmware/tests/test_battery.c`

## 1. Opis komponente

Vozilo se napaja iz **4 × AA baterije** na JoyCar ploči. Firmver prati njihov napon da bi ispunio FR-13: ispod 30 % vozilo usporava (motori najviše 50 %), a na 5 % ili niže, ili ispod 4.0 V, aktivira se FAILSAFE.

"Komponenta" je **djelitelj napona na JoyCar ploči**, čiji je izlaz na kontaktu **P2** micro:bit utora. PIC ga mjeri svojim ADC-om.

| Podatak | Vrijednost |
|---|---|
| Napon baterija | oko 6.45 V sa svježim baterijama (izmjereno), pada kako se baterije troše |
| Napon na P2 | 2.09 V pri V_BAT = 5.80 V (izmjereno 15.12.2026), omjer oko 0.36. Ranije zapisano: 2.6 V pri 6.45 V (omjer 0.40), ne slaže se (vidi odjeljak 8) |
| Djelitelj na JoyCar ploči | vrijednosti otpornika **TBD** (omjer određen mjerenjem) |
| Izbor funkcije P2 | jumper BAT/P2 na JoyCar ploči: mora biti na **BAT** |

## 2. Princip rada

Napon baterija (do ~6.5 V) je veći od opsega ADC-a (0–3.3 V), pa ga JoyCar ploča smanjuje otpornim djeliteljem. PIC mjeri napon na P2, a napon baterija dobija množenjem omjerom djelitelja:

`V_BAT = V_P2 × 2.775`

Procenat se računa linearno između praznih (4.0 V) i punih (6.4 V) baterija. Alkalne baterije se ne prazne linearno, pa je procenat samo procjena. Za FAILSAFE je važniji napon (granica 4.0 V).

## 3. Interfejs

| Signal | Smjer (iz MCU) | Napon | Opis |
|---|---|---|---|
| P2 (VBAT_SENSE) | ulaz (analogni) | 0 – ~2.4 V (sa svježim baterijama) | napon baterija kroz djelitelj JoyCar-a |
| GND | | | zajednička masa |

Nema protokola: jedno ADC mjerenje (12 bita, referenca 3.3 V) svakih 100 ms.

## 4. Povezivanje sa MCU

| Signal komponente | Ploča Vihor (PIC24) | EasyPIC (dsPIC33, test) | Napomena |
|---|---|---|---|
| P2 (VBAT_SENSE) | RA1 (AN1), J5 pin 6 preko R11 (0 Ω) | RB15 (AN15) | R12 se ne ugrađuje |
| GND | J5 | GND EasyPIC-a → GND JoyCar-a | obavezno |

Za test na EasyPIC-u: micro:bit nije u utoru, žica od P2 do RB15. **P2 nije na headeru servo 2:** kad je jumper BAT/P2 na BAT, header servo 2 nije spojen. P2 je dostupan na pinu jumpera BAT/P2 (~2.1 V; žica kroz otvor na vrhu jumpera) ili na kontaktu P2 u utoru. Nikad ne spajati RB15 na pin sa ~6 V (V_BAT prije djelitelja). žica GND–GND, Jumper BAT/P2 na BAT, JoyCar uključen. SW12 prekidači 1 i 2 ON, terminal na USB UART A (9600 8N1).

## 5. Upravljanje sa strane MCU

- Periferija: **ADC1** (drajver `adc`), kanal `BATTERY_ADC_CH` iz `board.h`.
- `battery_update()` se poziva u svakom prolazu glavne petlje, a mjerenje radi samo svakih 100 ms (preko `tick`), pa ne blokira.
- Napon se **usrednjava** preko zadnjih 8 mjerenja (0.8 s), jer motori pri pokretanju kratko obore napon.
- **Upozorenje** (< 30 %) se uključi ispod 30 %, a isključi tek iznad 33 % (histereza), da ne bi treperilo oko granice.
- **Kritično stanje** (≤ 5 % ili < 4.0 V) se postavi tek kad uslov traje 1 s, i onda **ostaje zapamćeno** do `battery_clear_low()` ili reseta. Kad se motori zaustave, napon baterija malo poraste, pa bi se vozilo inače samo ponovo pokrenulo.
- Sve granice su konstante u `battery.h`.

## 6. Biblioteka (API)

| Funkcija | Opis | Povratna vrijednost |
|---|---|---|
| `battery_init()` | uključi analogni pin, prvo mjerenje | 0 ili `BATTERY_ERR_ADC` |
| `battery_update()` | zvati stalno u petlji; mjeri svakih 100 ms | 0 ili `BATTERY_ERR_ADC` |
| `battery_get_voltage()` | napon baterija u mV (usrednjen) | mV |
| `battery_get_pin_mv()` | zadnji napon na P2 u mV (za kalibraciju) | mV |
| `battery_get_percentage()` | nivo baterija | 0–100 |
| `battery_is_warning()` | ispod 30 % (FR-13: WARN, motori najviše 50 %) | true/false |
| `battery_is_low()` | kritično (FR-13: ERROR, FAILSAFE) | true/false |
| `battery_clear_low()` | briše zapamćeno kritično stanje | |

Primjer upotrebe (povezivanje sa motorima, FR-13):

```c
battery_init();
while (1) {
    battery_update();
    motors_set_limit(battery_is_warning() ? 50 : 100);
    if (battery_is_low()) { motors_stop(); /* FAILSAFE */ }
}
```

## 7. Jedinični test

Program: `firmware/tests/test_battery.c` (ispis svake sekunde: napon na P2, V_BAT, procenat, upozorenje, kritično).

| Provjera | Postupak | Očekivano | Rezultat |
|---|---|---|---|
| Mjerenje | JoyCar uključen, posmatrati ispis | P2 jednak naponu na pinu jumpera (multimetar), V_BAT jednak naponu baterije | OK: P2 = 2.09 V (multimetar ~2.1 V) |
| Kalibracija | multimetrom izmjeriti V_BAT na JoyCar zaglavlju i uporediti sa ispisom | razlika manja od 0.1 V; ako je veća, izračunati novi `BATTERY_RATIO_X1000` = V_BAT / V_P2 × 1000 | sa starim omjerom 2.481: 5.19 V prema 5.80 V (multimetar), pa je omjer promijenjen na 2.775; poslije toga ispis 5.80 V, 75 % |
| Stabilnost | posmatrati ispis 30 s | V_BAT se ne mijenja više od ~0.02 V | OK: 5.79–5.80 V |
| Prazna baterija | žicu sa P2 prebaciti na GND (RB15 na GND) | V_BAT ~0, poslije 1 s `KRITICNO`; program radi dalje | OK |
| Zapamćeno kritično | žicu vratiti na P2 | napon se vrati, `KRITICNO` ostaje; nestaje tek komandom `c` | OK |
| Upozorenje (opciono) | promjenljivi izvor napona umjesto baterija ili potenciometar na RB15 | ispod 30 % `UPOZORENJE`, gasi se tek iznad 33 % | nije rađeno na ploči (nema promjenljivog izvora); uključivanje i isključivanje upozorenja viđeno pri prelazu P2 → GND → P2, histereza provjerena simulacijom na računaru |

Datum testa: 15.12.2026 · Ploča: EasyPIC Fusion v7 · Izvršio: Luka

Napomena: prvi pokušaj je mjerio ~0.4–1.1 V koji se stalno mijenjao, jer je žica bila na headeru servo 2, a on nije spojen na P2 kad je jumper na BAT.

## 8. Ograničenja i napomene

- Omjer djelitelja (2.775) je iz mjerenja 15.12.2026 (multimetar na V_BAT, ADC na P2). Ranije zapisani omjer (2.48, iz 6.45 V / 2.6 V) se ne slaže. Moguće je da je ranije mjereno na drugom mjestu ili drugim instrumentom. Provjeriti još jednom sa svježim baterijama (**TBD**); ako se omjer razlikuje, djelitelj nije običan otporni (npr. ima diodu) i treba dvije tačke kalibracije.
- Procenat je linearna procjena; granice punih (6.4 V) i praznih (4.0 V) baterija su prijedlog i treba ih provjeriti na vozilu.
- Napon pod opterećenjem (motori rade) je niži nego u mirovanju. Prag za kritično stanje je zato odložen za 1 s i usrednjen.
- Da li je djelitelj na JoyCar ploči iza prekidača ON/OFF (tj. da li P2 ima napon kad je JoyCar isključen) nije provjereno (**TBD**). Ako P2 nema napona, biblioteka javlja kritično stanje.

## 9. Izvori

- Datasheet: nema (djelitelj je dio JoyCar ploče); JoyCar uputstvo (Joy-IT), jumper BAT/P2
- `docs/architecture/hwsw-interface.md`, odjeljak 3 (tabela pinova, RA1) i 4.5 (kontakt P2, izmjereni napon)
- `docs/architecture/software.md` (3.1), modul Battery
- Specifikacija zahtjeva: FR-13, NFR-04

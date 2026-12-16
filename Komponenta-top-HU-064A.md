**Issue:** #71 (biblioteka), #59 (prepravka kita i test pucanja) · **Biblioteka:** `firmware/lib/coilgun.h`, `coilgun.c` · **Test:** `firmware/tests/test_coilgun.c`

## 1. Opis komponente

Elektromagnetni top (coilgun) je kit **HU-064A**: kondenzator C1 (1000 µF / 100 V) se puni iz vlastitih baterija kita (2 × AA) preko pretvarača napona, a pri ispaljivanju se prazni kroz kalem i izbacuje projektil iz cijevi. Na vozilu je cijev sa kalemom na servo motoru (kula), a ploča kita na šasiji.

| Podatak | Vrijednost (izmjereno 1.12.2026) |
|---|---|
| Napajanje kita | 2 × AA (2.9 V), struja punjenja ~0.5 A |
| Napon C1 | 30 V za 20 s, 40 V za ~40 s, najviše ~51 V (poslije ~3 min) |
| Energija pri 51 V | ~1.3 J |
| Otpor kalema | 1.5 Ω, vršna struja ~34 A |
| Masa kalema i cijevi | ~30 g |

Ploča puni C1 do radnog napona **~40 V** (FR-07) i ispaljuje najviše jednom u **40 s** (FR-08).

## 2. Princip rada

- **Punjenje:** pretvarač na kitu (blokirajući oscilator) diže napon baterija na desetine volti i puni C1. Kit se ručno uključuje prekidačem K1; poslije prepravke (#59) punjenje uključuje MOSFET sa signalom **CHARGE**, a K1 ostaje kao glavni sigurnosni prekidač.
- **Ispaljivanje:** taster K2 spaja C1 na kalem; struja (~34 A) stvara magnetno polje koje uvlači i izbacuje projektil. Poslije prepravke paralelno sa K2 je tiristor, koji provede na kratak impuls **FIRE** na gejtu i isprazni C1 kroz kalem.
- **Mjerenje napona:** djelitelj **1 MΩ / 33 kΩ na strani topa** spušta napon C1 na nivo ADC-a (40 V → 1.28 V, 51 V → 1.63 V, 100 V → 3.2 V). Na kabl J2 ne dolazi visok napon.
- Struja ispaljivanja teče samo kroz kit (C1 → kalem → tiristor → C1); kroz kabl idu samo signali.

## 3. Interfejs

| Signal | Smjer (iz MCU) | Napon | Opis |
|---|---|---|---|
| TOP_CHARGE | izlaz | 3.3 V logika | 1 = punjenje uključeno (gejt MOSFET-a); pull-down R3 na ploči |
| TOP_FIRE | izlaz | 3.3 V logika | impuls 10 ms na gejt tiristora; pull-down R4 na ploči |
| CAP_V | ulaz (analogni) | najviše ~3.3 V | napon C1 / 31.3 (djelitelj na topu) |
| GND | | | zajednička masa (minus C1 / kit) |

Tajming: CHARGE se drži dok napon ne dostigne 40 V (~40 s); FIRE impuls 10 ms; provjera da je C1 ispražnjen 300 ms poslije impulsa; najmanji razmak između ispaljivanja 40 s.

## 4. Povezivanje sa MCU

| Signal komponente | Ploča Vihor (PIC24) | EasyPIC (dsPIC33, test) | Napomena |
|---|---|---|---|
| TOP_CHARGE | RA3, J2 pin 3 | RD2 (LED PORTD) | na EasyPIC-u samo LED, kit nije spojen (faza 1) |
| TOP_FIRE | RA4, J2 pin 4 | RD3 (LED PORTD) | isto |
| CAP_V | RA0 (AN0), J2 pin 5, preko R5 (1k) i zenera D1 (3.3 V) | RB14 (AN14), simulacija otpornicima | LED-ovi za PORTB isključeni |
| GND | J2 | GND | |

**Faza 1 (bez kita):** napon C1 se simulira naponom na RB14. Biblioteka množi napon pina sa 31.3:

| Spoj na RB14 | Napon pina | "Napon C1" |
|---|---|---|
| GND | 0 V | 0 V (prazan) |
| tri otpornika 1k u nizu između 3.3 V i GND, donji spoj | ~1.1 V | ~34 V (nije dovoljno) |
| dva otpornika 1k u nizu, sredina | ~1.65 V | ~51 V (napunjen) |
| direktno 3.3 V | 3.3 V | ~103 V (greška: previsok napon) |

**Faza 2 i 3 (#59):** prepravka kita, provjera djelitelja multimetrom bez PIC-a, pa punjenje i pucanje sa EasyPIC-om. Na EasyPIC-u nema zaštite koju ima ploča (R5 + D1), pa se u CAP_V stavlja bar 1k u seriju, a djelitelj se prvo provjeri multimetrom.

## 5. Upravljanje sa strane MCU

- Periferije: dva digitalna izlaza (CHARGE, FIRE) i **ADC** (drajver `adc`). Tajming preko `tick`, bez blokiranja.
- `coilgun_update()` se poziva u glavnoj petlji. Svakih 100 ms izmjeri napon (prosjek 4 mjerenja) i vodi mašinu stanja:

| Stanje | Šta radi | Prelaz |
|---|---|---|
| OFF | ne puni; spreman ako je napon ≥ 37 V | punjenje traženo i napon < 37 V → CHARGING (dopuna) |
| CHARGING | CHARGE = 1 | napon ≥ 40 V → OFF; nema rasta 5 V za 10 s ili duže od 90 s → ERROR |
| FIRING | CHARGE = 0, FIRE impuls 10 ms | poslije 300 ms: napon < 15 V → OFF, inače ERROR (top nije opalio) |
| ERROR | sve ugašeno | `coilgun_clear_error()` → OFF |

- **Sigurnost (NFR-03):**
  - Ispaljivanje samo iz stanja OFF, sa naponom ≥ 37 V i ≥ 40 s od prošlog.
  - Prije impulsa FIRE punjenje se uvijek gasi: nikad se ne puni i puca u isto vrijeme.
  - Napon iznad 55 V gasi punjenje i javlja grešku (kit ne bi smio preko ~51 V; znak pogrešnog djelitelja).
  - Svaka greška gasi oba izlaza i briše zahtjev za punjenje.
- Pravilo "punjenje samo dok vozilo stoji" (stanja TRACK i AIM) je u mašini stanja, ne u biblioteci.

## 6. Biblioteka (API)

| Funkcija | Opis | Povratna vrijednost |
|---|---|---|
| `coilgun_init()` | izlazi na 0, ADC pin | |
| `coilgun_update()` | zvati stalno u petlji | |
| `coilgun_start_charge()` | puni do 40 V i drži napunjeno (dopuna ispod 37 V) | |
| `coilgun_stop_charge()` | gasi punjenje | |
| `coilgun_fire()` | ispaljuje ako je dozvoljeno | `COILGUN_FIRE_OK`, `_NOT_READY`, `_TOO_SOON` |
| `coilgun_get_voltage()` | napon C1 | u 0.1 V (400 = 40.0 V) |
| `coilgun_get_pin_mv()` | napon na ADC pinu | mV (za kalibraciju) |
| `coilgun_is_ready()` | napunjen, ne puni, bez greške, prošlo 40 s | true/false |
| `coilgun_ms_until_allowed()` | koliko još do dozvoljenog pucanja | ms (0 = može) |
| `coilgun_get_state()`, `coilgun_get_error()`, `coilgun_clear_error()` | stanje i greške | |

Primjer (mašina stanja mete):

```c
coilgun_init();
while (1) {
    coilgun_update();
    if (stanje == TRACK || stanje == AIM) coilgun_start_charge();   /* vozilo stoji */
    else coilgun_stop_charge();
    if (stanje == AIM && meta_zakljucana && coilgun_is_ready()) {
        coilgun_fire();                                              /* -> COOLDOWN */
    }
}
```

## 7. Jedinični test

Program: `firmware/tests/test_coilgun.c` (faza 1, bez kita; ispis svakih 500 ms). LED RD2 = CHARGE, RD3 = FIRE.

| Provjera | Postupak | Očekivano | Rezultat |
|---|---|---|---|
| Mjerenje | RB14 na GND, pa na sredinu dva 1k | ~0 V, pa ~51 V | OK: 0 mV → 0.0 V; 1649 mV → 51.6 V; 1098 mV → 34.4 V (tri 1k) |
| Punjenje se gasi na pragu | RB14 na GND, `c`, pa RB14 na sredinu dva 1k | `PUNI` i LED RD2 svijetli; na ~51 V `ne puni`, LED se gasi, `SPREMAN` | OK |
| Nema rasta | RB14 na GND, `c`, čekati 10 s | `GRESKA: napon ne raste`, LED RD2 ugašen | OK: greška tačno poslije 10 s `PUNI` |
| Previsok napon | RB14 direktno na 3.3 V | `GRESKA: previsok napon`, punjenje ugašeno | OK (javlja se i kad žica na protoboardu kratko dodirne 3.3 V; greška ostaje do `e`) |
| Pucanje odbijeno bez punjenja | RB14 na tri 1k (~34 V), `f` | `odbijeno: nije napunjen` | OK |
| Pucanje | RB14 na ~51 V, `e`, `f` | LED RD3 kratko bljesne; 300 ms kasnije `top nije opalio` (napon nije pao, kit nije spojen) | OK: `PUCANJ`, stanje `PUCA`, pa `top nije opalio`; odbrojavanje krenulo od 40 s. Bljesak LED RD3 (10 ms) nije posebno zabilježen |
| Razmak 40 s | `e`, odmah `f` | `odbijeno: nije proslo 40 s`, ispis odbrojava | OK |
| Dopuna | `c` na ~51 V, pa RB14 na tri 1k (~34 V) | ponovo `PUNI` (ispod 37 V) | OK: na 21.5 V (dok se žica premješta) punjenje se samo uključilo |

Datum testa: 16.12.2026 · Ploča: EasyPIC Fusion v7 (FRC takt), bez kita · Izvršio: Luka

Pravo punjenje i pucanje (faze 2 i 3) rade se poslije prepravke kita (#59).

## 8. Ograničenja i napomene

- **Opasnost:** C1 može ostati napunjen (~50 V, ~1.3 J). Prije diranja kita: ispaliti (K2) ili isprazniti, pa multimetrom provjeriti da je ispod 5 V. Nikad ne kratko spajati C1.
- Omjer djelitelja (31.3) je teorijski (1 MΩ / 33 kΩ); stvarni treba izmjeriti poslije prepravke (multimetar na C1 i na izlazu djelitelja) i upisati u `COILGUN_RATIO_X1000`.
- Pragovi za grešku "nema rasta" (5 V za 10 s) i "predugo" (90 s) su iz mjerenja kita sa svježim baterijama; sa slabim baterijama punjenje je sporije (**TBD**, provjeriti).
- Provjera "top nije opalio" ne zna da li je projektil izletio, samo da li se C1 ispraznio.
- Gejt tiristora (BT151) na EasyPIC-u: struja pina dsPIC33 nije provjerena u datasheetu, pa se za test stavlja veći otpornik (npr. 330 Ω); na ploči Vihor pin PIC24 daje do 18 mA.

## 9. Izvori

- Datasheet: kit HU-064A (uputstvo proizvođača); BT151-500R (WeEn), IRLZ44N (Infineon) za prepravku (#59)
- `docs/architecture/hwsw-interface.md`, odjeljak 5 (kit, mjerenja, konektor J2)
- `docs/architecture/software.md` (3.1): modul Coilgun; 4.2: mašina stanja Top/Meta
- Specifikacija zahtjeva: FR-07, FR-08, NFR-03
- `hardware/bom/README.md`, tabela 2 (dijelovi za prepravku)

**Issue:** #68 · **Biblioteka:** `firmware/lib/target.h`, `target.c` · **Test:** `firmware/tests/test_target.c`

## 1. Opis komponente

IR Distance Click (MikroElektronika) je pločica sa infracrvenim senzorom udaljenosti **Sharp GP2Y0A60SZ0F**. U vozilu je na **kuli**, zajedno sa kalemom topa. Dok se kula okreće, senzor traži metu na suparničkom vozilu i javlja koliko je ona daleko. Snop je uzak, pa senzor dobro pokazuje i smjer prema meti. Prepreke prati HC-SR04.

| Podatak | Vrijednost |
|---|---|
| Opseg (datasheet) | 10–150 cm |
| Opseg (izmjereno) | otkrivanje mete do oko 85 cm (prag biblioteke), tačnost oko 2 cm od 10 do 85 cm |
| Napajanje | 3.3 V ili 5 V (jumperi PWR SEL); kod nas **3.3 V** |
| Izlaz | analogni napon, veći što je meta bliža (nelinearno); najviše izmjereno 2.25 V |
| Osvježavanje izlaza | oko svakih 16.5 ms |
| Uključenje | pin EN: 1 = radi, 0 = isključen (izlaz pada na 0 V) |

## 2. Princip rada

Senzor šalje uzak infracrveni snop (870 nm). Svjetlost odbijena od predmeta pada na poziciono osjetljivi detektor (PSD) pod uglom koji zavisi od udaljenosti. To je **trijangulacija**: mjeri se ugao, a ne jačina odbijene svjetlosti, pa boja predmeta malo utiče na rezultat.

- Napon na izlazu je obrnuto proporcionalan udaljenosti, ali nije linearan. Zato je potrebna **kalibraciona tabela**.
- Napon je najveći na oko **5 cm**, a kad je predmet još bliži, ponovo opada. Ispod 10 cm senzor po datasheetu nije predviđen za mjerenje.
- Na 1 m i dalje napon je blizu vrijednosti za prazan prostor (ispod 0.25 V).

## 3. Interfejs

| Signal | Smjer (iz MCU) | Napon | Opis |
|---|---|---|---|
| OUT (pin AN na pločici) | ulaz (ADC) | 0 – oko 2.25 V | napon prema udaljenosti |
| EN (pin RST na pločici) | izlaz | 3.3 V logika | 1 = senzor radi, 0 = isključen |
| 3.3V | — | 3.3 V | napajanje (jumperi PWR SEL na 3V3) |
| GND | — | 0 V | zajednička masa |

Tajming: senzor sam osvježava izlaz oko svakih 16.5 ms. Poslije uključenja (EN = 1) izlaz je ispravan za nekoliko perioda, pa biblioteka prva mjerenja uzima tek poslije 50 ms.

## 4. Povezivanje sa MCU

| Signal komponente | Ploča Vihor (PIC24) | EasyPIC (dsPIC33, test) | Napomena |
|---|---|---|---|
| OUT | RB2 (AN4), konektor J1 pin 3 | **RB8 (AN8)**, mikroBUS 1 pin AN | analogni ulaz |
| EN | RB3, konektor J1 pin 4 | **RC1**, mikroBUS 1 pin RST | digitalni izlaz |
| 3.3V | J1 pin 1 | mikroBUS 1 pin 3.3V | |
| GND | J1 pin 2 | mikroBUS 1 pin GND | |

Za test na EasyPIC-u Click se utakne direktno u **mikroBUS 1**, pa fotografija povezivanja nije potrebna: raspored pinova na Click-u odgovara utičnici (OUT na AN, EN na RST). Na ploči treba još:
- jumperi PWR SEL na Click-u na **3V3**
- LED-ovi za PORTB isključeni (LED na RB8 bi opteretio analogni ulaz), pa LED na RB0 u testu ne treperi
- pull-up/pull-down prekidači za PORTB i PORTC u srednjem položaju (isključeni)
- SW12 prekidači 1 i 2 ON (USB UART A), terminal 9600 8N1

## 5. Upravljanje sa strane MCU

Koristi se **ADC1** (12 bita, referenca AVDD = 3.3 V) preko postojećeg drajvera `adc`. Jedno mjerenje traje oko 34 µs.

Koraci u `target_update()` (poziva se stalno iz glavne petlje, ništa ne čeka):
1. Ako je senzor isključen ili od uključenja nije prošlo 50 ms, funkcija se odmah vraća.
2. Svakih **4 ms** uzima jedno ADC mjerenje i stavlja ga u kružni bafer od **8 mjerenja** (32 ms, oko dvije periode senzora).

Kad se traži rezultat (`target_get_mv()`):
1. Svih 8 mjerenja se sortira. Odbacuju se dva najmanja i dva najveća (kratke smetnje), a ostala četiri se usrednje.
2. Prosjek se pretvara u mV.
3. Napon se pretvara u udaljenost linearno između tačaka kalibracione tabele:

| Napon (mV) | Udaljenost (mm) |
|---|---|
| 2254 | 50 (vrh krive) |
| 1630 | 100 |
| 950 | 200 |
| 700 | 300 |
| 480 | 500 |
| 330 | 850 |
| 240 | 1000 |

Napon ispod **330 mV** (`TARGET_MIN_MV`, oko 85 cm) znači da mete nema.

Zašto ovako:
- **Mjerenje u malim koracima:** glavna petlja nikad ne čeka senzor.
- **Filter:** odbacivanje krajnjih vrijednosti uklanja smetnje, a kratak prosjek brzo prati metu dok se kula okreće.
- **Tabela umjesto formule:** kriva senzora je nelinearna, a sa tabelom se lako unose nova mjerenja.

Sva računanja su u cijelim brojevima. Najveći međurezultat je 4095 × 3300 ≈ 13.5 miliona, što je daleko ispod granice 32-bitnog broja.

## 6. Biblioteka (API)

| Funkcija | Opis | Povratna vrijednost |
|---|---|---|
| `target_init()` | podesi ADC kanal i EN, uključi senzor | — |
| `target_update()` | zvati stalno u glavnoj petlji; jedno mjerenje svakih 4 ms | `0`, ili `TARGET_ERR_ADC` ako ADC nije završio |
| `target_enable()` / `target_disable()` | uključi / isključi senzor (EN) | — |
| `target_is_enabled()` | da li je senzor uključen | `true` / `false` |
| `target_is_ready()` | ima li 8 mjerenja od uključenja | `true` / `false` |
| `target_get_mv()` | filtriran napon na OUT | mV, ili `TARGET_NONE` ako nije spremno |
| `target_get_distance_mm()` | udaljenost do mete | mm, ili `TARGET_NONE` (nema mete ili nije spremno) |
| `target_is_detected()` | da li je meta ispred senzora | `true` / `false` |
| `target_mv_to_mm(mv)` | pretvaranje po tabeli, bez praga | mm |
| `target_get_error_count()` | broj neuspjelih ADC mjerenja | broj |

`target_update()`, `target_is_detected()` i funkcije za test su dodate uz funkcije iz `software.md` (3.1, modul TargetSensor). Naziv `_update()` je isti kao kod `battery_update()` i `obstacle_update()`.

Primjer upotrebe (uz kulu):

```c
adc_init();
turret_init();
target_init();
while (1) {
    target_update();
    if (turret_is_settled() && target_is_detected()) {
        uint16_t d = target_get_distance_mm();
        /* meta na uglu turret_get_angle(), udaljenost d */
    }
}
```

## 7. Jedinični test

Program: `firmware/tests/test_target.c`. Svakih 500 ms ispisuje filtriran napon i udaljenost (ili `nema mete`), a svakih 10 s broj prolaza glavne petlje u sekundi i broj ADC grešaka. Komande u terminalu: `e` uključi senzor, `d` isključi, `p` zaustavi/nastavi ispis, `m` jedan ispis odmah.

Meta: bijeli papir na kutiji, ravno ispred senzora. Udaljenost je mjerena od prednje strane senzora.

**Napon: multimetar (OUT prema GND) i ispis**

| Udaljenost | Multimetar | Ispis | Razlika |
|---|---|---|---|
| 10 cm | 1628 mV | 1616 mV | 12 mV |
| 20 cm | 965 mV | 970 mV | 5 mV |
| 30 cm | 716 mV | 716 mV | 0 |
| 40 cm | 582 mV | 580 mV | 2 mV |
| 50 cm | 503 mV | 501 mV | 2 mV |
| 60 cm | 442 mV | 441 mV | 1 mV |
| 70 cm | 399 mV | 394 mV | 5 mV |
| 85 cm | 340 mV | 332 mV | 8 mV |

**Udaljenost**

| Stvarna | Ispis: napon | Ispis: udaljenost | Greška |
|---|---|---|---|
| 3 cm | 1770 mV | 89 mm | očekivano (vidi 8) |
| 5 cm | 2254 mV | 50 mm | 0 |
| 10 cm | 1616 mV | 102 mm | +2 mm |
| 20 cm | 970 mV | 197 mm | −3 mm |
| 30 cm | 716 mV | 294 mm | −6 mm |
| 40 cm | 580 mV | 409 mm | +9 mm |
| 50 cm | 501 mV | 481 mm | −19 mm |
| 60 cm | 441 mV | 591 mm | −9 mm |
| 70 cm | 394 mV | 701 mm | +1 mm |
| 85 cm | 332 mV | 845 mm | −5 mm |
| 100 cm | — | `nema mete` | |

Tačke od 10 do 85 cm izmjerene su prije izmjene vrha tabele. Za napone ispod 1630 mV izmjena ne mijenja rezultat. Poslije izmjene ponovo su izmjereni 3, 5 i 10 cm (10 cm: 1687 mV, 95 mm).

**Ostale provjere**

| Provjera | Postupak | Očekivano | Rezultat |
|---|---|---|---|
| Prazan prostor | senzor prema praznom prostoru (dalje od 1.5 m) | `nema mete` | `nema mete` |
| Iza 85 cm | predmet se udaljava | `nema mete` | od 85 cm dalje `nema mete` |
| Isključenje | `d` | OUT blizu 0 V | ispis 0 mV, multimetar 0.1 mV |
| Uključenje | `e` | mjerenja ponovo stižu | odmah `senzor ukljucen`, zatim normalna mjerenja (senzor je spreman za oko 80 ms, prije sljedećeg ispisa) |
| Bez blokiranja | ispis "petlji u sekundi" | veliki broj | senzor isključen: 17 899–17 990; senzor uključen: oko 12 058 |
| ADC greške | isti ispis | 0 | uvijek 0 |
| Tamna površina | tamna površina na 30 cm | — | isti rezultat kao bijeli papir |

Datum testa: 17.12.2026 · Ploča: EasyPIC Fusion v7 · Izvršila: Anđela Laketa

## 8. Ograničenja i napomene

- **Bliže od 5 cm** napon ponovo opada, pa se meta na 3 cm očitava kao oko 9 cm. Bliska meta nikad nije prikazana kao daleka ili kao `nema mete` (ispod 3 cm nije mjereno). Ispod 10 cm senzor po datasheetu ionako ne mjeri.
- **Prag mete** od 330 mV (oko 85 cm) i tabela određeni su sa bijelim papirom. Sa stvarnom metom i kosom površinom treba ih provjeriti (**TBD**).
- **Usporenje petlje** dok senzor radi (sa oko 17 900 na oko 12 000 prolaza u sekundi) ne dolazi od samog ADC mjerenja (34 µs svake 4 ms), nego od provjere vremena (`tick_elapsed`) u svakom pozivu `target_update()`. Petlja se i dalje ne blokira.
- `target_update()` jednom u 4 ms čeka kraj ADC konverzije, oko 34 µs.
- **Ploča Vihor:** pinovi su RB2 (AN4) i RB3, a ADC PIC24 se podešava drugačije (registri ANSx). Biblioteka za sada javlja grešku pri kompajliranju za ploču Vihor (`#error`).

## 9. Izvori

- Datasheet: Sharp GP2Y0A60SZ0F; MikroElektronika IR Distance Click
- EasyPIC Fusion v7 uputstvo (mikroBUS 1: AN = RB8, RST = RC1)
- `docs/architecture/hwsw-interface.md` (3.1 Senzor za metu), `software.md` (3.1, modul TargetSensor)

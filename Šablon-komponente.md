> Šablon: kopirati sadržaj u novu stranicu `Komponenta-<ime>` i popuniti svaki odjeljak. Nepoznato označiti sa **TBD**.

**Issue:** #NN · **Biblioteka:** `firmware/lib/<modul>.h`, `<modul>.c` · **Test:** `firmware/tests/test_<modul>.c`

## 1. Opis komponente

Šta je komponenta, čemu služi u vozilu, osnovni podaci (napajanje, opseg, tačnost).

## 2. Princip rada

Kako komponenta radi (npr. mjerenje vremena odjeka, PWM signal...). Blok dijagram ili slika iz datasheeta, ako pomaže.

## 3. Interfejs

| Signal | Smjer (iz MCU) | Napon | Opis |
|---|---|---|---|
|  |  |  |  |

Protokol i tajming (dijagram signala, brzina, format poruka).

## 4. Povezivanje sa MCU

| Signal komponente | Ploča Vihor (PIC24) | EasyPIC (dsPIC33, test) | Napomena |
|---|---|---|---|
|  |  |  |  |

Šema povezivanja za test na EasyPIC-u (fotografija ili crtež) i šta treba uključiti na ploči (prekidači, napajanje).

## 5. Upravljanje sa strane MCU

Koje periferije se koriste (tajmer, UART, I2C, ADC, PWM), podešavanje registara i koraci rada (npr. mašina stanja). Zašto je izabran baš ovaj način.

## 6. Biblioteka (API)

| Funkcija | Opis | Povratna vrijednost |
|---|---|---|
| `<modul>_init()` |  |  |

Primjer upotrebe:

```c
<modul>_init();
...
```

## 7. Jedinični test

Program: `firmware/tests/test_<modul>.c`

| Provjera | Postupak | Očekivano | Rezultat |
|---|---|---|---|
|  |  |  |  |

Datum testa: · Ploča: EasyPIC Fusion v7 · Izvršio:

## 8. Ograničenja i napomene

## 9. Izvori

- Datasheet: 
- `docs/architecture/hwsw-interface.md`, `software.md` (3.1)

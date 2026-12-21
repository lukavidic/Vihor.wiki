**Issue:** #65 · **Biblioteka:** `firmware/lib/wifi.h`, `wifi.c` · **Test:** `firmware/tests/test_wifi.c`, `firmware/tests/server_8084.py`

## 1. Opis komponente

ESP-01 je mali WiFi modul sa čipom **ESP8266**. Na njemu je AT firmver, pa ga mikrokontroler preko UART-a upravlja tekstualnim komandama (`AT+...`). U vozilu povezuje vozilo sa aplikacijom na računaru: vozilo šalje logove i stanje, a aplikacija šalje komande START i STOP. Dogovor o porukama je u `docs/architecture/app-interface.md` (#73).

| Podatak | Vrijednost |
|---|---|
| Čip | ESP8266 |
| WiFi | 2.4 GHz (802.11 b/g/n); mreže na 5 GHz ne vidi |
| Napajanje | **3.3 V**, vršna struja do oko 300 mA pri slanju |
| Logički nivo | 3.3 V |
| Firmver | ESP8266 NonOS AT V1.7.4 (`hwsw-interface.md`, 7.0) |
| UART | 9600 baud, 8N1 (trajno podešeno sa `AT+UART_DEF`) |
| Uloga u vezi | TCP **klijent**; aplikacija na računaru je server, port **8084** |

## 2. Princip rada

Mikrokontroler šalje komandu kao red teksta, a modul odgovara redovima `OK`, `ERROR` i drugim. Za spajanje na aplikaciju redom idu:
1. `AT` (modul živ);
2. `ATE0` (modul ne ponavlja komande);
3. `AT+CWMODE=1` (klijent na WiFi mreži);
4. `AT+CIPMUX=0` (jedna veza);
5. `AT+CWJAP="mreža","lozinka"` (spajanje na WiFi);
6. `AT+CIPSTART="TCP","IP računara",8084` (veza prema aplikaciji).

**Slanje jednog reda:** `AT+CIPSEND=<broj bajtova>`. Modul odgovara sa `>`, zatim mikrokontroler šalje tačno toliko bajtova, a modul javlja `SEND OK`.

**Prijem:** ono što pošalje računar stiže samo od sebe, kao `+IPD,<n>:<podaci>`.

**Nenajavljene poruke:** pored `+IPD`, modul sam javlja i `CLOSED` (TCP veza zatvorena) i `WIFI DISCONNECT` (izgubljena mreža). Mogu stići u bilo kom trenutku, i dok se čeka odgovor na neku komandu.

## 3. Interfejs

| Signal (ESP-01) | Smjer (iz MCU) | Napon | Opis |
|---|---|---|---|
| TXD | ulaz (U1RX) | 3.3 V | modul šalje, MCU prima |
| RXD | izlaz (U1TX) | 3.3 V | MCU šalje, modul prima |
| RST | izlaz | 3.3 V | 0 = reset modula; MCU ga drži na 1 |
| EN (CH_PD) | — | 3.3 V | modul radi samo dok je EN na 3.3 V |
| VCC | — | 3.3 V | napajanje, **ne 5 V** |
| GND | — | 0 V | zajednička masa |
| GPIO0, GPIO2 | — | — | ne spajaju se |

Tajming:
- UART 9600 baud, oko 1 ms po znaku.
- Poslije reseta modul ispiše poruke na 74880 bauda (na 9600 to je nečitljivo), pa `ready`.
- Spajanje na WiFi traje nekoliko sekundi.

## 4. Povezivanje sa MCU

| Signal komponente | Ploča Vihor (PIC24) | EasyPIC (dsPIC33, test) | Napomena |
|---|---|---|---|
| TXD | RB12 (UART1 RX, PPS) | **RF2** (U1RX), konektor PORTF | |
| RXD | RB13 (UART1 TX, PPS) | **RF3** (U1TX), konektor PORTF | |
| RST | RB10 | **RD1**, konektor PORTD | aktivno nisko |
| EN | 3.3 V preko R1 (10k) | 3.3 V (mikroBUS 2) | |
| VCC | +3.3V, uz C1/C2/C3 | 3.3 V (mikroBUS 1) | |
| GND | GND | GND (mikroBUS 1) | |

Za test na EasyPIC-u:
- **Žice:** ESP-01 se spaja ženskim krajem žica na konektore portova i mikroBUS. Pinovi RX/TX na mikroBUS-u se ne koriste, jer su na UART2 (debug).
- **SW12:** prekidači 1 i 2 ON (USB UART A, terminal 9600 8N1). Prekidači označeni sa RF2/RF3, ako postoje, moraju biti OFF.
- **Pull prekidači:** pull-up/pull-down za PORTD i PORTF u srednjem položaju (isključeni).
- **Računar:** na istoj mreži kao modul, na njemu radi `firmware/tests/server_8084.py`.

## 5. Upravljanje sa strane MCU

**Prijem.** `uart.c` (#64) prima znakove u prekidu u kružni bafer od 128 B. `wifi_update()` u svakom prolazu glavne petlje prebaci sve pristigle znakove u parser.

**Parser** slaže redove i prepoznaje:
- odgovore na komande: `OK`, `ERROR`, `FAIL`, `busy`, `>`, `SEND OK`, `SEND FAIL`, `ALREADY CONNECTED`;
- nenajavljene poruke: `+IPD`, `CLOSED`, `WIFI DISCONNECT`, `WIFI GOT IP`, `ready`. One se prepoznaju **uvijek**, i usred čekanja na `>` ili `SEND OK`.

Podaci iz `+IPD` se slažu u redove do `\n`, a `\r` se zanemaruje. Jedan `+IPD` može donijeti dio reda ili više redova.

**Mašina stanja.** Svaka komanda je jedan korak sa svojim timeoutom, pa funkcija nikad ne čeka.

```
RESET -> POKRETANJE -> AT -> ATE0 -> CWMODE -> CIPMUX -> SPAJANJE_WIFI -> SPAJANJE_TCP -> SPOJEN <-> SLANJE
```

| Događaj | Šta biblioteka radi |
|---|---|
| `CLOSED` ili greška pri slanju | javlja prekid, poslije 1 s ponovo `SPAJANJE_TCP` |
| 3 s ništa sa računara (ni `PING`) | javlja prekid, `AT+CIPCLOSE`, poslije 1 s ponovo `SPAJANJE_TCP` |
| `SPAJANJE_TCP` ne uspije | novi pokušaj svakih 5 s; poslije 5 neuspjeha ponovo `SPAJANJE_WIFI` |
| `WIFI DISCONNECT` | javlja prekid, čeka do 15 s da se modul sam spoji (`WIFI GOT IP`), inače `SPAJANJE_WIFI` |
| dvije komande zaredom bez odgovora, ili `AT` 5 puta bez odgovora | reset modula preko RST pina |
| modul se sam resetovao (`ready`) | sve ispočetka od `AT` |

**Slanje** (`app-interface.md`, 7):
- Jedan red je jedan `AT+CIPSEND`. Sljedeći red ide tek poslije `SEND OK`.
- Red ima najviše 100 bajtova zajedno sa `\n`, samo ASCII 32–126.
- **Red za slanje** ima 8 mjesta:
  - kad je pun, nova `INFO` se odbacuje;
  - nova `WARN` ili `ERROR` izbacuje najstariju `INFO`;
  - ako u redu nema `INFO`, odbacuje se nova poruka, a stare ostaju.
- Odbačene poruke se broje. Čim se oslobodi mjesto, biblioteka sama šalje `WARN SYS: LOG_DROPPED N=<broj>`.
- **`STAT`** nije u redu, nego ima jedno svoje mjesto: novi `STAT` zamijeni stari koji još nije poslan.
- **Prvi red** poslije spajanja ide iz reda (`HELLO`), a poslije toga `STAT` ima prednost.
- Dok veze nema, poruke se ne primaju i ništa se ne čuva (`app-interface.md`, 5).

**Prijem komandi:**
- `START` i `STOP` idu u red komandi (4 mjesta).
- `PING` samo osvježava vrijeme posljednjeg prijema.
- Prazan red se zanemaruje.
- Sve ostalo je `WIFI_CMD_UNKNOWN`.

**Podaci za mrežu** (SSID, lozinka, IP računara) su u `firmware/lib/wifi_secrets.h`, koji je u `.gitignore`. U repou je samo primjer `wifi_secrets.example.h`. Biblioteka ih dobija preko `wifi_connect()` i `wifi_set_server()` i nigdje ih ne ispisuje: u AT ispisu se lozinka prikazuje kao `***`.

**Zašto ovako:** spajanje na WiFi traje nekoliko sekundi, a `CIPSEND` desetine milisekundi. Kad bi biblioteka čekala odgovor, za to vrijeme ne bi radili ni motori, ni senzori, ni FAILSAFE. Ovako glavna petlja nikad ne staje (test: oko 6 700 prolaza u sekundi i za vrijeme spajanja).

Memorija: oko 1.3 KB RAM-a, najviše za red od 8 poruka po 101 B.

## 6. Biblioteka (API)

| Funkcija | Opis | Povratna vrijednost |
|---|---|---|
| `wifi_init()` | UART1, pin RST, reset modula | — |
| `wifi_set_server(ip, port)` | IP i port aplikacije | — |
| `wifi_connect(ssid, pass)` | podaci za WiFi; spajanje radi `wifi_update()` | — |
| `wifi_update()` | zvati stalno u glavnoj petlji | — |
| `wifi_is_connected()` | TCP veza uspostavljena | `true` / `false` |
| `wifi_send_log(line)` | jedan red u red za slanje (`\n` se dodaje ako ga nema) | `WIFI_OK`, `WIFI_ERR_OFFLINE`, `WIFI_ERR_FULL`, `WIFI_ERR_LEN`, `WIFI_ERR_CHAR` |
| `wifi_send_stat(line)` | `STAT`, jedno mjesto | isto |
| `wifi_get_command()` | sljedeća komanda | `WIFI_CMD_START`, `WIFI_CMD_STOP`, `WIFI_CMD_UNKNOWN`, `WIFI_CMD_NONE` |
| `wifi_get_event()` | događaj veze, svaki se vraća jednom | `WIFI_EV_CONNECTED` (poslati `HELLO`), `WIFI_EV_LOST` (FAILSAFE), `WIFI_EV_NONE` |
| `wifi_get_conn_count()` | broj spajanja od uključenja (`CONN` u `HELLO`) | broj |
| `wifi_get_down_ms()` | koliko je trajao zadnji prekid (`DOWN` u `LINK_RESTORED`) | ms |
| `wifi_reset()` | reset modula preko RST | — |
| `wifi_state_name()`, `wifi_stats()`, `wifi_set_debug(uart)` | za test: stanje, brojači, ispis AT saobraćaja | |

**Odnos prema `software.md` (3.1):**
- `wifi_init()`, `wifi_connect()`, `wifi_send_log()`, `wifi_get_command()` i `wifi_is_connected()` su iz dokumenta.
- Ostale funkcije su dodate, jer ih traži `app-interface.md`: `STAT` na svom mjestu, `HELLO` i `LINK_RESTORED` poslije spajanja, FAILSAFE na prekid.
- Naziv `_update()` je isti kao kod ostalih biblioteka.
- Sastavljanje reda (`[12.4s] NIVO MOD: ...`) je posao modula Logger. Biblioteka samo iz zaglavlja reda čita nivo, za pravila reda za slanje.

Primjer upotrebe:

```c
#include "wifi.h"
#include "wifi_secrets.h"

wifi_init();
wifi_set_server(WIFI_SERVER_IP, WIFI_SERVER_PORT);
wifi_connect(WIFI_SSID, WIFI_PASS);
while (1) {
    wifi_update();
    wifi_event_t e = wifi_get_event();
    if (e == WIFI_EV_CONNECTED) { /* poslati HELLO, pa STAT */ }
    if (e == WIFI_EV_LOST)      { /* FAILSAFE: motori stoje, top razoruzan */ }
    wifi_cmd_t c = wifi_get_command();
    if (c == WIFI_CMD_START) { /* ... */ }
    /* svake sekunde: wifi_send_stat("[57.0s] INFO SYS: STAT MODE=RUN ...") */
}
```

## 7. Jedinični test

**Na ploči:** `firmware/tests/test_wifi.c` radi kao vozilo bez motora:
- poslije spajanja šalje `HELLO`, zatim, ako je bilo prekida, `FAILSAFE REASON=LINK` i `LINK_RESTORED`, a onda `STAT`;
- `STAT` šalje svake sekunde;
- odgovara na START, STOP i nepoznate komande.

Komande u terminalu:

| Komanda | Šta radi |
|---|---|
| `v` | ispis AT saobraćaja |
| `s` | stanje i brojači |
| `i` | 12 INFO poruka odjednom |
| `e` | 12 ERROR poruka odjednom |
| `r` | reset modula |

**Na računaru:** `firmware/tests/server_8084.py` (Python 3, bez dodatnih paketa) radi ono što će raditi aplikacija:
- prima vozilo na portu 8084;
- ispisuje redove i provjerava format;
- šalje `PING` svake sekunde;
- zatvara vezu poslije 3 s tišine.

Komande servera:

| Komanda | Šta radi |
|---|---|
| `start` | šalje START |
| `stop` | šalje STOP |
| `x` | šalje nepoznatu komandu |
| `ping` | isključuje i uključuje PING |
| `stat` | prikazuje ili sakriva STAT |
| `close` | zatvara vezu |
| `s` | stanje servera |
| `q` | kraj |

**Pokretanje i rad veze**

| Provjera | Postupak | Očekivano | Rezultat |
|---|---|---|---|
| Spajanje poslije reseta | RESET ploče | stanja redom do `SPOJEN` | RESET → … → `SPOJEN` za **6 564 ms** |
| Prvi red | server | `HELLO ... CONN=1` | `[10.4s] INFO SYS: HELLO DEV=VIHOR FW=0.1 CONN=1` |
| STAT | server `s` u razmaku od 72 s | jedan u sekundi | 195 → 267 (+72) |
| PING | terminal `s` | jedan u sekundi | 101 → 177 |
| START | server `start` | `CMD=START RES=OK`, STAT `MODE=RUN` | da |
| START drugi put | server `start` | `CMD=START RES=IGNORED` | da |
| STOP | server `stop` | `CMD=STOP RES=OK`, STAT `MODE=IDLE` | da |
| Nepoznata komanda | server `x` | `WARN SYS: CMD=UNKNOWN` | da |
| Format | server `s` | 0 neispravnih redova | 0 |

**Prekidi veze**

| Provjera | Postupak | Očekivano | Rezultat |
|---|---|---|---|
| 3 s bez PING-a | server `start`, pa `ping` (isključen) | prekid za oko 3 s, FAILSAFE | prekid 3 s poslije isključenja; terminal `veza prekinuta, FAILSAFE` |
| Ponovno spajanje | — | `HELLO CONN=2`, `FAILSAFE REASON=LINK`, `LINK_RESTORED` | sve tri poruke tim redom, oko 1 s poslije prekida (`DOWN=1.1`); dok je PING isključen, prekid se ponavlja svakih oko 4 s; kad se PING uključi, veza ostaje |
| Server zatvori vezu | server `close` | prekid, ponovo spojeno | ponovo `SPOJEN` za 1.07 s, `DOWN=1.0` |
| Server ugašen | server `q`, pa ponovo pokrenut | pokušaji svakih 5 s, samo se spoji | 5 pokušaja `SPAJANJE_TCP` u razmaku od 5 s, zatim `SPAJANJE_WIFI`; spojeno 6 s poslije pokretanja servera, `DOWN=27.4` |
| Reset modula | terminal `r` | ispočetka do `SPOJEN` | `SPOJEN` za 6.6 s (od toga spajanje na WiFi oko 6 s) |
| Nestanak WiFi-ja | gašenje hotspota | prekid, `CEKA_WIFI`, ponovo spojeno | **nije rađeno** (kućna mreža); provjereno samo u simulaciji |

**Red za slanje**

| Provjera | Postupak | Očekivano | Rezultat |
|---|---|---|---|
| Pun red INFO | terminal `i` | 4 odbijene; stiže `N=1`–`N=8`, pa `LOG_DROPPED N=4` | da |
| Pun red ERROR | terminal `e` | 4 odbijene (nove); stiže `N=1`–`N=8`, pa `LOG_DROPPED N=4` | da |
| STAT i veza | server `s` | STAT i dalje stiže, veza ne puca | da |

**Ostalo**

| Provjera | Rezultat |
|---|---|
| Petlji u sekundi | spojeno oko 6 685; za vrijeme spajanja na WiFi oko 6 450; bez servera oko 8 050 |
| Izgubljeni UART bajtovi | 0 |
| Brojači na kraju | poslano 1063, neuspjelo 0, odbačeno 8, PING 959; prekidi: WiFi 0, TCP 2, 3 s tišine 13, reseti 2, AT bez odgovora 0 |
| SSID i lozinka | `wifi_secrets.h` nije u repou (`.gitignore`) |

Datum testa: 21.12.2026 · Ploča: EasyPIC Fusion v7 · Mreža: kućni ruter, 2.4 GHz · Izvršila: Anđela Laketa

Prije testa na ploči biblioteka je provjerena i simulacijom sa lažnim ESP modulom: 38 provjera, uključujući +IPD usred slanja, komandu podijeljenu u dva +IPD i gubitak WiFi-ja.

## 8. Ograničenja i napomene

- **Gubitak WiFi mreže** (`WIFI DISCONNECT`) nije ispitan na ploči, nego samo u simulaciji. Treba ga provjeriti, npr. gašenjem hotspota.
- **`DOWN` u `LINK_RESTORED`** mjeri vrijeme od trenutka kad je vozilo zaključilo da je veza prekinuta do ponovnog spajanja. Kod prekida zbog tišine stvarno vrijeme bez veze je oko 3 s duže.
- **Poruke nastale dok veze nema** se ne čuvaju (`app-interface.md`, 5), a `wifi_send_log()` tada vraća `WIFI_ERR_OFFLINE`.
- **Brzina slanja:** oko 8 redova u sekundi (jedan `CIPSEND` po redu na 9600 bauda). Dovoljno za `STAT` jednom u sekundi i događaje.
- **Petlja** se vrti oko 6 700 puta u sekundi, manje nego u testovima servoa i IR-a. Razlog je što biblioteka u svakom prolazu čita UART i provjerava stanje veze. Ništa ne blokira.
- **Napajanje:** pri slanju modul povlači strujne šiljke. Ako se sam resetuje (brojač `reseti` raste bez komande `r`), treba dodati kondenzator od 100 µF uz modul. Na ploči Vihor su za to C1, C2 i C3.
- **Ploča Vihor:** UART1 ide na RB12/RB13 preko PPS-a, a RST na RB10. Biblioteka za sada javlja grešku pri kompajliranju za ploču Vihor (`#error`).

## 9. Izvori

- Espressif: ESP8266 AT Instruction Set (NonOS AT V1.7.x); ESP-01 pinout
- `docs/architecture/app-interface.md` (#73): komande, format poruka, tok veze, napomene za ESP-01 (7)
- `docs/architecture/hwsw-interface.md` (7: priprema modula i raniji test), `software.md` (3.1, modul WiFi)
- `firmware/lib/uart.c` (#64): prijem u prekidu, kružni bafer

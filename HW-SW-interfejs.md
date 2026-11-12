<html><body>
<!--StartFragment--><html><head></head><body><h1>Interfejs sistema (HW/SW)</h1>
<p><strong>Projekat:</strong> Autonomna mobilna platforma sa integrisanim elektromagnetskim topom
<strong>Verzija:</strong> 0.11 (nacrt)
<strong>Svrha:</strong> Zajednički dogovor hardverskog i softverskog tima: napajanje, pinovi mikrokontrolera, konektori i komunikacioni protokol. Svaka promjena pinova ili protokola ide prvo kroz izmjenu ovog dokumenta, uz saglasnost oba tima.</p>
<p>Vrijednosti označene sa <strong>TBD</strong> treba potvrditi (profesor, JoyCar dokumentacija, datasheet).</p>
<hr>
<h2>1. Ključne komponente</h2>

Komponenta | Izbor | Status
-- | -- | --
Mikrokontroler | PIC24FJ64GA702 (SOIC-28) | Potvrđeno
WiFi modul | ESP8266 (ESP-01), AT komande preko UART-a | Potvrđeno
Senzor za prepreke | HC-SR04 (ultrazvučni) | Potvrđeno
Senzor za metu | IR Distance Click (MikroE, Sharp GP2Y0A60SZ0F, analogni izlaz, 10–150 cm), moguća alternativa HC-SR04 | Potvrđeno
Kula | Okretna kula sa servo motorom SG90, na JoyCar izlazu Servo 1 (kontakt P1). Na kuli su top, senzor za metu i meta | Potvrđeno, opseg i napajanje TBD
Motori | JoyCar, sa JoyCar pločom koja sadrži PWM kontroler | Potvrđeno
Napajanje | 4 × 1.5 V AA baterije, naponi 3v3, 5V i V_BAT sa zaglavlja JoyCar ploče | Potvrđeno
Top | Elektromagnetski top | Još nije dostupan, rezervisani pinovi


<hr></body></html><!--EndFragment-->
</body>
</html>
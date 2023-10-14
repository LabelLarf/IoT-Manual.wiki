Intro van de opdracht

In deze manual wordt beschreven hoe je doormiddel van inkomende data (nummers/percentages) jouw ledstrip kleur kan aanpassen. Dit ga je doen met hulp van Adafruit IO.


## Benodigdheden:
**Hardware:**
* LEDstrip
* USB kabel
* ESP8266


**Software:**
* Arduino IDE
* Adafruit NeoPixel Library


<br> <br>

## Stap 1: Tekst van stap 1
 
Intro wat er gebeurt deze stap.

* Instaleer de library Adafruit IO Arduino in de Arduino applicatie. Tools -> Manage labraries
* Zorg er ook voor dat je board de goede board manager heeft en aangesloten is op het goede port, om verbindingsproblemen te voorkomen
* Sluit daarnaast je ledstrip aan op (van ledstrip naar board): +5V -> 3V3 | DIN -> D5 | GND -> GND


(Screenshots)

Bron informatie:[Zie hier](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)




<br> <br>

## Stap 2: Tekst van stap 2
 
Intro wat er gebeurt deze stap.

* Ga naar https://io.adafruit.com/ en maak een gratis account aan.
* Als deze is aangemaakt ga je naar https://io.adafruit.com/overview (Dit was voor mij niet duidelijk, als het niet te vinden is, ga in google en zoek Adafruit overview. Dan kom je op de goede pagina terecht.)


(Screenshots)

Bron informatie:[Zie hier](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)


<br> <br>

## Stap 3: Tekst van stap 3
 
Intro wat er gebeurt deze stap.

* Klik op de pagina de gele sleutel aan en kopieer je username en key.
* Maak vervolgens een dashboard aan, onder kopje dashboard en klik 'nieuw dashboard aanmaken.'Geef het een naam en een discriptie. Sla deze vervolgens op.
* Klik op het dashboard en maak een nieuw blok aan. (Dit is het tandwieltje)
* Kies uit de lijst de colorpicker en maak een nieuwe feed aan die je 'Color' noemt.
* Sla dit op en selecteer de Color feed en klik op Next Step.
* Geef het block een leuke optionele titel en creeer het blok.
* Klik vervolgens in het dashboard op de color picker om hiervan de kleur aan te passen en sla deze op.


(Screenshots)

Bron informatie: [Zie hier](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)



<br> <br>

## Stap 4: Tekst van stap 4
 
Intro wat er gebeurt deze stap.

* Ga in Arduino naar File > Examples > Adafruit IO Arduino > Adafruitio_14_neopixel en maak een nieuw example aan.
* Ga in de Arduino naar het tabje in de example naar ‘config.h’en plak je Adafruit IO username en Key erin bij IO_USERNAME en IO_KEY.
* Doe hetzelfde met je wifi netwerk + wachtwoord in WIFI_SSID + WIFI_PASS.
* Ga terug naar het vorige tabje: adafruit_14_Neopixel.ino en verander #define PIXEL_PIN 5 aan naar #define PIXEL_PIN D5.


(Screenshots)

Bron informatie: [Zie hier](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)




<br> <br>

## Stap 5: Tekst van stap 5
 
Intro wat er gebeurt deze stap.

* Verbind jouw ledstrip met de computer doormiddel van de board en upload je code. 
* Als deze helemaal geupload is, ga je naar je serial monitor (rechts bovenin) en zet je deze op 115200 baud (Dit kan je in de dropdown links selecteren).
* Als alles goed verlopen is verspringt de ledstrip naar de kleur die je gekozen had op de Adafruit.IO wesite.
* Wil je de kleur nog een keer aanpassen? Ga dan terug naar asafruit.IO website -> Dashboard -> naar de colorpicker en verander de kleur. Vergeet deze niet op te slaan!

(Screenshots)

Bron informatie: [Zie hier](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)
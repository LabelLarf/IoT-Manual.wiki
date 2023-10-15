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

## Stap 1: ESP8266 board aansluiten en libraries installeren
 
Voordat je kan beginnen is het belangrijk dat je de Library hebt geinstaleerd van Adafruit IO in jouw Arduino applicatie op je computer. Daarnaast zorg je ervoor de je board goed is aangesloten en je LEDstrip gekoppeld is aan je board.

* Installeer de library Adafruit IO Arduino in de Arduino applicatie. Tools -> Manage libraries
* Zorg er ook voor dat je board de goede board manager heeft en aangesloten is op het goede port, om verbindingsproblemen te voorkomen. Dit is board: NodeMCU 1.0 en port: dev/cu.SLAB/USB.to.UART voor mac.
* Sluit daarnaast je ledstrip aan op (van ledstrip naar board): +5V -> 3V3 | DIN -> D5 | GND -> GND

<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/1.jpg" width="300" align="top">
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/2.jpg" width="300" align="top">

<br> <br>

Bron informatie:[Zie hier](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)




<br> 

## Stap 2: Adafruit account aanmaken
 
Nu ga je een account aanmaken via adafruit.com, zodat je je ledstrip kunt gaan aansturen.

* Ga naar [adafruit.com](https://io.adafruit.com/) en maak een gratis account aan.
* Als deze is aangemaakt ga je naar https://io.adafruit.com/jouw-username/overview. Vergeet niet om jouw eigen username in de link in te vullen! (Dit was voor mij niet duidelijk, als het niet te vinden is, ga in google en zoek Adafruit overview. Dan kom je op de goede pagina terecht.)

<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/3.png" width="300" align="top">
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/4.png" width="300" align="top">

<br> <br>

Bron informatie:[Zie hier](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)


<br> <br>

## Stap 3: Dashboard en de colorpicker
 
Nu je een account hebt aangemaakt, gaan we het dashboard klaarzetten om jouw data naar de ledstrip te kunnen sturen. 

* Klik op de pagina de gele sleutel aan en kopieer je username en key en bewaar deze ergens voor later (in je notities bevoorbeeld). <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/5.jpg" width="300">
<br> <br>
* Maak vervolgens een dashboard aan, onder kopje dashboard en klik 'nieuw dashboard aanmaken.'Geef het een naam en een discriptie. Sla deze vervolgens op. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/6.jpg" width="300">
<br> <br>
* Klik op het dashboard en maak een nieuw blok aan. (Dit is het tandwieltje) <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/7.jpg" width="300">
<br> <br>
* Kies uit de lijst de colorpicker en maak een nieuwe feed aan die je 'Color' noemt.
* Sla dit op en selecteer de Color feed en klik op Next Step. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/8.jpg" width="300">
<br> <br>
* Geef het block een leuke optionele titel en creeer het blok. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/9.png" width="300">
<br> <br>
* Klik vervolgens in het dashboard op de color picker om hiervan de kleur aan te passen en sla deze op. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/10.png" width="300">

<br> <br>

Bron informatie: [Zie hier](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)


<br> <br>

## Stap 4: Slider block + Line gauge block aanmaken.
 
Nu we de colorpicker hebben aangemaakt, maken we nog 2 blokken aan in het dashboard. Dit zijn de slider block, om de data (percentages) aan te sturen en een line gauge block. De line gauge is niet verplicht om te gebruiken, maar paste perfect voor mijn project om beter visueel te zien hoe hoog/laag dit percentage eigenlijk is in het dashboard.

* Klik op het dashboard en maak een nieuw blok aan. (Dit is het tandwieltje)

* Kies uit de lijst de slider en ga naar next step.
* Selecteer de Color feed en klik nogmaals op Next Step.
* Geef het block een leuke optionele titel en kies hoe groot jij de stappen wilt laten zijn. Ik koos voor 33,33, aangezien ik 3 verschillende states (slecht, middel, goed) wil laten zien. Maak vervolgens het blok aan. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/11.png" width="300">
<br> <br>

* Maak nogmaals een nieuw blok aan, maar deze keer voor de line gauge als je deze wilt gebruiken. Kies ook hier welke data (getalen/percentages) je wilt gebruiken. Ik koos ook 3 kleuren voor mijn states, zodat ik visueel in het dashboard snel kon zien welke kleur mijn ledstrip zou moeten worden als hij een bepaald percentage zou hebben. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/12.png" width="300">
<br> <br>

Bron informatie: [Zie hier](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)



<br> <br>

## Stap 5: Adafruit dashboard koppelen met de ESP board en Ledstrip
 
Nu het dashboard klaar staat met de goede blocks, gaan we het dashboard koppelen met de ESP board en de ledstrip. 

* Ga in Arduino naar File > Examples > Adafruit IO Arduino > Adafruitio_14_neopixel en maak een nieuw example aan. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/13.png" width="300">
<br> <br>

* Ga in de Arduino naar het tabje in de example naar ‘config.h’en plak je Adafruit IO username en Key erin bij IO_USERNAME en IO_KEY. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/14.png" width="300">
<br> <br>

* Doe hetzelfde met je wifi netwerk + wachtwoord in WIFI_SSID + WIFI_PASS. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/15.png" width="300">
<br> <br> 

* Ga terug naar het vorige tabje: adafruit_14_Neopixel.ino en verander #define PIXEL_PIN 5 aan naar #define PIXEL_PIN D5. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/16.png" width="300">
<br> <br>


Bron informatie: [Zie hier](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)




<br> <br>

## Stap 6: Ledstrip kleur veranderen met colorpicker.
 
Nu de board succesvol gekoppeld is met je computer, gaan we checken of deze ook succesvol gekoppeld is en gaan we de ledstrip kleur veranderen. 

* Verbind jouw ledstrip met de computer doormiddel van de board en upload je code. (Zorg ervoor dat je de juiste board en port geselecteerd hebt.) <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/17.jpg" width="300">
<br> <br>
* Als deze helemaal geupload is, ga je naar je serial monitor (rechts bovenin) en zet je deze op 115200 baud (Dit kan je in de dropdown links selecteren). <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/18.jpg" width="300">
<br> <br>
* Als alles goed verlopen is verspringt de ledstrip naar de kleur die je gekozen had op de Adafruit.IO wesite.

<br> <br>
Bron informatie: [Zie hier](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)



<br> <br>

## Stap 7: LEDstrip kleur veranderen in combinatie met de slider.
 
Nu je via de adafruit website de kleur kan veranderen van de website, ga je nu de slider koppelen met de colorpicker, om te simuleren welke kleuren de ledstrip moet hebben als er bepaalde data binnen komt. Hier liep ik tegen een paar problemen aan. 

**Hoe ik de stappen zou verwachten:**

* Aangezien je de slider al hebt toegevoegd, gaan wij checken of de data die binnen komt ook echt in de board terecht komt. Dit check je in de serial monitor en de slider van positie te veranderen. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/19.png" width="300">
<br> <br>

* Nu ga je in adafruit voor iedere keer dat de slider veranderd van positie de kleur aanpassen in de colorpicker.
* Als eindresultaat heb je nu iedere keer als data veranderd, doormiddel van de slider, een andere kleur in je LEDstrip.


**Hoe het bij mij ging:**
* Iedere keer dat ik de slider veranderde in de 3 posities die ik ingesteld had, resette de colorpicker zich en kon ik hier niet verschillende kleuren in instellen. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/last-2.png" width="300">
<br> <br>
* Wel kreeg ik de data (percentages) in de serial monitor te zien, iedere keer als ik dit aanpaste. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/19.png" width="300">
<br> <br>


Bron informatie: Ik kon op internet geen geschikte oplossing vinden om via adafruit dit probleem op te lossen, dus probeerde ik dit zelf te doen.



<br> <br>

## Conclusie en ERRORS waar ik tegenaan liep.
 
Ik liep niet tegen errors aan die door code of door de hardware veroorzaakt werden, maar meer tegen een denk probleem. Het lukte mij niet om de colorpicker te koppelen met de slider op de Adafruit website. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/last-2.png" width="300">
<br> <br>

Ook kon ik op het internet geen geschikte informatie vinden om hier omheen te werken. Ik had zelfs andere bronnen opgezocht om dit zonder adafruit te doen, maar deze waren erg technisch, waar ik niet zo'n verstand van heb.

Uiteindelijk heb ik chat GPT nog gevraagd voor een oplossing waarbij hij mij deze code gaf:

<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/last.png" width="300" align="top">

<br> <br>

Hoewel dit aardige overzichtelijke code was, wist ik helaas niet hoe ik deze kon combineren met de code die bij de colorpicker en slider hoorden.


<br> <br>

## Bronnen:
 
Een lijstje van bronnen die ik gebruikt heb:

* [https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)

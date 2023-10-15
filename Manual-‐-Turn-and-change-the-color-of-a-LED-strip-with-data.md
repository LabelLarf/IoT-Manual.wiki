Intro to the assignment

This manual describes how you can adjust your LED strip color through incoming data (numbers/percentages). You are going to do this with the help of Adafruit IO.


## Supplies:
**Hardware:**
* LED strip
* USB cable
* ESP8266


**Software:**
* Arduino IDE
* Adafruit NeoPixel Library


<br> <br>

## Stap 1: ESP8266 board aansluiten en libraries installeren
 
Before you can begin, it is important that you have installed the Library from Adafruit IO into your Arduino application on your computer. In addition, make sure your board is properly connected and your LED strip is linked to your board.

* Install the library Adafruit IO Arduino in the Arduino application. Tools -> Manage libraries
* Also make sure your board has the right board manager and is connected to the right port, to avoid connection problems. This is board: NodeMCU 1.0 and port: dev/cu.SLAB/USB.to.UART for mac.
* In addition, connect your led strip to (from led strip to board): +5V -> 3V3 | DIN -> D5 | GND -> GND

<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/1.jpg" width="300" align="top">
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/2.jpg" width="300" align="top">

<br> <br>

Source information: [See here](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)




<br> 

## Step 2: Create Adafruit account
 
Now you are going to create an account through adafruit.com so you can start controlling your LED strip.

* Go to [adafruit.com](https://io.adafruit.com/) and create a free account.
* Once it is created go to https://io.adafruit.com/jouw-username/overview. Don't forget to enter your own username in the link! (This was not clear to me, if it can't be found, go into google and search Adafruit overview. That will take you to the right page).

<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/3.png" width="300" align="top">
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/4.png" width="300" align="top">

<br> <br>

Source information: [See here](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)


<br> <br>

## Step 3: Dashboard and the color picker
 
Now that you have created an account, we are going to set up the dashboard to be able to send your data to the ledstrip. 

* Click the yellow key on the page and copy your username and key and save it somewhere for later (in your notes for example). <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/5.jpg" width="300">
<br> <br>
* Then create a dashboard, under heading dashboard and click 'create new dashboard.'Give it a name and a discription. Then save it. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/6.jpg" width="300">
<br> <br>
* Click on the dashboard and create a new block. (This is the cog) <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/7.jpg" width="300">
<br> <br>
* From the list, select the colorpicker and create a new feed that you call "Color.
* Save this and select the Color feed and click Next Step. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/8.jpg" width="300">
<br> <br>
* Give the block a nice optional title and create the block. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/9.png" width="300">
<br> <br>
* Then in the dashboard, click on the color picker to adjust the color of this and save it. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/10.png" width="300">

<br> <br>

Source information: [See here](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)


<br> <br>

## Step 4: Create slider block + Line gauge block.
 
Now that we have created the colorpicker, we will create 2 more blocks in the dashboard. These are the slider block, to control the data (percentages) and a line gauge block. The line gauge is not mandatory to use, but fit perfectly for my project to better visually see how high/low this percentage actually is in the dashboard.

* Click on the dashboard and create a new block. (This is the cog)

* From the list, select the slider and go to next step.
* Select the Color feed and click Next Step again.
* Give the block a nice optional title and choose how big you want the steps to be. I chose 33.33 since I want to show 3 different states (bad, medium, good). Next, create the block. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/11.png" width="300">
<br> <br>

* Again, create a new block, but this time for the line gauge if you want to use it. Again, choose what data (numbers/percentages) you want to use. I also chose 3 colors for my states, so I could quickly see visually in the dashboard what color my LED strip should be if it had a certain percentage. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/12.png" width="300">
<br> <br>

Source information: [See here](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)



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

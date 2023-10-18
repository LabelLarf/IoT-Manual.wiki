Manual by: Larissa van Rijn

This manual describes how you can adjust your LED strip color through incoming data (numbers/percentages). You are going to do this with the help of Adafruit IO.

I use the manual for my IoT KittyFresh litter box part where by using data (percentages) I convert it into 3 colors through a led strip. This is to boost the display of the litter box which has the states: clean (green), slightly dirty (orange) and dirty (red). 

<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/kittyfresh.png" width="300" align="top">
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/states.png" width="150" align="top">
<br> <br>


## Supplies of what you need for this project:
**Hardware:**
* LED strip
* USB cable
* ESP8266


**Software:**
* Arduino IDE
* Adafruit NeoPixel Library


<br> <br>

## Stap 1: Connecting ESP8266 board and installing libraries
 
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
* Once it is created go to https://io.adafruit.com/jouw-username/overview. Don't forget to enter your own username in the link! 
- (This was not clear to me, if it can't be found, go into google and search Adafruit overview. That will take you to the right page).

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
* From the list, select the colorpicker and create a new feed that you call "Color".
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

## Step 5: Connect the Adafruit dashboard with the ESP board and led strip
 
Now that the dashboard is ready with the proper blocks, we are going to pair the dashboard with the ESP board and the LED strip. 

* In Arduino, go to File > Examples > Adafruit IO Arduino > Adafruitio_14_neopixel and create a new example. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/13.png" width="300">
<br> <br>

* In the Arduino, go to the tab in the example to 'config.h'and paste in your Adafruit IO username and Key at IO_USERNAME and IO_KEY. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/14.png" width="300">
<br> <br>

* Do the same with your wifi network + password in WIFI_SSID + WIFI_PASS. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/15.png" width="300">
<br> <br> 

* Go back to the previous tab: adafruit_14_Neopixel.ino and change #define PIXEL_PIN 5 to #define PIXEL_PIN D5. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/16.png" width="300">
<br> <br>


Source Information: [See here](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)




<br> <br>

## Step 6: LED strip color change with colorpicker.
 
Now that the board is successfully paired with your computer, we are going to check if it is also successfully paired and change the ledstrip color. 

* Connect your ledstrip to the computer through the board and upload your code. 
- (Make sure you have selected the right board and port). <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/17.jpg" width="300">
<br> <br>
* Once it is completely uploaded, go to your serial monitor (top right) and set it to 115200 baud (You can select this in the dropdown on the left). <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/18.jpg" width="300">
<br> <br>
* If all went well, the LED strip jumps to the color you had chosen on the Adafruit.IO wesite.

<br> <br>
Source information: [See here](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)



<br> <br>

## Step 7: LED strip color change in conjunction with the slider.
 
Now that you can change the color of the website through the adafruit website, now you're going to pair the slider with the colorpicker, to simulate what colors the LED strip should be when certain data comes in. This is where I ran into a few problems. 

**How I would expect the steps:**

* Since you have already added the slider, we are going to check that the data coming in is actually going into the board. You check this in the serial monitor and change the position of the slider. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/19.png" width="300">
<br> <br>

* Now in adafruit you adjust the color in the color picker every time the slider changes position.
* The end result is that every time data changes through the slider, you will have a different color in your LED strip.


**How it went for me:**
* Every time I changed the slider to the 3 positions I had set, the colorpicker reset itself and I could not set different colors in here. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/last-2.png" width="300">
<br> <br>
* I did get to see the data (percentages) in the serial monitor every time I adjusted this. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/19.png" width="300">
<br> <br>


Source information: I could not find a suitable solution on the Internet to solve this problem via adafruit, so I tried to do it myself.



<br> <br>

## Conclusion and ERRORS I ran into.
 
I didn't run into errors caused by code or hardware, but more of a thinking problem. I did not manage to link the colorpicker with the slider on the Adafruit website and don't even know if that's possible. <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/last-2.png" width="300">
<br> <br>

Also, I could not find any suitable information on the internet to work around this. I had even looked up other sources to do this without adafruit, but these were very technical, which I don't know much about and wasn't even sure if it was the right information or not to make it work.

Finally I asked chat GPT for another solution where he gave me this code:


```
#include <Adafruit_NeoPixel.h>

#define LED_PIN 6        // Define the pin where your LED strip is connected
#define LED_COUNT 10     // Define the number of LEDs in your strip

Adafruit_NeoPixel strip = Adafruit_NeoPixel(LED_COUNT, LED_PIN, NEO_GRB + NEO_KHZ800);

void setup() {
  strip.begin();
  strip.show();  // Initialize all pixels to 'off'
  Serial.begin(9600);
}

void loop() {
  if (Serial.available() > 0) {
    char receivedChar = Serial.read();  // Read a character from the serial monitor
    changeColor(receivedChar);
  }
}

void changeColor(char color) {
  int red, green, blue;
  
  // Determine the RGB values based on the received character
  if (color == 'R') {
    red = 255;
    green = 0;
    blue = 0;
  } else if (color == 'G') {
    red = 0;
    green = 255;
    blue = 0;
  } else if (color == 'B') {
    red = 0;
    green = 0;
    blue = 255;
  }
  
  // Set the LED strip color
  for (int i = 0; i < strip.numPixels(); i++) {
    strip.setPixelColor(i, strip.Color(red, green, blue));
  }
  strip.show();  // Update the LED strip
}
In this example, we listen for characters ('R', 'G', 'B') from the serial monitor and change the LED strip color accordingly (red, green, or blue) based on the received character. Make sure to tailor this to your specific LED strip and color control needs.

```


While this was nice clear code, unfortunately I tried but coudn’t combine it with the code that went with the colorpicker and slider. Then I asked Chat-GPT again for some code and tried again and this went on for two more tries. Then I asked Chat-GPT again and got this code, after I typed it more detailed with the board I used and that I wanted to use the Adafruit website, I got this code:

```
#include <Adafruit_MQTT.h>
#include <Adafruit_MQTT_Client.h>
#include <Adafruit_IO_Client.h>
#include <Adafruit_NeoPixel.h>

#define LED_PIN 6        // Define the pin where your LED strip is connected
#define LED_COUNT 10     // Define the number of LEDs in your strip

// Define your Adafruit IO credentials and feed details
#define AIO_USERNAME    "your_username"
#define AIO_KEY         "your_AIO_key"
#define PERCENTAGE_FEED "percentage-feed"

Adafruit_NeoPixel strip = Adafruit_NeoPixel(LED_COUNT, LED_PIN, NEO_GRB + NEO_KHZ800);

WiFiClient client;
Adafruit_MQTT_Client mqtt(&client, "io.adafruit.com", 1883, AIO_USERNAME, AIO_KEY);

Adafruit_MQTT_Subscribe percentageFeed = Adafruit_MQTT_Subscribe(AIO_USERNAME "/" PERCENTAGE_FEED);

void setup() {
  strip.begin();
  strip.show();  // Initialize all pixels to 'off'

  Serial.begin(115200);
  delay(10);

  // Connect to Wi-Fi and Adafruit IO
  connectToWiFi();
}

void loop() {
  // Connect to Adafruit IO if not connected
  if (!mqtt.connected()) {
    connectToAdafruitIO();
  }

  // Adafruit MQTT loop
  mqtt.processPackets(10000);
  mqtt.ping();

  // Check for new percentage data
  while (percentageFeed.available()) {
    int percentage = percentageFeed.readLastValue().toInt();
    changeColor(percentage);
  }
}

void connectToWiFi() {
  // Connect to Wi-Fi here
}

void connectToAdafruitIO() {
  // Connect to Adafruit IO here
}

void changeColor(int percentage) {
  // Define color ranges and corresponding colors
  int greenThreshold = 33;
  int blueThreshold = 66;

  int red = 0, green = 0, blue = 0;

  // Map percentage to color based on defined thresholds
  if (percentage <= greenThreshold) {
    green = 255;
  } else if (percentage <= blueThreshold) {
    blue = 255;
  } else {
    red = 255;
  }

  // Set the LED strip color
  for (int i = 0; i < strip.numPixels(); i++) {
    strip.setPixelColor(i, strip.Color(red, green, blue));
  }
  strip.show();  // Update the LED strip
}

```

When I tried to make it work however, when I inserted all the Adafruit information and compiled my code, I got a bunch of errors where I couldn't make sense of. I tried to remove and change some code lines, but that didn't matter. I think I could have made this work, if I had a little more knowledge of the code and a nice manual to help me with it :).

Here is a error I got: <br>
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/errorcode.png" width="500">
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/errorcode1.png" width="500">
<img src="https://github.com/LabelLarf/IoT-Manual/blob/main/errorcode2.png" width="500">

<br><br>
Was it challenging for me to try and make this work? Absolutely. The start of the manual is relatively easy and simpel to understand, of course there were some moments that I couldn’t find something on the spot, but it went relatively smooth. The problems started to occur when I tried to make 3 different states with the colorpicker and from that moment it was really changeling and ultimately failed in making it work. I tried to look more into it and try to understand the errors that I made in the code, but it didn't work. But it was also fun to look how I could make it work and what the next step could be. I think I got close, but not close enough unfortunately. 

Thank you for reading this manual and I hope you have a little more luck and knowledge then I have! :D

<br> <br>

## Sources:
 
A list of sources I used:

* [https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit)
* [https://chat-gpt.org/](https://chat-gpt.org/)
* [https://www.deepl.com/nl/translator](https://www.deepl.com/nl/translator)
* [https://www.adafruit.com/](https://www.adafruit.com/)
## Board

BoardName: **ESP32S3AISmartSpeaker**

![ESP32-S3-AI-Smart-Speaker-Development-Board](https://github.com/user-attachments/assets/b0f19580-2c21-4379-a39a-dc0d936a01f7)


## Pins
![SmartSpeaker](https://github.com/user-attachments/assets/15fc9565-734e-4b82-9a2a-2cd2ed1bba02)

## Instructions
- [Battery Installation](https://www.youtube.com/watch?v=0EZaJLG8ixc)
- [Reference Documentation](https://www.waveshare.com/wiki/ESP32-S3-AUDIO-Board)

### RTC

- Use any PCF85063A library (e.g. PCF85063A-SOLDERED) and 
- setup the pins with Wire.begin(11, 10);

### LEDs

- I recommend to use the Adafruit Neopixel Library
- Use any example sketch
- Make sure to use the following parameters to set up the leds:

```C++
// Which pin on the Arduino is connected to the NeoPixels?
#define LED_PIN    38

// How many NeoPixels are attached to the Arduino?
#define LED_COUNT 6

// Declare our NeoPixel strip object:
Adafruit_NeoPixel strip(LED_COUNT, LED_PIN, NEO_GRB + NEO_KHZ800);
```





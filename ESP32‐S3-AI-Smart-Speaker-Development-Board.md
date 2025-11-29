## Board

BoardName: **ESP32S3AISmartSpeaker**

This board provides some nice functionality:
- ES8311 Codec DAC Chip
- ES7210 Codec ADC Chip with stereo microphones
- SD Card
- 6 Neopixel Multicolor LEDs
- A PCF85063A Real Time Clock
- 3 User Definable Keys  
- GPIO interface
- camera interface
- lcd interface

The only stumbling block is that a TCA9555 port extender was used for some critcal pins, so they can't be used with the regular Arduino digitalWrite() and digitalRead(). 

I needed to extend this framework to provide it's own digitalWrite and digitalRead which can be used with both, the regular and the extended pins (see [this example](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-custom-boards/esp32-s3-ai-smart-speaker/test-exio/test-exio.ino))!

![ESP32-S3-AI-Smart-Speaker-Development-Board](https://github.com/user-attachments/assets/b0f19580-2c21-4379-a39a-dc0d936a01f7). 

## Documentation
- [Battery Installation](https://www.youtube.com/watch?v=0EZaJLG8ixc)
- [Reference Documentation](https://www.waveshare.com/wiki/ESP32-S3-AUDIO-Board)



## Examples

- Basic Usage Examples for each component can be found in the [AudioTools project](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-custom-boards/esp32-s3-ai-smart-speaker). 
- Apart from this you can use any [other example](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples) by just using the right Audio Source or Sink class!

## Pins
![SmartSpeaker](https://github.com/user-attachments/assets/15fc9565-734e-4b82-9a2a-2cd2ed1bba02)





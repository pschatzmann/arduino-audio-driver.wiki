Boards: 
- AudioKitAC101
- AudioKitEs8388V1
- AudioKitEs8388V2

The [AI Thinker AudioKit](https://vdoc.ai-thinker.com/en/esp32-audio-kit) comes with different codec chips and pin assignements: The AudioKitEs8388V1 is the most recent one to work. If this is not working try the other options.

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/734d31d2-87fa-4e35-ad1b-296c2c902f47" />

Use any [examples from audiokit directory](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-audiokit)!

## SD 

The Audio Boards have different DIP Switches. On some boards the word ON is printed on the upper left corder of the switch. We will use the word ON, in our documentation if the switch is in the upper position showing away from you.

### SD / SDFAT Library
The working of the SD drive depends on the dip switches. Please check the documentation of your board. Usually the setting OFF, ON, ON, OFF, OFF is recommended.

Please note that an active SD drive might also deactivate some of the buttons because the same GPIOs are used.

You can also switch the automatic SD initialization on or off:

```C++
  auto cfg = kit.defaultConfig();
  cfg.bits_per_sample = 16;
  cfg.channels = 1;
  cfg.sample_rate = 8000;
  cfg.sd_active = true;
  kit.begin(cfg);
```

In some exceptional cases you might want to use the SD of the AudioKit w/o setting up any AudioBoardStream. In this case you have to initialize the SD SPI pins yourself:

```C++
// These pins are defined in the HAL
// #define PIN_AUDIO_KIT_SD_CARD_CS 13  
// #define PIN_AUDIO_KIT_SD_CARD_MISO 2
// #define PIN_AUDIO_KIT_SD_CARD_MOSI 15
// #define PIN_AUDIO_KIT_SD_CARD_CLK  14

void setup() {
    SPI.begin(PIN_AUDIO_KIT_SD_CARD_CLK, PIN_AUDIO_KIT_SD_CARD_MISO, PIN_AUDIO_KIT_SD_CARD_MOSI, PIN_AUDIO_KIT_SD_CARD_CS);
    SD.begin(PIN_AUDIO_KIT_SD_CARD_CS);
    ...
```

### SDMMC Library
The ESP32 provides an example to test the SDMMC which is using the following pins:

```
  SD Card | ESP32
     D2       12
     D3       13
     CMD      15
     VSS      GND
     VDD      3.3V
     CLK      14
     VSS      GND
     D0       2  (add 1K pull up after flashing)
     D1       4
```

1 Bit Mode
The DIP Switches must be in the N/A, OFF, ON, OFF, OFF position. This has the advantage that you can still use the KEY2 if you set the first Dip Switch to ON! The critical setting here is to activate CMD.

4 Bit Mode
The DIP Switches must be in the OFF, ON, ON, OFF, OFF position. The critical setting here is to activate CMD and DATA3.

In order to avoid any conflicts with the SD library, I recommend to switch the sd initialization off:

```C++
  auto cfg = kit.defaultConfig();
  cfg.sd_active = false;
  kit.begin(cfg);
```


You can also easily define your custom boards by defining the __driver__ and your __specifc pins__

```C++

#include "AudioBoard.h"

DriverPins my_pins;
AudioBoard board(AudioDriverES8388, my_pins);

void setup() {
  // add i2c codec pins: scl, sda, port
  my_pins.addI2C(PinFunction::CODEC, 32, 22, 0x20);
  // add i2s pins: mclk, bclk, ws, data_out, data_in
  my_pins.addI2S(PinFunction::CODEC, 0, 27, 26, 25, 35);
  // add other pins: PA on gpio 21
  my_pins.addPin(PinFunction::PA, 21, PinLogic::Output);

  // configure codec
  CodecConfig cfg;
  cfg.adc_input = ADC_INPUT_LINE1;
  cfg.dac_output = DAC_OUTPUT_ALL;
  cfg.i2s.bits = BIT_LENGTH_16BITS;
  cfg.i2s.rate = RATE_44K;
  //cfg.i2s.fmt = I2S_NORMAL;
  //cfg.i2s.mode = MODE_SLAVE; 
  board.begin(cfg);   
}

```
The setup above let's you use the I2SCodecStream from the AudioTools, where the I2S pins and I2C pins will be determined and configured automatically.

However often it is simpler to use the Arduino API directly:

```C++

#include "AudioBoard.h"

AudioBoard board(AudioDriverES8388, NoPins);

void setup() {
  // Setup logging
  Serial.begin(115200);
  AudioDriverLogger.begin(Serial,AudioDriverLogLevel::Info); 

  // start I2C for the communication with the codec
  //  Wire.setSDA(PIN_I2C_SDA);
  //  Wire.setSCL(PIN_I2C_SCL);
  Wire.begin();

  // configure codec
  CodecConfig cfg;
  cfg.input_device = ADC_INPUT_LINE1;
  cfg.output_device = DAC_OUTPUT_ALL;
  cfg.i2s.bits = BIT_LENGTH_16BITS;
  cfg.i2s.rate = RATE_44K;
  // cfg.i2s.fmt = I2S_NORMAL;
  // cfg.i2s.mode = MODE_SLAVE;
  board.begin(cfg);
}

void loop() {}
```

In this case you would specify the I2S pins via the configuration of the I2SStream or your specific I2S API.
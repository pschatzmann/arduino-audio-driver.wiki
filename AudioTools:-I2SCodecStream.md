
You can use the [I2SCodecStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_i2_s_codec_stream.html) class like the I2SStream but it provides some additional functionality, like setting the volume via the codec. In the __constructor__ you need to provide an __audio board__ object.

```C++

#include "AudioTools.h"
#include "AudioLibs/I2SCodecStream.h"

I2SCodecStream i2s(LyratV43);

void setup() {
  // setup i2s and codec
  auto cfg = i2s.defaultConfig();
  cfg.sample_rate = 44100;
  cfg.bits_per_sample = 16;
  cfg.channels = 1;
  i2s.begin();
  // set volume
  i2s.setVolume(0.5);
}  

```
Please have a look at the related [Examples](https://github.com/pschatzmann/arduino-audio-driver/tree/main/examples/audiotools) that show e.g. how to define your custom board:
- Using a [standard board](https://github.com/pschatzmann/arduino-audio-driver/blob/main/examples/audiotools/audiotools-standard/audiotools-standard.ino)
- Using a [custom board with pins defined](https://github.com/pschatzmann/arduino-audio-driver/blob/main/examples/audiotools/audiotools-custom-max/audiotools-custom-max.ino)
- Using a [custom board w/o pin definitions](https://github.com/pschatzmann/arduino-audio-driver/blob/main/examples/audiotools/audiotools-custom-min/audiotools-custom-min.ino)

If your board has some predefined keys you can use the [AudioBoardStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_board_stream.html) class (which is a specialized subclass of I2SCodecStream) which provides the necessary functionality to manage the handling of the keys.
## WIP

#### Note: For the C++11 target only

Example [Makefile](https://gist.github.com/andyarvanitis/08e85096dc1df162d73dc047bec881c1)

Example [blink.purs](https://gist.github.com/andyarvanitis/ecd467efd99667e40521bdcc570f5022)

Example [blink_ffi.cpp](https://gist.github.com/andyarvanitis/fe8a3ede6f3f2091d5933ffab48fb629)

#### Prerequisites
* Familiarity with [Arduino](https://www.arduino.cc) and its [IDE](https://www.arduino.cc/en/Main/Software) (and installed)
* Familiarity with native command line tools, especially GNU Make
* [Boost](https://www.boost.org) libraries installed (using your system's package manager is easiest)
* This fork of [ArduinoSTL](https://github.com/andyarvanitis/ArduinoSTL) cloned somewhere
* Some of these files copied and others removed:
  ```bash
     $ cp -R $(ARDUINO_IDE_BASE)/Java/hardware/arduino/avr/cores/arduino $(FFI_SRC)/
     $ rm $(FFI_SRC)/arduino/hooks.cpp
     $ rm $(FFI_SRC)/arduino/main.cpp
  ```  

#### Notes/warnings
* The sample "blink" program above was only tested on a recent Arduino Uno
* Most Arduino devices have very little flash and RAM ([the Uno has 2 KB RAM](https://store.arduino.cc/usa/arduino-uno-rev3)), so it's probably very easy to write a program which can exceed either
* This setup was tested on macOS Mojave
* Using this is probably not for beginners – it's more complicated than using the Arduino IDE
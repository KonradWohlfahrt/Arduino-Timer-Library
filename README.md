# KONRAD MAKES STUFF TIMER LIBRARY
Welcome! This library lets you create a timer on different microcontrollers programmed using the Arduino IDE. Keep in mind that the oscillator of some microcontrollers is not very precise and will differ substantially after a few hours or days. Feel free to use it anywere in your projects.


***
# Features
- set the countdown time
- pause/resume the timer
- get the remaining and elapsed time


***
# Installation
1. Download the repository, extract the .zip into the libraries folder of the Arduino IDE
2. Start your Arduino IDE and open the example sketch at `File/Examples/KMSTimer/TimerTest.ino`
3. Upload the sketch and take a look at the serial monitor


***
# Usage
To use the library you have to include it in your sketch and create one or multiple objects of the Timer class. 
Then you can call functions to start and stop counting or get the elapsed/remaining time.
Sample code:
```cpp
// include the libraray
#include <KMSTimer.h>

// 00h : 01m : 30s
Timer t(0, 1, 30);

void setup() {
    // start the timer
    t.start();

    // get timer values
    int sec = t.getElapsedMilliseconds();
    int min = t.getRemainingMinutes();
    bool val = t.isPaused();
}
```
After you have changed the timer values, a call of `start()` will update the changes and restart the timer.


***
# Documentation
CONSTRUCTOR
- `Timer(uint16_t hours = 0, uint8_t minutes = 0, uint8_t seconds = 0, uint16_t milliseconds = 0);` => Constructs a timer object and sets the countdown time.

TIMER
- `void begin();` => Starts the countdown from this timestamp.
- `bool isOver();` => Returns true if the current timestamp exceeds the countdown, false otherwise.
- `void setPause(bool value);` => Pause or resume the countdown.
- `bool isPaused();` => Returns true if the countdown is paused, false otherwise.

SETTINGS
- `void setTimer(uint16_t hours = 0, uint8_t minutes = 0, uint8_t seconds = 0, uint16_t milliseconds = 0);` => Sets the countdown time.
- `uint32_t getTotalMilliseconds();` => Returns the total countdown time in milliseconds.
- `void setMilliseconds(uint16_t milliseconds);` => Sets the milliseconds (0 - 999).
- `uint16_t getMilliseconds();` => Returns the milliseconds.
- `void setSeconds(uint8_t seconds);` => Sets the seconds (0 - 59).
- `uint8_t getSeconds();` => Returns the seconds.
- `void setMinutes(uint8_t minutes);` => Sets the minutes of the timer (0 - 59).
- `uint8_t getMinutes();` => Returns the minutes.
- `void setHours(uint16_t hours);` => Sets the hours of the timer (0 - 1192).
- `uint16_t getHours();` => Returns the hours.

ELAPSED TIME
- `uint32_t getTotalElapsedMilliseconds();` => Returns the total elapsed milliseconds since the start.
- `uint16_t getElapsedMilliseconds();` => Returns the elapsed milliseconds.
- `uint8_t getElapsedSeconds();` => Returns the elapsed seconds.
- `uint8_t getElapsedMinutes();` => Returns the elapsed minutes.
- `uint16_t getElapsedHours();` => Returns the elapsed hours.

REMAINING TIME
- `uint32_t getTotalRemainingMilliseconds();` => Returns the total remaining milliseconds since the start.
- `uint16_t getRemainingMilliseconds();` => Returns the remaining milliseconds.
- `uint8_t getRemainingSeconds();` => Returns the remaining seconds.
- `uint8_t getRemainingMinutes();` => Returns the elapsed minutes.
- `uint16_t getRemainingHours();` => Returns the remaining hours.


***
# Credits
KMSTimer.h - Arduino library for creating a timer with the millis()-function.
Created by Konrad Makes Stuff, December 02, 2026.
Released into the public domain.
# Hi, I'm Isis Katherine 👋

Electrical Engineering student at Poli-USP (expected 2028), focused on
**embedded firmware** and industrial electronics.

> Yes, my name is Egyptian, and so are my projects. Naming code after
> goddesses is just a family reunion with better version control. 𓂀

## What I work with

**Languages**

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![VHDL](https://img.shields.io/badge/VHDL-543978?style=flat-square)
![SQL](https://img.shields.io/badge/SQL_(learning)-555555?style=flat-square&logo=sqlite&logoColor=white)

**Embedded**

![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Zephyr](https://img.shields.io/badge/Zephyr_RTOS-7E57C2?style=flat-square&logo=zephyrproject&logoColor=white)
![FRDM-KL25Z](https://img.shields.io/badge/FRDM--KL25Z-0A66C2?style=flat-square)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=flat-square&logo=platformio&logoColor=white)

**Interfaces:** SPI · I2C · UART · ADC · GPIO · nRF24L01

**Hardware & tools**

![KiCad](https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-333333?style=flat-square&logo=linux&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

Bench work: oscilloscope, multimeter, bench power supply, through-hole soldering.

## Featured projects

### 𓁟 Maat *(in progress)*
Acoustic condition-monitoring node on ESP32. Continuous ADC acquisition with
DMA, on-device DSP (RMS, peak, FFT), anomaly detection and power-loss-safe
logging to SD, with host-side unit tests and CI. *Maat is the goddess of
balance, which is exactly what an unbalanced machine lacks.*

### 🚗 [FRDM-KL25Z robot cars](https://github.com/im-katherine/PSI3422-Laboratorio-de-Sistemas-Eletronicos)
Firmware in C on Zephyr RTOS: direct register access, ADC, GPIO, SPI,
ultrasonic sensors, encoders, DC motors, nRF24L01 wireless between cars,
mutexes and semaphores for shared resources. Includes a custom KiCad PCB
that I designed and soldered (through-hole).

### 🔢 [Raspberry Pi robot](https://github.com/im-katherine/PSI3422-Laboratorio-de-Sistemas-Eletronicos)
Autonomous robot on Linux with C++ and OpenCV: it reads numbers on plates and
uses them to navigate a real test course.

### 🐈 [Bastet](https://github.com/im-katherine/bastet-personal-assistant) *(in progress)*
Modular desk assistant. First module: ESP32 + I2C OLED controlling Spotify
through its Web API (HTTPS, OAuth2) with a non-blocking architecture (no
`delay()`). Next: a Python backend for Google Calendar and voice.

### 🕰️ [Thoth](https://github.com/im-katherine/thoth-analog-clock) *(in progress)*
A discrete-logic analog clock built from CMOS ICs, quartz timing, and stepper motors —
no microcontroller, just electronics!  *Thoth is the god of time-keeping and writing.*

### 📜 [Seshat](https://github.com/im-katherine/seshat-telemetry) *(paused)*
Telemetry platform for radiation detectors, in Python: detector simulator,
events validated with Pydantic, automated tests. Planned: SQLite, FastAPI and
anomaly detection. *Seshat is the goddess of writing and measurement.*

## Why the Egyptian names?
My name is Isis, so the theme chose me. Maat (balance), Bastet (home),
Thoth (time) and Seshat (writing and measurement) each match what their
project does.

## Currently
Building Maat (continuous ADC acquisition, on-device DSP, power-loss-safe
logging) and testing Toth.

## Outside the terminal
Indie games, puzzles and reading.

📫 isiskatherinejamoreira@usp.br

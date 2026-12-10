ELDERLY ACTIVITY AND ROOM-TEMPERATURE MONITOR
Updated for DOIT ESP32 DevKit V1 / ESP-WROOM-32, 30-pin board
Revision: 9 December 2026

START WITH THE OFFLINE PROJECT
1. Extract this ZIP to C:\Elderly_Monitor_DevKit.
   That folder should directly contain esp_idf, esp_idf_cloud and wokwi.
   Use a fresh folder to avoid mixing the older ESP32-C3 build files with it.
2. Open C:\Elderly_Monitor_DevKit\esp_idf in VS Code.
3. Open the ESP-IDF terminal for your ESP-IDF v6.1 installation.
4. Run:

   cd C:\Elderly_Monitor_DevKit\esp_idf
   idf.py set-target esp32
   idf.py menuconfig

5. Under Elderly monitor demonstration > Temperature and humidity sensor:
   - Leave DHT11 selected if that is your physical sensor.
   - Select DHT22 AM2302 if you have fitted a DHT22.
   Save and exit. Both sensors use the same GPIO4 DATA connection.
6. Build and flash:

   idf.py build
   idf.py -p COM8 flash monitor

   COM8 is from your latest Device Manager screenshot. Use the port now shown
   for your board if Windows has assigned a different number. Ctrl+] exits the
   monitor. Only repeat set-target when setting up/changing the chip target;
   it resets the generated project configuration.

WIRING
  DHT DATA       GPIO4
  OLED SDA       GPIO21
  OLED SCL       GPIO22
  PIR OUT        GPIO27
  Help button    GPIO26 to GND, internal pull-up enabled

DHT and the existing 3.3 V-compatible OLED: VCC to 3V3, GND to GND.
HC-SR501: VCC to verified 5 V, GND shared with ESP32. Check VIN before using it
as a USB-powered 5 V output. Follow the printed labels on each sensor module.
Add a DHT DATA-to-3V3 pull-up if the module does not already have one.
GPIO3 is reserved for UART0 RX; GPIO10 is reserved for flash. Neither has an
external sensor/button connection. RTC_GPIO10 in the pinout means a function
of GPIO4, so select GPIO4 in the code.

WHAT IS INCLUDED
  START_HERE.md                 Full beginner hardware and software guide
  Elderly_Monitor_Report.docx    Updated five-page design report and test plan
  esp_idf/                      Offline ESP-IDF firmware: start here
  esp_idf_cloud/                RainMaker phone/voice/OTA firmware and setup
  wokwi/                        Circuit JSON, Arduino sketch, libraries and guide
  CHANGELOG.md                  Changes from the earlier C3 package
  VALIDATION.md                 Completed checks and remaining hardware tests

The Wokwi model intentionally uses DHT22 and a 128x64 OLED, drawing in the top
32 rows. The physical ESP-IDF projects use the selected DHT type and 128x32 OLED.

The source has been checked with host tests and configuration review. A full
ESP-IDF target build and physical-board test were not possible in the preparation
environment. No precompiled firmware binary is included. Build locally with
the ESP32 Xtensa tools installed; a C3-only RISC-V installation is insufficient.

Use the connected project only after the local hardware checks pass. Its README
explains provisioning, phone notifications, voice control and OTA. It has its own
sensor menu selection; settings are not automatically shared between folders.

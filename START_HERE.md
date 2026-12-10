# Elderly Activity and Room-Temperature Monitor

## What this project does

Build a classroom prototype using a DOIT ESP32 DevKit V1 with an ESP-WROOM-32 module, a DHT11 or DHT22, a 0.91-inch 128 x 32 SSD1306 OLED, and an HC-SR501 PIR motion sensor. It shows room temperature, humidity and recent motion; raises an inactivity indication; and provides a Help request using an optional pushbutton. The connected version adds ESP RainMaker phone notifications, a voice-controlled Help Alert switch, and over-the-air (OTA) firmware updates.

This is an activity and room-climate demonstrator. A PIR does not establish whether somebody is healthy, has fallen, is sleeping, or has left the room. The DHT sensor measures its surroundings, not clinical body temperature. The demonstration thresholds below are choices for testing, not care recommendations.

The guide follows the elderly-monitoring theme discussed most recently. It is a new project, separate from the earlier Question 7 greenhouse queue exercise. Keep the earlier project in its own folder.

This revision is for the 30-pin classic ESP32 board in your supplied pinout. Both physical firmware projects default to DHT11; select DHT22 in menuconfig if that is the sensor you fit. The correct build target is `esp32`, and your latest Device Manager screenshot showed COM8. Extract this revision into a fresh folder so old ESP32-C3 build files cannot be mixed into it.

## 1. Equipment

| Item | Quantity | Notes |
| --- | ---: | --- |
| DOIT ESP32 DevKit V1, ESP-WROOM-32 | 1 | Use the 30-pin board shown in your pinout. GPIO3 and GPIO10 remain unused for peripherals. |
| DHT11 or DHT22 sensor/breakout | 1 | DHT11 is the default. Match the menuconfig choice to your sensor and follow its printed pin labels. |
| 0.91-inch 128 x 32 SSD1306 I2C OLED | 1 | Reuse yours. Four connections: VCC, GND, SDA, SCL. |
| HC-SR501 PIR module | 1 | The main additional sensor. Check its actual pin labels before wiring. |
| Momentary pushbutton | 1, optional | Help request and acknowledgment. No external button resistor is needed with the configured pull-up. |
| Breadboard | 1 | Check whether its power rails are split halfway along. |
| Jumper wires | Approximately 12-18 | Male/male and male/female as needed by your modules. |
| USB data cable | 1 | A charging-only cable cannot program the ESP32. |
| 4.7-10 kOhm resistor | 1, conditional | DATA-to-3.3 V pull-up if the sensor/module has no suitable pull-up. Keep wires short. |
| 100 nF ceramic capacitor | 1, optional | Local DHT supply filtering; often marked 104. A short-wire test can start without it. A 470 uF electrolytic is not an equivalent replacement. |
| Multimeter | 1 recommended | Verify power rails, continuity and module pin labels. |
| Windows computer with VS Code and ESP-IDF | 1 | You already use ESP-IDF v6.1. |
| Smartphone, internet and 2.4 GHz Wi-Fi | For connected stage | RainMaker app and Alexa or Google Home account for the selected voice service. |
| Verified regulated 5 V connection | 1 | Board 5 V/VBUS output if confirmed; otherwise a suitable USB 5 V breakout. Common GND is required. |

A battery, SGP40 air-quality sensor, relay, pump, microphone and buzzer are not required for this build. Voice recognition happens in the chosen assistant, not on the ESP32.

## 2. Wire the real hardware

Disconnect USB power while changing connections. Use GPIO labels rather than counting header contacts. With USB at the bottom, your pinout places GPIO4/21/22 on the right and GPIO26/27 on the left. The 30 header contacts include power, ground and EN; they are not 30 available GPIOs.

| Component connection | ESP32 DevKit V1 connection | Reason |
| --- | --- | --- |
| DHT11/DHT22 VCC | 3V3 | Keeps the sensor and DATA pull-up in the 3.3 V domain. |
| DHT11/DHT22 DATA / S | GPIO4 | Digital temperature/humidity data. |
| DHT11/DHT22 GND | GND | Shared ground. |
| OLED VCC | 3V3 | Assumes your existing 3.3 V-compatible OLED breakout. |
| OLED GND | GND | Shared ground. |
| OLED SDA | GPIO21 | I2C data. |
| OLED SCL | GPIO22 | I2C clock. |
| HC-SR501 VCC | Verified 5 V supply | Standard HC-SR501 modules require more than 3.3 V at their supply input. |
| HC-SR501 OUT | GPIO27 | The module's documented output HIGH is 3.3 V. |
| HC-SR501 GND | GND | Must share ground with the ESP32. |
| Help pushbutton, one switched side | GPIO26 | Active LOW input with internal pull-up. |
| Help pushbutton, other switched side | GND | Press connects GPIO26 to GND. |

Do not connect 5 V to a GPIO or the 3V3 header. Do not assume a header named VIN is a usable 5 V output without checking the board. If the board has no accessible verified 5 V supply, power the PIR from a separate regulated 5 V source and join the grounds; do not join the two positive supplies. A four-leg tactile button has pairs of internally joined legs: use a multimeter to identify the two sides that become connected only when pressed.

For a bare four-pin DHT11 or DHT22, the manufacturer drawing identifies VDD, DATA, unused pin and GND. For a three-pin breakout, follow its own printing because module connector order varies. Add a suitable 4.7-10 kOhm pull-up from DATA to 3V3 if one is absent. If fitted, place the 100 nF ceramic directly across the DHT supply pins. It has no polarity. The optional capacitor does not fix a missing pull-up or incorrect wiring.

GPIO3 and GPIO10 are deliberately unused for peripherals. On this board GPIO3 is UART0 RX and GPIO10 is associated with flash memory; the earlier carrier's test-point description does not apply. The chosen connections avoid UART0 GPIO1/3, flash GPIO6-11, input-only GPIO34-39 and the classic ESP32 strapping pins GPIO0/2/5/12/15. In the image, RTC_GPIO10 is an alternate function of GPIO4; configure the DHT pin as GPIO4.

## 3. Set up the PIR

1. Set the HC-SR501 jumper to H (repeat-trigger mode), if your module has the H/L jumper.
2. Set its hold-time adjustment near the shortest setting. Check the module markings rather than guessing which trimmer controls time.
3. Start with moderate sensitivity. Aim across the walking path, away from direct sunlight and moving warm air.
4. Apply power and wait for the firmware's 60-second warm-up countdown to finish. Motion output may change during startup.
5. Move across the sensor's field of view and observe the motion indication.

The inactivity timer measures time since the most recent HIGH output observed after warm-up. A real HC-SR501 can keep OUT HIGH after the person stops moving. Consequently, the 30-second demonstration alert occurs about 30 seconds after that output finally goes LOW, not exactly 30 seconds after the last visible movement. The earliest normal no-motion alert is approximately 90 seconds after boot: 60 seconds warm-up plus 30 seconds inactivity.

## 4. Understand the firmware before editing it

The local ESP-IDF project is in `esp_idf`. Start there before building the connected project in `esp_idf_cloud`.

The code separates jobs into FreeRTOS tasks. A task is a function that runs repeatedly; when it sleeps or waits on a queue, another task can run. The classic ESP32 uses ESP-IDF's dual-core FreeRTOS scheduler. Application tasks are not manually pinned to a core. Each hardware driver has one task owner, and queues transfer copied data between tasks.

- The sensor task waits 2.5 seconds for startup, then reads the selected DHT11/DHT22 every 2.5 seconds and copies its result into a queue.
- The monitor task owns the current application state. It reads PIR/button inputs, consumes sensor and remote-control events, and decides when alerts start or clear.
- The display task waits for snapshots and is the only task that draws to the OLED.
- In the connected build, a cloud worker handles RainMaker operations independently of the monitoring path.

Queues transfer copies of structures, not pointers to temporary sensor variables. A one-item overwrite queue is appropriate for the display because it needs the latest status. A finite event queue retains distinct events where practical; queue failure must be logged. This arrangement differs from the earlier Question 7 requirement for an exactly five-item FIFO.

The software records a valid DHT sample's age. A failed reading does not become a fake 0 degrees C reading: the last valid measurement is retained and marked with `*` immediately when a read fails. Once its age reaches 10 seconds, it is also stale. If no valid reading has ever arrived, the display shows `TEMP --` and `HUM --`. A Help request remains active until acknowledged; motion alone does not clear it.

### Demonstration settings

| Setting | Default | Meaning |
| --- | ---: | --- |
| DHT read interval | 2500 ms | More than the datasheet's two-second interval. |
| PIR warm-up | 60 seconds | Ignore startup output when determining inactivity. |
| Inactivity threshold | 30 seconds | Short classroom demonstration setting. |
| Display update | Approximately 1 second, plus transitions | Temperature changes only when a new sensor sample arrives. |
| DHT stale age | 10 seconds | Distinguishes old readings from current readings. |
| Optional room-temperature alert | 32 degrees C ON, 30 degrees C clear | Demonstrates hysteresis; these are not medical thresholds. |

The Help button is debounced; each new press requests help or acknowledges an existing request. Holding the button down does not repeatedly toggle it. The remote Help Alert switch uses explicit ON and OFF commands.

## 5. Build and flash the local version on Windows

1. Extract the project ZIP to a new short path without spaces, for example `C:\Elderly_Monitor_DevKit`. The extraction folder should directly contain `esp_idf`, `esp_idf_cloud` and `wokwi`; avoid an extra nested folder.
2. In VS Code choose **File > Open Folder** and open `C:\Elderly_Monitor_DevKit\esp_idf`. This is the folder with the top-level CMakeLists.txt; do not open only `main`.
3. Open an ESP-IDF terminal using the extension command **ESP-IDF: Open ESP-IDF Terminal**. An already activated ESP-IDF PowerShell shortcut also works.
4. Check the environment and select the chip once for this new project:

```powershell
cd C:\Elderly_Monitor_DevKit\esp_idf
idf.py --version
idf.py set-target esp32
idf.py menuconfig
```

5. In **Elderly monitor demonstration > Temperature and humidity sensor**, select **DHT11** (default) or **DHT22 AM2302** to match your physical sensor. Verify the demonstration timings, Help-button option and temperature thresholds, then save and exit. The GPIO assignments are compile-time definitions in `main/project_config.h`, not menuconfig options: DHT4, OLED21/22, PIR27 and Help26. Leave those definitions unchanged for the wiring above. Changing the target again can reset configuration, so it is not a routine step before every build.
6. Build:

```powershell
idf.py build
```

7. Check **Device Manager > Ports (COM & LPT)**. Your latest screenshot showed **Silicon Labs CP210x USB to UART Bridge (COM8)**. Flash and monitor, replacing COM8 only if Windows now assigns a different port to this board:

```powershell
idf.py -p COM8 flash monitor
```

8. After startup, wait through the warm-up, then check the OLED and logs. Exit the monitor with **Ctrl+]** before opening another program that uses the same serial port.

When editing code or a configuration option, build and flash again. After a normal power cycle, the last flashed program starts automatically; you do not need to reflash merely to run it.

If `idf.py` is not recognized, the terminal environment is not activated. If the serial port is absent, try a verified data cable and the same connection that worked for your earlier project. If a running monitor holds the port, close it first. This DevKit uses UART0 through its CP210x USB bridge; the console is set to 115200 baud. If the Xtensa compiler is missing, use the ESP-IDF Installation Manager to add ESP32 support to your v6.1 installation. A C3-only RISC-V toolchain cannot build this target.

The firmware defaults to a 4 MB flash layout. This is an assumption for the new board; the old C3 board's flash log does not establish the new board's capacity. Confirm the detected capacity in the flashing/boot output. The connected partition table needs at least 4 MB. Do not disable a flash-size mismatch check to force an upload.

### Switching between DHT11 and DHT22

Both sensors use GPIO4, but their encoding and start-pulse requirements differ. This revision provides a driver with separate handling for each type. There is no reliable automatic detection, so match menuconfig to the sensor you fitted. A wrong choice can sometimes produce plausible but incorrect readings even when the checksum passes. Keep the 2500 ms interval and 2500 ms initial settling time. Rebuild and flash after changing the choice. Configure the choice separately in the offline and connected folders.

## 6. Complete the local hardware checks

Perform one check at a time and record the actual result. Expected behavior is not evidence that a test passed.

| Test | Procedure | Expected behavior |
| --- | --- | --- |
| Startup | Power on and observe the first minute. | Warm-up indication; no inactivity alert during warm-up. |
| Room climate | Keep the selected DHT sensor connected and wait for several samples. | Plausible temperature/RH; no repeated timeout or checksum error. |
| Motion | Walk across the PIR view after warm-up. | Motion state active and inactivity time resets. |
| Inactivity | Leave the view and wait until OUT goes LOW, then wait 30 seconds. | One inactivity event for this continuous no-motion episode. |
| Re-arm | Walk in front of the PIR again, then leave. | Old inactivity state clears; a later interval can create a new alert. |
| Help | Press and release once; press and release again. | Help request starts, then is acknowledged; no rapid toggling from bounce. |
| DHT fault at startup | Power off, disconnect only DHT DATA, then power on. Later power off, reconnect DATA and restart. | With DATA disconnected, `TEMP --` / `HUM --` and read-error logs appear. After reconnection and restart, valid readings resume. This test clears the previous readings at each reboot, so it does not test retaining an old reading across a live fault. |
| OLED fault | Power off before disconnecting OLED; reboot. Reconnect with power off and restart when finished. | The physical ESP-IDF build logs `OLED unavailable`; its display task stops while monitoring and serial alerts continue. A restart after reconnection initializes the display again. |

Before adding Wi-Fi, resolve any repeated DHT response problem. Check physical GPIO4, 3.3 V at the sensor, common ground, the correct sensor pin order, a DATA pull-up, and the selected sensor type. Changing the software choice does not convert a physical DHT11 into a DHT22.

## 7. Add phone alerts, voice control and OTA

The connected implementation and exact setup commands are provided in `esp_idf_cloud/README_CLOUD.txt`. It uses ESP RainMaker Classic v1.17.1 and the matching public evaluation app/service. Keep this folder separate from the offline build so the basic hardware test remains available. Complete this connected stage to demonstrate the theme's phone notifications, voice control and OTA requirements.

The component manager downloads the pinned upstream components automatically when you configure/build the connected project. Internet and Git are required. Use the existing ESP-IDF v6.1 environment and keep the generated dependencies.lock after the first successful build. The package's source/API checks do not establish a successful target build; retain the documented validation limitations.

For pairing, install the ESP RainMaker app from the official evaluation guide, sign in, enable the requested Bluetooth/nearby-device permissions, add a device and scan the provisioning QR information from the monitor. Supply the credentials for a 2.4 GHz Wi-Fi network. These credentials are entered through provisioning, not embedded in the source files.

Enable the app's notifications and the phone's operating-system notification permission. Trigger an inactivity episode and confirm a notification on the phone. An OLED message or serial log alone proves only the local alert logic. Repeat with a Help request. Turn Wi-Fi off temporarily and confirm the local monitoring/display continue; do not assume phone notifications were delivered while disconnected.

### Voice demonstration

The connected code exposes **Help Alert** as a standard switch. Link the same RainMaker account to the supported Alexa skill or Google Home integration, and discover/synchronize devices. Test the switch from the assistant's app before testing speech.

- Say **Alexa, turn on Help Alert** (or the corresponding Google command).
- Confirm Help appears on the OLED/app and a notification is received.
- Say **Alexa, turn off Help Alert** to acknowledge it.

The spoken phrase **help me** is not automatically mapped to this project. If your assessment requires that exact phrase, configure a supported assistant routine that turns on Help Alert, then demonstrate the routine. Account, region and service availability still need verification on your phone. No microphone is added to the ESP32.

### OTA demonstration

Flash the initial connected firmware over USB with the supplied OTA-compatible partition table. After pairing, keep the project name and partition arrangement unchanged. Increase the application version (for example 1.0.0 to 1.0.1), make a visible label change, and build. Upload only the application firmware image through the RainMaker dashboard or its documented public-evaluation OTA route, targeting your own node. Do not upload a bootloader, partition table, or merged flash image as the OTA application.

Wait for the device to download, install and restart, then confirm the new version and label, the same account pairing, and normal sensor operation. A successful build is not an OTA demonstration. If the public dashboard for your account does not expose the required OTA operation, record that service limitation and use the official public OTA instructions in the connected README; do not describe a USB reflash as OTA.

## 8. Use the Wokwi teaching model

Open an ESP32 Arduino project in Wokwi and replace its sketch, diagram and library list with the corresponding files in the supplied `wokwi` folder. Follow that folder's README for exact controls and expected timing.

The supplied diagram uses an **ESP32 DevKit V1**, a **DHT22** and a **128 x 64 OLED**, with only its top 32 rows used. The physical firmware uses the sensor type you select and your **128 x 32 OLED**. The simulator selects DHT22 explicitly in its Arduino sketch; physical menuconfig settings do not change that sketch. Follow GPIO labels when translating the circuit to real hardware.

The model demonstrates local state/queue behavior, not RainMaker notification delivery, voice-account linking, OTA, or the electrical performance of your wiring. No public Wokwi project has been published for you.

## 9. Record and submit the project

Capture the wiring, DHT sensor and PIR labels, an OLED climate reading, PIR warm-up, movement, inactivity, Help request, phone notification, voice command, and OTA version change. A useful video sequence is introduction, wiring, normal readings, a complete inactivity interval, reset by movement, Help request, phone/voice behavior, and OTA before/after versions. A time-lapse may make the warm-up shorter in the video, but identify any cuts and retain the actual timestamps in the log.

Use the included Word report as a design and test-plan document. There is no four-page limit for this project. Replace any pending results with your measurements and screenshots after performing the tests. Record the actual board, sensor model, firmware version, build outcome, test date and limitations. Keep Wi-Fi passwords, account details and provisioning secrets out of submitted screenshots and public code.

## References

1. Espressif, [ESP32 datasheet](https://documentation.espressif.com/esp32_datasheet_en.pdf) and [GPIO reference](https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32/api-reference/peripherals/gpio.html), for the 3.3 V MCU, GPIO functions and 2.4 GHz Wi-Fi.
2. Aosong, [DHT11 datasheet](https://www.electronicoscaldas.com/datasheet/DHT11_Aosong.pdf), for power, single-wire protocol, optional 100 nF capacitor and sample interval.
3. Manufacturer, [HC-SR501 module manual](https://docs.particle.io/assets/datasheets/makerkit/pir-sensor.pdf), for supply, output level and operating modes.
4. Adafruit, [Testing a PIR](https://learn.adafruit.com/pir-passive-infrared-proximity-motion-sensor/testing-a-pir), for stabilization and repeat-trigger behavior.
5. Espressif, [ESP-IDF v6.1 Windows project workflow](https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32/get-started/windows-start-project.html) and [FreeRTOS API](https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32/api-reference/system/freertos_idf.html).
6. Espressif, [RainMaker core API](https://docs.espressif.com/projects/esp-rainmaker/en/latest/esp32/c-api-reference/rainmaker_core.html), for parameters and alert reporting.
7. Espressif, [RainMaker standard types](https://docs.rainmaker.espressif.com/docs/dev/firmware/fw_usage_guides/custom-types-standard-types/) and [voice-assistant guide](https://docs.rainmaker.espressif.com/docs/dev/firmware/fw_usage_guides/voice-assistant-usage/).
8. Espressif, [OTA firmware guide](https://docs.rainmaker.espressif.com/docs/dev/firmware/fw_usage_guides/ota-firmware-upgrades/) and [OTA dashboard guide](https://docs.rainmaker.espressif.com/docs/dev/dashboard-cli/dashboard-user-guide-ota/).

9. Aosong, [AM2302/DHT22 technical manual](https://www.aosong.com/uploadfiles/2025/04/20250417105409216.pdf), for startup delay, pulse timing and signed 16-bit temperature encoding.
10. Adafruit, [DHT connections](https://learn.adafruit.com/dht/connecting-to-a-dhtxx-sensor), for supply and DATA pull-up wiring.

Board/sensor revision updated 9 December 2026; retained cloud references were checked during the original package preparation. Read the build-specific README and validation notes for what was actually checked in this package.

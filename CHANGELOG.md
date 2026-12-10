# ESP32 DevKit V1 revision

Updated 9 December 2026 for the DOIT-style 30-pin ESP-WROOM-32 board shown in the supplied pinout.

- Both physical projects now target the classic `esp32`, with a guard against building the peripheral map for a different chip. UART0 at 115200 baud matches the USB-to-UART bridge.
- The peripheral map is DHT GPIO4, OLED SDA21/SCL22, PIR GPIO27 and Help button GPIO26 to GND. GPIO3 and GPIO10 have no external peripheral connections; their new-board roles are UART0 RX and flash.
- The physical driver supports DHT11 (default) and DHT22/AM2302, selected in menuconfig. Each type has its own start pulse and decoder. The initial settling time and default sample interval are 2.5 seconds.
- Dual-core event processing refreshes timestamps after receiving events, preventing a newly arrived sensor sample from appearing to have an extremely large age. Driver and application-state ownership remain explicit.
- The RainMaker project retains its pinned Classic v1.17.1 dependency, OTA project name and partition layout. Classic ESP32 BLE-only/NimBLE settings are supplied.
- The Wokwi board is now the ESP32 DevKit V1 with the same signal GPIOs. Its teaching model remains DHT22 and a 128 × 64 OLED with the top 32 rows used.
- Windows instructions use a fresh `C:\Elderly_Monitor_DevKit` folder and COM8. The report and full guide match the new board and selectable sensor.

The new board's flash capacity is not established by the old C3 boot log. The default projects assume 4 MB; verify the detected capacity before using the connected partition layout. See `VALIDATION.md` for the distinction between completed checks and pending target/hardware tests.

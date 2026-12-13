# MeshCore Low Power Firmware
MeshCore firmware built for multi-day off-grid operation, with deep power optimization and advanced radio and network controls. Companions get a full on-device UI that connects over BLE, WiFi or USB — or runs standalone, no phone needed. Repeaters get a web portal with in-depth statistics for themselves and up to 16 other repeaters — plus mesh bridging over WiFi and MQTT.

**Supported devices:** 
- Heltec WiFi LoRa 32 V3, WSL3
- Heltec WiFi LoRa 32 V4.2, V4.3 (with or without OLED display)
- Heltec Vision Master E213 (2.13" e-ink) — V1.0\*, V1.1
- Heltec Vision Master E290 (2.9" e-ink)\*
- Heltec Wireless Paper (2.13" e-ink) — V1.1, V1.1.1, V1.2\*
- Heltec Mesh Node T096
- Seeed Studio XIAO ESP32S3 & Wio-SX1262 Kit (with or without OLED display)
- RAK4631 WisBlock
- Waveshare ESP32-S3-LR1121-XF (dual-band sub-GHz + 2.4 GHz, with or without OLED display)
- EBYTE EoRa-HUB-xxxTB (dual-band sub-GHz + 2.4 GHz)
- Heltec HT-CT62 (ESP32-C3 + SX1262 module), and DIY ESP32-C3 + SX1262 boards wired the same way (with or without OLED display)
- ProMicro nRF52840 on a fakeTec board with a Heltec HT-RA62 or Ai-Thinker Ra-01SH radio module, and DIY ProMicro + SX1262 boards wired the same way (with or without OLED display)
- ProMicro nRF52840 + ProMicro XD6500SHT board\*
- Seeed Wio Tracker L1 and L1 Pro (1.3" OLED), L1 Lite (no display), L1 E-Ink (2.13" e-ink)\*
- RAK3401 WisBlock with the RAK13302 1 W LoRa module, ported from the RAK4631\*
- LilyGO T-Echo, T-Echo Plus (1.54" e-ink)\*
- Heltec Mesh Node T114 (with or without 1.14" TFT display)\*
- ...

\* The developer has no unit of these devices: they are not tested or power-profiled by the developer.


[![GitHub Release](https://img.shields.io/github/v/release/dt267/MeshCore-Low-Power-Firmware-For-Heltec-V3-V4)](https://github.com/dt267/MeshCore-Low-Power-Firmware-For-Heltec-V3-V4/releases/latest) [![GitHub Release Date](https://img.shields.io/github/release-date/dt267/MeshCore-Low-Power-Firmware-For-Heltec-V3-V4)](https://github.com/dt267/MeshCore-Low-Power-Firmware-For-Heltec-V3-V4/releases/latest)

## Table of Contents
- [What's New](#whats-new)
- [Changelog](CHANGELOG.md)
- [Installation](#installation)
- [Idle Battery Life Estimation](#idle-battery-life-estimation-2000-mah-battery)
- [RX Duty Cycle](#rx-duty-cycle)
- [Hardware Wiring Guide](Hardware_Wiring_Guide.md) — I2C sensors, OLED, GPS, battery divider, DIY boards
- [Detailed Power Profiles by Device](Power-Profiles-Detailed.md)
- [Bypass External LNA on Heltec V4.2](Bypass-External-LNA-on-Heltec-V4.md)
- [Stock Antennas SWR Testing](Stock_Antennas_SWR_Testing.md)
- [Companion Display UI Guide](Companion_Display_Guide.md)
- [Companion TerminalCLI Commands](Companion_TerminalCLI_Commands.md)
- [Repeater / Room Server CLI Commands](Repeater_CLI_Commands.md)
- [Web Portal Guide](Portal_Guide.md)
- [License](#license)

## What's New

### v1.19_1213

- **New: Web Flasher.** *(Companion, Repeater, Room Server)*

  Install the firmware from the browser at [dt267.github.io/lpf-web-flasher](https://dt267.github.io/lpf-web-flasher/): pick the board, firmware and version, connect the board over USB, then press **Install**. It can also set the LoRa network right after the install. See [Web Flasher](#web-flasher).

- **New device: Heltec Mesh Node T114.** *(Companion, Repeater, Room Server)*

  `Heltec_t114_*.uf2` images for the T114 V2.0 and V2.1, with or without the 1.14" TFT display. Flash like the other nRF52 boards (see [Installation](#installation)).

  Like the other nRF52 boards, the T114 wakes on its own from low-battery sleep once the battery recovers. On a V2.0 board, staying ready for this wake draws about 0.5 mA during the sleep; with `set bat.wake off` the board sleeps without it.

  **Not yet tested on hardware:** the port is built from the Heltec T096 support.

- **New: `set screenoff`, and Screen Off on the repeater and room server.** *(Companion, Repeater, Room Server — OLED and TFT screens)*

  `set screenoff 15s|3min|never` sets how long the screen stays on after a button press. On a companion it is the same setting as Settings → **Screen Off**. A repeater or room server on ESP32 also has it as **Screen Off** on the Settings tab. See [Repeater CLI Commands](Repeater_CLI_Commands.md), [TerminalCLI Commands](Companion_TerminalCLI_Commands.md) and [Portal Guide](Portal_Guide.md#settings-tab).

- **Changed: Message Persist is back on ESP32 boards, with up to 1,000 messages; nRF52 boards no longer save messages to flash.** *(Companion)*

  On ESP32 boards, turn on **Message Persist** in Settings → General, on the portal's Settings tab or with `set msg.persist on`. The node then keeps up to 1,000 messages in flash, and they survive a power cut and the RESET button. Settings shows how many messages it keeps, which depends on the free SPIFFS space, or `OFF`. With it off, the node keeps 256 messages (128 on the HT-CT62) in RAM: a restart keeps them, but **Power off**, the low-battery sleep, a power cut or the RESET button deletes them. **Save messages** is gone from the Home menu.

  On nRF52 boards nothing is written to flash at **Power off**. Messages stay in RAM and survive a restart, **Power off** and the low-battery sleep; removing the battery or a power cut deletes them. See [Display Guide](Companion_Display_Guide.md#chats-page).

- **New: e-ink Refresh Frequency can be set to Never.** *(Companion)*

  Settings → Display → **Refresh Frequency** has one more choice, **Never**: no full refresh after any number of screen changes.

- **Fix: Refresh Frequency did nothing on the T-Echo and Wio Tracker L1 E-Ink.** *(Companion)*

  Settings → Display → **Refresh Frequency** now works on these two: a full refresh cleans the screen after the set number of screen changes.

- **New: keep or drop `[data] <binary>` messages; dropped by default.** *(Companion)*

  Data that other apps send on a channel, which the node cannot read, showed up as `[data] <binary>`. Settings → General → **Binary Message** now drops it by default: the node neither keeps nor shows it, and only an app connected at that moment receives it. **Keep** stores it as before, for your app to fetch later. Same as `set binary.msg keep|drop`, see [TerminalCLI Commands](Companion_TerminalCLI_Commands.md).

- **Changed: the USB CLI Rescue now works on every companion, with or without a display.** *(Companion)*

  Connect USB, reset the node and open a serial terminal at 115200 within 30 seconds, then press Enter. It works in BLE and WiFi mode. See [TerminalCLI Commands](Companion_TerminalCLI_Commands.md#forgotten-ble-pin).

- **New: status screens on the repeater and room server.** *(Repeater, Room Server)*

  With the screen on, each press of the button shows the next screen: radio settings, battery and clock; uptime, packet counts and signal; and on a repeater the neighbours, plus the UDP or ESP-NOW bridge and MQTT when they are turned on. An e-ink screen stays on and updates every 30 seconds.

- **New: local time on the repeater and room server.** *(Repeater, Room Server)*

  `set tz.offset 7` or `set tz.offset 5:30` shows the clock on the node's screen in your timezone. On ESP32 the portal has the same setting as **Timezone** and shows the node's clock under its name. See [Repeater CLI Commands](Repeater_CLI_Commands.md).

- **New: full refresh setting for e-ink repeaters and room servers.** *(Repeater, Room Server — e-ink)*

  `set einkrefresh 1|5|10|15|30|never` sets after how many screen changes a full refresh cleans the screen, or turns it off with `never`; the default is `10`. On ESP32 it is also **Full Refresh After** on the Settings tab. See [Repeater CLI Commands](Repeater_CLI_Commands.md) and [Portal Guide](Portal_Guide.md#settings-tab).

### v1.19_1206

- **New: bridge over your WiFi network.** *(Repeater — ESP32 boards)*

  The bridge can now run over UDP on the WiFi network of `start ota sta` instead of ESP-NOW, so the portal stays open while bridging. Turn it on with **UDP Enabled** on the Settings tab or `set bridge.type udp`. Repeaters on the same network find each other by themselves; `set bridge.peer <ip>` reaches one on another network, e.g. through a VPN between the two routers. The Stats tab lists the repeaters heard. See [Repeater CLI Commands](Repeater_CLI_Commands.md) and [Portal Guide](Portal_Guide.md#settings-tab).

- **New: MQTT observer.** *(Repeater — ESP32 boards, except the Heltec HT-CT62)*

  The repeater can send every packet it hears, and its own adverts, to an MQTT broker over your own WiFi network, so it shows up as an observer on networks such as meshcore-analyzer.eu and letsmesh.net, or on a broker you host yourself. Off by default. Pick a known broker with `set mqtt.preset`, or your own with `set mqtt.server`, `set mqtt.user` and `set mqtt.pwd`; set the region with `set mqtt.iata`, then `set mqtt on`. The same fields are in the **MQTT Observer** section of the Settings tab, and the commands also work from the app. See [Repeater CLI Commands](Repeater_CLI_Commands.md) and [Portal Guide](Portal_Guide.md#settings-tab).

- **New: WiFi signal on the Stats tab.** *(Repeater — ESP32 boards)*

  On your own WiFi network (`start ota sta` or the UDP bridge), the Stats tab shows the WiFi signal in dBm, the network name, the channel and the IP address. See [Portal Guide](Portal_Guide.md#repeater-stats-tab).

- **New: WiFi settings and a static IP for your WiFi network.** *(Repeater, Room Server — ESP32 boards)*

  The **WiFi STA** section of the Settings tab sets the network, its password and an optional static IP for `start ota sta`, the UDP bridge and MQTT. Over the CLI: `set wifi.static <ip> <mask> <gateway> <dns>`, or `set wifi.static off` to get the address from the router again. See [Repeater CLI Commands](Repeater_CLI_Commands.md) and [Portal Guide](Portal_Guide.md#settings-tab).

- **New: why the repeater rebooted, on the Stats tab.** *(Repeater — ESP32 boards)*

  The **Uptime** tile and the new grey dashed reboot line of the airtime chart show why the repeater rebooted, e.g. `Brownout (supply voltage too low)` or `Software reset`. See [Portal Guide](Portal_Guide.md#repeater-stats-tab).

- **New: download the packet list.** *(Repeater — ESP32 boards)*

  **Download CSV** in the Packets section of the Stats tab saves the packets the page has loaded: time, direction, SNR, RSSI and the raw packet in hex. With **Auto refresh** on, the file holds every packet since **Load**, while the list shows the newest 500. See [Portal Guide](Portal_Guide.md#packets).

- **New: change the private key on the portal.** *(Companion, Repeater, Room Server — ESP32 boards)*

  **Private Key** in the Public Info section of the Settings tab shows the node's identity key. Paste another key and Save to change it, without a backup file. A repeater or room server uses the new key after a reboot, a companion at once. See [Portal Guide](Portal_Guide.md#settings-tab).

- **New: reset a forgotten BLE PIN over USB.** *(Companion — boards with no display)*

  Connect USB, reset the node and open a serial terminal at 115200 within 30 seconds. Press Enter and `========= CLI Rescue =========` appears. Type `set pin <6 digits>`, or `set pin 0` for the default `123456`, then `reboot`. The other TerminalCLI commands work there too. See [TerminalCLI Commands](Companion_TerminalCLI_Commands.md#forgotten-ble-pin).

- **Changed: the LED blinks when the 5-second button hold returns the node to BLE.** *(Companion — boards with an LED and no display)*

  After 5 seconds the LED blinks 5 times; let go of the button and the node restarts in BLE mode.

- **Changed: a short Idle Close no longer closes the portal before you log in.** *(Repeater, Room Server — ESP32 boards)*

  Until someone logs in, the portal waits at least 10 minutes, whatever **Idle Close** (`ota.idle`) is set to. With a value under 10, the portal could close before the page was opened and the password typed.

- **Changed: the Stats tab loads faster.** *(Repeater — ESP32 boards)*

  The 14 days and All views, a Monitored node and **Export JSON** load up to three times faster when the repeater holds many days of statistics.

- **Fix: a monitored node showed as the Center on the Stats tab.** *(Repeater — ESP32 boards)*

  Picking a Monitored node now shows its own charts and figures. Since v1.18_1129, a node the Center had held for less than a day was shown with the **Center** badge, empty charts and an Uptime of `NaN`.

- **Fix: `start ota sta` ignored the static IP.** *(Companion — ESP32 boards)*

  `start ota sta` now joins your WiFi network with the IP set by `set wifi.static`, and the reply gives that address, e.g. `Open http://192.168.1.100 or http://meshcore-xxxx.local`. Since v1.18_1114, the node took an address from the router instead.

### v1.18_1129

- **New: Stats tab on the repeater portal.** *(Repeater — ESP32 boards)*

  The portal of a repeater now opens on a **Stats** tab: airtime by type of packet, the channels, senders and repeaters on the path that use the most airtime, neighbours, logins, sensors and the last packets, over 24 h, 14 days or everything the repeater holds. **Export JSON** saves the data to a file and **Open file** shows it again. See [Portal Guide](Portal_Guide.md#repeater-stats-tab).

- **New: statistics of your other repeaters.** *(Repeater — ESP32 boards, except the Heltec HT-CT62)*

  One repeater, the **Center**, can request the statistics of up to 16 of your other repeaters (**Monitored nodes**) over LoRa, on any board, and show them on its Stats tab. See [Portal Guide](Portal_Guide.md#repeater-statistics-of-your-other-repeaters).

- **New: repeater clock set over NTP or by another repeater.** *(Repeater)*

  While the portal runs on your own WiFi network (`start ota sta`), a repeater on an ESP32 board sets its clock over NTP (`pool.ntp.org`). A repeater that collects the statistics of your other repeaters (the Center) also sets their clocks, when its own clock was set over NTP in the last 24 hours or comes from GPS. See [Portal Guide](Portal_Guide.md#repeater-clock).

- **Changed: the portal closes without a reboot.** *(Repeater, Room Server — ESP32 boards)*

  **Idle Close** on the Settings tab sets when the portal closes, and `0` keeps it running on your own WiFi network. **Log out** and `stop ota` close it. See [Portal Guide](Portal_Guide.md#close-the-portal).

- **New device: LilyGO T-Echo and T-Echo Plus.** *(Companion, Repeater, Room Server)*

  `LilyGo_T-Echo_*.uf2` images for the T-Echo with its 1.54" e-ink display. On the Companion, a touch on the touch pad turns the front light on or off, and Settings → Display → **Brightness** sets how bright it is. Flash like the other nRF52 boards (see [Installation](#installation)).

  **Not yet tested on hardware:** the port is built from the other devices this firmware supports.

- **New device: Seeed Wio Tracker L1 E-Ink.** *(Companion, Repeater, Room Server)*

  `WioTrackerL1Eink_*.uf2` images for the L1 with the 2.13" e-ink display. The joystick, Menu button and Grove port work as on the L1. Flash like the other nRF52 boards (see [Installation](#installation)).

  **Not yet tested on hardware:** the port is built from the other devices this firmware supports.

- **New device: ProMicro nRF52840 + ProMicro XD6500SHT board.** *(Companion, Repeater, Room Server)*

  `ProMicro_XD6500SxT_*.uf2` images for the ProMicro nRF52840 + ProMicro XD6500SHT board. Flash like the other nRF52 boards (see [Installation](#installation)).

  **Not yet tested on hardware:** the port is built from the ProMicro nRF52840 support.

- **Changed: unlock keys with Up, then Down.** *(Companion)*

  Locked keys now open with Up, then Down, instead of a single Up. See [Display Guide](Companion_Display_Guide.md#home-page).

- **New: Auto Lock.** *(Companion)*

  **Auto Lock** in Settings → General locks the keys after 15 seconds without a key press. While the keys are locked, the screen turns off 3 seconds after a key press. See [Display Guide](Companion_Display_Guide.md#home-page).

- **Changed: Russian on-screen keyboard, и and й on OLED.** *(Companion)*

  On the Russian on-screen keyboard, `е` types at once instead of opening an `е` / `ё` choice. On OLED, `и` and `й` now have their upright shape instead of looking like `u` and `ŭ`.

- **Changed: OLED brightness.** *(Companion)*

  Settings → Display → **Brightness** on OLED gains a `1%` level.

See [CHANGELOG.md](CHANGELOG.md) for all earlier releases.

## Installation

### Web Flasher

Install from the browser at **[dt267.github.io/lpf-web-flasher](https://dt267.github.io/lpf-web-flasher/)**: pick the board, firmware and version, connect the board over USB, then press **Install**. Works in Chrome, Edge or Firefox 151+ on a computer, or Chrome on Android.

- **ESP32 boards:** **Full install** erases the flash and installs the merged image, for a first install or when coming from other firmware. **Update** keeps settings and contacts, and only works on a board already running this firmware.
- **nRF52 boards:** installs through the board's bootloader and keeps settings.
- **LoRa network:** optionally pick a preset or enter your own radio settings; they are applied right after the install.

The manual methods below still work.

### ESP32-S3 / ESP32-C3

> **Unified binary:** A single firmware file runs on both OLED and no-display hardware variants — no separate build required. The display is detected automatically at boot via I2C probe. The device name shown in the MeshCore app reflects the actual hardware detected (e.g. *Heltec V4.3 No Display* vs *Heltec V4.3 OLED*).

Two binary formats are provided for each firmware variant:

| File | Contents | Use case |
| :--- | :--- | :--- |
| `<name>.bin` | Application only | Update / OTA — preserves existing partitions |
| `<name>_merged.bin` | Bootloader + partition table + application | First-time install or full recovery |

> **Custom partition table on 4 MB boards — flash the merged image first.** Waveshare ESP32-S3-LR1121-XF, EBYTE EoRa-HUB and Heltec HT-CT62 use this firmware's own partition table:
>
> | Partition | Offset | Size |
> | :--- | :--- | :--- |
> | nvs | `0x9000` | 20 KB |
> | otadata | `0xE000` | 8 KB |
> | app0 (OTA slot 0) | `0x10000` | 1.6875 MB |
> | app1 (OTA slot 1) | `0x1C0000` | 1.6875 MB |
> | spiffs (settings, contacts) | `0x370000` | 512 KB |
> | coredump | `0x3F0000` | 64 KB |
>
> It differs from other firmware for these boards, so the first time you install this firmware — on a new board, or one coming from any other firmware — flash the `_merged.bin` image (Option 1). It writes the bootloader, this partition table and the application in one go. Option 2 and Wi-Fi OTA only work once this partition table is on the board.

**Option 1: Full flash (merged binary) — recommended for first-time install**

Flash the `_merged.bin` file starting at address `0x0`. This is self-contained and requires no prior MeshCore installation.
```
python -m esptool --chip esp32s3 write_flash 0x0 <name>_merged.bin
```
For Heltec HT-CT62 (ESP32-C3) use `--chip esp32c3` here and in Option 2. If esptool cannot connect, hold **BOOT** (GPIO9) while pressing **RESET** to enter download mode.

> **Note:** Full flash erases the NVS partition, which stores BLE pairing keys — you will need to re-pair BLE devices after flashing. Settings stored in the SPIFFS filesystem partition are beyond the merged binary range and are **not** affected.

**Option 2: Application update via esptool**

Flash the plain `<name>.bin` file at `0x10000`. The existing bootloader and partition table are preserved.
```
python -m esptool --chip esp32s3 write_flash 0x10000 <name>.bin
```

> **Repeater statistics:** before flashing a repeater over USB (Option 1 or 2), run `stats-save` on its Command Line and wait for `OK`, then flash without rebooting it in between. Flashing clears the repeater's RAM: without it, only the hourly summaries saved in flash come back, and the statistics since the last hourly save, the detail of the last 24 hours, the neighbours and the packet list are lost. Wi-Fi OTA does this by itself. See [Portal Guide](Portal_Guide.md#repeater-stats-tab).

**Option 3: Wi-Fi OTA** *(requires v1.14_0320 or later)*
Type `start ota` via TerminalCLI (Companion) or Command Line (Repeater / Room Server) → connect to `MeshCore-OTA` Wi-Fi → go to `192.168.4.1/update`. Upload the plain `<name>.bin` file only — the merged binary is **not** compatible with OTA.

### nRF52840

**Option 1: UF2 drag-and-drop**
Double-tap the Reset button → a USB drive appears → copy the `.uf2` file onto it. The device reboots automatically when done.
- **RAK4631:** drive is named `RAK4631`
- **Heltec T096:** drive is typically named `HT-n5262G`
- **ProMicro:** drive is typically named `NICENANO`. If the first line of `INFO_UF2.TXT` on the drive reads `UF2 Bootloader 0.6.0`, the Companion `.uf2` does not install: after the copy the LED keeps blinking fast and the board never reboots (Repeater and Room Server install fine). Update the bootloader first: copy `update-nice_nano_bootloader-0.11.0_nosd.uf2` from the [Adafruit nRF52 Bootloader releases](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases/tag/0.11.0) onto the drive, wait until the drive comes back with `0.11.0` in `INFO_UF2.TXT`, then copy the firmware again. The bootloader update erases the installed firmware.

**Option 2: BLE DFU** *(requires v1.14_0320 or later)*
Enter DFU mode, then use the **nRF Device Firmware Update** app (iOS/Android) to upload the `.zip` DFU package.

Ways to enter DFU mode:
- **RAK4631, RAK3401:** Type `start ota` via TerminalCLI (Companion) or Command Line (Repeater / Room Server)
- **Heltec T096:** Hold the user button while pressing Reset — or type `start ota` via TerminalCLI / Command Line — or on Companion: **Settings → Start OTA**


## Idle Battery Life Estimation (2000 mAh battery)

| Device | Idle Current (mA) | Estimated Idle Runtime (Hours) | Estimated Idle Runtime (Days) | Firmware |
| :--- | :--- | :---: | :---: | :---: |
| Heltec T096 Companion BLE, KCT8103L LNA off, SX1262 Boosted Gain off, RX Duty Cycle on | 3.68 | 462.0 | 19.25 | v1.18_1018 |
| Heltec T096 Repeater, KCT8103L LNA off, SX1262 Boosted Gain off, RX Duty Cycle on | 3.64 | 467.0 | 19.46 | v1.18_1018 |
| Heltec V4.3 Companion BLE, KCT8103L LNA off, SX1262 Boosted Gain off, RX Duty Cycle on | 11 | 154.5 | 6.4 | v1.18_1018 |
| Heltec V4.3 Companion BLE, KCT8103L LNA on, SX1262 Boosted Gain off, RX Duty Cycle on | 19.4 | 87.6 | 3.7 | v1.18_1018 |
| Heltec V4.3 Companion, BLE off, KCT8103L LNA off, SX1262 Boosted Gain off, RX Duty Cycle on | 4.48 | 379.5 | 15.81 | v1.18_1114 |
| Heltec V4.3 Repeater, KCT8103L LNA off, SX1262 Boosted Gain off, RX Duty Cycle on | 4.52 | 376.1 | 15.7 | v1.18_1018 |
| Heltec V4.3 Repeater, KCT8103L LNA on, SX1262 Boosted Gain off, RX Duty Cycle on | 12.78 | 133.0 | 5.5 | v1.18_1018 |
| Heltec V3 Companion BLE, SX1262 Boosted Gain off, RX Duty Cycle on | 6.15 | 276.4 | 11.52 | v1.18_1018 |
| Heltec V3 Companion, BLE off, SX1262 Boosted Gain off, RX Duty Cycle on | 3.83 | 443.9 | 18.49 | v1.18_1114 |
| Heltec V3 Repeater, SX1262 Boosted Gain off, RX Duty Cycle on | 3.82 | 445.0 | 18.54 | v1.18_1018 |
| RAK4631 Companion BLE, SX1262 Boosted Gain off, RX Duty Cycle on | 2.25 | 755.6 | 31.48 | v1.18_1018 |
| RAK4631 Repeater, SX1262 Boosted Gain off, RX Duty Cycle on | 2.21 | 769.2 | 32.05 | v1.18_1018 |
| ProMicro fakeTec Companion BLE, SX1262 Boosted Gain off, RX Duty Cycle on | 2.7 | 629.6 | 26.23 | v1.18_1018 |
| ProMicro fakeTec Repeater, SX1262 Boosted Gain off, RX Duty Cycle on | 2.64 | 643.9 | 26.83 | v1.18_1018 |
| DIY ESP32-C3 Super Mini + SX1262 Companion BLE, 32.768 kHz crystal, SX1262 Boosted Gain off, RX Duty Cycle on | 4.7 | 361.7 | 15.07 | v1.18_1018 |
| DIY ESP32-C3 Super Mini + SX1262 Repeater, 32.768 kHz crystal, SX1262 Boosted Gain off, RX Duty Cycle on | 3.33 | 510.5 | 21.27 | v1.18_1018 |

## RX Duty Cycle

RX duty cycle (`set rx.duty on`, or **RxDuty** on the Companion display) lets the receiver sleep between short listening windows. It runs only with some SF and bandwidth combinations. The table shows where it runs and the share of the time the receiver still listens, the figure `get rx.duty` shows (lower saves more):

| SF | BW 62.5 kHz | BW 125 kHz | BW 250 kHz | BW 500 kHz |
|---|---|---|---|---|
| SF5 | – | – | – | – |
| SF6 | 55% | – | – | – |
| SF7 | 47% | 55% | – | – |
| SF8 | 41% | 47% | 55% | – |
| SF9 | 72% | 77% | – | – |
| SF10 | 72% | 72% | 77% | – |
| SF11 | 72% | 72% | 72% | 77% |
| SF12 | 72% | 72% | 72% | 72% |

– = does not run, the receiver listens all the time.

---

## License

The files in this repository are licensed under the [MIT License](LICENSE).

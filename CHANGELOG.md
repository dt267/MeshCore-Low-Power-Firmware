# Changelog

### v1.19_1227

- **New device: ProMicro with an e-ink display.** *(Companion, Repeater, Room Server)*

  `ProMicro_*_eink*.uf2` images for a DIY ProMicro + SX1262 with a 2.13" or 2.9" SSD1680 e-ink display. The QIYUN QYEG0213BNS800 and QYEG0290BNS800 panels are recognised at start-up; any other panel is driven as the WeAct 2.13". The e-ink images have no GPS, and the companion no vibration motor: the display uses those pins. See [Hardware Wiring Guide](Hardware_Wiring_Guide.md#diy-promicro-nrf52840--sx1262).

- **New: `get display` and `set einkrefresh`.** *(Companion)*

  `get display` shows the display the node found at start-up; on the ProMicro e-ink it adds the panel's ID, to send along when a panel does not show right. `set einkrefresh 1|5|10|15|30|never` is the same setting as Settings → **Refresh Frequency** on e-ink boards. See [TerminalCLI Commands](Companion_TerminalCLI_Commands.md).

- **New: `get sensors`.** *(Companion, Repeater, Room Server)*

  Lists the GPS module, I2C sensors and RTC chip the node detected, e.g. `GPS, BME280, RV3028 (0x52)`. See [Repeater CLI Commands](Repeater_CLI_Commands.md) and [TerminalCLI Commands](Companion_TerminalCLI_Commands.md).

- **Changed: neighbours are seen without adverts.** *(Repeater)*

  A repeater now also marks a neighbour as heard, with its SNR, from the flood packets it relays. A repeater in range whose advert was never heard shows by the first bytes of its key: on the Stats tab with the names that match, e.g. `7B4F (Hilltop)`, and on the repeater's screen and in the `neighbors` reply as `7B4F`. The Neighbours screen of the MeshCore and MeshCore Open apps cannot read them yet. See [Portal Guide](Portal_Guide.md#repeater-stats-tab).

- **Changed: a wrong password is answered.** *(Companion, Repeater, Room Server)*

  A repeater or room server now tells the companion that the password was wrong. The companion's own screen shows `Login refused`, and MeshCore Open reports the failed login within a few seconds instead of trying 5 times for over a minute. Both the companion and the repeater or room server need this version.

- **Changed: BME680 without Bosch's BSEC library.** *(Companion, Repeater, Room Server — RAK4631, RAK3401)*

  Both boards now read the BME680 like the other boards: telemetry shows the gas resistance in ohms instead of the air quality index (IAQ), and no longer the accuracy of that index.

- **Changed: new GPS (NMEA) and LPS22HB drivers.** *(Companion, Repeater, Room Server)*

  Both are now written for this firmware and replace the MicroNMEA and Arduino_LPS22HB libraries. GPS sentences from BeiDou-only modules (`$BD...`) are read too, and the clock can no longer be set a day behind just after midnight UTC. An LPS22HB now shows temperatures below 0 °C correctly.

- **Changed: new driver for the INA219, INA226, INA260 and INA3221 voltage / current sensors.** *(Companion, Repeater, Room Server)*

  The node now finds these sensors at any I2C address they can be set to, up to 4 at once, and tells them apart. The SQ52201, an INA226 made by Silergy, works too. Before, each was looked for at one or two addresses only, and an INA226 or INA260 at `0x40` was read as an INA219, with wrong values.

- **Changed: several temperature, humidity or pressure sensors at once.** *(Companion, Repeater, Room Server)*

  Two BME680, BME280 or BMP280 at `0x76` and `0x77`, of the same type or mixed, now work together, and so do two LPS22HB at `0x5C` and `0x5D`. An SHT4x is also found at `0x45` and `0x46`, up to 3 at once. Each sensor has its own telemetry channel.

- **Fix: a companion could freeze while connected over BLE.** *(Companion — ESP32-S3 boards)*

  Saving to flash in the first minute after the app connected, most often with a long contact list, could stop BLE and then freeze the node until a reset.

- **Fix: the app could lose the BLE connection again right after reconnecting.** *(Companion — ESP32 boards)*

  This happened most often when the link had dropped while the app was loading the contact list, and could repeat several times in a row.

- **Fix: the USB port could stop working after a reset.** *(Companion, Repeater, Room Server — ESP32-S3 boards with native USB)*

  The node kept running, but its USB port neither sent nor received until the next reset or until the cable was plugged in again. In the Web Flasher this showed as `No reply from the device` after an install.

- **Fix: the UDP bridge lost packets.** *(Repeater — ESP32)*

  Each packet now goes directly to every bridged repeater, up to 8 of them, so WiFi resends what gets lost. Since v1.19_1206 it went out once as a broadcast, and some packets never arrived. Update every bridged repeater: an older one still sends broadcasts.

- **Fix: no neighbours from nRF52 monitored nodes.** *(Repeater — Center on ESP32)*

  An nRF52 repeater now saves the SNR of its neighbours every hour, so the Center shows them. Update the Center before its monitored nodes: an older Center cannot read the statistics of a v1.19_1227 node.

- **Fix: logins wore out the flash.** *(Repeater, Room Server)*

  The list of admins, and on a room server that of all users, is now saved only when it has changed. Until now it was written again after every login with the admin password, and on a room server after every guest login as well. This matters most on an nRF52 board that a monitoring tool logs in to often.

- **Fix: a room server forgot its users after a restart.** *(Room Server)*

  Users now keep posting and getting posts after a reboot, an update or a power cut, without logging in again. This includes users added with `setperm`, and boards without an RTC. Until now only admins were remembered, and they too got no new posts until they sent something.

- **Fix: damaged copies of a packet spread through the mesh.** *(Companion, Repeater)*

  A node that repeats now passes on only one of two copies that differ in nothing but their last two bytes. LoRa's error check hardly covers these bytes, so a copy damaged there was repeated everywhere as a packet of its own.

- **Fix: a channel's hop limit did not hold with 1-byte path hashes.** *(Companion, Repeater)*

  Messages on a channel with `ch.hops` now stop at the limit. Until now, with **PathHash** at `1 byte`, they started over once the path was full and went on through the mesh. The companion and the repeaters on the way need this version; with 2 or 3 bytes the limit holds on any repeater.

- **Fix: a message sent from the screen could show `Not delivered` although it had arrived.** *(Companion)*

  `Delivered!` now also shows when the confirmation comes after the last try, or after you have left the waiting screen.

- **Fix: a new channel took over the settings of a removed one.** *(Companion)*

  A channel added after removing another could start with the removed channel's Priority, hop limit and mute, and show its messages. It now starts with the defaults and no messages.

- **Fix: the node paused during a full refresh of the e-ink screen.** *(Companion, Repeater, Room Server — e-ink)*

  The periodic full refresh stopped everything else for up to about 4 seconds: ACKs went out late and a short button press was lost. The node now keeps working while the screen refreshes.

- **Fix: `set quick.channel` changed quick message 0 instead of the channel.** *(Companion)*

- **Fix: the TFT display of the Heltec T114 stayed off.** *(Companion, Repeater, Room Server)*

  The node did not detect the display at start-up and ran as a board without one.

- **Fix: the green LED of the Heltec T114 stayed on from start-up until the first transmission.** *(Companion, Repeater, Room Server)*

- **Fix: an RV3028 RTC (e.g. RAK12002) lost the time on a power cut.** *(Companion, Repeater, Room Server)*

- **From MeshCore's dev branch.**

  Changes merged into the `dev` branch of MeshCore after v1.19.0. *Rewritten*: this firmware has its own code for it.

  - Rewritten: the duty cycle limit is now kept exactly. A limit of 10% could let through up to 13.6% ([#3990](https://github.com/meshcore-dev/MeshCore/pull/3990)). *(Companion, Repeater, Room Server)*
  - Rewritten: a packet with 1-byte path hashes stops when its path is full, instead of starting over ([#3871](https://github.com/meshcore-dev/MeshCore/pull/3871)). *(Companion, Repeater)*
  - Rewritten: an app that sends many commands at once gets all the replies ([#4131](https://github.com/meshcore-dev/MeshCore/pull/4131)). *(Companion)*
  - Rewritten: pairing over BLE while contacts are being saved can no longer damage the saved data ([#3503](https://github.com/meshcore-dev/MeshCore/pull/3503)). *(Companion — nRF52)*
  - Rewritten: the watchdog also restarts a node that hangs while the CPU sleeps ([#4049](https://github.com/meshcore-dev/MeshCore/pull/4049)). *(Companion, Repeater, Room Server — nRF52)*

### v1.19_1213

- **New: Web Flasher.** *(Companion, Repeater, Room Server)*

  Install the firmware from the browser at [dt267.github.io/lpf-web-flasher](https://dt267.github.io/lpf-web-flasher/): pick the board, firmware and version, connect the board over USB, then press **Install**. It can also set the LoRa network right after the install. See [Web Flasher](README.md#web-flasher).

- **New device: Heltec Mesh Node T114.** *(Companion, Repeater, Room Server)*

  `Heltec_t114_*.uf2` images for the T114 V2.0 and V2.1, with or without the 1.14" TFT display. Flash like the other nRF52 boards (see [Installation](README.md#installation)).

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

  `LilyGo_T-Echo_*.uf2` images for the T-Echo with its 1.54" e-ink display. On the Companion, a touch on the touch pad turns the front light on or off, and Settings → Display → **Brightness** sets how bright it is. Flash like the other nRF52 boards (see [Installation](README.md#installation)).

  **Not yet tested on hardware:** the port is built from the other devices this firmware supports.

- **New device: Seeed Wio Tracker L1 E-Ink.** *(Companion, Repeater, Room Server)*

  `WioTrackerL1Eink_*.uf2` images for the L1 with the 2.13" e-ink display. The joystick, Menu button and Grove port work as on the L1. Flash like the other nRF52 boards (see [Installation](README.md#installation)).

  **Not yet tested on hardware:** the port is built from the other devices this firmware supports.

- **New device: ProMicro nRF52840 + ProMicro XD6500SHT board.** *(Companion, Repeater, Room Server)*

  `ProMicro_XD6500SxT_*.uf2` images for the ProMicro nRF52840 + ProMicro XD6500SHT board. Flash like the other nRF52 boards (see [Installation](README.md#installation)).

  **Not yet tested on hardware:** the port is built from the ProMicro nRF52840 support.

- **Changed: unlock keys with Up, then Down.** *(Companion)*

  Locked keys now open with Up, then Down, instead of a single Up. See [Display Guide](Companion_Display_Guide.md#home-page).

- **New: Auto Lock.** *(Companion)*

  **Auto Lock** in Settings → General locks the keys after 15 seconds without a key press. While the keys are locked, the screen turns off 3 seconds after a key press. See [Display Guide](Companion_Display_Guide.md#home-page).

- **Changed: Russian on-screen keyboard, и and й on OLED.** *(Companion)*

  On the Russian on-screen keyboard, `е` types at once instead of opening an `е` / `ё` choice. On OLED, `и` and `й` now have their upright shape instead of looking like `u` and `ŭ`.

- **Changed: OLED brightness.** *(Companion)*

  Settings → Display → **Brightness** on OLED gains a `1%` level.

### v1.18_1121

- **New device: RAK3401 with the RAK13302 1 W LoRa module.** *(Companion, Repeater, Room Server)*

  `RAK_3401_*.uf2` images for the RAK3401 WisBlock Core with the RAK13302 in the IO slot; a RAK4631 with a RAK13302 runs them too. Flash like the other nRF52 boards (see [Installation](README.md#installation)).

  **Not yet tested on hardware:** the port is built from the RAK4631 support.

- **Changed: RAK4631 user button on AIN1 only.** *(Companion)*

  The user button is AIN1 (P0.31) to GND, header J11 pin 1 on the RAK19007. A button on IO5 (P0.09) no longer works. See [wiring](Hardware_Wiring_Guide.md#optional-oled-display).

- **Changed: three lines of a message on OLED with the large font.** *(Companion)*

  The OLED `Large` message font goes from 13 px to 12 px, so a message shows three lines instead of two.

- **New: Brightness on OLED.** *(Companion)*

  Settings → Display → **Brightness** now works on OLED screens too: `100%`, `75%`, `50%`, `25%`.

- **New: Lock keys.** *(Companion)*

  With the joystick on or a CardKB attached, **Lock keys** at the top of the Home menu locks the keys, and a lock icon shows in the header. Any key then shows `Press Up to unlock`. See [Display Guide](Companion_Display_Guide.md#home-page).

- **New: Mute a contact, room server or channel.** *(Companion)*

  **Mute** in the contact or channel menu, or in the popup while reading a message, silences that conversation: its new messages make no sound or vibration, show no alert and do not turn the screen on. They are still kept and show as unread. **Unmute** turns it back on. See [Display Guide](Companion_Display_Guide.md#new-message-alert).

- **New: display on Vision Master E213 V1.0 and Wireless Paper V1.1.** *(Companion, Repeater, Room Server)*

  These units have an older e-ink panel, and the firmware ran on them without the display. It now detects the panel at boot and drives it.

### v1.18_1114

> **Important fix, update recommended for ESP32 boards on v1.18_1018, v1.18_1025, v1.18_1031 or v1.18_1107:** *(Companion, Repeater, Room Server)* after OTA or a connection mode change, the node could keep drawing high current until the RESET button was pressed. The WiFi / Bluetooth radio is now shut down properly when the node restarts. In those versions, a restart while WiFi or Bluetooth was on, such as the end of OTA, `reboot` during OTA, or a companion's switch from WiFi or BLE to USB, left the radio powered: a Heltec V4 repeater drew about 32 mA instead of 4.4 mA until the RESET button was pressed or the power removed. Updating over OTA from these versions clears it, no RESET needed.

- **New device: Seeed Wio Tracker L1, L1 Pro and L1 Lite.** *(Companion, Repeater, Room Server)*

  One set of `WioTrackerL1_*.uf2` images serves all three: the L1 and L1 Pro with their 1.3" OLED, and the L1 Lite, which has no display and runs without one. The joystick is built in and always on, with the Menu button as Back, and the Grove port takes I2C sensors or a CardKB. Flash like the other nRF52 boards (see [Installation](README.md#installation)).

  **Not yet tested on hardware:** the port is built from the other devices this firmware supports.

- **New: 5-way joystick on Heltec V4, E213, E290 and Waveshare LR1121.** *(Companion)*

  The joystick and on-screen keyboard now work on these boards too. On the E213 and E290, the second button is Back while the joystick is on. See [wiring](Hardware_Wiring_Guide.md#5-way-joystick).

- **New: send emoji from the node.** *(Companion)*

  Turn on **Emoji** in Settings → Input Languages. In the message editor, Tab with the CardKB, or the `EMO` key on the on-screen keyboard, shows a grid of emoji: the top row types at once, the other keys open a row of similar ones. See [Display Guide](Companion_Display_Guide.md#on-screen-keyboard).

- **New: favourites on the Location Radar.** *(Companion)*

  **Source** → **Faves** shows only your favourite contacts, to keep an eye on a group. The top left shows how long ago the selected contact's position was received. See [Display Guide](Companion_Display_Guide.md#location-radar-screen).

- **New: direct messages from the node are retried.** *(Companion)*

  A direct message sent from the display is tried up to 5 times, the last time by flood, as the app does. The screen shows each try and whether it goes direct or by flood, e.g. `Retry 2/5 direct...`.

- **New: OTA over your own WiFi network.** *(Companion, Repeater, Room Server — ESP32 boards)*

  `start ota sta`, or **Start OTA STA** in the companion's Settings, runs the update on the WiFi network set with `wifi.ssid` / `wifi.pwd` instead of the `MeshCore-OTA` hotspot. The repeater's reply, or the companion's screen, gives the address to open. Both OTA modes also answer at a `.local` name: `meshcore.local` on the hotspot, `meshcore-xxxx.local` on your own network. On the companion, any button press leaves OTA. `wifi scan` lists the networks a repeater or room server hears. See [Repeater CLI](Repeater_CLI_Commands.md) and [Display Guide](Companion_Display_Guide.md).

- **Improved: lower idle current with BLE off.** *(Companion — ESP32 boards)*

  Turning **BLE** off in Settings now shuts Bluetooth down completely, so a node used on its own without the app lasts longer on battery. Idle current with BLE off, SX1262 Boosted Gain off and RX Duty Cycle on, previous release → this release: Heltec V4.3 8.06 mA → 4.48 mA, Heltec V3 4.06 mA → 3.83 mA.

- **New: page icons in the header.** *(Companion)*

  Each page shows its icon at the top left instead of its name, leaving more room in the header for status icons. A new icon shows when Bluetooth is off. See [Display Guide](Companion_Display_Guide.md#home-screen-pages).

- **New: set the time zone, date and time on the node.** *(Companion)*

  Settings → General has **Timezone**, **Date** and **Time**, so the clock can be set without the app or GPS. Pick the time zone first, then enter the local date and time. See [Display Guide](Companion_Display_Guide.md#date-and-time-screen).

### v1.18_1107

- **New: 5-way joystick and on-screen keyboard on ProMicro, Heltec V3, WSL3, T096 and EoRa-HUB.** *(Companion)*

  A joystick moves through the screens directly, and without a CardKB an on-screen keyboard types messages in every input language, with accented letters right on the screen. Turn it on with **Joystick** in Settings → General. See [Display Guide](Companion_Display_Guide.md#5-way-joystick) and [wiring](Hardware_Wiring_Guide.md#5-way-joystick).

- **New: path hash size and default region on the node.** *(Companion)*

  Settings → Radio has **PathHash** (`1 byte` → `2 bytes` → `3 bytes`) and **Region**; long press on the Radio page now opens the same list as Settings → Radio, Repeat included. Region opens a list: **None**, **Discover**, which asks the repeaters in direct range for their regions as the app's "Fetch regions from repeaters" does, and with the CardKB **Type name...**. See [Display Guide](Companion_Display_Guide.md#region-screen).

- **New: Location Radar.** *(Companion)*

  **Location Radar** at the top of the saved locations list shows your saved locations and contacts around you, so you can see where a contact is next to places you know. Long press picks the zoom, the source or **Trace**. Saved locations are now numbered from 0, as in `set loc.<N>`. See [Display Guide](Companion_Display_Guide.md#location-radar-screen).

- **Fix: compass mounted upside down.** *(Companion)*

  A compass module mounted upside down now gives the right heading: calibration detects it, so turn the device clockwise while calibrating, and calibrate once more after updating. Before, east and west were swapped and the GPS Trace arrow pointed the wrong way.

- **New: one `help` for every node.** *(Companion, Repeater, Room Server)*

  Companion, repeater and room server now share the same `help`, also over the companion's Remote CLI (**TerminalCLI** in a person's menu). `help` lists the sections, `help <section>` shows one, e.g. `help gps`, and `help <word>` finds commands by word, e.g. `help wifi`; this replaces `help all`. See [Companion TerminalCLI Commands](Companion_TerminalCLI_Commands.md).

- **New: Reply names the author.** *(Companion)*

  **Reply** on someone else's message in a channel or room now mentions its author, as the apps do, and messages show mentions as `@name`. With the CardKB the mention is already typed in and you can edit it; with presets the title shows `@name`.

- **New: emoji in messages and names.** *(Companion)*

  Emoji from the app now show on TFT and e-ink displays and with the OLED large font. With the OLED normal font the common ones show as text, e.g. 😜 as `;P`.

- **Fix: overlapping text in messages with a line break.** *(Companion)*

  A line break in a message now starts a new line on TFT and e-ink displays and with the OLED large font. Before, the text after it was drawn over by the next line on TFT and e-ink, and ran into the previous sentence on OLED.

### v1.18_1031

- **New: most of what the app sets can now be done on the node.** *(Companion)*

  - **Contacts:** favourites, **Remove contact**, **Reset path**, **Share contact**, and a person's **Permissions** (Telemetry, Location, Environment, Remote CLI). See [Display Guide](Companion_Display_Guide.md#contact-action-screen).
  - **Channels:** **+ Add channel** at the end of the conversation list (Public, and with the CardKB hashtag and private channels), **Share** and **Invite** in a channel's menu, **Join channel** on a received invite and **Join #sos** on a message naming a hashtag channel. See [Display Guide](Companion_Display_Guide.md#channels).
  - **Settings:** now in groups, with **Auto-add** and the telemetry settings added. Changes are saved when you leave Settings. See [Display Guide](Companion_Display_Guide.md#settings-page).
  - **TerminalCLI:** commands for the rest (auto-add, telemetry, position, flood scope, radio tuning, `erase`), and **TerminalCLI** in a person's menu for a node that allows you Remote CLI. See [Companion TerminalCLI Commands](Companion_TerminalCLI_Commands.md).

- **New: warning before messages or contacts run out of room.** *(Companion)*

  The node warns once when 20 places are left, counting places an older entry can give up, and alerts each message or contact lost once it is full.

- **New: radio presets on the node.** *(Companion)*

  Settings → Radio → **Preset** lists the region presets of the MeshCore app, then up to five of your own saved with `set radio.custom.<N>`; the header shows the selected one's frequency, bandwidth, SF and CR, and long press uses it. TX power stays as it is; Settings → Radio → **TX Power** picks it from a list in 3 dB steps. The config portal has the same **Preset** list in its Radio section and a **Custom Radio Presets** section for C1 to C5, which are included in backup/restore. See [Display Guide](Companion_Display_Guide.md#radio-preset-screen).

- **Changed: the Radio page shows the link instead of the settings.** *(Companion)*

  One row for the preset and TX power, then noise floor, RSSI / SNR of the last packet, packets received / sent, airtime and receive errors. Long press opens Preset, TX Power, RxGain and RxDuty. See [Display Guide](Companion_Display_Guide.md#radio-page).

- **New: GPS interval and mode on the node.** *(Companion)*

  Long press on the GPS page opens **GPS** on/off, **Interval** (`Always`, `30s` up to `1h`) and **Mode** (which satellite systems are used). Mode is shown only when the GPS takes it: the built-in GPS of boards such as Heltec V4 and T096, or an ATGM336H on the GPS header. See [Display Guide](Companion_Display_Guide.md#gps-page-optional).

- **Changed: the HT-CT62 keeps up to 250 contacts (was 350).** *(Companion, HT-CT62)*

  This leaves enough memory for Bluetooth. If your node has more than 250 contacts, remove the ones you don't need before updating. Otherwise, on the first start the node keeps your favourites, then the most recently heard contacts, and removes the rest together with their messages. Restoring a backup with more than 250 contacts does the same.

- **New: LoRa radio off.** *(Companion)*

  Settings → **LoRa Radio** or `radio off`; an icon in the Home header shows it, and a restart turns the radio back on.

- **New: repeater and room server tools.** *(Companion)*

  A repeater's menu has **Ping (zero hop)** and **Trace path**, a repeater's or room server's menu **Request status**. A login with no reply over the stored path is retried once by flood. See [Display Guide](Companion_Display_Guide.md#path-trace-screen).

- **New: sensor contacts.** *(Companion)*

  Sensors appear in the contact list with a pulse trace icon; their menu has **Request telemetry** and, with the CardKB, **TerminalCLI**. A sensor answers telemetry only after you have logged in to it once with its admin password.

- **New: Refresh Frequency for e-ink screens.** *(Companion, e-ink)*

  Settings → Display → **Refresh Frequency** sets after how many screen changes a full refresh cleans the screen, done once you stop pressing keys: `1`, `5`, `10` (default), `15` or `30`. Leaving Settings no longer does a full refresh of its own; opening the CardKB message composer does one. Switching pages is also faster.

- **Fix: text on e-ink screens faded.** *(Companion, Repeater, Room Server — E213, E290, Wireless Paper)*

  Text that stays on screen, such as the header and battery icon, no longer turns faint after a while, and new text is no longer darker than the rest.

- **New: type messages in other languages with the CardKB.** *(Companion)*

  Settings → **Input Languages** adds Belarusian, Kazakh, Russian, Ukrainian, US-International (accented letters for French, German, Spanish and other Latin-script languages) and Vietnamese (Telex) to English. In the message editor, Tab switches between them. On an OLED, set **Message Font** to `Large` to see accents and non-Latin letters. See [Display Guide](Companion_Display_Guide.md#typing-in-other-languages).

- **New: Delete all messages.** *(Companion)*

  The Home menu has **Delete all messages**: it deletes every message on the node, in RAM and in flash. Contacts, channels and settings are kept. See [Display Guide](Companion_Display_Guide.md#home-page).

- **Fix: the app got no reply to CLI commands once the node's message store was full.** *(Companion)*

  When the node held as many messages as it can keep, replies to TerminalCLI commands from the app, and to commands sent from the app to a repeater or room server, never reached the app.

### v1.18_1025

- **New: conversations read like a chat.** *(Companion)*

  A conversation shows its messages like a chat, oldest at the top: received ones on the left with the sender's name, yours on the right. See [Display Guide](Companion_Display_Guide.md#level-1--group-detail).

- **Changed: a new message raises an alert instead of opening on its own.** *(Companion)*

  An alert shows where new messages are, e.g. `New messages from: Alien, Public`: single click opens the conversation list, double click closes it. The list and the Chats page show unread messages as `*2`. See [Display Guide](Companion_Display_Guide.md#new-message-alert).

- **Changed: stored messages are kept through power off and low battery; Message Persist is removed.** *(Companion)*

  Messages are now kept through **Power off**, the low-battery sleep and an OTA update. This replaces **Message Persist** (the setting and `msg.persist` are removed). On ESP32 boards, a power cut or the RESET button still deletes them, unless you used **Save messages** in the Home menu before. See [Display Guide](Companion_Display_Guide.md#chats-page).

- **New: run TerminalCLI commands on the node with the CardKB keyboard.** *(Companion)*

  With a CardKB attached, the Home menu (long press on the Home page) has **TerminalCLI**: type a command, press Enter, and the reply appears under it. Settings such as `set ch.hops`, `set ch.msgs` or `set tx` can be changed without the app. See [TerminalCLI Commands](Companion_TerminalCLI_Commands.md).

- **New: run commands on a repeater or room server from the node with the CardKB keyboard.** *(Companion)*

  With a CardKB attached, the menu of a repeater or room server has **TerminalCLI**: enter its admin password, then type commands. See [Display Guide](Companion_Display_Guide.md#terminalcli-on-a-repeater-or-room-server) and [Repeater CLI Commands](Repeater_CLI_Commands.md).

- **New: repeaters in the contact list, Trace position, every telemetry reading.** *(Companion)*

  Repeaters now appear in the contact list, marked with a repeater icon. Contacts and DM conversations are marked with a person icon. **Trace position** in a contact's menu shows where the contact is, when it shares its position. **Request telemetry** works on repeaters too and now shows every reading (`VBAT`, `#2`, `#3`...), not only battery and GPS. See [Display Guide](Companion_Display_Guide.md#contact-action-screen).

- **New: compass on the Sensors page.** *(Companion)*

  An HMC5883L compass (tested with GY-271 and GY-273 modules; QMC5883L support is not yet tested on hardware) on the I2C sensor pins shows on the Sensors page as a dial with the heading. Calibrate it in Settings → **Compass Calib.**: hold the device level and turn it slowly through a full circle. The heading is also sent in telemetry, and on the GPS Trace screen an arrow points to the target. See [Display Guide](Companion_Display_Guide.md#compass-calibration) and, for wiring, [Hardware Wiring Guide](Hardware_Wiring_Guide.md#i2c-sensors-and-cardkb).

- **New: startup alert listing what was found.** *(Companion)*

  At startup a **Detected:** alert lists the GPS and the I2C sensors found.

- **Changed: time zones with half-hour and 45-minute offsets.** *(Companion)*

  `set tz.offset` now takes minutes too, e.g. `set tz.offset 5:30` for UTC+5:30 or `set tz.offset 5:45` for UTC+5:45; `set tz.offset 7` works as before. The web portal's timezone field takes the same format. See [TerminalCLI Commands](Companion_TerminalCLI_Commands.md).

- **New: 128×128 SH1107 OLED detected at boot.** *(Companion, Repeater, Room Server — V3, WSL3, V4, RAK4631, ProMicro, HT-CT62, XIAO S3, Waveshare LR1121)*

  Besides the 0.96" SSD1306 and the 1.3" SH1106 (128×64), a 128×128 SH1107 OLED (1.12" or 1.5") at I2C address 0x3C now works too. The firmware tells the three controllers apart at boot, so there is no setting to choose.

  The Heltec V3 and V4, which until now worked only with their own 0.96" SSD1306, can use any of the three. Boards without a display can take an external module on the same OLED bus (SDA **GPIO17**, SCL **GPIO18**), plus 3.3 V and GND:
  - **WSL3:** header JP3, pin 12 (GPIO17) and pin 9 (GPIO18).
  - **V4 bought without a display:** header P5.

### v1.18_1018

- **New: messages stay on the node after the app syncs them, and the messages you send are shown too.** *(Companion)*

  Syncing with an app no longer clears the node's messages. Everything received stays on the node, together with everything you send from the app, the CardKB editor or Quick Send, so each conversation reads in full on the display and a second app can still get it. The node keeps up to 256 messages (128 on the HT-CT62); when it is full, the oldest go first, following each channel's priority (`none` / `low` / `normal` / `high`). The messages live in RAM. They survive a restart with the `reboot` command, from the app, from **Reboot** in the Home menu, after changing the connection mode and after a firmware update over the air, unless the new version changes how messages are stored. Everything else clears them: **Power off**, the low-battery deep sleep, removing power, and the RESET button on ESP32 boards. In all these cases **Message Persist** still keeps the ones no app has received yet.

- **New: every app on every paired device gets every message over Bluetooth.** *(Companion)*

  Until now the first app to sync took the messages off the node, so a second phone, a PC or another app on the same phone never got them. Over a paired Bluetooth connection the node now remembers, for each device and each app, which messages it has already sent there (up to 10), so each of them receives everything it has not had yet. USB and WiFi connections share one record. A device the node does not recognise, after pairing it again or when it is not among the last 10 seen, receives every stored message on its first connection.

- **New: CHATS page.** *(Companion)*

  The second Home page lists the most recent conversations, each with its number of messages and the age of its newest one. Long press opens the full conversation list, whose header shows how full the store is (e.g. `12/256`). Long press on the Home page now opens the Home menu instead of the messages. See [Display Guide](Companion_Display_Guide.md#chats-page).

- **New: Home menu: Sync to app, Reboot, Shutdown.** *(Companion)*

  Long press on the Home page opens a menu with **Sync to app** selected:

  - **Sync to app** (manual sync): while an app is connected, sends every received message stored on the node to that app again: for example after reinstalling the app, or to a second app over USB or WiFi.
  - **Reboot**: restarts the node.
  - **Shutdown**: powers the node off without going through Settings.

  See [Display Guide](Companion_Display_Guide.md#home-page).

- **New: set a channel's priority on the display.** *(Companion)*

  The popup on a channel message has **Priority**, which opens the four priorities (`none` / `low` / `normal` / `high`), the same setting as `set ch.msgs`. A channel set to `none` is marked `blocked` in the conversation list; once its last message is gone it stays listed at the end, where long press opens its priority. Choosing `low` now trims the channel's older messages at once, from the display or the Command Line. See [Display Guide](Companion_Display_Guide.md#channel-priority).

- **New: contact lists show when each contact was last heard, and a contact's menu opens its messages.** *(Companion)*

  The Contacts page and the contact list show the time since each contact was last heard (`2m`, `5h`, `3d`) at the right of its name. When there are messages with a contact or room server, its action menu starts with **Chat (n)**, which opens the conversation at the newest message; paging past either end goes back to the menu. See [Display Guide](Companion_Display_Guide.md#contacts-page).

- **Change: AEIC images no longer appear on the node's display.** *(Companion)*

  The node cannot decode these images, so it no longer shows a `<AEIC image>` line for them. While an app is connected an image passes through as before: MeshCore Open Advanced receives the image, other apps one `<AEIC image>` line per image. An image received with no app connected is not kept.

- **New: Dark / Light theme and your own display colors on color TFT displays.** *(Companion, Heltec T096)*

  **Settings → Theme**, or `set theme dark|light` from the TerminalCLI channel, switches between the default dark background and a white background with dark text. The choice is saved. Colors now follow the regions of the screen: the header row, the navigation marks (page dots, scroll arrows, selection), the bottom status line, the big clock, the readings on the data pages and the Low Battery screen. Each of them, the remaining text and the background can be set from the TerminalCLI channel with `set color.<region> <rrggbb>`; the screen redraws at once and the colors are saved. Dark and Light keep their own colors, and `set color.reset` brings back the defaults. See [TerminalCLI Commands](Companion_TerminalCLI_Commands.md).

- **New: the GPS page shows which GPS chip is fitted.** *(Companion)*

  With GPS off, the bottom line of the GPS page shows the chip ID the module reports at startup, such as `AT6558R-5N-32-1C580901` (L76K), `UC6580I-00` (T096) or `AT6668-6N-74-00000A30` (ATGM336H-6N), so you can tell which module is plugged into the GPS header. A module that does not report one shows `chip unknown`. See [Display Guide](Companion_Display_Guide.md#gps-page-optional).

- **New: WiFi mode can now be set up from the official app's WiFi Settings screen, and the home screen shows the node's network name (`meshcore-xxxx.local`) with the IP.** *(Companion, ESP32 boards)*

### v1.17_1011

- **New: compressed messages from Meshcore Open and MeshCore Open Advanced (MCOa) are now readable on the node's display and in the official app.** *(Companion)*

  These apps can send text in compressed formats the official app cannot read: SMAZ (`s:...`) and MCOtxt (`mct:...`) showed up as strings of random characters, and MCOtxt sent in MCOa's binary mode did not show up at all. The node now recognises these formats by itself, with no setting: its display and every connected app except MCOa show the plain text. A message too long for one app frame arrives in the official app as several consecutive messages from the same sender. Formats the node cannot render are shown as one line with the sender's name: `<MCMP v3 message>`, `<MCOimg v4 image>`, or `<AEIC image>` once per image. MCOa still receives every message in its original form.

- **New device: ProMicro nRF52840 on a fakeTec board with a Heltec HT-RA62 or Ai-Thinker Ra-01SH, and DIY ProMicro + SX1262 boards.** *(Companion, Repeater, Room Server)*

  The ProMicro is a nice!nano-style nRF52840 board; the fakeTec is a carrier PCB that takes a ProMicro and an SX1262 radio module. Companion is the unified BLE / USB image, as on the RAK4631. Flash the `ProMicro_*.uf2` files like the other nRF52 boards (see [Installation](README.md#installation)). The same images run on a DIY ProMicro wired to an SX1262 module on the same pins (see Wiring): the module must switch its RF path with DIO2 and have the SX1262 DC-DC inductor fitted, as the HT-RA62 and Ra-01SH do, and be powered from the ProMicro's 3.3 V (VCC) pin, which the firmware switches off at power off.

  **Idle current:** the Companion with BLE on idles at **2.7 mA** with RX Duty Cycle on and SX1262 Boosted Gain off, about **26 days** on a 2000 mAh battery. The Repeater idles at **2.64 mA** under the same conditions, about **27 days**.

  **Wiring (fakeTec V4 silkscreen labels):**

  | | Pin |
  | :--- | :--- |
  | LoRa module | NSS **D15** (P1.13), SCK **D14** (P1.11), MOSI **D18** (P1.15), MISO **D19** (P0.02), RESET **D10** (P0.09), BUSY **D20** (P0.29), DIO1 **D16** (P0.10), RXEN **RXEN** pad (P0.17) |
  | I2C sensors, OLED | SDA **D8** (P1.04), SCL **D7** (P0.11) |
  | User button | **D6** (P1.00) to GND |
  | GPS | GPS TX → **D4** (P0.22), GPS RX ← **D3** (P0.20), GPS EN ← **D5** (P0.24), optional |
  | Battery divider | **D21** (P0.31), fakeTec R1/R2 |
  | Buzzer, optional (Companion) | fakeTec MOSFET switched by **D0** (P0.08) |
  | Vibration motor, optional (Companion) | fakeTec MOSFET switched by **D1** (P0.06) |

  **Optional OLED:** a 0.96" SSD1306 or 1.3" SH1106 OLED (128×64, I2C address 0x3C) on the I2C pins and the fakeTec 3.3 V pin. Works the same as the HT-CT62's optional OLED (see v1.17_1004).

  **GPS:** any NMEA module at 9600 or 115200 baud. The firmware finds the baud rate at boot, and also checks whether the module's enable pin is wired to D5. If it is, the module is switched off while GPS is off or sleeping between fixes; if it is not, the module stays powered.

  **Buzzer and vibration motor (Companion, optional):** a passive buzzer on the fakeTec MOSFET switched by D0, a vibration motor on the one switched by D1. The node beeps and vibrates when a message arrives while no app is connected, and when you send a message or an advert. The buzzer can be muted in Settings; the vibra has no off switch.

  **Battery:** battery reading and low-battery protection stay off until you `set adc.multiplier <ratio>` for your divider. Once it is set, the cutoff defaults to 3400 mV: the fakeTec's 3.3 V pin (radio, OLED, GPS) comes from an LDO fed by the battery, and 3400 mV leaves it headroom. `set bat.cfg` accepts a cutoff down to 2900 mV.

  **32.768 kHz crystal:** the firmware is built for a ProMicro, or equivalent nRF52840 hardware, with the 32.768 kHz crystal fitted on P0.00/P0.01, and runs the clock from that crystal, which keeps it accurate.

- **New: `help` command on the repeater and room server.** *(Repeater, Room Server)*

  Type `help` in the app's remote CLI or on the serial console to list the command sections: `name clock password radio repeat flood advert region bat sensor`, plus `neighbor` on a repeater, and `gps` and `bridge` on nodes that have them. `help <section>` shows that section, e.g. `help radio`, and `help <word>` finds the commands containing a word you remember, e.g. `help flood` or `help txdelay`. Long sections such as `help region` list only the command names; `help region put` shows that command's arguments. Only commands the node accepts are listed: GPS commands only when a GPS was found at boot, and serial-only commands such as `erase` and `get prv.key` only on the serial console.

- **New: type messages on the node with an M5Stack CardKB keyboard.** *(Companion)*

  Connect an M5Stack Unit CardKB v1.1 to the node's I2C sensor pins: SDA, SCL, 3.3 V and GND. The node looks for it while running, so it can be plugged in and unplugged at any time: keep it unplugged and connect it only when you want to type. The display shows "Keyboard ready" when it is found. While the keyboard is attached, **Reply** on a message and **Send message** on a contact open a text editor instead of the Quick Reply screen: type up to 151 characters, Enter sends, Esc leaves without sending, Left / Right move the cursor, Up / Down jump to the start / end, and Del deletes the character before the cursor. On the other screens, Down and Right move to the next item, Up to the previous one, Enter selects and Esc goes back; from any screen, Fn + 1 … 9 goes straight to that Home screen page, counted as the page dots show them (1 Home, 2 Quick Send, 3 Contacts,...). Without the keyboard the node works as before. Available on every supported device with a display except the Heltec Wireless Paper.

  **Low-power CardKB firmware (optional):** with its original firmware the CardKB adds about 5.6 mA to the node's current. With [`M5Stack_CardKB_v1.1_low_power.hex`](https://github.com/dt267/MeshCore-Low-Power-Firmware/releases/download/MeshCore-low-power-v1.17.dev_1011/M5Stack_CardKB_v1.1_low_power.hex), included in this release for the CardKB's ATmega8A, it draws about 0.32 mA at 3.3 V. The node works with either firmware. Keep the CardKB's fuses as shipped: low 0x84, high 0xD9. Differences from the original firmware: a key is sent when pressed rather than when released, up to 16 keys are buffered, and Shift, Sym and Fn work as on a computer keyboard: hold one while pressing other keys, or tap it on its own to lock it and tap it again to unlock. The LED lights while a modifier is locked.

- **New: uptime on the Battery page, and live radio stats in the Radio page's sub-level.** *(Companion)*

  The Battery view of the Sensors page shows how long the node has been running since its last restart, under the 14-day chart: `Uptime 5h 12m`, then `Uptime 3d 04h` from the first day on. Long press on the Radio page now also shows the last received packet's RSSI and SNR, and the number of packets the radio has received and sent since the last restart, below RxGain and RxDuty. See the [Display Guide](Companion_Display_Guide.md#radio-page).

### v1.17_1004

- **New device: Heltec HT-CT62 — ESP32-C3 + SX1262 module, and DIY ESP32-C3 + SX1262 boards.** *(Companion, Repeater, Room Server)*

  The first ESP32-C3 board. Companion is the unified BLE / USB / WiFi image; repeater includes the ESP-NOW bridge. The same images run on a DIY ESP32-C3 board wired to an SX1262 on the CT62 pins (see Wiring): the SX1262 module must switch its RF path with DIO2 and use a 1.8 V TCXO on DIO3, as the CT62 does, and NSS needs a 10k pull-up to 3.3 V (built into the CT62) to keep the radio asleep in deep sleep. There are two image sets; pick the one that matches how the board's USB port reaches the chip:

  - **`Heltec_ct62_*`** — USB goes through a USB-to-serial chip (CH340K / CP2102) on UART0, as on Heltec's HT-CT62 reference design.
  - **`Heltec_ct62_*_cdc`** — USB is wired straight to the ESP32-C3 (GPIO18/19), as on the reference design with R4/R10 fitted and no USB-to-serial chip.

  **Idle current:** a DIY ESP32-C3 Super Mini + SX1262 Companion with the 32.768 kHz crystal fitted and BLE on idles at **4.7 mA** with RX Duty Cycle on (`set rx.duty on`) and SX1262 Boosted Gain off, about **15 days** on a 2000 mAh battery. The Repeater idles at **3.33 mA** under the same conditions, about **21 days**.

  **Wiring:**

  | | `Heltec_ct62_*` | `Heltec_ct62_*_cdc` |
  | :--- | :--- | :--- |
  | USB | via USB-to-serial chip: its RXD ← **GPIO21** (U0TXD), its TXD → **GPIO20** (U0RXD) | D- → **GPIO18**, D+ → **GPIO19** |
  | I2C sensors, OLED | SDA **GPIO18**, SCL **GPIO19** | SDA **GPIO20**, SCL **GPIO21** |
  | SX1262 (DIY) | NSS **GPIO8**, SCK **GPIO10**, MOSI **GPIO7**, MISO **GPIO6**, RESET **GPIO5**, BUSY **GPIO4**, DIO1 **GPIO3** | same |
  | User button | **GPIO9** (BOOT) to GND | same |
  | Battery divider output | **GPIO2** | **GPIO2** |
  | 32.768 kHz crystal | **GPIO0** (XTAL_32K_P) / **GPIO1** (XTAL_32K_N), load capacitor from each pin to GND | same |

  The module and the reference design have no voltage divider on the battery pin (GPIO2), so battery reading and low-battery protection stay off until you wire a divider and `set adc.multiplier <ratio>`. No GPS: the C3 has no pins left for one.

  **Optional OLED:** a 128×64 I2C OLED at address 0x3C on the I2C pins and 3.3 V is detected at boot, so the same image runs with or without one. Both common modules work: the 0.96" SSD1306 and the 1.3" SH1106. The firmware tells the two controllers apart at boot, so there is no setting to choose. With the display, Companion shows the full display UI, and Repeater and Room Server show their status screen. The display is turned off before power-off and before low-battery deep sleep. Without a display, Companion's BLE PIN stays at 123456; with one, a new random PIN is shown on the display at every boot. A PIN set with `set pin` is used either way.

  The 32.768 kHz crystal is optional, but recommended: it keeps the RTC more accurate and lowers Companion's current over BLE.

  The firmware uses its own partition table, so flash the `_merged.bin` image the first time (see [Installation](README.md#installation)).

- **New: optional OLED display on XIAO ESP32S3 & Wio-SX1262 Kit.** *(Companion, Repeater, Room Server)*

  Wire a 0.96" SSD1306 or 1.3" SH1106 OLED (128×64, I2C address 0x3C) to SDA **GPIO5** (D4), SCL **GPIO6** (D5) and 3.3 V. Works the same as the HT-CT62's optional OLED (see above).

- **New: optional OLED display and battery reading on Waveshare ESP32-S3-LR1121-XF.** *(Companion, Repeater, Room Server)*

  **OLED:** wire a 0.96" SSD1306 or 1.3" SH1106 OLED (128×64, I2C address 0x3C) to header J5: SDA **IO8** (pin 11), SCL **IO9** (pin 12), GND (pin 13) and 3.3 V (pin 28). Works the same as the HT-CT62's optional OLED (see above); the BOOT button is the display's button.

  **Battery:** the module has no battery voltage divider of its own. Wire one from the battery to header J5: divider output to **IO1** (pin 2), divider ground to GND (pin 3), then `set adc.multiplier <ratio>`. Until it is set, battery reading and low-battery protection stay off.

- **Change: I2C sensor pins on EBYTE EoRa-HUB moved to header J5.** *(Companion, Repeater, Room Server)*

  Wire I2C sensors to SDA **GPIO6** (J5 pin 17), SCL **GPIO7** (J5 pin 18), GND (J5 pin 1) and 3.3 V (J5 pin 2 or 3). The pins given in v1.17_0913 (SDA GPIO18, SCL GPIO17) carry only the onboard OLED and are not brought out to any header.

- **New: `help <keyword>`, and long CLI replies now page on the official app's Command Line screen.** *(Companion)*

  `help` now lists the keywords to look up; `help <keyword>` lists the commands with a word starting with it, e.g. `help gps` or `help wifi`; `help all` gives the full list. The Command Line screen exists only in the official app 1.50 and later; it used to show only the first part of a long reply; it now shows one page at a time, ending with `mm: more` — type `mm` for the next page. The TerminalCLI channel still shows every page at once. See [Companion TerminalCLI Commands](Companion_TerminalCLI_Commands.md).

- **Fix: restoring a backup on the config portal did nothing.** *(Companion, Repeater, Room Server — ESP32 boards)*

  On Companion the page said "Import done", but after the reboot every setting was unchanged. The portal now also shows "Import failed" with the error code whenever an import fails.

- **Fix: merged images for Waveshare ESP32-S3-LR1121-XF and EBYTE EoRa-HUB were built for the wrong flash size.** *(Companion, Repeater, Room Server)*

- **Fix: "Failed to fetch device info" on the official iOS MeshCore app after pairing a node for the first time.** *(Companion — all ESP32 boards)*

  After the PIN was entered, the app could stop with `writeCharacteristic ... Timed out after 15s` and only connected after a disconnect and reconnect. It now connects straight away — as long as you type the PIN within 15 seconds, which is how long the app waits.

- **Fix: with RX Duty Cycle on, long messages were often lost.** *(All roles — SX1262 and LR1121 boards, RX Duty Cycle on)*

  Packets close to the maximum size are now received in full. Since v1.17_0906 they could be cut off mid-reception, so the message was lost or a DM needed several retries.

### v1.17_0920

- **New: configurable low-battery thresholds and pack voltage, with a Battery section on the config portal.** *(Companion, Repeater, Room Server)*

  - **`set bat.cfg <cutoff>,<max>` / `get bat.cfg`:** to support batteries other than Li-ion / LiPo. Note that the boards' on-board charger only handles those two chemistries; anything else must be charged externally, and running the board on another chemistry is at your own risk. With Li-ion / LiPo the cutoff default stays at the board's 3.4 V: that keeps about 10 % of the charge in reserve so the battery check keeps running during deep sleep. `set bat.cfg` allows lowering it to 2.9 V, leaving headroom for other battery chemistries whose safe discharge floor sits lower than Li-ion's. Apply the same rule to any other chemistry — set the cutoff where that pack still has a reserve below it — or the board will never wake up on its own. Values are in volts; `max` goes up to 5.5 V. `0` in either slot keeps the board default. The wake-up point is derived from the cutoff by the firmware.
  - **Battery section on the config portal:** every battery setting in one place — ADC multiplier, cutoff and max voltage — with the voltage and charge level as the node reads them right now. The settings are included in the portal's backup / restore file.
  - **Safety check on `adc.multiplier` and cutoff:** a value that would read below the current battery level (50 mV margin) is now refused instead of applied — previously it could trip an immediate low-battery deep sleep.

### v1.17_0914

- **Fix: Companion could crash on `start ota` and then stay in a boot loop.** *(Companion — ESP32 boards)*

  Affects v1.17_0913 companion builds; repeater and room server are not affected.

### v1.17_0913

> **Known issue, fixed in v1.17_0914:** Companion builds of this release can crash on `start ota` and then loop at boot until reset. Since OTA itself is what fails, a companion already on v1.17_0913 must be updated over USB.

- **New device: EBYTE EoRa-HUB-xxxTB — dual-band sub-GHz + 2.4 GHz.** *(Companion, Repeater, Room Server)*

  A second LR1121 board: an ESP32-S3 carrier for EBYTE's E80-xxxM2213S module with a 0.96" OLED, dual-band across the sub-GHz LoRa bands and 2.4 GHz, each band with its own TX power. Companion is the unified BLE / USB / WiFi image; repeater includes the ESP-NOW bridge. Tested on hardware on both bands.

  > **Wiring:** I2C sensors — SDA **GPIO18**, SCL **GPIO17**. GPS — module RX → **GPIO47**, module TX → **GPIO48**.

- **New: adjustable ESP-NOW bridge TX power.** *(Repeater — ESP-NOW bridge builds)*

  `set bridge.tx <dbm>` (2-20 dBm, rounded to the nearest hardware step) or the new "TX Power (dBm)" field on the config portal lowers the bridge's 2.4 GHz transmit power where two repeaters have signal to spare, to save current. Applies immediately, no reboot; kept in backup/restore. Default stays at the 20 dBm maximum.

- **New: the config portal checks a firmware file against the board before flashing it.** *(Companion, Repeater, Room Server — ESP32 boards)*

  A `.bin` built for another board still boots and drives that board's pins, which can damage it. **Flash Firmware** now refuses one before uploading. A file for a different node type, or with no board identity — anything built before this release — flashes only after ticking a confirmation.

- **New: `adc.multiplier` works on every board.** *(Companion, Repeater, Room Server)*

  `set adc.multiplier <ratio>` fine-tunes the battery voltage reading against a meter; `0` restores the board default. Previously Xiao S3 Wio only.

- **New: `help` lists every command the node accepts.** *(Companion — TerminalCLI)*

  Typing `help` in the TerminalCLI channel returns the full command list, grouped into sections.

- **Changed: `radio.rxgain` on Heltec V4.3 / T096 is now `off` / `int` / `ext`.** *(Companion, Repeater, Room Server)*

  `off` = KCT8103L LNA bypassed and SX1262 Rx power saving gain (lowest RX current). `int` = SX1262 Rx boosted gain only. `ext` = KCT8103L LNA only. Default is `off`. Same names on the display and the config portal. Other boards keep `off` / `on`. After upgrading, an old `on` comes up as `int`, an old `off` as `off`.

### v1.17_0906

- **New: LR1121 radio health telemetry, with automatic image recalibration.** *(Companion, Repeater, Room Server — LR1121 boards)*

  Supply voltage and die temperature are now surfaced as a "Radio" sensor channel — on the Companion Sensors screen and via **Request Telemetry**. The same reading also triggers an automatic image-rejection recalibration after a >10°C drift or a 10-20 MHz retune, per the datasheet — sub-GHz only, since the 2.4 GHz path doesn't support or need it.

- **Changed: a large frequency change on `set radio` or `tempradio` no longer needs a reboot.** *(Companion, Repeater, Room Server — boards whose radio supports it)*

  A move of 20 MHz or more — crossing sub-GHz bands, or between sub-GHz and 2.4 GHz — now applies on its own by re-initializing the radio in place. Previously this required a manual reboot.

- **Improved: RX Duty Cycle reliability.** *(All roles — SX1262 and LR1121 boards, RX Duty Cycle on)*

  General reliability work on the RX Duty Cycle path. Among it: the RSSI fast path from the hybrid channel-sensing feature (v1.15_0419) is no longer a fast path once RX Duty Cycle keeps the radio asleep most of the time, so it's skipped — with RX Duty Cycle on, `int.thresh > 0` now only activates CAD.

- **New: Node Discovery on the Recent page.** *(Companion — boards with a display)*

  Long pressing the Recent page (formerly "Recent Advert") now opens a two-item menu — **Send Zero Hop Advert** (the previous one-press action) and **Node Discovery**. Node Discovery probes for nearby repeaters and merges the answers into the same recently-heard list, showing SNR both ways instead of an age — your signal as the repeater heard it, then its signal as you heard it. A repeater that answers but isn't a saved contact shows its public key prefix instead of a name.

  The **Send Advert** item is removed from Settings — Recent is now the only place to send one.

- **Fix: `set radio`/`tempradio` now reject a bandwidth the radio chip can't actually use.** *(Companion, Repeater, Room Server — all boards)*

  A bandwidth outside the radio's actual supported steps, typed manually via CLI, used to be accepted instead of rejected. Now checked against the exact steps the radio chip supports.

### v1.17_0830

- **New device: Waveshare ESP32-S3-LR1121-XF — dual-band sub-GHz + 2.4 GHz.** *(Companion, Repeater, Room Server)*

  The first LR1121 board here, a dual-band radio running on both the sub-GHz LoRa bands and 2.4 GHz, each band with its own TX power setting. Companion is the unified BLE / USB / WiFi image; repeater includes the ESP-NOW bridge. Tested on hardware on both bands.

  > **Wiring:** I2C sensors — SDA **GPIO8**, SCL **GPIO9**. GPS — module RX → **GPIO43**, module TX → **GPIO44**.

- **New: `get`/`set radio` on the Companion TerminalCLI.** *(Companion — all platforms)*

  Reads and sets frequency, bandwidth, spreading factor and coding rate — the same commands the Repeater already has. See [Companion TerminalCLI Commands](Companion_TerminalCLI_Commands.md).

  A change to the spreading factor, bandwidth, coding rate or a small frequency shift applies right away. A frequency change of 20 MHz or more — moving between sub-GHz bands, or between sub-GHz and 2.4 GHz — replies `OK - applying shortly`, and the app's Settings screen behaves the same way. Neither needs a reboot.

- **Changed: Battery history is now 14 days, not 24 hours.** *(Companion — all platforms)*

  The Sensors screen's **Battery** bar chart (added in v1.16_0719) now shows one bar per day over the last 14 days instead of one bar per hour over the last 24. At these boards' actual idle power draw, battery barely moves hour to hour, so the daily trend is the more useful view.

- **Triple-click the button to go back.** *(Companion — single-button boards)*

  A triple-click now steps backward through the Quick Send, Settings and Radio sub-menus.

- **New: hold the button 5 seconds to force BLE mode.** *(Companion — boards with no display)*

  On a board with no display, switching the connection mode to WiFi or USB has no way back if that transport never comes up — the CLI that would switch it is only reachable over the same dead link. Holding the button for 5 seconds now reverts the node to BLE and reboots it.

- **Fix: RX duty cycle windows now computed for the SF and bandwidth in use.** *(All roles — SX1262 boards)*

  Previously they were hardcoded to SF8 / BW 62.5 kHz. If no valid window fits the current SF/BW, `set rx.duty on` reports the refusal and stays off instead of saving a broken state.

- **Fix: dropped the −120 dBm noise-floor clamp.** *(All roles)*

  Noise floor was pinned to a −120 dBm minimum; that clamp is removed.

- **Fix: Companion TerminalCLI.** *(Companion)*

  Typing `gps` on a board with GPS support but no module detected could crash and reboot the node; it now replies "Can't find GPS". A command sent with a trailing space, tab or newline — no longer falls through to "unknown cmd".

- **Fix: repeater bridge default.** *(Repeater)*

  The previous release shipped it defaulting to on by mistake. Fresh flashes and factory resets now default it to off; a node that already has it on keeps it.

### v1.17_0816

- **New: RX duty cycle.** *(All roles — SX1262 boards)*

  Receiving continuously is the largest part of a node's idle current. The SX1262 has a Listen mode (`SetRxDutyCycle`) that alternates a short receive window with sleep. A Heltec V3 repeater idles at **4.9 mA instead of 7.8 mA** — **14.5 days instead of 9.1** on a 2000 mAh battery. Other boards save a similar 2-3 mA off their [idle figure](README.md#idle-battery-life-estimation-2000-mah-battery).

  No packets lost, tested against continuous reception: weak signals below the noise floor, back-to-back packets, while the node is transmitting, and two transmitters colliding on a live network. Noise floor measurement and AGC auto-reset keep working with it on.

  Off by default. Turn on with `set rx.duty on`, in the **Radio** section of the config portal, or on a companion's display — from **Settings**, or by long pressing the **Radio** page for a sub-level holding **RxGain** and **RxDuty**. Included in backup/restore.

  > Only works at **SF5 to SF8**. `get rx.duty` tells you whether your node is running it.

- **New: per-channel message priority.** *(Companion — all platforms)*

  Received messages all share one unsynced offline message queue until the app syncs them, so a busy channel (bot pings, frequent status broadcasts) can crowd out messages from channels that actually matter. Each channel can now be capped to protect the others' space, or promoted to the same protected standing a direct message has always had — previously DM-only. Four levels:

  | Level | Behavior |
  |---|---|
  | `none` | Completely blocked — never delivered to the app, never shown on-screen, no notification of any kind |
  | `low` | Capped at 12 unsynced offline messages (5% of the 256-message queue on these boards) — enough to see recent activity without hogging space other channels need; oldest trimmed first once the channel exceeds it, never the message currently on screen |
  | `normal` (default) | Unchanged existing behavior |
  | `high` | Same standing as a direct message — never dropped to make room for anything else |

  Configure via the **Command Line** (`get/set ch.msgs <channel> <none|low|normal|high>`, `ch.msgs status`, `ch.msgs clear`) — available on every platform — or the **Companion Portal** (WiFi-capable boards), in the same **Channel Settings** table as the existing per-channel hop limit. Included in backup/restore.

- **New: delete messages on the device.** *(Companion — all platforms)*

  The popup on a message now has **Delete** for the message on screen, and **Delete all** for the whole conversation when you reached it through the message list; both confirm first. Until now the message list only emptied by syncing to the app, so a device used without a phone could not clear it at all. A deleted message is gone for good — an app connecting later will never receive it.

### v1.17_0809

- **ESP-NOW bridge, now power-optimised and built into the standard repeater firmware.** *(Repeater — all ESP32 boards)*

  Upstream MeshCore has an ESP-NOW bridge, which links two repeaters over WiFi radio so packets cross between separate LoRa segments with no wiring involved — for example joining a fast short-range network to a slow long-range one, or covering two physically separated areas. It was not power-optimised.

  Here a Heltec V4 repeater idles at about **13.5 mA** with the bridge running. It is part of the regular repeater firmware and turns on and off at runtime, so there is no separate binary to flash. Set the same channel and secret on both repeaters and they start exchanging packets — no pairing step, no link to establish.

  Configure via the **Command Line**:

  | Command | Effect |
  |---|---|
  | `set bridge.enabled on` / `off` | Enable/disable the bridge — takes effect immediately, no reboot |
  | `set bridge.channel <1-14>` | WiFi channel; must match on both repeaters |
  | `set bridge.secret <text>` | Shared secret; must match on both repeaters |
  | `set bridge.delay <ms>` | Delay before a bridged packet enters the mesh — set `0` unless the two segments overlap |

  Also available in the **Repeater Config Portal**, under an **ESP-NOW Bridge** section, and included in backup/restore.

  > With the bridge disabled (the default), this build behaves exactly like the standard repeater firmware — no extra power draw.

  > **A bridge joins exactly two repeaters.** They pair with each other on first contact and stay paired. If a third repeater runs on the same channel *and* the same secret, which of them ends up paired is decided by whichever is heard first, and the odd one out is ignored — so give every pair its own secret. Check with `get bridge.peer` on both: the peer one reports must be the self the other reports. If the repeater has its own display, it shows the same self > peer line on-screen.

- **Fix: repeat logins to a repeater could hang once a direct path was already known.** *(Repeater)*

  The reply to a repeat login was sent as an unscoped flood instead of back along the known path, so it got dropped on any network with `region denyf *` — reliably the case across a bridge. Now replies along the known path, like every other authenticated request.

### v1.16_0802

- **New: standby mode and GNSS mode selection for a confirmed ATGM336H-6N quick-link GPS module.** *(Companion, Repeater, Room Server — E213, V3, E290)*

  Both take effect only once the attached module is confirmed to be an **ATGM336H-6N** — detected from the module's own hardware-info reply (tested via M5Stack's Unit GPS v1.1); other modules are left alone.

  - **Standby mode:** the quick-link GPS module is externally, continuously powered — the board has no wire to cut its power directly. Turning GPS off (or between fixes, while duty-cycling) now sends the module into its own low-power standby mode instead of leaving it running at full power the whole time.
  - **GNSS mode selection:** the same `GNSS Mode` setting already available on V4 and T096 (CLI `get/set gps.mode`, Companion Portal dropdown, shown read-only on the on-device GPS page) is now available on E213, V3, and E290 too: GPS / GPS+BDS / GPS+BDS+GLONASS+Galileo / GPS+BDS+GLONASS+Galileo+QZSS.

- **New: GPS-on reminder icon in the header.** *(Companion — all platforms with GPS)*

  GPS is easy to turn on and forget about, quietly draining the battery in the background. A small circle-with-center-dot icon now appears in the header whenever GPS is active, positioned just left of the battery icon. Shown on the Home page only on OLED (limited header space); shown on every page on T096 and e-ink, which have more header room.

- **New: `gps.minsat` / `gps.hdop` — tune how many satellites and how accurate a fix needs to be before GPS reports it as valid.** *(Companion, Repeater, Room Server — all platforms with GPS)*

  Previously fixed in firmware (minimum 6 satellites, HDOP ≤ 2.0). Now configurable via CLI (`get/set gps.minsat`, `get/set gps.hdop`) and the Companion/Repeater/Room Server portal, so it can be tuned for different sky conditions without a rebuild. Companion's GPS page also now shows current HDOP next to satellite count (`sat / hdop`).

> **Heltec V3 GPS wiring:** module RX → **GPIO47**, module TX → **GPIO48**.
> **Heltec E213 GPS wiring:** module RX → **GPIO43**, module TX → **GPIO44**.
> **Heltec E290 GPS wiring:** module RX → **GPIO43**, module TX → **GPIO44**.

- **New: configurable default channel for Quick Send.** *(Companion — all platforms)*

  Quick Send previously always sent to the Public channel. It now targets a configurable channel instead, settable via **Qk.Ch.** in on-device Settings, CLI (`get/set quick.channel`), or a new Default Channel dropdown in the Companion Portal's Quick Send Presets section — and included in portal backup/restore.

### v1.16_0726

- **New: GPS support for Heltec Vision Master E213 via the quick-link UART header.** *(Companion, Repeater, Room Server — E213)*

  E213 exposes its native UART0 pins on the board's quick-link connector. Wire any NMEA GPS module's TX/RX there (crossed), with the module connected and powered at boot/reset so the firmware can confirm it's present — GPS then works as usual. Its baud rate doesn't need to be known in advance: it's auto-detected in software on first use, and re-detected automatically if a different module is swapped in while GPS is off.

- **Fix: a GPS module that stops responding mid-session is now detected.** *(Companion, Repeater, Room Server — V4, T096, E213)*

  Previously, if a working GPS module died or was unplugged after startup, the device had no way to notice — the GPS page just kept showing "no fix" forever. It now shows "Lost GPS module" after about a minute of silence while GPS is on, and recovers automatically once the module (or a replacement) starts responding again, no reboot needed.

- **Fix: Quick Send presets not saved on NRF52 boards.** *(Companion — T096, RAK4631)*

  Presets were only ever written/read via an ESP32-only SPIFFS path, so on NRF52 they silently reset to defaults on every reboot. Now uses the cross-platform store, like Saved Locations.

### v1.16_0719

- **New: Sensors screen.** *(Companion — all platforms)*

  A new **Sensors** page on the Home screen. **Battery** shows a 24-hour rolling battery-percentage history as a bar chart, one bar per hour. If an environment sensor is attached, long press cycles through its readings — temperature, humidity, pressure, altitude, voltage, current, power, distance, or gas resistance — as a plain value+unit grid (`°C`, `hPa`, `V`...). The header shows the sensor's actual name (e.g. "BME280") while viewing its page, and precise Vbat voltage while viewing "Battery". With only one sensor attached, the page title just reads "SENSOR"; with more than one, pages are numbered by detection order ("Sensor 1", "Sensor 2"...) rather than the raw LPP channel number.

- **Message Persist setting now available in the WiFi Companion Portal, and included in backup/restore.** *(Companion — WiFi transport, V3, V4, E213, E290, Wireless Paper, XIAO S3)*

  The Message Persist toggle (added in v1.16_0714) was previously only reachable via CLI or the on-device UI. It's now also a checkbox under General Settings in the Companion Portal, and its value round-trips through the portal's Backup/Restore.

### v1.16_0714

- **New setting: choose whether unsynced messages are saved to flash.** *(Companion — all platforms)*

  Companion → Settings → **Message Persist**, or CLI `get/set msg.persist`. Off by default — unsynced messages only live in RAM until the app syncs them. Turn on to also persist them to flash so they survive a crash, reboot, or dead battery before the app catches up. Turning off immediately clears any already-persisted copy from flash.

  On NRF52 boards (T096, RAK4631), each persisted message costs one physical flash-page erase, on a small 100KB partition shared with contacts — fine for normal personal use, but sustained heavy traffic (hundreds to 1000+ msgs/day) wears against that partition's erase-cycle lifetime faster than typical usage. ESP32 boards aren't affected: SPIFFS appends into already-erased space and only erases a block during garbage collection, not on every message write.

### v1.16_0712

- **New: reach Companion via mDNS hostname instead of typing an IP.** *(Companion — WiFi transport, V3, V4, E213, E290, Wireless Paper, XIAO S3)*

  When connected over WiFi, the node is now reachable at `meshcore-xxxx.local` (`xxxx` = the first 2 bytes of its public key, unique per node) instead of needing to know its DHCP-assigned IP. Confirmed working with the official MeshCore app.

- **New: unsynced messages now survive a crash or reboot.** *(Companion)*

  Previously, any message received while the app wasn't connected only lived in RAM — a crash, reboot, or dead battery before the app had a chance to sync meant it was gone for good. Unsynced messages are now also saved to flash and restored automatically on boot, along with the on-device unread indicator. USB-connected companions are covered too, since USB has no reliable way to detect whether the app is actually listening — messages are saved as they arrive rather than waiting for a disconnect that may never be seen in time.

- **New: e-ink ghost-clearing.** *(Companion, Repeater, Room Server — E213, E290, Wireless Paper)*

  Each boot now runs a quick black/white flush to prevent ghosting from building up, Companion adds a **Settings → Clear Ghost** action for a deeper manual clean, and a static screen gets an automatic full refresh every 5 minutes of idle to prevent burn-in.
  
### v1.16_0705

- **New setting: WiFi static IP configuration.** *(Companion — V3, V4, E213, E290, Wireless Paper)*

  When using WiFi transport mode, you can now assign a fixed IP address instead of relying on DHCP. Configure via CLI (`get/set/clear wifi.ip`) or the config portal (Static IP + Subnet Mask fields in the App Transport Connection section). Blank Static IP = DHCP. Included in backup/restore.

- **New setting: Message Font — Normal or Large now available on all displays.** *(Companion — V3, V4, T096, E213, E290, Wireless Paper)*

  On OLED (V3/V4): Message Normal Font with transliteration; Message Large Font with native UTF-8 (Latin, Cyrillic, and Greek).
  On TFT (T096): both Normal and Large render native UTF-8 — only the size changes.
  On e-ink: as before — Normal or Large, both native.

- **Fix: incoming message alert sometimes silently missed, bouncing to the Home screen instead.** *(Companion)*

  If the app had synced messages off the device (draining the offline queue) and later disconnected, the next incoming message could fail to show its on-device alert — the screen would wake but land on Home instead. Caused by a stale internal "unread" marker left behind after the queue was drained. Fixed.

- **Fix: WiFi STA could get stuck associated with no IP after reconnect.** *(Companion — WiFi transport)* 
  
  If no valid IP is held for 30s, the node now forces a WiFi reconnect to retrigger DHCP, instead of staying stuck until a manual reboot. Static IP config is preserved.

- **Fix: restoring a large backup could crash the node.** *(Companion — config portal)* 
  
  Backups grow past 100 KB with many contacts; restore now streams the file instead of loading it all into RAM, so it no longer overflows and crashes.

- **Backup/restore now covers all passwords.** *(Companion, Repeater, Room Server)*

  Passwords are now part of the backup, so a restore fully re-provisions the node with nothing left to re-enter by hand: WiFi and portal login on Companion; Admin and Guest on Repeater and Room Server.

### v1.16_0628

- **Portal: out-of-range numeric inputs are now blocked before saving.** *(Companion, Repeater, Room Server)*

  Save is blocked if any numeric field is out of range; a red error message lists which fields need fixing (e.g. `Spreading Factor (5-12): >= 5`). Covers SF, CR, TX Power, interference threshold, timezone offset, duty cycle, flood max, channel hop limits, and all other bounded numeric fields.

- **Fix: Portal Password and WiFi Password fields now show `********` when already set.** *(Companion)*

  The Repeater and Room Server portals already had this behaviour; the Companion portal was missing it. Both fields now pre-fill with `********` when a password is stored. Submitting without changing the value leaves the password untouched; submitting blank clears it.

- **E-ink font bumped from 13 px to 15 px.** *(Companion — E213, E290, Wireless Paper)*

- **New setting: Message Font — Normal (15 px) or Large (18 px) for message body.** *(Companion — E213, E290, Wireless Paper)* Large is useful for Cyrillic/Greek where glyphs are taller.

- **Fix: newest contacts were invisible on the Contacts screen.** *(Companion)* Index offset bug from upstream PR #2763 (anon-contact slots) — contacts now display correctly.

- **Fix: companion clock stuck in the future.** *(Companion)* If a stored contact had a future-dated timestamp from a mis-clocked peer, the app's correct time sync was refused because it appeared to go backwards. Now accepted; affected contact timestamps are clamped to the corrected clock.

### v1.16_0621

- **Configuration portal for Companion, Repeater, and Room Server — configure, back up, restore, and update firmware without the CLI.** *(ESP32 devices only)*

  Open it the same way as before — `start ota` in the CLI, or **Start OTA** from the companion Settings menu. Previously this landed on a firmware-only upload page; it now opens the full configuration portal where you can configure, back up, restore, flash firmware, and reboot — all from one page in the browser.

  The companion backup covers custom preferences (Quick Send presets, saved locations, channel hop limits, display settings, WiFi credentials,...) that upstream MeshCore doesn't have — handy when moving to a new device. For the Repeater and Room Server, this is the first time backup and restore are available at all — no more re-entering everything from scratch after a node failure or hardware swap.

  The portal is password-protected. Companion: set one with `set portal.password` in the CLI. Repeater / Room Server: the existing admin password is used automatically.

  The backup format is compatible with the official MeshCore app — upstream preferences in the backup can be restored by the app. Passwords are never written to backup files.

- **Config portal AP: open network, login page, 1-client limit, 10-minute idle auto-shutdown.**

  The WiFi AP is open (no AP password); access is gated by a browser login page using the portal password described above. Only one device can associate with the AP at a time. If no device connects within 10 minutes of the AP opening, it shuts down automatically.

  <img alt="config-portal" src="https://github.com/user-attachments/assets/92a088b9-49b3-40d1-8caa-fd3da634347b" />


- **Fix: full-flash (`_merged.bin`) images for Vision Master E213 and E290 were built with the wrong flash size.**

  Both boards have 16 MB of flash, but their merged full-flash images were generated with an 8 MB flash-size header. The pre-merged images are now built with the correct 16 MB size. If you previously flashed an E213 or E290 using a `_merged.bin`, re-flash with the corrected image. OTA (`.bin`) updates were not affected.

- **Known limitation: only the SSD1680 panel revision of the 2.13" e-ink boards is supported.**

  The e-ink display driver was rewritten from scratch for this firmware and tested only on the Vision Master E213 V1.1 (SSD1680 panel). Wireless Paper V1.1.1 / V1.2 use the same SSD1680 code path and are expected to work, but have not been tested. Units with a UC8151 controller (E213 V1.0, Wireless Paper V1.1), or the oldest Wireless Paper V1 (DEPG0213BNS800), hang during e-ink init at boot. Use the official MeshCore firmware on those units.

### v1.16_0614

- **New devices: Heltec Vision Master E213, Wireless Paper, and Vision Master E290 — full e-ink companion support (Companion, Repeater, Room Server).**

  Three e-ink boards are now fully supported with the complete companion UI — Quick Send, Contacts, Settings, Saved Locations, GPS Trace, and message preview. Repeater and Room Server firmware are provided for all three.

  - **Heltec Vision Master E213** *(author-tested, v1.1.1)* — ESP32-S3 with a 2.13" e-ink display (250×122 px), SX1262 LoRa, and a QuickLink I2C port. Has a second user button (GPIO21): press to scroll up in any list, or to go back — faster than double clicking the main button.
  - **Heltec Wireless Paper** — ESP32-S3 with the same 2.13" e-ink panel as the E213 in a more compact form factor. Shares the same companion UI and firmware variants as the E213. Single button only.
  - **Heltec Vision Master E290** — ESP32-S3R8 with a larger 2.9" e-ink display (296×128 px), SX1262 LoRa, and a QuickLink I2C port. Also has a second button (GPIO21) like the E213. The companion UI adapts automatically to the wider panel — more message lines and a larger clock on the Home screen.

  **Common characteristics across all three e-ink boards:**
  - **Always-on display** — e-ink retains content indefinitely without power; no screen timeout.
  - **Native multilingual text** — Latin, Cyrillic, and Greek scripts render natively.
  - **Font Weight setting** — choose between **Thin** and **Bold** via **Settings → Font Weight**. Preference is saved to flash.
  - **I2C sensor support** — environment sensors can be connected via the QuickLink I2C port.

- **Companion: unified BLE / USB / WiFi connection mode for all ESP32-S3 boards.**

  All ESP32-S3 companion builds (Heltec V3, V4, E213, Wireless Paper, E290, XIAO S3) now ship as a single unified firmware image that supports all three connection transports: **BLE**, **USB serial**, and **WiFi TCP**. The active mode is saved to flash and selected at boot — no per-mode build is needed.

  Switching is done via **Settings → Connection Mode**, which opens a direct selection screen listing all three modes with the current one marked `*`. Navigate to the desired mode and confirm — the device reboots into the new mode.

  Alternatively, switch via [TerminalCLI](Companion_TerminalCLI_Commands.md): `set conn.mode wifi|ble|usb`. WiFi credentials are configured with `set wifi.ssid` / `set wifi.password`, or from the **OTA update page** which now includes a WiFi credentials form alongside the firmware upload button.

  In WiFi mode, the node connects as a STA to your router and the Home screen shows the IP address and port. All three modes meet the low-power criteria of this repo.  

- **Companion UI: Home screen always shows a large clock; message count shown in the header.**

  The center of the Home screen now always shows the current time (`HH:MM`) in a large font — `MSG: N` is gone. If there are messages stored in memory, their count and a small envelope icon appear in the header (where the small clock used to be); the header is left empty when count is zero. The header clock is visible again on all other pages as before.

  On e-ink displays (E213, Wireless Paper, E290), the clock is rendered in a large font; pairing pin or connection status appears at the bottom-left, and the date at the bottom-right. On OLED and T096, the layout is: large clock → date → connection status, stacked top to bottom.

  Before the clock is synchronized with the app or GPS, the display shows uptime counting up from `00:00` since boot, consistent with the small header clock.

- **Repeater/Room Server: flood hop limits now correctly ignore leading-zero path padding.**

  Some senders limit how far a packet propagates by pre-filling the path with zero entries — a TTL trick used by custom firmware, and by companions in this firmware via `ch.hops`. Previously, repeaters counted these zeros as real relay hops, causing packets to be dropped too early or assigned incorrect retransmit priority when any of the flood hop limits (`flood.max`, `flood.max.unscoped`, `advert.hops.max`, `group.hops.max`) was in use. All policy checks now count only actual relay hops, ignoring the leading-zero prefix. In addition, `flood.max.unscoped` is now automatically capped when `flood.max` is reduced or `path.hash.mode` is changed, consistent with the other hop limits.

- **Note on filenames:** Previously, companion firmware was released as separate per-transport builds — the BLE build had `_ble` in its filename (e.g. `Heltec_v3_companion_radio_ble_v1.16.dev_0607.bin`, `RAK_4631_companion_radio_ble_v1.16.dev_0607.uf2`). Since BLE + USB + WiFi are now unified into a single build for ESP32-S3, and BLE + USB for nRF52, the `_ble` suffix is gone. Companion filenames are now simply `Heltec_v3_companion_radio_v1.16.dev_0614.bin` and `RAK_4631_companion_radio_v1.16.dev_0614.uf2`.

### v1.16_0607

- **Companion UI: Native multilingual display on Heltec T096 (ST7735S)**

  Node names and messages now render natively on the T096 color TFT — characters are displayed as-is instead of being converted to ASCII equivalents. Supported languages include all 31 from v1.14 plus additional scripts:

  **Latin-based:** Catalan, Croatian, Czech, Danish, Dutch, Estonian, Finnish, French, German, Hungarian, Icelandic, Italian, Latvian, Lithuanian, Maltese, Norwegian, Polish, Portuguese, Romanian, Slovak, Slovenian, Spanish, Swedish, Turkish, Vietnamese, Welsh

  **Cyrillic:** Belarusian, Bulgarian, Macedonian, Russian, Serbian, Ukrainian

  **Greek:** Greek

- **Companion UI: Contacts screen now includes room servers; request telemetry from any contact.**

  Room servers appear in the contact list tagged `[R]`. Selecting any contact — chat node or room server — and long pressing opens an action menu: **Send message** or **Request telemetry**. Requesting telemetry displays the node's battery voltage and GPS coordinates (if present); long press to open the GPS Trace screen for that location.

  GPS coordinates follow the **Pos. Format** selected in Settings (DD, UTM, or MGRS).

  The message inbox group list now tags group/channel entries with `[G]` and room server entries with `[R]` for consistent visual distinction. Each room message shows the original author's name. When viewing a room message, long press to open the popup and select **Reply** to post back to the room (visible to all subscribers).

  > **Private room servers:** messaging requires a prior login. Public rooms (no password) work without any login. For private rooms, log in once via the MeshCore app — if your account has admin rights on that room server, the session persists across reboots. Regular user sessions are not saved to flash and will require re-login after the room server reboots.

- **Companion: switch the app connection between BLE and USB serial without reflashing.**

  In USB mode the node behaves like a standard `usb` build — the PC app connects over the USB serial port directly. Toggle via **Settings → Connection Mode** on the display, or via TerminalCLI: `set conn.mode usb` / `set conn.mode ble`. The setting persists across reboots. BLE toggle is hidden in the Settings menu while USB mode is active.

- **Repeater, Room Sever: hold user button 5 seconds to power off.**

  Hold the user button for 5 seconds to power off the node — faster than reaching for the CLI when you're standing next to it. The LED blinks 5 times as a warning before shutdown.

- **Repeater, Room Server: `advert.hops.max` default changed to 8; room server support added; `flood.max.advert` alias.**

  `advert.hops.max` now defaults to `8` instead of `flood.max` — advert relay limiting is active out of the box without any configuration. Room servers now also enforce this limit (previously repeater-only). The command `flood.max.advert` is accepted as an alias for compatibility with upstream firmware.

### v1.15_0531

- **Full support for Heltec T096 — companion, repeater, and room server**

  The Heltec T096 is now fully supported across all node types. The hardware is an nRF52840-based board with an SX1262 radio, KCT8103L FEM, UC6580 GPS, and a 0.96" 160×80 color TFT display (ST7735S).

  The complete companion UI — Quick Send, Contacts, Settings, GPS, Saved Locations, GPS Trace, and message preview — runs on the color TFT.

  **Differences from other supported boards:**

  - **Color TFT display.** All companion pages render in color on the 160×80 ST7735S — unlike other supported boards which use a monochrome OLED.

  - **Brightness control.** A **Brightness** item in the Settings page adjusts the TFT backlight intensity: `25` → `50` → `75` → `100`. Setting is saved to flash.

  - **KCT8103L FEM — same as Heltec V4.3.** `set radio.rxgain on` / `off` works identically.

  - **UC6580 GPS.** `gps.interval` works the same as on Heltec V4. Constellation selection (`gps.mode`) uses a different set of options:

    | Value | Constellations |
    |---|---|
    | `1` | GPS L1 only |
    | `2` | All-system L1 (GPS+BDS+GLO+GAL) |
    | `3` | All-system + QZSS dual-band *(default)* |

- **AGC auto-reset improvements (all node types).**

  Coordination between AGC auto-reset and channel busy detection has been improved. While the noise floor baseline is being re-established after a reset, channel sensing falls back to hardware CAD only.

- **Fix: excessive flash writes on nRF52 Companion (T096, RAK4631).**

  Each received advertisement previously triggered an immediate flash write — both to the advert blob store and to the contact list. In areas with high advert traffic this caused unnecessary flash wear, and a malicious node spamming adverts could wear out ExtraFS in hours. Advert blobs are now buffered in RAM and flushed to flash at most once every 10 minutes. Auto-discovered contacts use the same 10-minute pattern instead of a short debounce timer.

### v1.15_0524

- **Fix: radio deafness recovery in noisy environments (all node types).**

  When strong in-band interference causes the SX1262 AGC to become overwhelmed, the radio can go deaf — severely degraded in receive sensitivity. The firmware now detects this condition automatically and triggers an immediate hardware recalibration, restoring sensitivity without waiting for the scheduled `agc.reset.interval`. The `agc.reset.interval` setting remains available but is now unnecessary.

  Two new commands let you monitor and reset the AGC reset counter:

  | Command | Effect |
  |---------|--------|
  | `get agc.resets` | Show how many times the AGC has been auto-reset since boot or last `clear` |
  | `clear agc.resets` | Reset the counter to zero |

  **Real-world validation:** A repeater installed near a periodic in-band interference source (confirmed via RTL-SDR) accumulated 918 auto-resets over 8.5 hours (~1.8/min), matching the observed interference sweep cycle. A second repeater at a clean location recorded 0 resets over the same period, confirming no false positives. Without this feature, the first repeater was unreachable remotely due to persistent deafness.

- **GPS update interval configurable at runtime on Heltec V4 (all node types).**

  A new `gps.interval` setting controls the sleep time between GPS position updates. After each fix, GPS powers down for the configured interval, then wakes and acquires a new fix. Set it to `0` to keep GPS always on. Default is 10 seconds.

  Available on **Companion** via [TerminalCLI](Companion_TerminalCLI_Commands.md) and on **Repeater / Room Server** via the Command Line:

  | Command | Effect |
  |---|---|
  | `get gps.interval` | Show current interval (`always on` if 0) |
  | `set gps.interval 0` | GPS always on — maximum accuracy, highest power draw |
  | `set gps.interval 30` | GPS sleeps 30s after each fix, then re-acquires |
  | `set gps.interval 300` | GPS sleeps 5 minutes after each fix |

  Setting is saved to flash and takes effect immediately — no reboot needed.

- **GPS constellation selection for L76K on Heltec V4 (`gps.mode`) (all node types).**

  Choose which satellite constellations the L76K module tracks. Average current draw is essentially the same across all configurations in duty cycle mode with `gps.interval` greater than 10 (~23 mA mean current measured on Heltec V4.3 Companion with `gps.mode = 4` and `gps.interval = 10`). Leave at the default `4` for the most robust fix; adjust only if you have a specific coverage reason.

  | Value | Constellations |
  |---|---|
  | `1` | GPS only |
  | `2` | GPS + BeiDou |
  | `3` | GPS + GLONASS |
  | `4` | GPS + BeiDou + GLONASS *(default)* |

  Available on **Companion** via [TerminalCLI](Companion_TerminalCLI_Commands.md) and on **Repeater / Room Server** via the Command Line:

  | Command | Effect |
  |---|---|
  | `get gps.mode` | Show current constellation selection |
  | `set gps.mode 4` | GPS + BeiDou + GLONASS (default) |
  | `set gps.mode 1` | GPS only |

  Setting is saved to flash. Change takes effect on next GPS on.

- **Companion: GPS screen shows interval and constellation when GPS is off.**

  When GPS is off, the GPS page now shows the configured update interval (`intv`) and constellation selection (`mode`, Heltec V4 only), so you can verify settings before enabling GPS.

### v1.15_0517

- **Companion: per-channel outgoing hop limit (`ch.hops`).**

  Limit how far your outgoing messages travel on a specific channel, without affecting any other channel or any other node in the network. Useful for keeping a private or local-area channel confined to a small radius — for example, a home-to-nearby-relay link — without touching the rest of the city mesh.

  Configure via **TerminalCLI**:

  | Command | Effect |
  |---|---|
  | `set ch.hops <channel> <N>` | Limit outgoing messages on `<channel>` to at most N hops |
  | `set ch.hops <channel> off` | Remove the limit |
  | `get ch.hops <channel>` | Show current limit |
  | `ch.hops status` | List all channels with an active limit |
  | `ch.hops clear` | Remove all limits |

  ```
  set ch.hops Public 2         # Public channel messages travel at most 2 hops
  set ch.hops My Local Net 3   # My Local Net channel travel at most 3 hops
  set ch.hops Public off       # remove the limit
  ch.hops status
  ```


  The limit applies to **your outgoing messages only** — other nodes sending on the same channel are unaffected. No repeater configuration or network coordination required.

  The repeater's `group.hops.max` algorithm has been updated to correctly account for sender-side pre-fill, so `ch.hops` and `group.hops.max` work together without conflict — update repeater firmware to get full compatibility.

  Settings are stored in flash and persist after reboot.

- **Companion: toggle RxGain directly from the Radio screen.**

  Long press on the **Radio** page toggles RxGain (OFF → ON) and shows a popup confirming the new mode. The current mode is displayed on the Radio page itself (`RxG: OFF` / `RxG: ON`), so you can check it at a glance without going into Settings.

### v1.15_0510

- **Repeater: per-type relay hop cap (`advert.hops.max` / `group.hops.max`).**

  Two new settings let you independently limit how far **advertisement packets** and **group messages** are relayed across the mesh, without affecting direct messages, ACKs, or path discovery.

  | Setting | Controls | Default |
  |---|---|---|
  | `advert.hops.max` | Max hops to relay node advertisement (ADVERT) packets | = `flood.max` |
  | `group.hops.max` | Max hops to relay group messages (GRP_TXT / GRP_DATA) | = `flood.max` |

  These are **repeater-only** settings. Configure via the **Command Line** in the MeshCore App:
  ```
  set advert.hops.max 3    # relay adverts at most 3 hops from sender
  set group.hops.max 5     # relay group messages at most 5 hops
  get advert.hops.max
  get group.hops.max
  ```

  Setting either value to `0` completely suppresses that packet type — no relay at all, while everything else (DM, ACK, path) continues to work normally.

  **Why this matters — advert storm reduction:**

  Each repeater periodically broadcasts an advertisement that every other repeater in range relays, up to `flood.max` times (default 64). In a network of 35 repeaters and 35 companions, advert traffic alone consumes roughly 4% of airtime. Limiting to 3 hops brings that down to under 0.5% — a 7× reduction — with no loss of communication capability.  

  **No coordination required.** Each repeater applies its own cap independently. You do not need all repeaters to agree on the same value — even a partial deployment reduces airtime. No region configuration, no App UI changes needed.

  **Recommended profiles:**

  | Profile | `advert.hops.max` | `group.hops.max` | Airtime (35R / 35C) | Use case |
  |---|---|---|---|---|
  | Default | = `flood.max` | = `flood.max` | ~4% | No change |
  | Optimized | 3 | 5 | ~0.5% | Most deployments |
  | DM-focused | 0 | 3 | ~0.2% | Prioritise direct messages |
  | EU compliance | 0 | 3 | ~0.2% | Large EU networks (legal requirement) |

  > **Relationship with `flood.max` and path hash size:** `flood.max` is the master hop cap for **all** flood payloads. Its default of 64 is calibrated for 1-byte path hash mode. With larger hashes the packet fills up sooner — 2-byte hash caps at 32 hops, 3-byte hash caps at 21 hops — so `flood.max` is typically set to match. `advert.hops.max` and `group.hops.max` are automatically clamped to `flood.max` and work correctly with all hash sizes. If you want to suppress adverts entirely while keeping everything else unrestricted, set `advert.hops.max 0` — leave `flood.max` untouched.

- **Repeater: combining hop caps with region scope for full community isolation.**

  `advert.hops.max` and `group.hops.max` work standalone — no coordination needed. For operators who also want to restrict which community's group messages get relayed, combine them with region rules and the companion's scope settings:

  1. Each companion sets a region scope — either per-channel via the burger menu, or globally via **Settings → Experimental → Default Region Scope**. All outgoing flood packets (including DM path discovery) are tagged with the community name.
  2. Each repeater: `denyf *` + `allowf <community>` — only relay community-tagged traffic.
  3. Add `set advert.hops.max 0` to also suppress advert relay.

  With a global Default Region Scope, DM path discovery is tagged and passes through `denyf *` repeaters — direct messaging works normally inside the community.

  > **Default Region Scope** is in the App's Experimental Settings and is opt-in. Per-channel scope (burger menu) only tags group messages for that channel, not advertisements or DM path discovery.

- **Companion: GPS coordinate display formats — DD / UTM / MGRS.**

  A new **Pos. Format** item in the Settings page lets you choose how GPS coordinates are shown on the GPS page, GPS Trace screen, and Quick Send status bar.

  | Format | Example |
  |---|---|
  | DD *(default)* — Decimal Degrees | `10.7769  106.7009` |
  | UTM — Universal Transverse Mercator | `48P 681978E 1190975N` |
  | MGRS — Military Grid Reference System | `48PXS8197890975` |

  Setting is saved to flash and persists after reboot.

  > **Sharing coordinates with others.** Coordinates attached to messages are always sent in DD form, no matter which Pos. Format you chose. Each receiver sees them in the format they set on their own device — so you can read MGRS while your friend reads DD on the same shared point. Same applies to saved locations and to the TerminalCLI `loc` commands: input and storage stay in DD; only the on-screen display changes.

### v1.15_0426

- **Companion: redesigned message preview.**

  Messages are now grouped by sender or channel so you can read a conversation in one place instead of hunting through a mixed list.

  From the **group list** you can scroll back through older messages from any sender or channel, including ones you've already read. Long press a group to open it.

  When new messages arrive, you go straight to a **new messages view** that shows only the unread ones — from all senders and channels — one by one. Once you've read them all, a single click takes you home.

  Long messages scroll one full page at a time with no overlap. Small arrows (`▲` / `▼`) appear at the corner of the screen to let you know there is more content above or below.

- **Companion: reply directly from message preview.**

  While reading any message, long press to open the menu. A new **Reply** option lets you send a preset message back without leaving the screen:

  - If the message came from a contact, the reply goes to that contact as a private direct message.
  - If the message came from a channel (Public, #SOS, or any other), the reply goes back to that same channel.

  > **Note:** The **Quick Send** page always sends to the Public channel. Use Reply from the message preview when you want to respond to a specific contact or a non-Public channel.

- **Companion: Contacts page and direct messaging.**

  A new **Contacts** page sits between Quick Send and Saved Locations. Long press it to open the contact list, only chat-capable nodes are listed (repeaters, room servers and sensors are excluded — they cannot receive direct messages). Select a contact and long press to send them a direct message using your Quick Send presets.

- **Companion: configurable Screen Off timeout in Settings.**

  A new **Screen Off** item in the Settings page lets you choose how long the display stays on after the last button press: `15s` → `3min` → `Never`. Setting is saved to flash and persists after reboot.

- **Companion: Flip Screen setting in Settings.**

  A new **Flip Screen** toggle in the Settings page rotates the display 180°. Setting is saved to flash and persists after reboot.

### v1.15_0419

- **Hybrid RSSI + hardware CAD channel sensing (all node types).**

  `isChannelActive()` now performs a two-stage check before transmitting:
  1. RSSI check (fast, single SPI register read) — defers if signal is above `noise_floor + int.thresh`.
  2. Hardware CAD (`scanChannel()`) — if RSSI misses, performs LoRa chirp correlation to detect signals below the noise floor (~16ms blocking scan on SX126x).

  RSSI also detects any in-band signal (interference, jamming), while CAD only correlates LoRa chirp patterns and ignores non-LoRa noise entirely. With hybrid, RSSI acts as the first guard — CAD only runs when the channel appears clear to RSSI.

  `int.thresh=0` disables both RSSI and CAD. `int.thresh=1` enables full hybrid at maximum sensitivity.

  **On repeaters** (single source sending): results depend on topology. Field tests with 4 repeaters (SF8/BW62.5kHz, **`txdelay=2`**, 100 messages):

  - **Repeaters close together / strong inter-repeater signal:** RSSI handles detection well, CAD rarely fires. Example: int.thresh=1 → **9% collision rate**.
  - **Spread-out repeaters, some pairs below noise floor:** RSSI misses sub-NF pairs; CAD fills the gap. Example: hybrid/CAD **8%** vs RSSI-only **17%**.
  - **Many hidden node pairs:** neither RSSI nor CAD helps. **Only `txdelay` reduces the floor.** Example: ~20–24% regardless of sensing method.

  **On companions** (multiple sources sending concurrently): channel sensing still helps, but with diminishing returns. Tested with 2 concurrent companions plus a third node sending long messages every 5s (SF8/BW62.5kHz):

  - `int.thresh=3`: **53–64%** of messages successfully relayed by all 4 repeaters (confirmed by hearing each relay back)
  - `int.thresh=0` (no sensing): **0–1%** relayed by all 4; most messages are relayed by 0–1 repeaters only — collisions occur at two levels: concurrent companion transmissions corrupt each other at the repeater, and the resulting relay transmissions from multiple repeaters collide on the way back

  Channel sensing — even imperfect — is far better than none. The remaining loss at int.thresh=3 is a fundamental ALOHA-style limitation: uncoordinated LoRa nodes cannot eliminate simultaneous transmission without a shared scheduling mechanism that does not exist in this protocol.

- **Companion: `get/set txdelay`, `get/set direct.txdelay`, `get/set int.thresh` via [TerminalCLI](Companion_TerminalCLI_Commands.md).**

  Relay timing and interference threshold are now configurable without reflashing.

- **Companion: "Heard N Repeats" alert after Quick Send.**

  After sending from the Quick Send screen, the display shows how many repeaters have relayed the message (e.g. "Heard 3 Repeats"). The counter updates in real time as each relay is heard.

- **Companion: local time and date on the display.**

  All pages now show the current time (`HH:MM`) in the header, between the page title and the battery icon. The Home page also shows the full date at the bottom (e.g. `14 Apr 2026`).

  Time is sourced from the device RTC, which is synchronized upon app connection or GPS fix. Configure your local timezone offset once via [TerminalCLI](Companion_TerminalCLI_Commands.md):
  ```
  set tz.offset 7    # UTC+7
  set tz.offset -5   # UTC-5
  get tz.offset
  ```
  Offset is saved to flash. All internal timestamps remain UTC — the offset is applied only for display.

- **Companion: Metric / Imperial units.**

  A new **Units** item in the Settings page toggles between Metric and Imperial. Setting is saved to flash and persists after reboot.

  | Display | Metric | Imperial |
  |---|---|---|
  | GPS Trace distance | `150m` / `1.2km` | `492ft` / `0.7mi` |
  | GPS page altitude | `245m` | `804ft` |
  | Home page date | `14 Apr 2026` | `Apr 14 2026` |

- **Companion: GPS Privacy mode.**

  A new **GPS Privacy** item in the Settings page lets you stop GPS coordinates from being attached to Quick Send messages. When enabled, the Quick Send bottom line shows `GPS: Private` as a reminder. Toggle it off to resume sharing coordinates. Setting is saved to flash.

- **Companion: ESP32 BLE now connects reliably on Windows 11.**
- **Companion: ESP32 & nRF52 BLE random disconnect issue is fixed.**
- **Included 'default-scope'**

### v1.14_0410

- **Message preview: scroll long messages & see all 256 buffered messages.**

  The message preview screen is rebuilt from the ground up. All 256 buffered messages are now navigable — previously capped at 32. Long messages that overflow the screen can be scrolled line by line.

  #### Button controls in message preview

  | Action | Effect |
  |---|---|
  | **Single click** | Scroll text down (3 lines); advances to next older message at end of text |
  | **Double click** | Scroll text up (3 lines); goes to next newer message at top; at newest → home |
  | **Long press** | Open menu: **Save location** *(if message has GPS coords)* / **Home** |

  #### Counter and unread tracking

  ```
  ┌──────────────────────────────┐
  │ 5/19                    42s  │
  │──────────────────────────────│
  │ (2) Alien:                   │
  │ Hello everyone, just wanted  │
  │ to check in. We made it to   │
  │ base camp safe and sound.    │
  │                           ▼  │
  └──────────────────────────────┘
  ```

  `5/19` = viewing message #5 (newest = 19, oldest = 1). `▼` = more text below. `42s` = time since received. The counter tracks unread messages — when you close preview and return, only new messages since last session are counted.

- **Saved Locations: save GPS coordinates from messages to flash.**

  When viewing a message with GPS coordinates, long press opens a menu. Choose **Save location**, then pick one of 10 slots to save into. Saved locations persist in flash memory — they survive reboot.

  Navigate to the **SAVED LOCS** page on the home screen to browse your saved locations and open the **GPS Trace screen** for any of them.

  ```
  ┌──────────────────────────────┐
  │ SAVED  2/10                  │
  │──────────────────────────────│
  │ > Alien: I need help         │
  │   Big Boy: Heading home      │
  │                              │
  │                              │
  └──────────────────────────────┘
  ```

  Each entry shows **sender + message snippet** so you can identify entries even when multiple locations from the same person are saved.

  | Press | Effect |
  |---|---|
  | Single click | Move highlight to next entry |
  | Long press | Open **GPS Trace screen** for that location |
  | Double click | Return to home |

- **GPS Trace screen: live distance & bearing to a saved location.**

  ```
  ┌──────────────────────────────┐
  │ Alien: I need help       5m  │
  │──────────────────────────────│
  │      10.7769  106.7009       │
  │                              │
  │            1.2km             │
  │                              │
  │          247°  WSW           │
  └──────────────────────────────┘
  ```

  The timer in the top-right corner shows how long you have been on this Trace screen. Requires own GPS fix for distance/bearing. Raw coordinates are always shown. Any button returns to the Saved Locations list.

- **Saved locations CLI commands ([TerminalCLI](Companion_TerminalCLI_Commands.md)).**

  Manage saved locations from the terminal without touching the display:

  | Command | Effect |
  |---|---|
  | `get loc` | List all occupied slots (`N:lat,lon:name`, N is 0-based) |
  | `set loc.<N> <name> <lat> <lon>` | Save to slot N (0-based; display shows 1–10) |
  | `del loc.<N>` | Clear slot N (0-based) |
  | `del loc.all` | Clear all slots |

### v1.14_0404

- **Quick Send and Settings — control your Companion without a phone.**

  Two new pages are added to the Companion's display, accessible without a phone or app.

  #### Button controls

  - **Single click / Double click** — navigate between pages (next / previous)
  - **Long press on FIRST page** — reopen unread message preview (up to 32 messages buffered)
  - **Long press** on Quick Send or Settings — enter the page; active item highlights
    - Single click = next item · Double click = exit · Long press = confirm

  #### Quick Send

  Send a short status message directly over LoRa to the public channel — no typing, no phone needed. Useful when your phone is dead or unavailable.

  GPS coordinates are automatically appended if available (e.g. `I'm OK @10.7769,106.7009`). If GPS has no current fix, last known coordinates are used with a `?` prefix so you know before sending.

  **10 built-in presets:**
  - I'm OK
  - On my way
  - I need help
  - Everyone OK here
  - Wait for me
  - Heading home
  - Running late
  - Lost contact, call me
  - Battery low, signing off
  - All clear

  **Customize via [TerminalCLI](Companion_TerminalCLI_Commands.md)** — changes are saved to flash and persist after reboot:
  ```
  get quick                        list all current presets
  set quick.0 Arrived at camp      set preset at index 0
  set quick.reset                  restore all 10 built-in defaults
  ```

  #### Settings

  A scrollable list of device settings, controlled directly from the button:

  | Item | Action |
  |---|---|
  | BLE | Toggle Bluetooth on/off (shows connection state) |
  | Repeat | Toggle repeat mode on/off |
  | RxGain | Toggle RxGain: OFF → ON |
  | Buzzer | Toggle buzzer on/muted *(boards with buzzer only)* |
  | Send Advert | Broadcast your presence to nearby nodes |
  | Start OTA | Start OTA update mode — connect to `MeshCore-OTA` WiFi and go to `192.168.4.1/update` |
  | Shutdown | Power off the device |

- **Heltec V4.3 support (KCT8103L FEM).**
  Firmware automatically detects V4.2 / V4.3 at boot — no configuration required. V4.3 replaces the GC1109 FEM with KCT8103L, which supports explicit LNA/bypass RX mode selection via `radio.rxgain`.

  | Mode | Description |
  |---|---|
  | `on` *(default)* | FEM LNA active — best sensitivity |
  | `off` | FEM bypass — SX1262 boosted gain compensates, better in high-interference environments near strong transmitters |


  **[TerminalCLI](Companion_TerminalCLI_Commands.md)** (Companion app), **Command Line** (Repeater / Room Server):
  ```
  set radio.rxgain on
  set radio.rxgain off
  get radio.rxgain
  ```
  
  Setting is saved and restored after reboot.

- **Unified firmware for "No Display" hardware variants.**

  A single firmware binary now runs on both OLED and no-display hardware — no separate build required. The display is detected automatically at boot via I2C probe.

  | Hardware | Detected as |
  |---|---|
  | Heltec V3 with OLED | Heltec V3 |
  | Heltec WSL3 (no OLED) | Heltec WSL3 |
  | Heltec V4.2 with OLED | Heltec V4.2 OLED |
  | Heltec V4.2 without OLED | Heltec V4.2 No Display |
  | Heltec V4.3 with OLED | Heltec V4.3 OLED |
  | Heltec V4.3 without OLED | Heltec V4.3 No Display |

  The device name shown in the MeshCore app reflects the actual hardware detected. On no-display hardware, the user button has no effect (previously it could trigger unintended I2C writes).

### v1.1414_0327
- **Bidirectional clock sync on Repeater and Room Server — no more `clkreboot` needed.**
  `clock sync` now works in both directions — no manual `clkreboot` + re-sync required.

- **Repeat mode on Companion now supports custom frequencies.**
  Useful for off-grid or emergency deployments where no public MeshCore network is available and a private frequency is used. You can add your operating frequency to the allowed list via [TerminalCLI](Companion_TerminalCLI_Commands.md) — for example `add repeat.freq 915`.

  | Command | Parameters | Notes |
  |---|---|---|
  | `get repeat.freqs` | — | List all frequencies allowed for repeat mode (MHz) |
  | `add repeat.freq <MHz>` | `MHz`: frequency in MHz, e.g. `915` | Add a frequency to the repeat allowed list (max 5). Setting is retained after reboot |
  | `del repeat.freq <MHz>` | `MHz`: frequency in MHz | Remove a frequency from the repeat allowed list |

- **Low-battery protection and battery voltage reading now available on Xiao S3 Companion** (previously Repeater/Room Server only).
  Use `get adc.multiplier` / `set adc.multiplier <value>` in [TerminalCLI](Companion_TerminalCLI_Commands.md) — same commands and circuit as documented in the [Earlier](#earlier) section below. Setting is retained after reboot and power cycle.

- **BLE random disconnects may be fixed.**
  Early testing shows 100h+ continuous connection stability in the background — feedback welcome.

### v1.14_0322
- **Node names and messages in non-English languages now display correctly on Companion's screen.**
  Characters from Bulgarian, Catalan, Croatian, Czech, Danish, Dutch, Estonian, Finnish, French, German, Hungarian, Icelandic, Italian, Latvian, Lithuanian, Macedonian, Maltese, Norwegian, Polish, Portuguese, Romanian, Russian, Serbian, Slovak, Slovenian, Spanish, Swedish, Turkish, Ukrainian, Vietnamese, and Welsh are automatically converted to their closest English equivalents — so text stays readable on standard OLED/LCD screens without any layout changes.

### v1.14_0320
- **Command Line Interface for Companion.**
  Setup: In the MeshCore app, create a channel named "TerminalCLI". It will now act as a Terminal CLI for Companion; everything typed here is a command. Supported CLI for Companion:

  | Command | Parameters | Notes |
  |---|---|---|
  | `stats` | — | Display battery (mV), uptime (s), noise floor, last RSSI/SNR, RX/TX/error packet counters |
  | `reboot` | — | Reboot the device |
  | `poweroff` | — | Power off the device |
  | `gps` | — | Show GPS status |
  | `gps on` | — | Enable GPS |
  | `gps off` | — | Disable GPS |
  | `reg read <addr>` | `addr`: hex register address | Read 1 byte from radio register. Example: `reg read 08B5` |
  | `reg write <addr> <val>` | `addr`, `val`: hex | Write 1 byte to radio register. Example: `reg write 08B5 04` |
  | `get radio.rxgain` | — | Show current RX gain mode: `off` or `on` |
  | `set radio.rxgain <mode>` | `off` \| `on` | Set RX gain mode. |
  | `start ota` | — | Start Wi-Fi OTA firmware update: connect to `MeshCore-OTA`, go to `192.168.4.1/update` |

- **Wi-Fi OTA Update for Companion.**
  Type `start ota` in "TerminalCLI" (above) and use it just like the Wi-Fi OTA Update on the Repeater.  

  <img height="600" alt="Screenshot 2026-03-19 at 9 38 13 PM" src="https://github.com/user-attachments/assets/c1df229f-5eed-43b8-abdb-906c3c864a62" />

### v1.14_0315
- **Synchronizing GPS usage with low-power mode on Heltec V4.2.**
  GPS power is kept on only as needed for frame acquisition; update intervals scale dynamically (10-30s) based on signal quality. GPS power profile on repeater: 
   - Mean: 32.39 mA. 
   - Estimated battery life: ~52 h (2000 mAh battery)
  
  <img alt="v4-repeater-gps-power-usage" src="https://github.com/user-attachments/assets/cf934adc-ca11-41c3-99a9-7a8d7e1f0857" />

### v1.14_0307
- **Adaptive Rx Boosted Gain on Heltec V4.2.**
  A new algorithm for acquiring and calculating ambient noise floor that accurately tracks environmental fluctuations. This enables the Heltec V4.2 to autonomously toggle the Rx Boosted Gain mode based on real-time noise floor conditions.
- **'poweroff' CLI command for repeater and room server.**

### v1.13_0301
- **Read/write SX1262 register CLI for repeater and room server.**
  Usage:
  ```
  reg read <address> : read 1 byte from the register.
  reg write <address> <value> : write 1 byte to the register.
  ```
  Examples:
  ```
  reg read 08AC ; read Whitening Initial Value (0x08AC).
  reg read 0x0740 ; read Sync Word (supports '0x' prefix).
  reg write 0740 1424 ; write 0x14, 0x24 — set private LoRa sync word.
  reg write 08AC 00 ; write 0x00 to 0x08AC.
  ```
  Example Output:
  ```
  reg[0x08AC] = 0xFF (255)
  OK - wrote 0x14 to reg[0x0740]
  ```
  Note: Register values will revert to defaults after reboot. Use at your own discretion.

### Earlier
- **Low-battery protection:** automated deep sleep at 3.4V and system recovery at 3.5V, allowing stable re-activation after recharging. With a deep sleep current below 0.5mA, a remaining 200mAh battery can provide 400 hours (~16.7 days) of standby time.
- **Supported battery monitoring for Xiao S3 Wio.** Use cli command `set adc.multiplier 2.04` or `set adc.multiplier 0` to enable/disable battery voltage measurement and low-battery protection feature on repeater/room server. The factor `2.04` must be adjusted accordingly if different resistor values are utilized in the voltage divider circuit. Measure battery voltage circuit:  
  <img height="100" alt="xiao-measure-bat" src="https://github.com/user-attachments/assets/d073d1f0-44a8-41b7-8f30-631816615716" />
- Improved battery measurement and management.
- No clock drift problem on repeater and room server firmware.
- Serial port will be deactivated after 30 seconds idle.

# MeshCore Companion Radio TerminalCLI Commands

## Command Line Interface for Companion.
Setup: In the MeshCore app, create a channel named "TerminalCLI". It will now act as a Terminal CLI for Companion; everything typed here is a command.

The same commands also work on the app's **Command Line** screen. That screen shows one reply per command, so a long reply (`get quick`, `get loc`, `ch.hops status`, `ch.msgs status`) comes a page at a time, ending with `mm: more`; type `mm` for the next page. The TerminalCLI channel shows every page at once.

<img height="600" alt="Screenshot 2026-03-19 at 9 38 13 PM" src="https://github.com/user-attachments/assets/c1df229f-5eed-43b8-abdb-906c3c864a62" />

## Forgotten BLE PIN

1. If the node is in USB or WiFi mode, return it to BLE mode. With a display: **Connection Mode** on the [Settings page](Companion_Display_Guide.md#settings-page). With no display: hold the user button for 5 seconds (the LED blinks 5 times on boards that have one), then let go. The node restarts in BLE mode.
2. Connect USB, reset the node and open a serial terminal at 115200 within 30 seconds.
3. Press Enter. `========= CLI Rescue =========` appears.
4. Type `set pin <6 digits>`, or `set pin 0` for the default `123456`, then `reboot`.

The other commands below work there too.

## Command Reference

| Command | Parameters | Notes |
  |---|---|---|
  | `help` | — | List the command sections this board has, e.g. `node contacts location mesh radio repeat channel`. Also works over the companion's Remote CLI (**TerminalCLI** in a person's menu), which does not list local-only commands such as `erase`. |
  | `help <section>` | `section`: a name from `help` | Show that section's commands. A section too long for one reply lists only the command names; look one up with `help <word>`. |
  | `help <word>` | `word`: a word of the command, or its start, e.g. `wifi`, `rx`, `tx` | List the commands this board supports that have a word starting with `word` (not case-sensitive). Example: `help ch` lists the `ch.hops` and `ch.msgs` commands. |
  | `mm` | — | Command Line screen only: show the next page of the last long reply. Replies `no more` when there is none. |
  | `stats` | — | Show battery voltage (mV), uptime (s), noise floor, last RSSI/SNR, and RX/TX/error packet counts |
  | `reboot` | — | Reboot the device |
  | `poweroff` | — | Power off the device. Alias: `shutdown` |
  | `erase` | — | Factory reset: erase everything stored on the node and restart. Not accepted from remote CLI. |
  | `ver` | — | Show firmware version and build date |
  | `board` | — | Show the board/manufacturer name this firmware was built for |
  | `get display` | — | Show the display the node found at start-up, e.g. `SH1106 128x64`. On the ProMicro e-ink also the panel's ID. `-` when the display does not report one. Without a display, replies `ERR: no display on this board`. |
  | `get sensors` | — | Show the GPS module, I2C sensors and RTC chip the node detected, e.g. `GPS, BME280, RV3028 (0x52)`, or `none`. |
  | `get name` | — | Show the node name |
  | `set name <text>` | `text`: max 31 chars | Set the node name. The characters `[` `]` `\` `:` `,` `?` `*` are rejected. Saved to flash. |
  | `set pin <n>` | `n`: 6-digit BLE pairing pin, or `0` for the built-in default | Set the BLE pairing pin. Saved to flash; takes effect on the next reboot. `0` restores the compiled-in default, which on a board with a display is a new random pin each session. |
  | `get ble.name` / `set ble.name [text]` | `text`: max 31 chars, omit for the default | Set the BLE name (default `MeshCore-<node name>`). Takes effect on the next reboot. |
  | `get screenoff` / `set screenoff <time>` | `15s` \| `3min` \| `never` | How long the screen stays on after a button press, on OLED and TFT screens. Saved to flash, applies at once. Same as Settings → **Screen Off**. Without a display, replies `ERR: no display on this board`. |
  | `get einkrefresh` / `set einkrefresh <n>` | `1` \| `5` \| `10` \| `15` \| `30` \| `never` | A full refresh cleans the e-ink screen after this many screen changes; `never` turns it off. Same as Settings → **Refresh Frequency**. Saved to flash, applies at once. Without an e-ink display, replies `ERR: no e-ink display on this board`. |
  | `get msg.persist` / `set msg.persist on\|off` | `on` \| `off` | ESP32 boards only. `on` keeps up to 1,000 messages in flash, depending on the free SPIFFS space, so they survive a power cut and the RESET button. Replies `on, N messages` or `off`; `Error: not enough flash for Message Persist` when there is no room. Same as Settings → **Message Persist**. |
  | `get binary.msg` / `set binary.msg keep\|drop` | `keep` \| `drop` | `drop` (default): channel data the node cannot read is not kept or shown, and only an app connected at that moment receives it. `keep`: it is stored for your app to fetch later and shows as `[data] <binary>`. Same as Settings → **Binary Message**. |
  | `get buzzer` / `set buzzer on\|off` | `on` \| `off` | Boards with a buzzer only. `off` mutes the notification tones. Saved to flash, applies at once. Same as Settings → **Buzzer**. |
  | `get joystick` / `set joystick on\|off` | `on` \| `off` | ProMicro, Heltec V3, V4, WSL3, E213, E290, T096, T114, EoRa-HUB and Waveshare LR1121 only. Turns the [5-way joystick](Companion_Display_Guide.md#5-way-joystick) on or off. Saved to flash, applies at once, without the five-button check of Settings → **Joystick**. Without a display, replies `ERR: no display on this board`. |
  | `clock` | — | Show the current UTC date and time |
  | `clock sync` | — | Set the clock from the timestamp of the command itself, i.e. the clock of the phone that sent it. Refused if that clock is older than the firmware build date. |
  | `gps` | — | Show GPS status: enabled/disabled, fix status, satellite count |
  | `gps on` | — | Enable GPS |
  | `gps off` | — | Disable GPS |
  | `get gps.interval` | — | Show GPS update interval (`always on` if `0`) |
  | `set gps.interval <s>` | `s`: seconds `1..86400`, or `0` = GPS always on (no sleep) | Set how often the GPS wakes up to update location. Applied immediately and saved. Default: `10`. |
  | `get gps.minsat` | — | Show how many satellites GPS needs before it reports a valid fix |
  | `set gps.minsat <n>` | `n`: `4..24` | Set how many satellites GPS needs before reporting a valid fix. Higher = more reliable, but may take longer to get one. Applied immediately and saved. Default: `6`. |
  | `get gps.hdop` | — | Show the accuracy threshold (HDOP ×10 — lower number means stricter/more accurate) GPS requires before reporting a valid fix |
  | `set gps.hdop <n>` | `n`: `5..250` (HDOP×10, e.g. `20` = HDOP 2.0) | Set how accurate a position must be before GPS reports a valid fix. Lower = stricter/more accurate but may take longer; higher = looser/faster but less precise. Applied immediately and saved. Default: `20` (HDOP 2.0). |
  | `get gps.mode` | — | Show current GNSS constellation selection. *(Heltec V4 / T096 / T114 / E213 / V3 / E290 / Wio Tracker L1 / T-Echo only)* |
  | `set gps.mode <n>` | **Heltec V4, T114, Wio Tracker L1, T-Echo:** `1`=GPS `2`=GPS+BDS `3`=GPS+GLO `4`=GPS+BDS+GLO (default `4`) · **T096:** `1`=GPS-L1 `2`=All-sys-L1 `3`=All-sys+QZSS-dual (default `3`) · **E213 / V3 / E290:** `1`=GPS `2`=GPS+BDS `3`=GPS+BDS+GLO+GAL `4`=GPS+BDS+GLO+GAL+QZSS (default `4`; only takes effect on a confirmed ATGM336H-6N module, tested via M5Stack's Unit GPS v1.1) | Select GNSS constellation preset. Saved to flash; takes effect on next GPS on. |
  | `get radio` | — | Show current radio parameters as `freq,bw,sf,cr` — frequency (MHz), bandwidth (kHz), spreading factor, coding rate |
  | `set radio <freq>,<bw>,<sf>,<cr>` | `freq`: MHz `150..2500`; `bw`: kHz, exact chip step only — **SX1262:** `7.8` `10.4` `15.6` `20.8` `31.25` `41.7` `62.5` `125` `250` `500` · **LR1121:** `62.5` `125` `250` `500`, plus `203.125` `406.25` `812.5` above 1 GHz; `sf`: `5..12`; `cr`: `5..8` | Set all four at once, **comma-separated** (no spaces). Saved and applied without a reboot. Example: `set radio 869.525,250,10,5` |
  | `get radio.custom` | — | List your radio presets C1..C5 as `C1: freq,bw,sf,cr name`; an unused slot shows `C1: empty` |
  | `set radio.custom.<N> <freq>,<bw>,<sf>,<cr> [name]` | `N`: `1..5`; values as in `set radio`; `name`: optional, up to 16 bytes, spaces allowed | Save a radio preset in slot N, replacing what was there. It shows as `C<N>: name` at the end of the [Preset list](Companion_Display_Guide.md#radio-preset-screen), where a long press uses it. Does not change the radio. Example: `set radio.custom.1 868.731,62.5,7,7 Moscow` |
  | `get radio.rxgain` | — | Show the RX gain state, worded like the `set` reply, e.g. `> RX gain on` or `> External FEM LNA on` |
  | `set radio.rxgain <mode>` | `off` \| `on` · Heltec V4.3 / T096: `off` \| `int` \| `ext` | `off` = SX1262 Rx power saving gain (lowest RX current). `on` = SX1262 Rx boosted gain. Heltec V4.3 / T096: `off` also bypasses the KCT8103L LNA, `int` = SX1262 Rx boosted gain only, `ext` = KCT8103L LNA only; `on` is another spelling of `int`. Saved and applied immediately. Default: `off` on Heltec V4.3 / T096, `on` elsewhere. |
  | `get rx.duty` | — | Show whether RX duty cycle is on, and the listening windows in use |
  | `set rx.duty <on\|off>` | `on` \| `off` | Sleep the receiver between short listening windows to cut idle current by 2-3 mA. `on` uses the windows computed for the spreading factor in use; if none fit the current SF/BW the request is refused and duty cycling stays off. Saved; applied immediately. Default: `off`. See [RX Duty Cycle](README.md#rx-duty-cycle). |
  | `get agc.resets` | — | Show how many times the AGC has been auto-reset since boot or last `clear agc.resets`. Returns `n/a (not supported on LR1121)` on LR1121 boards. |
  | `clear agc.resets` | — | Reset the AGC auto-reset counter to zero. No-op on LR1121 boards (replies `not applicable on LR1121`). |
  | `get tx` | — | Show current transmit power (dBm) |
  | `set tx <dBm>` | `dBm`: integer | Set transmit power in dBm. Saved and applied immediately. |  
  | `radio on` / `radio off` | — | Turn the LoRa radio on or off, same as **Settings → LoRa Radio**. Off: nothing is sent or received. A restart turns it back on. |
  | `start ota` | — | Start OTA firmware update. On ESP32: connect to Wi-Fi `MeshCore-OTA`, then go to `192.168.4.1` or `meshcore.local` (opens the config portal). On nRF52: enters BLE DFU mode. |
  | `start ota sta` | — | Start OTA on your own WiFi network (set with `wifi.ssid` / `wifi.password`) instead of the `MeshCore-OTA` hotspot. The reply comes before the node joins, e.g. `Starting OTA STA: joining WiFi 'HomeWiFi'. Open http://meshcore-xxxx.local in ~30 s; if it fails, the node restarts.`, where `xxxx` is the first 2 bytes of the node's public key. With `wifi.static` set, the node uses that IP and the reply gives it too: `Open http://192.168.1.100 or http://meshcore-xxxx.local`. The screen shows the channel, signal and IP once joined, or why the join failed. ESP32 only. |
  | `get repeat` | — | Show whether repeat mode is `on` or `off`, and the current frequency |
  | `set repeat on` | — | Enable repeat mode |
  | `set repeat off` | — | Disable repeat mode |
  | `get repeat.freqs` | — | List all frequencies (MHz) allowed for repeat mode |
  | `add repeat.freq <MHz>` | `MHz`: e.g. `915` or `915.125` | Add a frequency to the repeat allowed list (max 5). Saved after reboot. |
  | `del repeat.freq <MHz>` | `MHz`: frequency to remove | Remove a frequency from the repeat allowed list |
  | `get adc.multiplier` | — | Show the battery voltage calibration multiplier |
  | `set adc.multiplier <value>` | `value`: decimal, e.g. `2.000` | Set battery voltage calibration multiplier. Use `0` to reset to default (HT-CT62, XIAO S3 Wio: no default, `0` turns battery reading off). |
  | `get bat.cfg` | — | Show the battery thresholds in effect as `<cutoff>,<max>` in volts. |
  | `set bat.cfg <cutoff>,<max>` | two values in volts (decimal point, e.g. `3.4`), **comma-separated**; `0` in either slot = board default | `cutoff`: the node deep-sleeps below it (default `3.4` on most boards, keeps ~10 % of the charge in reserve so deep sleep can keep checking the battery; settable down to `2.9` for headroom on other battery chemistries) and wakes on its own once the battery has recovered above it; `max`: the pack's full-charge voltage, up to `5.5`. Batteries other than Li-ion / LiPo are used at your own risk. Example for 2S LTO: `set bat.cfg 4.4,5.4`. |
  | `get bat.wake` / `set bat.wake on\|off` | `on` \| `off` | Heltec T114 only. `on` (default): the node wakes on its own from low-battery sleep once the battery recovers. On a T114 V2.0, staying ready for this wake draws about 0.5 mA during the sleep; with `off` the board sleeps without it. Saved and applied immediately. |
  | `get txdelay` | — | Show flood relay jitter window scale factor (default `0.50`) |
  | `set txdelay <value>` | `value`: decimal `0..10`, e.g. `2.0` | Set flood relay jitter window scale. Higher = wider window = fewer collisions but higher latency. |
  | `get direct.txdelay` | — | Show direct relay jitter window scale factor (default `0.20`) |
  | `set direct.txdelay <value>` | `value`: decimal `0..10` | Set direct relay jitter window scale. |
  | `get af` / `set af <value>` | `value`: decimal `0..9` | Airtime factor, as in the app's settings |
  | `get rxdelay` / `set rxdelay <value>` | `value`: decimal `0..20` | Rx delay base, as in the app's settings |
  | `get multi.acks` / `set multi.acks <n>` | `0` \| `1` | Multi-ACKs, as in the app's settings |
  | `get path.hash.mode` / `set path.hash.mode <n>` | `0` = 1 byte, `1` = 2 bytes, `2` = 3 bytes | Path hash size, as in the app's settings |
  | `get flood.scope` | — | Show the default flood scope (region), or `off` |
  | `set flood.scope <name>` | `name`: 1-30 chars, with or without the leading `#`, or `off` | Set the default flood scope, the same as the app's default region |
  | `get contacts.autoadd` / `set contacts.autoadd on\|off` | `on` \| `off` | `on`: add every new contact heard. `off`: add only the types in `contacts.autoadd.types`. Same as Settings → Contacts → **Auto-add**. |
  | `get contacts.autoadd.types` | — | Show which contact types are still added while `contacts.autoadd` is `off` |
  | `set contacts.autoadd.types <types>` | comma-separated `chat`, `repeater`, `room`, `sensor`, or `none` | Example: `set contacts.autoadd.types chat,room` |
  | `get contacts.autoadd.hops` / `set contacts.autoadd.hops <n>` | `n`: `0..64` | Add a new contact only when heard within this many hops: `1` = direct only, `0` = no limit |
  | `get contacts.overwrite` / `set contacts.overwrite on\|off` | `on` \| `off` | When the contact list is full, replace the oldest contact that is not a favourite |
  | `get telemetry.base` / `set telemetry.base <mode>` | `no` \| `yes` \| `contacts` | Who may request your telemetry. `contacts`: the contacts allowed in their **Permissions** on the node or in the app. Same as Settings → Contacts → **Telemetry**. |
  | `get telemetry.loc` / `set telemetry.loc <mode>` | `no` \| `yes` \| `contacts` | Whether telemetry includes your location |
  | `get telemetry.env` / `set telemetry.env <mode>` | `no` \| `yes` \| `contacts` | Whether telemetry includes environment sensors |
  | `get lat` / `set lat <deg>` | `deg`: `-90..90` | Your latitude, for a node without GPS. A GPS fix replaces it. |
  | `get lon` / `set lon <deg>` | `deg`: `-180..180` | Your longitude, for a node without GPS. A GPS fix replaces it. |
  | `get advert.loc` / `set advert.loc on\|off` | `on` \| `off` | Whether your adverts carry your position |
  | `get int.thresh` | — | Show RSSI interference threshold in dB above noise floor (`0` = disabled) |
  | `set int.thresh <dB>` | `dB`: integer `0..200` | Set RSSI interference threshold. `0` disables the check. |
  | `get tz.offset` | — | Show the UTC offset used for display, e.g. `+7:00` (`+0:00` = UTC) |
  | `set tz.offset <offset>` | `offset`: `[+\|-]H[:MM]`, minutes `00` / `15` / `30` / `45`, `-12:00..+14:00` | Set local timezone offset. Examples: `set tz.offset 7` for UTC+7, `set tz.offset 5:30` for UTC+5:30, `set tz.offset -3:30` for UTC-3:30. Applied to the clock and date on the display only — all internal timestamps remain UTC. |
  | `get quick` | — | List all Quick Send presets with their index numbers |
  | `set quick.<N> <text>` | `N`: 0–9, `text`: message | Set preset at index N. Example: `set quick.2 Meet me at the park` |
  | `set quick.reset` | — | Restore all 10 presets to built-in defaults |
  | `get quick.channel` | — | Show the channel Quick Send currently targets |
  | `set quick.channel <channel>` | `channel`: channel name (spaces allowed) | Set the channel Quick Send sends to. Must be an existing, named channel. |
  | `get loc` | — | List occupied saved location slots, one per line: `N:lat,lon:name` (N is 0-based) |
  | `set loc.<N> <name> <lat> <lon>` | `N`: 0–9; name may contain spaces; lat/lon come last | Save a GPS location to slot N (0-based, the same number the display shows). Example: `set loc.0 Base camp 10.7769 106.7009` |
  | `del loc.<N>` | `N`: 0–9 | Clear saved location at slot N (0-based) |
  | `del loc.all` | — | Clear all saved location slots |
  | `get theme` | — | Show the display theme: `dark` or `light`. *(color TFT: Heltec T096, T114)* |
  | `set theme <theme>` | `dark` \| `light` | Switch the display theme, same as **Settings → Theme**. Applied immediately and saved. *(color TFT: Heltec T096, T114)* |
  | `get color` | — | Show the color of each screen region in the theme on screen. A `*` marks a color you set; the others are the theme's defaults. Example: `> light: header 008000* nav f88000 footer f88000 clock 0000ff data f88000 alert ff0000 text 000000 bg ffffff` *(color TFT: Heltec T096, T114)* |
  | `set color.<region> <color>` | `region`: `header` (top row) · `nav` (page dots, scroll arrows, selection) · `footer` (bottom status line) · `clock` (big clock on the Home page) · `data` (readings on the Radio, GPS and Sensors pages) · `alert` (Low Battery screen) · `text` (all other text) · `bg` (background); `color`: hex `rrggbb`, e.g. `ff6400` (a leading `#` is accepted), or `default` | Set the color of one region in the theme on screen; Dark and Light keep their own colors. Applied immediately and saved. `default` returns that region to the theme's color. The T096 screen shows mid-level colors much darker than a computer monitor does (`800000` looks almost black), so choose colors by looking at the device. *(color TFT: Heltec T096, T114)* |
  | `set color.reset` | — | Return every region of the theme on screen to its default color *(color TFT: Heltec T096, T114)* |
  | `set ch.hops <channel> <N>` | `channel`: channel name; `N`: 1..max | Limit outgoing messages on the channel to at most N hops. Channel names with spaces are supported. |
  | `set ch.hops <channel> off` | `channel`: channel name | Remove the hop limit for the channel |
  | `get ch.hops <channel>` | `channel`: channel name (spaces allowed) | Show current hop limit for the channel |
  | `ch.hops status` | — | List all channels that have an active hop limit |
  | `ch.hops clear` | — | Remove all channel hop limits |
  | `set ch.msgs <channel> <tier>` | `channel`: channel name (spaces allowed); `tier`: `none` \| `low` \| `normal` \| `high` | Set how many messages the channel may keep in the node's message store. `none` = completely blocked — never delivered to the app, never shown on-screen, no notification of any kind. `low` = capped at 5% of the store (12 messages; 6 on the HT-CT62), oldest trimmed first once over the cap — except the message currently on screen, which is never trimmed. `normal` (default) = unlimited, unchanged behavior. `high` = unlimited and never dropped to make room — same protected standing as a direct message. |
  | `get ch.msgs <channel>` | `channel`: channel name (spaces allowed) | Show current message priority tier for the channel |
  | `ch.msgs status` | — | List all channels not set to `normal` (the default) |
  | `ch.msgs clear` | — | Reset all channels to `normal` |
  | `get conn.mode` | — | Show current connection transport: `ble`, `usb`, or `wifi` |
  | `set conn.mode <mode>` | `ble` \| `usb` \| `wifi` | Switch transport mode. Saves to flash and reboots immediately. In USB mode the node connects via USB serial; BLE is not started. In WiFi mode the node connects as a STA to the configured network and listens for TCP connections on port 5000. The official app's WiFi Settings screen toggles WiFi mode through `wifi.enabled`; turning WiFi off there returns the node to BLE. |
  | `get wifi.status` | — | Show `connected` or `disconnected` for the WiFi network |
  | `get wifi.ip` | — | Show the node's current IP address, or `(not connected)` |
  | `get wifi.ssid` | — | Show the WiFi SSID configured for WiFi mode and `start ota sta` |
  | `set wifi.ssid <ssid>` | `ssid`: network name (max 32 chars) | Set the WiFi SSID for WiFi mode and `start ota sta`. Saved to flash. |
  | `get wifi.password` | — | Show the WiFi password configured for WiFi mode and `start ota sta`. Alias: `get wifi.pwd` |
  | `set wifi.password <password>` | `password`: max 64 chars | Set the WiFi password for WiFi mode and `start ota sta`. Saved to flash. Leave blank or omit for open networks. Alias: `set wifi.pwd` |
  | `get wifi.static` | — | Show static IP and subnet configured for WiFi mode and `start ota sta`, or `DHCP` if none is set |
  | `set wifi.static <ip> [subnet]` | `ip`: e.g. `192.168.1.100`; `subnet`: e.g. `255.255.255.0` (optional, default `255.255.255.0`) | Set a static IP for WiFi mode and `start ota sta`. Saved to flash; takes effect after next reboot into WiFi mode or the next `start ota sta`. If subnet is omitted, the previously saved subnet is kept. Example: `set wifi.static 192.168.1.100` or `set wifi.static 192.168.1.100 255.255.255.0`. Alias: `set wifi.ip` |
  | `clear wifi.static` | — | Remove static IP; the node will use DHCP on next boot in WiFi mode and on the next `start ota sta`. Alias: `clear wifi.ip` |
  | `get portal.password` | — | Show the config portal login password, or `(none)` if none is set. Alias: `get portal.pwd` |
  | `set portal.password <password>` | `password`: max 32 chars | Set the config portal login password. When set, the browser must log in before accessing the portal. Saved to flash. Alias: `set portal.pwd` |
  | `clear portal.password` | — | Remove the portal password; the portal becomes accessible without login. Alias: `clear portal.pwd` |

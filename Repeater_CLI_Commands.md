# MeshCore Repeater / Room Server / Sensor CLI Commands

Custom CLI commands added in this firmware build, beyond the upstream MeshCore defaults.
For the full upstream command reference see [docs/cli_commands.md](https://github.com/meshcore-dev/MeshCore/blob/main/docs/cli_commands.md).

## Command Reference

| Command | Parameters | Notes |
|---|---|---|
| `get advert.hops.max` | — | Show max hops for relaying advertisement (ADVERT) packets. Default: `8`. Alias: `flood.max.advert` |
| `set advert.hops.max <N>` | `N`: `0..flood.max` | Limit how far ADVERT packets are relayed. `0` = suppress all advert relay. Clamped to `flood.max`. Repeater and room server. |
| `get group.hops.max` | — | Show max hops for relaying group messages (GRP_TXT / GRP_DATA) |
| `set group.hops.max <N>` | `N`: `0..flood.max` | Limit how far group messages are relayed. `0` = suppress all group relay. Clamped to `flood.max`. **Repeater only.** |
| `get radio` | — | Show current radio parameters as `freq,bw,sf,cr` — frequency (MHz), bandwidth (kHz), spreading factor, coding rate |
| `set radio <freq>,<bw>,<sf>,<cr>` | `freq`: MHz `150..2500`; `bw`: kHz, exact chip step only — **SX1262:** `7.8` `10.4` `15.6` `20.8` `31.25` `41.7` `62.5` `125` `250` `500` · **LR1121:** `62.5` `125` `250` `500`, plus `203.125` `406.25` `812.5` above 1 GHz; `sf`: `5..12`; `cr`: `5..8` | Set all four at once, **comma-separated** (no spaces). Saved and applied without a reboot. Example: `set radio 869.525,250,10,5` |
| `get radio.rxgain` | — | Show the RX gain state, worded like the `set` reply, e.g. `> RX gain on` or `> External FEM LNA on` |
| `set radio.rxgain <mode>` | `off` \| `on` · Heltec V4.3 / T096: `off` \| `int` \| `ext` | `off` = SX1262 Rx power saving gain (lowest RX current). `on` = SX1262 Rx boosted gain. Heltec V4.3 / T096: `off` also bypasses the KCT8103L LNA, `int` = SX1262 Rx boosted gain only, `ext` = KCT8103L LNA only; `on` is another spelling of `int`. Saved and applied immediately. Default: `off` on Heltec V4.3 / T096, `on` elsewhere. |
| `tempradio <freq>,<bw>,<sf>,<cr>,<mins>` | same as `set radio`, plus `mins`: minutes `>0` | Apply radio params temporarily, then revert automatically after `mins`. Not saved to flash. Example: `tempradio 869.525,250,10,5,30` |
| `get rx.duty` | — | Show whether RX duty cycle is on, and the listening windows in use |
| `set rx.duty <on\|off>` | `on` \| `off` | Sleep the receiver between short listening windows to cut idle current by 2-3 mA. `on` uses the windows computed for the spreading factor in use; if none fit the current SF/BW the request is refused and duty cycling stays off. Saved; applied immediately. Default: `off`. See [RX Duty Cycle](README.md#rx-duty-cycle). |
| `get agc.resets` | — | Show how many times the AGC has been auto-reset since boot or last `clear agc.resets`. Returns `n/a (not supported on LR1121)` on LR1121 boards. |
| `clear agc.resets` | — | Reset the AGC auto-reset counter to zero. No-op on LR1121 boards (replies `not applicable on LR1121`). |
| `get screenoff` | — | Show how long the screen stays on. |
| `set screenoff <time>` | `15s` \| `3min` \| `never` | Set how long the screen stays on after a button press, on OLED and TFT screens. Saved; applied immediately. Default: `15s`. Without a display, replies `ERR: no display on this board`. |
| `get einkrefresh` | — | Show after how many screen changes an e-ink screen gets a full refresh. |
| `set einkrefresh <n>` | `1` \| `5` \| `10` \| `15` \| `30` \| `never` | A full refresh cleans an e-ink screen after this many screen changes; `never` turns it off. E-ink boards have this instead of `screenoff`. Saved; applied immediately. Default: `10`. |
| `get tz.offset` | — | Show the timezone as a UTC offset, e.g. `> +7:00`. |
| `set tz.offset <offset>` | `[+\|-]H[:MM]`, `-12:00..+14:00`, minutes `00` `15` `30` `45` | Show times in your timezone, e.g. `set tz.offset 7` or `set tz.offset 5:30`. The clock itself stays UTC; change the offset by hand for daylight saving time. Saved; applied immediately. Default: `+0:00`. |
| `get adc.multiplier` | — | Show the battery voltage calibration multiplier in effect. |
| `set adc.multiplier <value>` | `value`: decimal, e.g. `5.100`; `0` = board default (HT-CT62, XIAO S3 Wio: no default, `0` turns battery reading off) | Fine-tune the battery voltage reading against a meter on the battery terminals. Saved; applied immediately. |
| `get bat.cfg` | — | Show the battery thresholds in effect as `<cutoff>,<max>` in volts. |
| `set bat.cfg <cutoff>,<max>` | two values in volts (decimal point, e.g. `3.4`), **comma-separated**; `0` in either slot = board default | `cutoff`: the node deep-sleeps below it (default `3.4` on most boards, keeps ~10 % of the charge in reserve so deep sleep can keep checking the battery; settable down to `2.9` for headroom on other battery chemistries) and wakes on its own once the battery has recovered above it; `max`: the pack's full-charge voltage, up to `5.5`. Batteries other than Li-ion / LiPo are used at your own risk. Example for 2S LTO: `set bat.cfg 4.4,5.4`. |
| `get bat.wake` / `set bat.wake on\|off` | `on` \| `off` | Heltec T114 only. `on` (default): the node wakes on its own from low-battery sleep once the battery recovers. On a T114 V2.0, staying ready for this wake draws about 0.5 mA during the sleep; with `off` the board sleeps without it. Saved and applied immediately. |
| `get sensors` | — | Show the GPS module, I2C sensors and RTC chip the node detected, e.g. `GPS, BME280, RV3028 (0x52)`, or `none`. |
| `get gps.interval` | — | Show GPS update interval. Returns `always on` if `0`. |
| `set gps.interval <s>` | `s`: seconds `1..86400`, or `0` = GPS always on (no sleep) | Set how often the GPS wakes up to update location. Applied immediately and saved. Default: `10`. |
| `get gps.minsat` | — | Show how many satellites GPS needs before it reports a valid fix |
| `set gps.minsat <n>` | `n`: `4..24` | Set how many satellites GPS needs before reporting a valid fix. Higher = more reliable, but may take longer to get one. Applied immediately and saved. Default: `6`. |
| `get gps.hdop` | — | Show the accuracy threshold (HDOP ×10 — lower number means stricter/more accurate) GPS requires before reporting a valid fix |
| `set gps.hdop <n>` | `n`: `5..250` (HDOP×10, e.g. `20` = HDOP 2.0) | Set how accurate a position must be before GPS reports a valid fix. Lower = stricter/more accurate but may take longer; higher = looser/faster but less precise. Applied immediately and saved. Default: `20` (HDOP 2.0). |
| `get gps.mode` | — | Show current GNSS constellation selection. *(Heltec V4 / T096 / T114 / E213 / V3 / E290 / Wio Tracker L1 / T-Echo only)* |
| `set gps.mode <n>` | **Heltec V4, T114, Wio Tracker L1, T-Echo:** `1`=GPS `2`=GPS+BDS `3`=GPS+GLO `4`=GPS+BDS+GLO (default `4`) · **T096:** `1`=GPS-L1 `2`=All-sys-L1 `3`=All-sys+QZSS-dual (default `3`) · **E213 / V3 / E290:** `1`=GPS `2`=GPS+BDS `3`=GPS+BDS+GLO+GAL `4`=GPS+BDS+GLO+GAL+QZSS (default `4`; only takes effect on a confirmed ATGM336H-6N module, tested via M5Stack's Unit GPS v1.1) | Select GNSS constellation preset. Saved to flash; takes effect on next GPS on. |
| `get bridge.type` | — | Show the bridge type: `espnow` or `udp` on ESP32 boards. |
| `set bridge.type <espnow\|udp>` | `espnow` \| `udp` | ESP32 only. `udp` runs the bridge over your own WiFi network (set with `wifi.ssid` / `wifi.pwd`) and keeps the node joined to it, so the portal stays open while bridging. Repeaters on the same network find each other by themselves. Default: `espnow`. |
| `get bridge.enabled` | — | Show whether the bridge is currently enabled |
| `set bridge.enabled <on\|off>` | `on` \| `off` | Enable/disable the bridge. Takes effect immediately — no reboot. |
| `get bridge.peer` | — | ESP-NOW: show this repeater's own address and the one it paired with. The peer shown here must be the self shown on the other repeater — otherwise they are not talking to each other. UDP: show the peer address set with `set bridge.peer`, or `off`. |
| `set bridge.peer <ip>\|off` | `ip`: IPv4 address \| `off` | UDP only. Send to this one repeater instead of the other repeaters on your network (up to 8), e.g. one on another network reached through a VPN between the two routers. Set it on both repeaters. Default: `off`. |
| `get bridge.port` / `set bridge.port <n>` | `n`: `1..65535` | UDP only. The UDP port, the same on both sides. Default: `5000`. |
| `get bridge.status` | — | UDP only. Show this repeater's address, packets sent / received / failed, and the other repeaters heard in the last 50 s, e.g. `> self 192.168.1.68:5000 tx 12 rx 9 drop 0 peers 1: 192.168.1.36 4s`. |
| `get bridge.channel` | — | Show the WiFi channel the bridge uses |
| `set bridge.channel <n>` | `n`: `1..14` | ESP-NOW only. Set the WiFi channel. Must match on both sides of the bridge. Default: `1`. |
| `get bridge.secret` | — | Show the shared secret used to obfuscate bridge traffic |
| `set bridge.secret <text>` | `text` | Set the shared secret used to obfuscate bridge traffic. Must match on both sides of the bridge. |
| `get bridge.tx` | — | Show the ESP-NOW bridge 2.4 GHz TX power in dBm, with the accepted range |
| `set bridge.tx <dbm>` | `dbm`: `2..20` | Set the ESP-NOW bridge TX power. Rounded to the nearest hardware step (`2, 5, 7, 8, 11, 13, 14, 15, 16, 18, 20` dBm); `0` or less = minimum. Applied immediately — no reboot. Also settable on the config portal. Default: `20`. |
| `get bridge.delay` | — | Show the delay applied to packets arriving over the bridge |
| `set bridge.delay <ms>` | `ms`: `0..10000` | Delay before a bridged packet is handed to the mesh, guarding against collision with the original LoRa packet. Set `0` when the two segments cannot hear each other, which is the usual case. Default: `500`. |
| `get bridge.source` | — | Show which packets get bridged: `logTx` (transmitted) or `logRx` (received) |
| `set bridge.source <tx\|rx>` | `tx` \| `rx` | Select which packets get bridged. Default: `tx`. |
| `start ota sta` | — | Start the OTA update on your own WiFi network (set with `wifi.ssid` / `wifi.pwd`) instead of the `MeshCore-OTA` hotspot. The reply gives the network joined and the address to open, e.g. `Started: WiFi 'HomeWiFi' (ch7, -47 dBm), http://192.168.1.68 or http://meshcore-xxxx.local`, where `xxxx` is the first 2 bytes of the node's public key. If the node cannot join, the reply says why and the node keeps running. `start ota` and `start ota sta` switch between the two at any time. ESP32 only. |
| `get wifi.ssid` | — | Show the WiFi network used by `start ota sta`. ESP32 only. |
| `set wifi.ssid <ssid>` | `ssid`: max 32 chars | Set the WiFi network used by `start ota sta`. Saved. ESP32 only. |
| `get wifi.pwd` | — | Show its password. Alias: `get wifi.password`. ESP32 only. |
| `set wifi.pwd <password>` | `password`: max 64 chars | Set its password. Saved. Alias: `set wifi.password`. ESP32 only. |
| `get wifi.static` | — | Show the static IP, mask, gateway and DNS, or `off` when the router gives the address. ESP32 only. |
| `set wifi.static <ip> <mask> <gateway> <dns>` | All four, IPv4 addresses separated by spaces | Use a fixed IP on the network of `wifi.ssid`, e.g. `set wifi.static 192.168.1.50 255.255.255.0 192.168.1.1 192.168.1.1`. Used from the next `start ota sta`. Saved. ESP32 only. |
| `set wifi.static off` | — | Let the router give the address again. ESP32 only. |
| `wifi scan` | — | List the WiFi networks the node hears, strongest first, with signal and channel, e.g. `*HomeWiFi -53 ch7, Neighbor -71 ch1`. The network set in `wifi.ssid` comes first, marked `*`, or shows as `not seen`. ESP32 only. |
| `stop ota` | — | Close the portal without a reboot. Refused while a firmware upload runs. ESP32 only. |
| `get ota` | — | Show whether the portal runs, e.g. `> sta 192.168.1.57, keeps running` (on your own WiFi network with `ota.idle off`), `> ap 192.168.4.1, closes in 412 s` (on the `MeshCore-OTA` hotspot), `> sta joining, keeps running` (still joining your WiFi network after a reboot), `> ap 192.168.4.1, receiving firmware` (an upload in progress) or `> off`. ESP32 only. |
| `get ota.idle` | — | Show the portal idle timeout in minutes, or `off`. ESP32 only. |
| `set ota.idle <min>\|off` | `min`: `1..240` \| `off` | Close the portal after `min` minutes with no web request, on both the `MeshCore-OTA` hotspot (`start ota`) and your own WiFi network (`start ota sta`). Until someone logs in, the portal waits at least 10 minutes. `off` keeps the portal running on your own WiFi network and starts it again after a reboot; the `MeshCore-OTA` hotspot still closes after 10 minutes. `off` is refused while the ESP-NOW bridge is on; while the UDP bridge or MQTT is on it stays `off`. Saved. Default: `10`. ESP32 only. |
| `get mqtt` | — | Show the MQTT observer state and the counts since boot, e.g. `> up, sent 1520, skipped 0, failed 0`. States: `off`, `needs mqtt.server and mqtt.iata`, `waiting for WiFi`, `waiting for the clock`, `connecting`, `up`, `retry in 40s`. `skipped`: packets heard faster than they could be sent. Repeater on ESP32 boards except the Heltec HT-CT62, like every `mqtt` command below. |
| `set mqtt <on\|off>` | `on` \| `off` | Send every packet the repeater hears, and its own adverts, to the MQTT broker, over your own WiFi network (set with `wifi.ssid` / `wifi.pwd`). While it is on, the repeater stays joined to that network and `ota.idle` stays `off`. Refused while the ESP-NOW bridge is on. Default: `off`. |
| `set mqtt.preset <name>` | `analyzer-eu` \| `letsmesh-eu` \| `letsmesh-us` \| `meshcoretel` | Fill in the server and the login of a known broker: meshcore-analyzer.eu, letsmesh.net (EU or US), meshcoretel.ru. |
| `get mqtt.server` / `set mqtt.server <uri>` | `mqtt://`, `mqtts://`, `ws://` or `wss://` + `host[:port][/path]` | Broker address, max 95 chars, e.g. `wss://mqtt.example.org:443/mqtt`. |
| `get mqtt.auth` / `set mqtt.auth <jwt\|user>` | `jwt` \| `user` | `jwt`: log in with a token signed by the node's key, as meshcore-analyzer.eu and letsmesh.net ask. `user`: `mqtt.user` and `mqtt.pwd`, or none when they are blank. Default: `user`. |
| `get mqtt.user` / `set mqtt.user <name>\|off` | max 32 chars | User name for `mqtt.auth user`. |
| `get mqtt.pwd` / `set mqtt.pwd <password>\|off` | max 64 chars | Password for `mqtt.auth user`. `get` only shows whether one is set. |
| `get mqtt.owner` / `set mqtt.owner <key>\|off` | 64 hex digits | Optional for `jwt`: the owner's public key, which some networks use to link the repeater to you. |
| `get mqtt.email` / `set mqtt.email <address>\|off` | max 64 chars | Optional for `jwt`: the owner's email. |
| `get mqtt.iata` / `set mqtt.iata <code>` | 2..8 letters or digits | Region code in the topics, usually the IATA code of the nearest airport, e.g. `SGN`. Nothing is sent until it is set. |
| `get mqtt.interval` / `set mqtt.interval <min>` | `1..60` | Minutes between status messages (online, battery, uptime, packet counts). Default: `5`. |
| `neighbors` | — | More in its reply: a neighbour is also heard on the flood packets it relays, and a repeater whose key is unknown is listed by its path hash, 2-6 hex digits instead of 8, e.g. `05B5:22:49`. Newest first. **Repeater only.** |
| `stats-save` | — | Save the statistics, neighbours and packet list kept in RAM to flash, so that they survive a power loss or a flash over USB. Replies `OK - <size> B` when done. Takes 6-8 s, in which the repeater does not relay. A firmware update through the portal does it by itself. ESP32 only. **Repeater only.** |

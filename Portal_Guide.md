# Web Portal Guide

ESP32 boards have a web portal for settings and firmware updates. On a repeater it also shows the repeater's statistics. nRF52 boards have no portal.

## Table of Contents
- [Open the portal](#open-the-portal)
- [Close the portal](#close-the-portal)
- [Repeater: Stats tab](#repeater-stats-tab)
- [Repeater: statistics of your other repeaters](#repeater-statistics-of-your-other-repeaters)
- [Repeater clock](#repeater-clock)
- [Settings tab](#settings-tab)
- [Update tab](#update-tab)
- [Companion portal](#companion-portal)

## Open the portal

| Command | Connect to | Open |
|---|---|---|
| `start ota` | WiFi `MeshCore-OTA` | `192.168.4.1` or `meshcore.local` |
| `start ota sta` | your own WiFi network, set with `wifi.ssid` / `wifi.pwd` | the address in the reply, e.g. `http://192.168.1.57` or `http://meshcore-1a2b.local` |

On a companion, **Start OTA** and **Start OTA STA** in Settings do the same.

Log in with the admin password on a repeater or room server, or with the password set by `set portal.password` on a companion.

The label beside the name shows the node type: **Companion**, **Repeater** or **Room Server**.

## Close the portal

*Repeater, Room Server*

- Closing the portal does not reboot the node. Only a firmware update does.
- **Idle Close (min)** in the **Portal** section of the Settings tab sets how many minutes after the last open page is closed the portal closes. The default is 10. Until someone logs in, the portal waits at least 10 minutes, so a shorter value leaves time to open the page and type the password.
- `0` keeps the portal running on your own WiFi network (`start ota sta`), also after a reboot. The `MeshCore-OTA` hotspot still closes after 10 minutes.
- While the UDP bridge or MQTT is on, Idle Close stays `0`: both need the WiFi network.
- The top right of the page shows which applies: `Closes 10 min after the last page is closed` or `Portal keeps running`.
- **Log out** ends your session and closes the portal, unless it is set to keep running.
- `stop ota` closes the portal at once. `get ota` shows whether it is running.

## Repeater: Stats tab

*Repeater — ESP32 boards*

The portal of a repeater opens on the Stats tab. **24 h**, **14 days** or **All** sets the range of every chart. **All** shows everything the repeater holds, RAM and flash, and takes a few seconds longer to load. The page updates by itself every 30 seconds.

![Stats tab, top of the page](images/portal_guide/portal_stats_overview.png)

The boxes at the top show the battery, the noise floor, the share of the last hour spent receiving and transmitting, the TX queue and the uptime. Click a box for its chart. On your own WiFi network, the line under the repeater name also shows the WiFi network name, signal and channel.

![Airtime utilization](images/portal_guide/portal_stats_airtime.png)

**Airtime utilization** shows the share of time the radio received and sent, by type of packet. Click a bar to see what used the most airtime in that hour. A red dashed line marks a power loss or the start of the data, a grey dashed line a reboot. Point at a line to see why the repeater restarted, e.g. `Brownout (supply voltage too low)`. The **Uptime** tile shows the reason of the last reboot.

![Top entries by airtime](images/portal_guide/portal_stats_top.png)

**Top entries by airtime** lists the channels, senders and repeaters on the path that used the most airtime. **vs average** compares it with their usual daily airtime. With [other repeaters](#repeater-statistics-of-your-other-repeaters) added, click a name, here or under **Airtime above average** (see below), to see its airtime per hour at each of them.

The other sections:

| Section | Shows |
|---|---|
| **Airtime above average** | Channels, senders and repeaters that used at least **Ratio** times their usual daily airtime in the last 24 hours, and at least **Min Airtime**. Both are set in the **Stats** section of the Settings tab. A monitored node is shown with the Center's Ratio and Min Airtime |
| **LoRa logins** | Login requests to this repeater received over LoRa |
| **Signal and errors** | SNR distribution, RSSI, packets received / sent, duplicates, receive errors, failed transmissions |
| **Not repeated** | Flood packets this repeater did not repeat, by the setting that stopped them. This shows whether a hop limit actually cuts traffic |
| **Neighbours** | Repeaters heard directly (advert, discovery or packet path), with their SNR per hour |
| **Sensors** | Sensor values, one sample every 10 minutes, see below |
| **UDP bridge** | While the UDP bridge is on: this repeater's address, packets sent and received, and the other repeaters heard in the last 50 s |
| **MQTT observer** | While MQTT is on: the broker, the region and the state, e.g. `up`, with the messages sent |
| **Packets** | The last packets received and sent, see below |

![Sensors on the Stats tab](images/portal_guide/portal_stats_sensors.png)

**Sensors** appears when [I2C sensors](Hardware_Wiring_Guide.md#i2c-sensors-and-cardkb) are connected. Each value has its own box: channel, sensor, what it measures, the latest value and a chart of the range. The repeater takes a sample every 10 minutes; the values are the same as in a telemetry response. Click a box for the full chart with the lowest, average and highest value. A monitored node shows its sensors too.

![UDP bridge on the Stats tab](images/portal_guide/portal_stats_udp_bridge.png)

![MQTT observer on the Stats tab](images/portal_guide/portal_stats_mqtt.png)

### Packets

The **Packets** section lists the last packets the repeater received and sent, whole, newest first. Press **Load** to fill it; **Auto refresh** adds new packets every 5 seconds. The list shows the newest 500.

| Column | Shows |
|---|---|
| **Time** | When the packet was received or sent |
| **Direction** | `RX` received, `TX` sent, `TX fail` could not be sent |
| **Type**, **Route** | Packet type (advert, channel message, direct message, trace...) and `Flood`, `Direct`, `Transport flood` or `Transport direct` |
| **Length**, **SNR**, **RSSI** | Size in bytes; signal of a received packet |
| **Path** | The hops of the path; for a trace, each hop with the SNR it received the trace with |
| **Info** | The name in an advert, the tag of a trace |
| **Note** | `dup` heard again, `relayed` / `relay` received and then repeated by this repeater, `own` sent by this repeater itself |

Click a row for the raw packet and its payload in hex, with **Copy raw**. A `Reboot` row marks where the repeater restarted, with the reason when it is known.

**Download CSV** saves every packet the page has loaded since **Load**, also those **Auto refresh** added, one per line: `time`, `direction`, `snr` (dB), `rssi` and `raw` (the whole packet in hex). SNR and RSSI are empty for sent packets.

The repeater keeps 28 KB of packets in RAM (14 KB on the Heltec HT-CT62), so how many depends on their length. The list survives a reboot and a firmware update through the portal, not a power loss. It is not shown for monitored nodes.

### History in RAM and flash

The repeater keeps the last 14 days of statistics in RAM. They survive a reboot and a firmware update through the portal. Each hour is also saved to flash when it ends, with everything the Stats tab shows of it: airtime and packets, top entries, sensors, dropped packets and neighbour SNR. The files hold up to 31 days, in four files. When they are full, the oldest file is deleted as a whole, so the oldest quarter of the history goes at once: the flash keeps **23 to 31 days**, on every flash size (4 MB boards included: Heltec HT-CT62, Waveshare LR1121, EBYTE EoRa-HUB).

A repeater on a very busy mesh may keep fewer days.

> **Before you unplug the repeater or flash it over USB, run `stats-save` and wait for `OK`.** Do not reboot it in between. Unplugging the repeater or flashing it over USB clears its RAM. Only the hourly summaries saved in flash come back. Everything else is kept in RAM only and is lost: the statistics since the last hourly save, the detail of the last 24 hours, the neighbours and the packet list. `stats-save` writes them to flash too. Send it from the Command Line of the app.
>
> Repeaters on nRF52 boards have no `stats-save`: they keep their statistics through a reboot and a flash over USB. After a power loss only the hourly summaries of the last 48 hours come back from flash.

### Save the history and view it later

The repeater forgets its oldest statistics as new ones come in. To keep them longer, save them to your computer from time to time, for example every two weeks.

- **Export JSON** at the bottom of the Stats tab saves everything the repeater shown holds, RAM and flash, to one file named `<repeater name>_stats_<date>_<time>.json`. To save a monitored repeater, pick it in the **Repeater** list first.
- **Open file** shows a saved file on the Stats tab as the repeater looked when the file was saved: **24 h**, **14 days** and **All** end at that moment, and every chart and list works as with live data. A note at the top says that a saved file is shown. **Export JSON** and the packet list are hidden meanwhile.
- **Back to live** returns to the repeater's live data.
- To view saved files without connecting to the repeater, save the Stats page itself in the browser (Ctrl+S). Opened from your computer, that page asks for a saved file.

## Repeater: statistics of your other repeaters

*Repeater — ESP32 boards, except the Heltec HT-CT62*

One repeater, the **Center**, can request the statistics of up to 16 other repeaters over LoRa and show them on its Stats tab. These are its **Monitored nodes**. A monitored node can be any board, nRF52 included, and must run this firmware.

1. Add the repeater in the **Repeaters** section of the Center's Stats tab. The key field lists the repeaters heard nearby.
   - **Your own repeater:** enter its public key and its admin password, then press **Add**. The password is sent once to log in and is not stored. The Center then lowers its own role on that repeater to read-only, so it can only request statistics; if Add shows `login ok, setperm unconfirmed`, add again with the password. **Add** waits for the login over LoRa, up to about a minute, and then shows **Logged in** or why it failed; a repeater whose login fails is not added. Add again with the password to log in to a repeater already in the list.
   - **Someone else's repeater:** never ask for its admin password. Send its owner the Center's public key (Settings tab, **Public Info**). The owner runs `setperm <Center's public key> 1` on the repeater, which gives the Center the same read-only role. Then enter the repeater's public key, leave the password blank and press **Add**. The owner takes the access back with `setperm <Center's public key> 0`.
2. On the Center's Settings tab, set **Requests to Monitored Repeaters** in the **Stats** section, from `Every hour` to `Every 6 h`.

How the Center asks:

- The Center asks only when its clock is set, from the app, NTP or GPS.
- **First request (flood):** the Center sends the request as a flood. The monitored node answers with one short packet, also as a flood, without data yet. The Center then sends the path back to the monitored node, so both know the route, and keeps it, also across reboots. Data is only ever sent direct.
- **Next requests (direct):** request and answer go direct along that path. Each request asks for everything since the newest data the Center holds, up to 6 hours at a time. The monitored node answers in a few short packets; missing ones are asked for again, direct.
- **No answer within 30 seconds:** the Center asks once more, direct. Still no answer: it sends one flood request to find a new path, as the first time.
- After 3 failed rounds in a row, that flood is sent at most once every 6 hours. Data missed in a failed round is fetched at the next successful one.

![Repeaters section](images/portal_guide/portal_stats_repeaters.png)

The **Repeaters** section shows, for each monitored node, how recent its newest data is, the last request and how long the Center transmitted for the requests. **Remove** deletes the monitored node and its data.

Click a monitored node's name, or pick it in the **Repeater** list at the top, to show its statistics. A monitored node appears there once the Center has received statistics from it. The name then carries the **Monitored node** label; on the Center's own statistics, its name carries the **Center** label.

![A monitored node](images/portal_guide/portal_stats_monitored.png)

The statistics of the monitored nodes are kept in the Center's flash, shared between them. The more monitored nodes, the fewer days of each. The **Repeaters** section says how many days are kept. At least:

| Flash size of the Center | Boards | 1 monitored node | 4 monitored nodes | 16 monitored nodes |
|---|---|---|---|---|
| 16 MB | Heltec V4, Vision Master E213, E290 | 20 days | 20 days | 17 days |
| 8 MB | Heltec V3, Wireless Paper, XIAO ESP32S3 | 20 days | 20 days | 6 days |
| 4 MB | Waveshare LR1121, EBYTE EoRa-HUB | 16 days | 4 days | not possible: 8 monitored nodes at most |

The requests take airtime. Transmit time per day for each monitored node, measured at SF8, 62.5 kHz, CR 4/5:

| Requests to Monitored Repeaters | Center (the requests), s/day | Monitored node (the answers), no sensors, s/day | Monitored node, 8 sensor values, s/day |
|---|---|---|---|
| Every hour | 7 | 26 | 40 |
| Every 3 h | 2 | 16 | 24 |
| Every 6 h | 1 | 14 | 20 |

At most 47 s per day together, under 0.06 % of the day. The Center transmits its share once for each monitored node.

When the Center and a monitored node do not hear each other directly, every repeater that relays the request and the answer transmits them again. The table counts rounds that succeed the first time: repeated requests and floods come on top.

## Repeater clock

*Repeater*

While the portal runs on your own WiFi network (`start ota sta`), a repeater on an ESP32 board sets its clock over NTP from `pool.ntp.org`. The network must reach that name: the public NTP pool over the internet, or an NTP server on your network that your DNS answers that name with.

The [Center](#repeater-statistics-of-your-other-repeaters) sends its time with each request, when its own clock was set over NTP in the last 24 hours or comes from GPS. The monitored node, on any board, then sets its clock to it.

## Settings tab

*Companion, Repeater, Room Server*

![Settings tab](images/portal_guide/portal_settings.png)

The sections depend on the node type and the board. **Save** stores the changes, **Save and reboot** stores them and reboots. A setting that needs a reboot says so.

**Private Key** under Public Info shows the node's identity key. Paste another key and Save to change it: the public key changes too, and the node shows up as a new contact on the mesh. A repeater or room server uses the new key after a reboot, a companion at once.

On a repeater, the **Bridge** section has **ESP-NOW Enabled** and **UDP Enabled**: ticking one clears the other. Leave **UDP Peer IP** blank to reach the other repeaters on your network, up to 8 of them. **UDP Port** is 5000 by default and must be the same on both sides.

![Bridge section with UDP on](images/portal_guide/portal_settings_bridge.png)

On a repeater (ESP32 boards, except the Heltec HT-CT62), the **MQTT Observer** section sends every packet the repeater hears, and its own adverts, to an MQTT broker over your own WiFi network. **Broker** fills in the server and the login of meshcore-analyzer.eu, letsmesh.net or meshcoretel.ru. For a broker you host yourself, pick **Other**, type its **Server**, set **Login** to **User and password** and fill in **User** and **Password** (both blank if the broker takes anonymous logins). **Region** is required, usually the IATA code of the nearest airport. Tick **MQTT Enabled** and Save. **State** shows whether it is connected. MQTT and **ESP-NOW Enabled** cannot be on together.

![MQTT Observer section](images/portal_guide/portal_settings_mqtt.png)

On a repeater or room server, the **WiFi STA** section sets your own WiFi network, the one `start ota sta`, the UDP bridge and MQTT join. Leave **Static IP** blank to get the address from the router, or fill in **Static IP**, **Subnet Mask**, **Gateway** and **DNS** together. The changes apply the next time the node joins the network.

On a repeater or room server, **Timezone** in the **Display** section sets the UTC offset of the clock under the node name and on the node's screen. With an OLED or TFT screen the section also has **Screen Off**, how long the screen stays on after a button press: **15 s**, **3 min** or **Never**. With an e-ink screen it has **Full Refresh After** instead: how many screen changes before a full refresh cleans the screen, or **Never**.

**Backup** saves one file with the node's identity (private key), all settings and the passwords. **Restore** loads such a file.

## Update tab

*Companion, Repeater, Room Server*

![Update tab](images/portal_guide/portal_update.png)

**Flash Firmware** takes the plain `<name>.bin` file, not the merged one. The portal checks that the file is for this board and node type before it flashes. The node reboots into the new firmware after the upload.

## Companion portal

*Companion — ESP32 boards*

The companion portal has the Settings and Update tabs. It closes 10 minutes after the page was last used, and the companion reboots. Any button press on the companion also leaves the portal.

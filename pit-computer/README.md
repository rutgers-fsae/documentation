# Pit Computer

## Necessary Functionality
1. Weather Station
    - Wind direction sensor
    - Wind speed sensor
    - Adafruit humidity sensor 
    - GPS module with PPS (sets the Pi's clock)
2. Remote Telemetry & Web Dashboard
    - Receive down-sampled 5Hz data from the car and display a live-updating dashboard 
    - Transmit CAN frames to the car to remotely change parameters 
3. Battery powered
    - AA? D? LiPo/LiFo?

### Weather Station
- Record data from:
    1. wind speed sensor
    2. wind direction sensor
    3. adafruit bme680
- each sensor should have its own systemd daemon which:
    1. starts on boot
    2. time stamps data with the system clock, in UTC (see [Time Sync](#time-sync))
        - whether or not each daemon writes to its own csv or to a shared one (via a producer/consumer setup) is irrelevant

#### Time Sync
All pit and car data shares one time series: **UTC**. The pit and car each get it from their own GPS receiver, so no sync signal is sent between them.

- **Pit clock:** a GPS module with a PPS output, connected to the Pi, sets the system clock through `gpsd` and `chrony`. This must work with no internet
    - module: [Adafruit Ultimate GPS HAT](https://www.adafruit.com/product/2324) (Pi 3/4). It uses the Pi's hardware UART, and its PPS output is on GPIO 4 by default, so sensors must not use those pins and the RFD900x must connect over USB
    - the antenna needs a clear view of the sky
- **Weather daemons:** only read the system clock. They do not handle GPS or PPS themselves
- **Every pit CSV row includes:**
    - `utc_ns`: when the sample was taken, in ns since 1970-01-01 UTC
    - `monotonic_ns`: the Pi's monotonic clock, so rows logged before the first GPS fix can be corrected afterward
    - `clock_synced`: `1` if `chrony` was synced to GPS at that moment, otherwise `0`
- **Logging never waits for a GPS fix**
- **DAQ boards:** get UTC from the STM32 over CAN (see [UTC time CAN frame](#utc-time-can-frame))
- **Car data:** each `TELEMETRY` packet carries the UTC time of its sample. The pit logs that and its own receive time, and uses the sample time to line up data

> [!IMPORTANT]
> (Bench testing) Success Criteria:
> 1. Every sensor has its own daemon; unplugging or killing one does not interrupt logging from the others
> 2. After 10 consecutive power cycles, every daemon is running within 60 s of power-on with no manual steps
> 3. A 2-hour recording has no gap longer than 1 s from any sensor, and pulling the power mid-recording loses at most the last 5 s of data
> 4. After a cold boot with no internet and a clear view of the sky, `chronyc sources` shows the GPS PPS as the selected source, and `chronyc tracking` shows a system time offset under 10 ms
> 5. Rows logged before the GPS fix have `clock_synced` = `0`, and rows after it have `1`
> 6. With the vectorNav's PPS output temporarily wired to a spare Pi GPIO, each pulse lands within 10 ms of a whole second on the Pi's clock (check that the output is 3.3 V or lower before connecting it; USB does not carry the pulse)

### Remote Telemetry/Web Dashboard
- the pit computer should _receive_ packets of down-sampled data (around 5Hz) from the car (via RFD900x)
- the received remote data, and the locally collected data, should be displayed on a local web server
    - extend the existing dashboard ([rutgers-fsae/pi-dashboard](https://github.com/rutgers-fsae/pi-dashboard)), do not build a new one. It already has the live position plot, start/stop controls, lap controls, CSV downloads, and operator PIN
    - end-users should be able to start and stop "sessions" from the pit dashboard. Starting or stopping a session does the same to every weather station log **and** the custom data acquisition (DAQ) boards on the car, using a [CAN signal](#session-can-signal)
        - pit logging starts/stops immediately, even if the car is out of range
        - the dashboard shows whether the car has confirmed the change, and warns if the car's session does not match the pit's
- the pit computer should also be able to _transmit_ CAN frames to the RFD900x on the car, to allow for remote control of certain parameters
- all radio traffic uses the [radio protocol](#radio-protocol) below

> [!IMPORTANT]
> Success Criteria:
> 1. After 10 consecutive power cycles, the Pi's Wi-Fi network is up and the dashboard loads from a phone or laptop within 60 s of power-on, with no internet connection
> 2. The web server runs as a systemd daemon and restarts by itself within 10 s of being killed
> 3. Every weather station channel and every field in the `TELEMETRY` packet is shown, updating at least 4 times per second for car data
> 4. Car data is marked stale within 2 s of the radio being unplugged, and recovers without a restart when it is plugged back in
> 5. At least 95% of `TELEMETRY` packets arrive over a 10-minute test at 50m 
> 6. Starting and stopping a session 20 times creates 20 matching recordings on the pit and on every DAQ board, and the car acknowledges each change within 3 s while in range
> 7. If a session is started with the car radio off, pit logging still starts and the dashboard shows the car as not synced; when the radio is turned on, the car joins the session within 5 s
> 8. After setting start/finish from the pit dashboard, driving (or replaying) 5 laps counts exactly 5 laps, including with 5% of packets dropped
> 9. A completed session's pit CSVs can be downloaded from the dashboard and opened without errors
> 10. An allowed CAN frame sent from the pit appears on a bench CAN bus with the same ID and data; a frame that is not on the allowlist never does

### Radio Protocol
A small binary protocol over the RFD900x pair, which acts as a transparent serial link. There is no Pi on the car: the car side is a PCB with an STM32 wired to an RFD900x.

```
vectorNav --UART--> STM32 <--UART--> RFD900x  ~~~  RFD900x <-> pit Pi <-> browser
                      ^
                      v
                   CAN bus <-> DAQ boards
```

- **STM32 (car):** sends `TELEMETRY` and `CAN_DATA`, carries out `COMMAND` and `CAN_TX`, and replies with `ACK`. The vectorNav is connected by UART, separate from the radio's UART. Configure it to output `TimeUtc`, INS position and velocity, yaw, acceleration, GNSS fix, and satellite count at 5 Hz or faster. Check the voltage levels: an RS-232 vectorNav port needs a transceiver before the STM32.
- **Pit Pi:** a `radio` daemon reads the packets, logs them to CSV, and does lap timing. It takes the place of the [vectorNav logger](https://github.com/rutgers-fsae/vectorNav) for the dashboard: it publishes the same telemetry JSON and answers the same control commands, so `pi-dashboard` needs few changes.

**Link settings (both radios):** 57600 baud, 8N1, `MAVLINK=0` (raw data), same `NETID`. Pick a `NETID` other than the default.

#### Packet format
All multi-byte values are little-endian, with no padding.

| Field | Type | Notes |
| --- | --- | --- |
| sync | 2 bytes | `0xA5 0x5A` |
| version | u8 | `1` |
| type | u8 | see below |
| seq | u16 | one counter per sender, starts at a random value on boot, wraps |
| len | u8 | payload length, 0-240 |
| payload | `len` bytes | |
| crc | u16 | CRC-16/CCITT-FALSE over `version` through the end of `payload` |

In Python the CRC is `binascii.crc_hqx(data, 0xFFFF)`. On the STM32, use polynomial `0x1021`, initial value `0xFFFF`, no reflection, no final XOR. On both, the ASCII string `123456789` must give `0x29B1`.

If the version, length, or CRC is wrong, drop the packet and search for the next sync **starting one byte after the bad one**. Ignore unknown types.

#### Packet types
| Type | Name | Direction | When |
| --- | --- | --- | --- |
| `0x01` | `TELEMETRY` | car → pit | 5 Hz |
| `0x02` | `CAN_DATA` | car → pit | up to 5 Hz |
| `0x10` | `COMMAND` | pit → car | on user action, or to resync |
| `0x11` | `CAN_TX` | pit → car | on user action |
| `0x12` | `ACK` | car → pit | reply to `COMMAND` and `CAN_TX` |

**`TELEMETRY`** (31 bytes, Python struct `<QIBBBiiHhhh`)

| Field | Type | Unit |
| --- | --- | --- |
| utc_ns | u64 | when the sample was taken, in ns since 1970-01-01 UTC |
| session_id | u32 | last session commanded, running or stopped; `0` if none since boot |
| flags | u8 | bit 0 recording (last state sent to the DAQ boards), bit 1 vectorNav data OK, bit 2 position valid, bit 3 UTC time valid |
| gnss_fix | u8 | vectorNav fix value |
| gnss_sats | u8 | count |
| lat, lon | i32, i32 | degrees × 10⁷ (INS position) |
| speed | u16 | cm/s |
| yaw | i16 | degrees × 100 |
| ax, ay | i16, i16 | m/s² × 100 |

Send `0` for anything unavailable and clear its flag.

> [!NOTE]
> The STM32 fills `utc_ns` from the vectorNav's `TimeUtc` output (a calendar date and time), converted to ns since 1970. Do not use `TimeGps`: it is GPS time, which counts from 1980 and is currently 18 s ahead of UTC. Only set the "UTC time valid" flag once the vectorNav reports that its UTC time, including leap seconds, is valid.

**`CAN_DATA`**: `count` (u8, max 18), then `count` × 13-byte CAN frames holding the latest value of each ID on the telemetry list (`TODO`: list of IDs, with a link to the DBC).

**CAN frame** (13 bytes, `<IB8s`): `id` (u32, bit 31 set for a 29-bit extended ID), `dlc` (u8, 0-8), `data` (8 bytes, zero-padded).

**`COMMAND`**: `cmd` (u8), then its arguments.

| cmd | Name | Arguments | Action on the car |
| --- | --- | --- | --- |
| `1` | `START_SESSION` | session_id (u32, random, not 0) | broadcast the session as recording; does nothing if this `session_id` is already recording |
| `2` | `STOP_SESSION` | session_id (u32, the session being stopped) | broadcast the session as stopped, even if already stopped |

Laps are not radio commands. The pit Pi stores the start/finish position (the car's latest position when the button is pressed) and counts laps from the received positions. At 5 Hz the car can move several meters between packets, so check whether the **path between** two consecutive positions passes start/finish, not just each point, and interpolate the crossing time.

**`CAN_TX`**: one CAN frame.

**`ACK`** (3 bytes, `<HB`): `acked_seq` (u16), `status` (u8): `0` done, `1` failed, `2` not allowed, `3` malformed.

#### Session CAN signal
The STM32 tells the DAQ boards to start and stop with one CAN frame, sent as soon as the state changes and then once per second, so a board that misses a frame or boots late still catches up. CAN ID: `TODO`, `dlc` 5, little-endian.

| Bytes | Field | Notes |
| --- | --- | --- |
| 0-3 | session_id (u32) | |
| 4 | recording (u8) | `1` recording, `0` stopped |

- **DAQ boards:** on `1`, start a new file if the `session_id` is different from the current one, otherwise keep recording. On `0`, close the file. If the signal disappears, keep doing what they were doing.
- **Matching files:** the pit and every DAQ board save the `session_id` with their recordings.
- **STM32 reboot:** do not send this frame until the first session command arrives, so a reboot cannot stop a recording.
- **What an `ACK` means:** the STM32 sent the CAN frame, not that every board is recording. To show that on the dashboard, each DAQ board needs to send its own status frame (`session_id` and recording state), added to the `CAN_DATA` list.

#### UTC time CAN frame
The STM32 also sends UTC to the DAQ boards once per second, so their recordings line up with the pit and telemetry data. CAN ID: `TODO`, `dlc` 8, little-endian.

| Bytes | Field | Notes |
| --- | --- | --- |
| 0-7 | utc_ns (u64) | UTC at the moment the frame is sent, in ns since 1970-01-01 |

- **STM32:** send the time of the latest vectorNav sample plus the time passed since that sample arrived, not the sample time alone. Only send this frame while UTC time is valid; never send `0` or a guess.
- **DAQ boards:** when the frame arrives, log `utc_ns` next to the board's own clock (the one used to time stamp its samples). Sample times are converted to UTC afterward from these pairs, which also corrects for clock drift.
- **DAQ boards never wait for this frame to start recording.** Samples logged before the first one can still be converted, as long as the board has not rebooted.
- **Bench test:** send one CAN frame that two DAQ boards both record. After conversion to UTC, their times for it agree within 10 ms.

#### Rules
- **Retries:** the pit has one command outstanding at a time. If there is no `ACK` within 500 ms, resend the same packet with the **same `seq`**, up to 5 attempts, then show an error.
- **Duplicates:** the STM32 remembers the `seq` of the last `COMMAND` or `CAN_TX` it handled. If it arrives again, it resends the previous `ACK` and does not repeat the action.
- **Staying in sync:** if `TELEMETRY` shows a different session or recording state than the pit's, the pit sends `START_SESSION` or `STOP_SESSION` again with its latest `session_id`, at most once every 2 s. This covers sessions started out of range and STM32 reboots.
- **Lost telemetry:** never resend `TELEMETRY` or `CAN_DATA`; the next packet replaces it.
- **CAN safety:** the STM32 checks every `CAN_TX` against an allowlist in its firmware (ID, length, and min/max values). An empty allowlist blocks everything, and is the default. Allowlist: `TODO`.
- **Access:** sending any command requires the dashboard's operator PIN. `NETID` is not security, so enable the RFD900x's encryption if its firmware supports it.

Test both parsers (Python and STM32) without radios, using the same example packets: a round trip of every packet type, a corrupted byte, a packet split across two reads, and garbage before a valid packet.

### Battery Powered 
- the pit computer (the pi and all its attached peripherals) should be battery powered to allow for portability and long use 
- the type of battery (e.g. AAA/AA/D/LiFo/LiPo/etc) should be decided according to power/current specifications for the entire system

> [!IMPORTANT]
> Success Criteria:
> 1. The Pi and all its peripherals (sensors/radio) are powered only by the batteries
> 2. Runs for 8 hours on one charge/set of batteries while logging every sensor, serving the dashboard, and receiving telemetry
> 3. No Pi undervoltage warnings (`vcgencmd get_throttled` returns `0x0`) after 10 minutes with the radio transmitting continuously at its configured power

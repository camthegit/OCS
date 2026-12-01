# OCS and Feather Shutter Bridge

This note records the working OCS4 / Teensy 4.1, Feather Base, and Feather Remote arrangement and the software path used to report shutter status to the OCS web panel and Alpaca clients such as NINA.

## Command and status flow

```text
OCS web panel / NINA (ASCOM Alpaca)
        │ open / close / stop
        ▼
OCS Roof controller ── RE1 / RE2 outputs ──► Feather Base GPIO1 / GPIO3
                                                   │ ESP-NOW command
                                                   ▼
                                             Feather Remote
                                                   │ ESP-NOW status + battery
                                                   ▼
Feather Base Serial0 TX ──UART──► OCS Serial2 RX (Teensy pin 7)
                                                   │
                                                   ▼
                                      ShutterBridge plugin
                                                   │ virtual roof limits
                                                   ▼
                                    OCS Roof / web / Alpaca state
```

OCS sends movement requests to the Base through its configured roof relays. The Base reads those requests on GPIO1 (open) and GPIO3 (close), then sends sequence-numbered `OPEN`, `CLOSE`, or `STOP` command packets to the Remote over ESP-NOW. The Remote acknowledges each newly handled command immediately. The Base logs the matching ACK on its USB serial monitor and stops retransmitting that command, while continuing to wait for movement status and the final endpoint. The Remote returns status and battery telemetry by ESP-NOW. The Base forwards each status report as a text line such as `MOVING,4.23` or `CLOSED,4.23` on `Serial0`; ACK packets are not forwarded to OCS.

The bridge parses that line, updates OCS's virtual roof-limit states, and updates the remote battery value used by the OCS status display. OCS's normal roof monitor then observes the virtual endpoint and finishes the movement. The Alpaca dome shutter status reads the same OCS roof state, so the web panel and NINA see a consistent result.

## Feather command acknowledgement and standby radio

The ESP-NOW packet now identifies command, status, acknowledgement, and presence messages separately and carries a sequence number. At startup, and again if no Remote packet has arrived for `REMOTE_COMM_TIMEOUT_MS` (3000 ms), the Base sends a harmless `PING` every `PRESENCE_PROBE_MS` (100 ms). The Remote learns the Base MAC from that packet, returns a `PONG`, and immediately reports its current shutter state and battery (rate-limited by `PRESENCE_STATUS_MIN_INTERVAL_MS`, 500 ms). This lets the Base discover the Remote even when no shutter command has been issued, including when the Remote is cycling through light sleep. The Base serial monitor reports each status as `RADIO STATUS: <state> ...`, along with probes, confirmed communication, and link loss.

Movement command retries from the Base use the same sequence. The Remote caches the last handled command so a repeated packet re-sends its ACK without restarting shutter movement. `MOVING` and endpoint status remain separate telemetry; the Base only uses a matching sequence's endpoint or error status to recognize movement completion.

The Base retries commands every `COMMAND_RETRY_MS` (100 ms). `ACK_DEADLINE_MS` (3000 ms) controls a one-time serial warning if no matching ACK has arrived; it does not stop retries. The Base serial monitor prints `RADIO ACK` when an explicit ACK arrives and `RADIO ACK TIMEOUT` if the deadline passes. Presence probes do not operate or stop the shutters.

## Feather firmware source layout

Both Feather projects now keep their `.ino` file as the Arduino `setup()` / `loop()` entry point and place implementation modules under `src/`:

- Feather Base: `BaseController` owns command/input sequencing; `BaseRadio` owns ESP-NOW packet I/O; `BaseConfig.h` contains pins, the Remote MAC, and Base timing constants.
- Feather Remote: `ShutterController` owns shutter state and test-limit simulation; `RemoteRadio` owns ESP-NOW setup, Base-address learning, and packet I/O; `RemotePower` owns the standby sleep cycle; `BatteryMonitor` owns ADC/divider conversion; `RemoteConfig.h` contains pins and Remote settings.
- Each project has a `src/ShutterProtocol.h` with the packet and enum definitions. These two copies must remain identical, and both Feather firmwares must be updated together when the protocol changes.

The Remote test/sleep controls and timing values remain grouped in `RemoteConfig.h` near the top of the configuration. No runtime behavior or pin assignments were intended to change as part of this source organization pass.

The Remote's bench and power settings are grouped near the top of `Feather_Remote.ino`:

- `SHUTTER_TEST_MODE` simulates endpoint inputs; keep motors disconnected while it is true.
- `SHUTTER_SLEEP_ENABLED` independently enables standby sleep, including while test mode is enabled. It currently defaults to `false` so serial debugging and continuous radio availability remain active unless explicitly enabled.
- With sleep enabled, `STANDBY_SLEEP_INTERVAL_MS` is 500 ms and `RADIO_LISTEN_WINDOW_MS` is 100 ms. After each timer wake, firmware starts ESP-NOW and leaves a defined receive window before sleeping again. A received presence probe gets a short `PRESENCE_REPLY_HOLD_MS` (50 ms) so the PONG and status can finish transmitting before sleep resumes.
- The Remote remains awake during shutter movement and for `POST_COMMAND_AWAKE_MS` (1500 ms) after handling a command. In test mode, simulated movement also runs awake.

At 500 ms sleep plus a 100 ms receive window, the nominal standby cycle is about 600 ms, plus radio startup. The Base's 100 ms discovery probes repeatedly overlap that window. The Base repeats a pending command every 100 ms until ACK, also allowing a request to overlap a receive window. The 3000 ms ACK deadline only warns; command retries continue. These intervals should be verified on hardware, especially at the intended radio range. No radio protocol can guarantee delivery through a persistent link failure; the serial timeout and repeated probes make non-delivery visible while preserving retries.

## Alpaca Switch battery sensor

`ALPACA_REMOTE_BATTERY_SWITCH` enables two read-only switches: the variable sensor **Remote Feather Battery Voltage**, followed by the boolean **Remote Feather Battery Telemetry Available** switch. They are appended after the configured relay and lighting switches, preserving their existing IDs. In the current configuration they follow two power switches and two room-light switches, so voltage is switch ID 4 and availability is ID 5 (IDs start at 0); clients should query `GetSwitchName` rather than assume those IDs if the configuration changes.

- `CanWrite` is false for both switches. Attempts to set either return an invalid-operation error.
- `GetSwitchValue` for the voltage sensor returns the latest remote voltage in volts, with a declared range of 0–5 V and 0.01 V step. If no valid voltage has arrived, or telemetry has been stale for more than 5 seconds, it returns **0 V** and does not raise an Alpaca error.
- `GetSwitchValue` for telemetry availability returns **1** when a valid, fresh battery reading is available and **0** otherwise. Its boolean `GetSwitch` method returns the same state.
- The voltage sensor's boolean `GetSwitch` method returns false at 0 V and true above 0 V, as required for the boolean companion method on a variable sensor. Use the availability switch to distinguish a missing reading from a measured zero.

This uses ASCOM Switch's read-only sensor model: `CanWrite=false` identifies sensors, `GetSwitchValue` supplies the variable numeric reading or availability state, and clients can discover them by name. [ASCOM Switch interface guidance](https://ascom-standards.org/newdocs/switch-faq.html)

## Serial and board connections

- The OCS4 host-board connector is labelled **Serial3**, but the user's board trace found it wired to Teensy 4.1 pins **7 and 8**. Those Teensy pins are **Serial2 RX and TX**, respectively; the plugin therefore owns `Serial2` at **115200 baud**.
- Connect Feather Base **Serial0 TX** to OCS **Serial2 RX, Teensy pin 7**, and connect the boards' grounds. The ShutterBridge currently receives telemetry only; OCS Serial2 TX, Teensy pin 8, is not used by this plugin.
- OCS `ROOF_MOTOR_OPEN_RELAY` is configured as relay 1 and `ROOF_MOTOR_CLOSE_RELAY` as relay 2. The OCS4 pin map assigns those relay outputs to Teensy pins 24 and 25. The Feather Base firmware reads its open and close requests on **GPIO1** and **GPIO3**, configured with pull-downs; a HIGH requests the corresponding direction.
- The command wiring is assumed to provide a Feather-safe logic level at GPIO1/GPIO3. Do not connect a higher-voltage relay output directly to an ESP32-S3 GPIO; use the intended isolated or level-limited interface.
- The Base's ESP-NOW peer address is configured in `Feather_Base.ino`. It must match the Feather Remote's active MAC address.
- The Base uses `Serial0` at 115200 baud for telemetry to OCS and USB `Serial` at 115200 baud for its debug console. USB debug is explicitly initialized with `Serial.begin(115200)`. Both Feather projects default `STARTUP_GRACE_MS` to 0; increase it temporarily if a manual serial/upload grace period is useful. The OCS bridge does not use this UART to send movement commands.

## Virtual limit behavior

`Config.h` assigns roof-open to sense handle 1 and roof-closed to handle 2. Both configured sense polarities are active LOW. The ShutterBridge no longer switches the physical DIN1/DIN2 pins to outputs or writes to them. Instead, `SenseInput` supports a logical virtual-state override, and the plugin updates the two roof-limit handles from remote telemetry:

| Remote report | OCS open limit | OCS closed limit | Effect |
|---|---:|---:|---|
| `OPEN` | Active | Inactive | Roof monitor completes opening and reports open |
| `CLOSED` | Inactive | Active | Roof monitor completes closing and reports closed |
| `MOVING` | Inactive | Inactive | Existing OCS opening/closing operation remains in motion |
| `UNKNOWN` | Inactive | Inactive | Does not cancel a command; while idle, no confirmed endpoint means Alpaca may report Error |
| `ERROR` | Inactive | Inactive | OCS stops the roof operation; Alpaca reports Error |
| No status received since OCS startup | Inactive | Inactive | Limits remain unconfirmed; normal OCS location checks may block movement. An explicit OCS safety override can be used for a controlled test without Feather feedback. |
| Previously valid status becomes stale for over 5 seconds | Inactive | Inactive | Bridge clears endpoints and stops an active OCS movement once when the link is declared stale |

The important `UNKNOWN` behavior is intentional: the Remote can report UNKNOWN during startup or before its first confirmed limit. Treating that report as a stop used to cancel each OCS command before it could run. At the bridge level, an explicit `ERROR` stops movement; loss of telemetry stops movement only when a previously active telemetry link becomes stale. If no telemetry has arrived since OCS startup, the bridge keeps limits unconfirmed but does not repeatedly stop a movement that OCS has allowed (for example, under its explicit safety override). OCS's normal roof safety and movement-timeout logic still applies.

The bridge's virtual override applies to the configured roof-sense handles; other OCS sense inputs retain their normal behavior. A virtual endpoint remains in effect until another recognized status changes it or telemetry becomes stale.

## Test mode and observed result

The Remote firmware's test and sleep modes are independent. For bench testing the simulated limits and low-power receive path together, set `SHUTTER_TEST_MODE = true` and `SHUTTER_SLEEP_ENABLED = true`; the Remote sleeps only while idle, wakes ESP-NOW for each receive window, and stays awake during simulated travel. For uninterrupted USB serial debugging, leave sleep disabled. In all test mode cases, keep motors disconnected; output pins indicate simulated motion and direction.

The user confirmed that open/close commands and shutter status now work from both the OCS web page and NINA through ASCOM Alpaca.

## Electrical note for the next host board

Earlier measurements reported about 4.14 V at Teensy pins 2 and 3 and 3.29 V at pins 20 and 21. The software no longer drives pins 2 and 3, but OCS still initializes the configured physical sense pins as inputs. The virtual-state change does not electrically isolate those pins or resolve the measured voltage. Verify the protection network and voltage at the MCU side before finalizing or powering a replacement host board. The in-circuit 1.65 kΩ readings do not establish the individual resistor values.

The OCS4 pin map lists SENSE5/SENSE6 as pins 20/21 and notes that they share their pins with analog inputs. They were discussed as possible future inputs, but this working software bridge does not require remapping the roof limits to them.

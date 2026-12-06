# Configuration

All settings are in `appsettings.json`, in the `PulseGeneratorSettings` section.
The file in the ZIP has comments explaining each setting.

## General Settings
| Setting | Default | Description |
|---------|---------|-------------|
| `ClockName` | `Demo` | Name of the Fastclock to follow. Do not use `Demo` at meetings. |
| `UseRemoteClock` | `false` | `true` to use the cloud clock, `false` to use a local Fastclock server. |
| `LocalServerHref` | `http://localhost:5000` | Address of the local Fastclock server. |
| `RemoteServerHref` | `https://fastclock.azurewebsites.net` | Address of the cloud clock. |
| `ReconnectDelaySeconds` | `5` | Seconds to wait before connecting again when the connection to the clock server is lost. |
| `SessionEndedIndicationSeconds` | `5` | When a session ends: seconds from the stopped indication to the session-ended indication, for sinks that show them. |
| `AnalogueClockStartTime` | `06:00` | Default time of the analogue clocks. Can also be set in `AnalogueTime.txt`. |
| `FastForwardIntervalMilliseconds` | `500` | Time per minute when fast-forwarding. |
| `PulseDurationMilliseconds` | `300` | Pulse length. Must be at least 200 ms shorter than `FastForwardIntervalMilliseconds`. |
| `Use12HourClock` | `true` | Must be `true` for 12-hour analogue clocks such as FREMO RUT clocks. |
| `FlipPolarity` | `false` | Swaps pulse polarity. Better to fix polarity on the clocks. |

## Sink Settings
Each sink has its own section with a `Disabled` setting. Set `"Disabled": false` to turn a sink on.
See [[Sinks]] for each sink's settings.

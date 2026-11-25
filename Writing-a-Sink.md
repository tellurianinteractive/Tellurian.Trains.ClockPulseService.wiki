# Writing a Sink

A sink receives logical clock signals from the service and passes them on to hardware, a network protocol or other software.
The target does not have to be an analogue clock. For example, the ZNServerSink sends the time to a ZN server as text,
and the UdpBroadcastSink sends characters that any app can listen for.

## The Interfaces
| Interface | Required | Methods | Max. duration |
|-----------|----------|---------|---------------|
| `IPulseSink` | **Yes** | `PositiveVoltageAsync`, `NegativeVoltageAsync`, `ZeroVoltageAsync` | about 10 ms |
| `IControlSink` | No | `InitializeAsync(TimeOnly analogueStartTime)`, `CleanupAsync` | about 100 ms |
| `IStatusSink` | No | `ClockIsStartedAsync`, `ClockIsStoppedAsync`, `SessionIsCompletedAsync` | about 100 ms |
| `ITimeSink` | No | `TimeChangedAsync(TimeOnly time)` | about 100 ms |
| `IAnalogueClockStatus` | No | `AnalogueClocksAreFastForwardingAsync`, `AnalogueClocksStoppedFastForwardingAsync` | about 100 ms |

Every sink must implement `IPulseSink`, because the service keeps all sinks in one list of `IPulseSink`.
The other interfaces are optional. Implement only those your sink needs.
All sinks are called at the same time, and the service waits for all of them to finish before going on. A slow sink therefore holds up the next signal for every sink, so keep the methods short.

### IPulseSink: the minute ticks
The service calls these methods each time the time it tracks moves forward one minute:
- `PositiveVoltageAsync` or `NegativeVoltageAsync` starts the minute change. They alternate every minute.
- `ZeroVoltageAsync` follows after the pulse duration and ends the minute change.

How a sink uses them depends on what it drives:
- **Pulse-driven analogue clocks** (RpiRelayBoardSink, SerialPortSink) switch the output voltage
  positive, negative or off, exactly as the method names say.
- **Time-based targets** (ZNServerSink) do not need the ticks: they leave the pulse methods empty
  and use `ITimeSink` instead (see below).
- **Message-based targets** (UdpBroadcastSink) send one message per call and let the receiver decide what it means.

During fast-forwarding the ticks come much faster, by default every 500 ms instead of every fast minute,
until the tracked time has caught up with the Fastclock.

### ITimeSink: the actual Fastclock time
Use this when the target needs to know what time it is, such as a digital display or a server, rather than "move one minute".
`TimeChangedAsync` is called with the Fastclock time in 24-hour format, the first time it is available and then each time it changes.
It is not affected by `Use12HourClock` or by fast-forwarding of the analogue clocks.
ZNServerSink uses it to send `UHR:HH:mm` to the ZN server.

> Do not work out the time by counting ticks. The ticks follow the analogue clocks,
> which use 12-hour time when `Use12HourClock` is set, and they start from the time saved for the analogue clocks.

### IControlSink: setup and cleanup
`InitializeAsync` is called once, before any ticks, with the time the service starts from.
Use it to open ports or connections, find servers, or set a starting state.
For example, SerialPortSink opens the serial port, and ZNServerSink finds the ZN server.
The time passed here is the analogue clock time, so time-based sinks should use `ITimeSink` instead.
`CleanupAsync` is called when the service stops. Use it to close ports and stop timers.
If you also hold resources such as sockets or ports, implement `IDisposable` as well.

### IStatusSink: clock state
Called when the Fastclock starts or stops, and when the session ends.
`ClockIsStoppedAsync` is also called before a session starts and after it ends.
`SessionIsCompletedAsync` comes a few seconds after the final `ClockIsStoppedAsync`.
Use these for indicators, such as RpiRelayBoardSink's red/green lamp or alarm, or for messages, such as UdpBroadcastSink's `|`, `-` and `X`.

### IAnalogueClockStatus: fast-forwarding
Called when fast-forwarding starts and stops, for example to show that the clocks are adjusting.
Only LoggingSink implements it today.

## Which Sinks Implement What
| Sink | `IPulseSink` | `IControlSink` | `IStatusSink` | `ITimeSink` | `IAnalogueClockStatus` |
|------|:-:|:-:|:-:|:-:|:-:|
| ZNServerSink | ✓ (ignored) | ✓ | ✓ (logs only) | ✓ (time updates) | |
| RpiRelayBoardSink | ✓ (relays) | ✓ | ✓ (lamp or alarm relay) | | |
| SerialPortSink | ✓ (DTR/RTS) | ✓ | | | |
| UdpBroadcastSink | ✓ (UDP characters) | ✓ | ✓ (UDP characters) | | |
| LoggingSink | ✓ | ✓ | ✓ | | ✓ |

LoggingSink only writes to the log, so it is a good place to start. For a time-based sink, look at ZNServerSink.

## Steps
1. Add the class in `Service/Sinks`. Use the existing sinks as examples.
2. Add a settings class for it, with a `Disabled` property, and add it to `PulseGeneratorSettings`.
3. Add a settings section to `appsettings.json`.
4. Create the sink in `Worker.cs`, where the other sinks are created, when it is not disabled.
5. Add tests in `Service.Tests`. `MonitoringPulseSink` and `FailingPulseSink` are useful helpers.

Contributions are welcome as pull requests to the
[repository](https://github.com/tellurianinteractive/Tellurian.Trains.ClockPulseService).

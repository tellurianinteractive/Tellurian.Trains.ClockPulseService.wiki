# Writing a Sink

A sink receives clock signals from the service and passes them on to hardware, a network protocol or other software.
The target does not have to be an analogue clock. For example, the ZNServerSink sends the game time to a ZN server as text,
and the ServerSentEventsSink rebroadcasts the clock's events on the local network.

Most interfaces give the sink the Fastclock server's own events, as they are: the same types as in the
[Tellurian.Trains.MeetingApp.Contracts](https://www.nuget.org/packages/Tellurian.Trains.MeetingApp.Contracts) package.
Only the pulse and fast-forward signals are the service's own, because they drive the analogue clocks.

## The Interfaces
| Interface | Required | Methods | Max. duration |
|-----------|----------|---------|---------------|
| `IPulseSink` | **Yes** | `PositiveVoltageAsync`, `NegativeVoltageAsync`, `ZeroVoltageAsync` | about 10 ms |
| `IControlSink` | No | `InitializeAsync(TimeOnly analogueStartTime)`, `CleanupAsync`, `ConnectedAsync(ClockConnectedEvent)`, `HeartbeatAsync(ClockHeartbeatEvent)` | about 100 ms |
| `IStatusSink` | No | `StateChangedAsync(ClockStateEvent)`, `ConfigurationChangedAsync(ClockConfigurationEvent)`, `MessageChangedAsync(ClockMessageEvent)` | about 100 ms |
| `ITimeSink` | No | `TimeChangedAsync(ClockTimeEvent)` | about 100 ms |
| `IAnalogueClockStatus` | No | `AnalogueClocksAreFastForwardingAsync`, `AnalogueClocksStoppedFastForwardingAsync` | about 100 ms |

Every sink must implement `IPulseSink`, because the service keeps all sinks in one list of `IPulseSink`.
The other interfaces are optional. Implement only those your sink needs.
`ConnectedAsync`, `HeartbeatAsync`, `ConfigurationChangedAsync` and `MessageChangedAsync` have default implementations that do nothing,
so implement them only if your sink uses them.

The service calls the sinks one signal at a time: all sinks get the same call together, and the next call waits until all have finished.
A slow sink therefore holds up the next signal for every sink, so keep the methods short.
An exception thrown by a sink does not affect the other sinks. It is logged as an error the first time;
repeated failures of the same call are not logged again until the call works, which is logged once.

## Each Change Once
The status and time methods are called once for each change. When the service reconnects to the Fastclock server,
the server sends the clock's full status again, but events that have not changed are not passed on.
`ConnectedAsync` and `HeartbeatAsync` are called every time.

### IPulseSink: the minute ticks
The service calls these methods each time the analogue clocks move forward one minute:
- `PositiveVoltageAsync` or `NegativeVoltageAsync` starts the minute change. They alternate every minute.
- `ZeroVoltageAsync` follows after the pulse duration and ends the minute change.

The analogue clocks follow the game time only, also while the clock is stopped, and never show real time.

How a sink uses the ticks depends on what it drives:
- **Pulse-driven analogue clocks** (RpiRelayBoardSink, SerialPortSink) switch the output voltage
  positive, negative or off, exactly as the method names say.
- **Time-based targets** (ZNServerSink, ServerSentEventsSink) do not need the ticks: they leave the pulse methods empty
  and use `ITimeSink` instead (see below).
- **Message-based targets** (UdpBroadcastSink) send one message per call and let the receiver decide what it means.

During fast-forwarding the ticks come much faster, by default every 500 ms instead of every fast minute,
until the analogue clocks have caught up with the game time.

### ITimeSink: the Fastclock time
Use this when the target needs to know what time it is, such as a digital display or a server, rather than "move one minute".
`TimeChangedAsync` gets the `time` event: `Kind` tells whether it is game time or real time, and `Time` holds the session,
the weekday and the time as `HH:mm` in 24-hour format. It is not affected by `Use12HourClock` or by the analogue clocks.
ZNServerSink uses only game time and sends it as `UHR:HH:mm` to the ZN server.

> Do not work out the time by counting ticks. The ticks follow the analogue clocks,
> which use 12-hour time when `Use12HourClock` is set, and they start from the time saved for the analogue clocks.

### IControlSink: setup, cleanup and the connection
`InitializeAsync` is called once at startup, before any other call, with the time the analogue clocks start from.
Use it to open ports or connections, find servers, or set a starting state.
For example, SerialPortSink opens the serial port, and ZNServerSink finds the ZN server.
`CleanupAsync` is called when the service stops. Use it to close ports and stop timers.
If you also hold resources such as sockets or ports, implement `IDisposable` or `IAsyncDisposable` as well.

`ConnectedAsync` is called each time the service connects to the Fastclock server, with the clock name, the server version
and how often heartbeats come. `HeartbeatAsync` is called at each heartbeat. When two heartbeats are missed, the connection is lost.

### IStatusSink: state, configuration and message
`StateChangedAsync` gets the clock's state: not started, running, stopped, paused, break or completed, with reasons where there are any.
`ConfigurationChangedAsync` gets how the session is set up, such as the speed, start and end, and whether the clock shows real time.
`MessageChangedAsync` gets the message shown on the clock.

For a simple started/stopped indicator, use `ClockIndicationTracker` as RpiRelayBoardSink and UdpBroadcastSink do.
It counts the clock as running only when game time runs: in state running, and not in real-time mode.
It gives each indication once, and *completed* when the session ends.

### IAnalogueClockStatus: fast-forwarding
Called when fast-forwarding starts and stops, for example to show that the clocks are adjusting.
Only LoggingSink implements it today.

## Which Sinks Implement What
| Sink | `IPulseSink` | `IControlSink` | `IStatusSink` | `ITimeSink` | `IAnalogueClockStatus` |
|------|:-:|:-:|:-:|:-:|:-:|
| ZNServerSink | ✓ (ignored) | ✓ | | ✓ (game time) | |
| ServerSentEventsSink | ✓ (ignored) | ✓ (rebroadcast) | ✓ (rebroadcast) | ✓ (rebroadcast) | |
| RpiRelayBoardSink | ✓ (relays) | ✓ | ✓ (lamp or alarm relay) | | |
| SerialPortSink | ✓ (DTR/RTS) | ✓ | | | |
| UdpBroadcastSink | ✓ (UDP characters) | ✓ | ✓ (UDP characters) | | |
| LoggingSink | ✓ | ✓ | ✓ | ✓ | ✓ |

LoggingSink only writes to the log, so it is a good place to start. For a time-based sink, look at ZNServerSink.

## Steps
1. Add the class in `Service/Sinks` as an `internal sealed` class. Use the existing sinks as examples.
   If it drives hardware, put the hardware access behind a small interface, like `ISerialPort` or `IGpioController`, so the sink can be tested without the hardware.
2. Add a settings record for it in `Service/Settings`, with a `Disabled` property, and add it to `PulseGeneratorSettings`.
3. Add a settings section to `appsettings.json`.
4. Create the sink in `Worker.CreateSinks`, where the other sinks are created, when it is not disabled.
5. Add tests in `Service.Tests`. `MonitoringPulseSink`, `FailingPulseSink`, `TestEvents`, `InstantTimeProvider` and `RecordingLogger` are useful helpers.

Contributions are welcome as pull requests to the
[repository](https://github.com/tellurianinteractive/Tellurian.Trains.ClockPulseService).

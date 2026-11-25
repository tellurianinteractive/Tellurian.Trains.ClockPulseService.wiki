# Writing a Sink

A sink is a class that implements one or more of these interfaces:

| Interface | Receives |
|-----------|----------|
| `IPulseSink` | Positive, negative and zero voltage signals for analogue clocks. |
| `IControlSink` | Initialize with the current analogue time before any pulses, and clean up when the service stops. |
| `IStatusSink` | Clock started, clock stopped and session completed. |
| `IAnalogueClockStatus` | Analogue clocks started or stopped fast-forwarding. |

Each method should complete within about 100 milliseconds.

Steps:
1. Add the class in `Service/Sinks`. Use the existing sinks as examples.
2. Add a settings section for it in `appsettings.json`, with a `Disabled` setting.
3. Create the sink from its settings in `Worker.cs`, where the other sinks are created.
4. Add tests in `Service.Tests`.

Contributions are welcome as pull requests to the
[repository](https://github.com/tellurianinteractive/Tellurian.Trains.ClockPulseService).

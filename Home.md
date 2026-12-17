# Clock Integration Service

Clock Integration Service connects the *Fastclock* used at model railway meetings to clocks, displays and systems in the hall.
It receives the time and clock status from the [Fastclock API](https://github.com/tellurianinteractive/Tellurian.Trains.ModuleMeetingApp/wiki/API-Guidelines)
as Server-Sent Events, and forwards them to one or more [[Sinks]].
It needs Fastclock 4.0 or later: the major version of the service follows the Fastclock release.

The service runs locally in the hall, on the hall's local Wi-Fi network.
It gets the time from a clock server running locally (no Internet needed), or from the cloud clock when Internet is available.
See `UseRemoteClock` in [[Configuration]].

## Pages
- [[Background]]: why the service exists and how it started.
- [[How It Works]]: pulses, fast-forwarding and start/stop indication.
- [[Installation and Running]]: downloading, running and installing as a service, and the SD card on a Raspberry Pi.
- [[Configuration]]: the settings in `appsettings.json`.
- [[Sinks]]: details and wiring for each sink.
- [[Writing a Sink]]: how to add support for new hardware or protocols.

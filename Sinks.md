# Sinks

A *sink* translates the logical clock signals to some form of I/O.
Several sinks can be enabled at the same time. If one fails, the others keep working.

## ZNServerSink
*Contributed by [Dirkjan Kaper](https://github.com/nh-finescale).*

Sends the fast clock time to a [*Zugnummern-Meldeanlage* (ZN)](https://bmertins.de/FREMO/ZN/index.html) server
using the FREMO ZN protocol. The ZN server is found automatically by UDP broadcast discovery, retried for `DiscoverySeconds`.
If no server answers, or nothing has been sent to the server for 5 minutes (for example while the clock is stopped), discovery is tried again every minute, so a ZN server started after the service is also found.
The sink then identifies itself with a station code and name, and sends the game time as `UHR:HH:mm` messages in 24-hour format
each time it changes. Real time is not sent. This does not depend on the `Use12HourClock` setting for analogue clocks.

```json
"ZNServerSink": {
  "DiscoveryIPAddress": "255.255.255.255",
  "DiscoveryPort": 57111,
  "DiscoverySeconds": 5,
  "StationCode": "FKB",
  "StationName": "Falkenberg",
  "Disabled": true
}
```

## RpiRelayBoardSink
Uses a [Waveshare RPi Relay Board](https://www.waveshare.com/wiki/RPi_Relay_Board) on a Raspberry Pi running Linux.

| GPIO pin | Use |
|----------|-----|
| 20 | Positive pulse |
| 21 | Negative pulse |
| 26 | Clock stopped/started indication |

`ClockStoppedPinUse` controls the indication relay:
- `RedGreen`: pin low = red (clock stopped), pin high = green (clock running).
- `Alarm`: the relay switches briefly when the clock starts (1 s) or stops (3 s).

```json
"RpiRelayBoardPulseSink": {
  "ClockStoppedPinUse": "RedGreen",
  "Disabled": true
}
```

## SerialPortSink
Sets DTR high for positive voltage and RTS high for negative voltage.
With `DtrOnly` it uses DTR for both positive and negative pulses.

```json
"SerialPulseSink": {
  "PortName": "COM3",
  "DtrOnly": false,
  "Disabled": true
}
```

## ServerSentEventsSink
Broadcasts the clock's Server-Sent Events over UDP, so apps on the same network can follow the clock without connecting to the Fastclock server.
Each datagram holds one event in SSE text format, with the same event names and JSON as the server's event stream:

```
event: time
data: {"kind":"Game","time":{"session":1,"weekday":"Monday","time":"06:01"}}
```

A .NET app can read the data with `ClockEventJson.Deserialize(eventName, data)` from the [Tellurian.Trains.MeetingApp.Contracts](https://www.nuget.org/packages/Tellurian.Trains.MeetingApp.Contracts) package.

At every `heartbeat`, the sink also resends the latest `connected`, `configuration`, `state`, `message` and `time` events, so an app that starts listening later gets the full clock state within one heartbeat interval.
When the service loses its connection to the Fastclock server, the events stop. Treat two missed heartbeats as a lost connection, as for the server's own event stream.

```json
"ServerSentEventsSink": {
  "IPAddress": "255.255.255.255",
  "PortNumber": 25502,
  "Disabled": true
}
```

## UdpBroadcastSink
Broadcasts single ASCII characters over UDP:

| Character | Meaning |
|-----------|---------|
| `+` | Positive pulse |
| `-` | Negative pulse, or clock stopped |
| `_` | Zero voltage |
| <code>&#124;</code> | Clock started |
| `X` | Session completed |

```json
"UdpBroadcastSink": {
  "IPAddress": "255.255.255.255",
  "PortNumber": 25501,
  "Disabled": true
}
```

## LoggingSink
Writes all signals to the console. It is always enabled and is useful for testing without hardware.

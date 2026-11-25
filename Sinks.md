# Sinks

A *sink* translates the logical clock signals to some form of I/O.
Several sinks can be enabled at the same time. If one fails, the others keep working.

## ZNServerSink
*Contributed by [Dirkjan Kaper](https://github.com/nh-finescale).*

Sends the fast clock time to a [*Zugnummern-Meldeanlage* (ZN)](https://bmertins.de/FREMO/ZN/index.html) server
using the FREMO ZN protocol. The ZN server is found automatically by UDP broadcast discovery.
The sink then identifies itself with a station code and name, and sends the Fastclock time as `UHR:HH:mm` messages in 24-hour format
each time the time changes. This does not depend on the `Use12HourClock` setting for analogue clocks.

```json
"ZNServerSink": {
  "DiscoveryIPAddress": "255.255.255.255",
  "DiscoveryPort": 57111,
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

# Background

## Motivation
The service was first created as *Clock Pulse Service*, to drive pulse-controlled analogue clocks from the Fastclock.
The idea was to remove the need for other software to translate time into clock pulses.
The service also fast-forwards the analogue clocks automatically when they are behind the fast clock.

Over time, sinks have been added that are not about pulses at all,
such as sending the time to a FREMO ZN server. That is why it is now called **Clock Integration Service**.

## How It Started
In March 2022 I started writing the service to poll the
[clock API](https://github.com/tellurianinteractive/Tellurian.Trains.ModuleMeetingApp/wiki/API-Guidelines)
and work out which pulses to send.
I bought a [RPi Relay Board](https://www.waveshare.com/wiki/RPi_Relay_Board) and mounted it on my old Raspberry Pi 2.
Then I wrote a sink for that relay board and ran it on the Raspberry Pi.
After some adjustments it worked as expected.

## Is This the Right Solution for You?
For analogue clocks, the service assumes a pulse-driven 12-hour clock, such as the FREMO RUT clocks.
If your clock works differently, you can call the clock API directly to get the time,
or [[write a sink|Writing a Sink]] for your clock.

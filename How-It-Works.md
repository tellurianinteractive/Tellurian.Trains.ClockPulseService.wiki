# How It Works

The service calls the Fastclock API at a regular interval (every 2 seconds by default)
and works out what has changed. It then passes signals to all enabled [[Sinks]].

## Pulses to Analogue Clocks
The logical pulses are:
- **Positive voltage**, sent when moving the analogue clock to an even minute.
- **Negative voltage**, sent when moving the analogue clock to an odd minute.
- **Zero voltage**, sent after the configured pulse duration.

The polarity can be swapped with the `FlipPolarity` setting,
but it is better to fix the polarity on the clocks themselves.

## Fast-Forwarding
When the analogue clock time differs from the fast clock time by more than one minute,
pulses are sent faster so the analogue clocks catch up.

When the Fastclock is reset to a new session, its time is set to the session start time.
This often differs from what the analogue clocks show, so fast-forwarding starts automatically
and continues until the analogue clocks also show the session start time.
Set the fast-forwarding speed to suit the slowest clock.

## Remembering the Analogue Time
The time shown on the analogue clocks is saved to `AnalogueTime.txt`,
so the service knows where the clocks are after a restart.

You can override this from the command line:
- `-r` resets the analogue time to `AnalogueClockStartTime`.
- `-t HH:mm` sets the analogue time to the given time.

## Start and Stop Indication
Sinks can show when the clock is stopped or started, and when a session has ended.
How this is shown depends on the sink. For example, the RPi Relay Board uses a third relay.

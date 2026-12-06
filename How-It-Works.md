# How It Works

The service keeps a connection open to the Fastclock server and receives each change as it happens,
as Server-Sent Events. It passes each change once to all enabled [[Sinks]], and drives the analogue clocks.

If the connection is lost, the service connects again: first after 5 seconds, then waiting longer after each failure, up to 2 minutes.
Each new connection starts with the clock's full status, so nothing is missed while it was away.

## Pulses to Analogue Clocks
The analogue clocks follow the game time only. They never show real time: while the Fastclock shows real time,
in a pause or in real-time mode, the analogue clocks stay where they are.

The logical pulses are:
- **Positive voltage**, sent when moving the analogue clock to an even minute.
- **Negative voltage**, sent when moving the analogue clock to an odd minute.
- **Zero voltage**, sent after the configured pulse duration.

The polarity can be swapped with the `FlipPolarity` setting,
but it is better to fix the polarity on the clocks themselves.

## Fast-Forwarding
When the analogue clock time differs from the game time by more than one minute,
pulses are sent faster so the analogue clocks catch up. This also happens while the clock is stopped,
so the analogue clocks always show the current game time.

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

The clock counts as running only while game time runs. Not started, stopped, paused, break and real-time mode all count as stopped.
Each change is shown once. When the session ends, the stopped indication is followed by the session-ended indication
after `SessionEndedIndicationSeconds`.

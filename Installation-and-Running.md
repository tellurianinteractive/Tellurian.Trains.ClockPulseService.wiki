# Installation and Running

## Get the Software
Download the ZIP file for your platform from
[Releases](https://github.com/tellurianinteractive/Tellurian.Trains.ClockPulseService/releases):

| ZIP | Platform |
|-----|----------|
| `win-x64` | Windows on Intel/AMD |
| `win-arm64` | Windows on ARM |
| `linux-arm` | Raspberry Pi with 32-bit OS |
| `linux-arm64` | Raspberry Pi with 64-bit OS |

The builds are self-contained, so .NET does not need to be installed.
Unzip the file and copy it to the computer you will run it on.

## Where to Run It
To drive analogue clocks, run the service on a computer with an I/O device
that can be connected to the clocks in the hall, for example through a RUT socket.

If the Fastclock server runs in the cloud, you need an Internet connection.
If you run the Fastclock server locally, you can run both it and this service on the same computer,
for example a Raspberry Pi.

## Configure
Edit `appsettings.json` before starting. At least set `ClockName` and enable the sinks you need.
See [[Configuration]].

## Install as a Service on Linux
The ZIP contains `deploy.sh`:

```bash
chmod +x deploy.sh
./deploy.sh -i
```

Options:
- `-d <dir>`: installation directory (default `/opt/clockpulse`).
- `-i`: install and start as a systemd service.
- `-u <user>`: user to run the service as (default: current user).

## Update on Linux
Unpack the new ZIP and run its `deploy.sh` the same way, with `-i` if the service is installed as a systemd service.
A running service is stopped while the files are replaced, and started again.
Your `appsettings.json` is kept. The new version's default settings are put beside it as `appsettings.json.new`,
so you can compare them and copy any new settings you want.

## SD Card on a Raspberry Pi
The service writes very little to the SD card:
- `AnalogueTime.txt`, a few bytes at each pulse, so that the analogue clocks keep their time after a restart.
- A few log lines per game minute, when the service runs as a systemd service and the Pi keeps its log on the card.

At this rate an SD card does not wear out in practice, least of all on a Pi used a few days a year at meetings.
SD cards fail mostly from other causes: power cut while the card is written to, or cheap and fake cards.

### Advice
- **Use a branded card**, preferably one sold as *high endurance*. It costs little more than an ordinary card.
- **Keep a spare card** with a copy of your working setup, made with Raspberry Pi Imager or a disk copy tool.
  If the card fails at a meeting, swap cards and start again in a minute.
- **Keep a copy of your `appsettings.json`** somewhere else than on the Pi.
- **Shut the Pi down before you cut the power**, when you can: `sudo shutdown -h now`.
  If the power is cut anyway, `AnalogueTime.txt` keeps its last saved time (since release 4.1.1).

### Keep the Log in Memory (optional)
If you want the Pi to write even less to the card, you can keep the system log in memory.
This affects all programs on the Pi, and the log is lost at every restart.

Check where the log is kept:

```bash
ls -d /var/log/journal          # exists: the log is kept on the SD card
systemctl is-active rsyslog     # active: log lines are also copied to /var/log/syslog
```

To keep it in memory, set `Storage=volatile` in `/etc/systemd/journald.conf`, then run `sudo systemctl restart systemd-journald`.
If rsyslog is active, you can turn it off with `sudo systemctl disable --now rsyslog`.

> NOTE: Do not make the whole file system read-only, for example with the *overlay file system* in `raspi-config`.
> The analogue time could then not be saved, and the analogue clocks would be out of step with the service after every restart.

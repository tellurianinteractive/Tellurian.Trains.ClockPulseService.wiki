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

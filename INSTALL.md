# Installing SpareWatt Hub 1.2.0

## Check the download (optional)

In PowerShell, in the folder you downloaded to:

```powershell
Get-FileHash .\SpareWattHubSetup.exe
```

The result should match the text in `SpareWattHubSetup.exe.sha256`.

## Install

1. Do this in daylight. Many inverters switch off their network connection at night, so the hub can't find them.
2. Run `SpareWattHubSetup.exe`. If Windows warns about an unknown publisher, click **More info**, then **Run anyway**.
   Approve the request to make changes.
3. The hub needs Python 3.8 or later, installed for all users. If the PC doesn't have it, the installer offers to get
   Python 3.13 with Windows Package Manager. You can also install it yourself from <https://www.python.org>, choosing
   "Install for all users".
4. The installer looks for your inverter. If it doesn't find one, type the inverter's address, which your router can show you.
5. When it says SpareWatt Hub is running, open SpareWatt on your iPhone or iPad and tap **Find My Hub**.

The hub starts with Windows and runs in the background, even when nobody is signed in.

## What it sets up

| What | Where |
|---|---|
| Program | `C:\Program Files\SolarHub` |
| History, settings and logs | `C:\ProgramData\SolarHub` |
| Starts with Windows | Scheduled task "Solar Hub", running as the limited LOCAL SERVICE account |
| Firewall | Port 8787, home network only |

"Solar Hub" is the name it had before SpareWatt. Don't forward port 8787 on your router.

## Settings

Edit `C:\ProgramData\SolarHub\hub.conf` as an administrator, then restart the PC or the "Solar Hub" task.

| Setting | Standard | Meaning |
|---|---|---|
| `INVERTER_HOST` | found by the installer | The inverter's address |
| `INVERTER_PORT` | `502` | The inverter's Modbus TCP port. Some makers use another, such as 1502 |
| `POLL_SECONDS` | `5` | Seconds between readings (2 or more) |
| `KEEP_READINGS_DAYS` | `1825` | How long every single reading is kept |
| `CAPPED_W` | `auto` | Output that counts as "at the inverter's limit" |
| `GRID_SIGN` | `1` | Use `-1` if a grid meter shows sending and taking the wrong way round |
| `HUB_TOKEN` | none | A password the app must give. Without one, any device on your home network can read your solar figures |

## How much space it uses

- Every reading is kept for five years. One-minute averages and daily totals are never deleted.
- Expect roughly 0.25 GB a year. If the disk has less than 2 GB free, the hub deletes the oldest individual readings, but keeps
  the averages and totals.
- Log files can't grow past about 2 MB in total.

## Update

Run the newer `SpareWattHubSetup.exe`. Your history and settings are kept, except that a `POLL_SECONDS` of 10, the old
standard, becomes 5.

## Remove

**Settings > Apps > Installed apps > SpareWatt Hub > Uninstall.** Your history stays in `C:\ProgramData\SolarHub`. Delete that
folder to remove it too.

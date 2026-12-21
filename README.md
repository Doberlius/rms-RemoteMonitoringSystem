# rms-RemoteMonitoringSystem

A lightweight Windows monitor written in Rust that you can ask questions. It watches your PC (CPU, memory, GPU, disks, network,
battery, temperatures, fans, every process), keeps a year of history, warns you when something goes
wrong, and lets your AI agent read all of it.

![Live dashboard while the CPU goes from idle to full load: temperature climbs to 95 °C and the CPU fan to 4,500 RPM](docs/dashboard-live.gif)

*The dashboard during a 30 second full CPU load: usage jumps to 93%, the package hits 95 °C and the fan
spins up to 4,528 RPM. Recorded on an MSI Cyborg 15 (i7-12650H, RTX 4060 Laptop).*

## What people use it for

**Overnight 3D renders and video exports.** Tell rms to watch `blender.exe` (or Premiere, DaVinci,
HandBrake) and you get a notification the moment it exits, whether the render finished or crashed. In the
morning, the history shows whether the CPU or GPU ran hot or slowed down halfway through.

**Gaming and other heavy load.** See CPU and GPU temperature, clocks and fan speed while you play. You get an
alert if the CPU stays at 95 °C or the GPU at 87 °C for 30 seconds, and a critical one if the CPU fan
stops while the CPU is hot.

**"Why is my PC slow / loud right now?"** Ask your agent. It checks what is using CPU, memory, disk, GPU or
network and tells you in plain words, and it can end or suspend the process if you ask it to.

**Long compiles, model training, big downloads.** Watch GPU usage and VRAM, disk throughput and network
speed over hours, then look back at the whole run as a chart.

**Away from the desk.** Open the dashboard on your phone over your own Tailscale network: check on a render,
see alerts, or restart the PC (it asks for an authenticator code and gives you a countdown to cancel).

**Keeping the machine healthy.** Alerts when a drive drops below 10% or 20 GB free, when memory stays above
90%, or when the battery runs low on a trip. Battery wear and charge rate are tracked too.

To watch a program, add this to `%ProgramData%\rms\config.toml` (open it with
`notepad "%ProgramData%\rms\config.toml"` from an elevated terminal). The service picks the change up by itself.

```toml
[[watch]]
process = "blender.exe"
on_exit = true        # alert when it exits
cpu_pct = 90          # optional: also alert when it stays above 90% CPU
for_s = 60
```

## Quick start

1. Download `rms-RemoteMonitoringSystem-<version>-windows-x64.zip` from the
   [latest release](https://github.com/Doberlius/rms-RemoteMonitoringSystem/releases/latest) and unzip it.

2. Open an elevated terminal (Terminal or PowerShell, "Run as administrator") in the unzipped folder:

   ```
   .\rms.exe install
   .\rms.exe owner setup
   ```

   `install` copies rms to Program Files, registers the background service and the tray icon, and adds
   `rms` to PATH, so in any new terminal plain `rms` works. `owner setup` sets the
   dashboard password and shows a QR code for your authenticator app. You can delete the unzipped folder
   afterwards.

   The files are not code-signed yet. To check your download, compare
   `Get-FileHash rms.exe` with `SHA256SUMS.txt` on the release page.

3. Open `http://127.0.0.1:8737` and sign in.

4. Give your agent the skill. In Claude Code:

   ```
   claude plugin marketplace add Doberlius/rms-RemoteMonitoringSystem
   claude plugin install rms@rms-RemoteMonitoringSystem
   ```

   Inside a session the same is `/plugin marketplace add Doberlius/rms-RemoteMonitoringSystem` followed by
   `/plugin install rms@rms-RemoteMonitoringSystem`.

   Any other agent that can run shell commands can use rms too: give it
   [`plugins/rms/skills/rms/SKILL.md`](plugins/rms/skills/rms/SKILL.md) as instructions, or copy that folder
   into its skills directory if it reads `SKILL.md` files.

5. Ask your agent about your PC. On the same machine nothing else needs setting up: the CLI picks up a
   read-only token the service made for you.

## Installation guide

The quick start above is all you need on the PC itself. This part covers using the dashboard from your
phone or another computer, anywhere, without opening a port on your router.

### Before you start

- `rms install` and `rms owner setup` are done, and `http://127.0.0.1:8737` works on the PC.
- You have a Google, Microsoft, GitHub or Apple account to sign in to Tailscale with. Tailscale is free
  for personal use.

### A. Set up Tailscale on the PC

1. Install it from https://tailscale.com/download/windows, or in a terminal:

   ```
   winget install Tailscale.Tailscale
   ```

2. Click the Tailscale icon in the system tray, choose **Log in**, and sign in. Your phone has to sign in
   with the same account later.
3. Open a new terminal and run `tailscale status`. The first line should show this PC with an address
   starting with `100.`.

### B. Turn on HTTPS for your Tailscale network (once, in a browser)

1. Open https://login.tailscale.com/admin/dns
2. Under **MagicDNS**, click **Enable** if it is not on already.
3. Under **HTTPS Certificates**, click **Enable HTTPS**.

The PC's Tailscale name (for example `my-pc.tail1234.ts.net`) ends up in public certificate logs.
Nobody outside your Tailscale network can connect to it, but the name itself is visible. If you would
rather not show your PC's name, rename the machine on the **Machines** page of the admin console first.

### C. Publish the dashboard

In a terminal on the PC:

```
rms remote on
```

It prints the address, in the form `https://<pc-name>.<tailnet>.ts.net/`. Tailscale handles the
certificate and renews it on its own. Later, `rms remote status` shows the address again and
`rms remote off` stops sharing.

- The first visit can take 10 to 30 seconds while Tailscale fetches the certificate.
- If the command fails with a certificate error, part B is not finished. Check it and run the command again.
- If Tailscale answers "access denied", run the command from an elevated terminal.
- `rms remote on` uses HTTPS port 443 of your Tailscale name. If you already share something else there with
  `tailscale serve`, this replaces it.

### D. On your phone

1. Install the **Tailscale** app (App Store or Google Play), sign in with the same account, and switch it on.
2. Open the address from part C in **Safari** (iPhone) or **Chrome** (Android) and sign in with your
   dashboard password and authenticator code.
3. Add it to the home screen:
   - **iPhone**: Share, then **Add to Home Screen**. From now on open the dashboard from that icon: iPhone
     only allows notifications for web apps opened from the home screen (iOS 16.4 or later).
   - **Android**: the menu (three dots), then **Install app** or **Add to Home screen**.
4. Open it from the new icon, go to **Alerts**, tap **Enable on this device**, and allow notifications.
5. Tap **Send test**. Every device you enabled should get a notification within a few seconds.

If the test does not arrive on Android, allow Chrome to run in the background (battery settings for
Chrome: unrestricted). Some Android skins, such as Honor's MagicOS, still only show the notifications
while the dashboard is open.

### Updating and removing

- To update, download the new release and run `.\rms.exe install` from its folder in an elevated terminal. Settings, tokens and
  history are kept.
- `rms uninstall` removes the service, the tray icon and the PATH entry. `rms uninstall --purge` also
  deletes the settings, logs and history.
- `rms remote off` stops sharing the dashboard; uninstalling Tailscale removes remote access completely.

## Hardware support

CPU load, memory, GPUs, disks, network, battery, processes, history, alerts, the dashboard and the agent
skill work the same on any Windows PC or laptop, whatever the brand. Temperature and fan sensors are the
part every manufacturer does differently:

| Machine | CPU temperature | Fan speeds |
|---|---|---|
| MSI laptops | exact, from the laptop firmware (tested) | CPU and GPU fan (tested) |
| ASUS laptops (ROG, TUF, Zenbook, Vivobook) | estimated, from Windows thermal zones | CPU, GPU and middle fan, from the ASUS firmware (not yet tested on real hardware) |
| Any other laptop or desktop (Dell, HP, Lenovo, Acer, Gigabyte, Razer, Samsung, custom builds) | estimated, from Windows thermal zones | not available yet |

Estimated temperatures come from the ACPI thermal zone Windows already exposes. On most laptops it follows
the CPU closely; on some desktops it is missing or stuck at a fixed value. The dashboard marks it with `~`
and `rms hw` shows which source your PC uses. NVIDIA GPUs also report temperature and clocks; AMD and Intel
GPUs report usage and memory.

If your brand is missing fan speeds and you can run a few read-only commands, open an issue: every brand
that exposes its sensors through firmware can be added the same way.

## Ask your agent

```
> why is my laptop so loud right now?

  rms -f compact
  cpu 71% 4.1GHz 88C 41.2W fan 4380/3020 | ram 63% 20.1G/31.7G | gpu RTX 4060L 97% 79C | ...
  rms ps -f tsv -t 5 -s cpu

The game you started (game.exe) is keeping the GPU at 97% and the CPU at 88 °C, so both fans are
close to full speed. Nothing else is above 2% CPU.
```

| The agent can | Using |
|---|---|
| Tell you how the PC is doing | live CPU and per-core load, memory, both GPUs, disks, network, battery, temperatures, fan RPM |
| Find what is slowing the PC down | processes sorted by CPU, memory, disk I/O, GPU or network |
| Look inside one process | command line, user, parent and children, open connections |
| Answer questions about the past | any metric over the last hour, day, month or year, with min and max |
| Explain alerts | what fired, when, the peak value, whether it is still going on |
| End, suspend, resume or reprioritise a process | only one you name, and only with a token that allows it |

**What the agent never does**, even when asked: shut down, restart or sleep the PC, start or stop Windows
services, create tokens or change the owner password. Those need an elevated terminal or a code from your
authenticator app, so they stay with you.

**What the agent sees**: the monitor's numbers plus process names, paths and command lines. It does not see
your screen, your files, your keystrokes or your browser history.

Behind the scenes the agent runs the same short commands you can type yourself:

![Terminal: rms -f compact, a temperature and fan history table, and the alert list](docs/cli.gif)

## Dashboard and phone

![History page switching between CPU, temperatures, fans and memory over 24 hours](docs/history.gif)

- **Overview**: live charts for every part of the machine, per-core bars, fan speeds.
- **Processes**: sort, filter, inspect, end, suspend, change priority.
- **History**: 15 minutes to a year, with min and max bands and the top processes for the period.
- **Alerts**: what is firing now, the last 7 days, the rules in use, and notification settings.
- **System**: shutdown, restart, sleep and hibernate with a cancelable countdown, Windows services, API
  tokens, the audit log and hardware details.

`rms remote on` serves the same dashboard over HTTPS inside your Tailscale network. Open it on your phone
and add it to the home screen to use it like an app. Notifications arrive as a Windows toast on the PC and
as browser push on devices you turn them on for.

## Why a skill and not an MCP server

Most "let the AI see my system" tools are MCP servers. Every MCP tool definition sits in the model's
context on every turn, whether you ask about your PC or not, and the tools usually answer in JSON.

This plugin is a skill. Until you ask about your PC, the agent sees one short description. When you do ask,
it reads the skill once and runs the `rms` CLI, choosing the smallest output for the question.

Measured on the same laptop. Tokens are estimated at about 4 bytes each.

| | MCP style | rms skill | Difference |
|---|---|---|---|
| In context on every turn | 2,422 B (11 tool definitions) | 290 B (skill description) | 8x smaller |
| "How is my PC?" | 5,229 B JSON snapshot | 193 B, one line | 27x smaller |
| Top 10 processes | 7,930 B JSON | 730 B table | 11x smaller |
| Active and recent alerts | 1,609 B JSON | 188 B | 9x smaller |
| Time per call | depends on the server | 17 to 24 ms | |
| Extra process to run | an MCP server | none | |

The MCP column is an equivalent tool list I wrote for this comparison, with one-line descriptions. Real
servers usually describe their tools at more length, so the gap tends to be bigger. The skill itself
(3.3 KB) is read once per conversation, the first time the PC comes up.

Put simply: "is anything wrong with my PC?" costs about 50 tokens of output instead of about 1,300, and
conversations that never mention the PC pay almost nothing for having the plugin installed.

## How light it is

Measured over 30 seconds on the same laptop, with the service sampling every 2 seconds:

| | |
|---|---|
| CPU | 0.05% of the machine on average, 0.15% at peak |
| Memory | 23 MB private |
| Disk | one SQLite write per minute |
| Binaries | `rms.exe` 6 MB, `rms-tray.exe` 0.3 MB |

It is written in Rust and talks to Windows directly: performance counters, ETW, the NVIDIA driver API, and
the laptop firmware for fans. It never wakes a sleeping NVIDIA GPU just to read it, and it only traces
per-process network traffic while someone has the process list open.

## All commands

Every command takes `-f human|compact|tsv|json` (`--json` for short), and `--fields a,b.c` trims JSON to
the fields you name.

### Live readings

| Command | What it shows |
|---|---|
| `rms` or `rms snapshot` | everything |
| `rms cpu` | total and per-core load and clock |
| `rms mem` | memory use |
| `rms disk` | drives, free space, read and write speed |
| `rms net` | network adapters and throughput |
| `rms gpu` | both GPUs: load, VRAM, temperature, clocks, sleep state |
| `rms battery` | charge, rate, AC or battery |
| `rms hw` | static hardware: CPU model and cores, RAM, GPUs, Windows version |
| `rms watch` | repeat the snapshot (`-i <ms>` period, `-n <count>` times) |

### Processes

| Command | What it does |
|---|---|
| `rms ps` | process list. `-s cpu\|mem\|io\|gpu\|net\|threads\|handles\|pid\|name`, `-t <n>` rows, `--offset <n>`, `--all`, `--name <text>`, `--min-cpu <pct>`, `--min-mem <MB>`, `--tree` |
| `rms proc <pid\|name>` | one process: command line, user, elevation, children, connections |
| `rms kill <pid\|name>` | end it. `--tree` includes children, `--yes` skips the question |
| `rms suspend <pid\|name>` | freeze all its threads |
| `rms resume <pid\|name>` | unfreeze it |
| `rms priority <pid\|name> <level>` | `idle`, `below-normal`, `normal`, `above-normal` or `high` |

### History and alerts

| Command | What it does |
|---|---|
| `rms history <metric,...>` | stored values. `--from` and `--to` take `now`, `-30s`, `-15m`, `-2h`, `-7d` or epoch ms. `--points <n>`, `--minmax` |
| `rms history --list` | every metric name you can ask for |
| `rms alerts` | active alerts and recent events. `--from -7d` for older ones |

Metric names look like `cpu.usage_pct`, `cpu.temp_c`, `fan0.rpm`, `gpu0.temp_c`, `mem.load_pct`,
`vol.C.free_pct`, `net.rx_bps` and `bat.pct`. `*` matches one part, as in `gpu*.temp_c`.

### Service and setup

`install`, `uninstall`, `owner setup` and creating or revoking tokens need an elevated terminal.

| Command | What it does |
|---|---|
| `rms install` | install the service, the tray icon and PATH entry; also upgrades in place |
| `rms uninstall` | remove them. `--purge` also deletes config, logs and history |
| `rms status` | service state, sampling interval, last sample |
| `rms service --console` | run the service in the terminal instead (for testing) |
| `rms owner setup` | set the dashboard password and authenticator |
| `rms token list` | API tokens |
| `rms token create <name> --scope <scopes>` | new token. Scopes: `read`, `process:control`, `service:control`, `launch`, `power`, `admin` |
| `rms token revoke <id>` | delete a token |

### Power, services and remote access

| Command | What it does |
|---|---|
| `rms power` or `rms power status` | any pending shutdown or restart |
| `rms power <shutdown\|restart\|sleep\|hibernate>` | runs after a countdown. `--delay <s>` (default 60), `--force`, `--totp <code>` |
| `rms power cancel` | cancel the countdown |
| `rms power lock` | lock the screen |
| `rms svc` or `rms svc list` | running Windows services. `--name <text>`, `--all` |
| `rms svc <start\|stop\|restart> <name>` | control a service |
| `rms remote status` | Tailscale state and the dashboard address |
| `rms remote on` / `rms remote off` | serve the dashboard over Tailscale HTTPS, or stop |

## Using it on a PC you are not sitting at

Your agent can run anywhere in your Tailscale network and point the CLI at the PC:

```
rms token create claude --scope read      (on the PC, elevated)
set RMS_HOST=100.x.y.z:8737               (where the agent runs)
set RMS_TOKEN=rms_...
```

Use `--scope read,process:control` if you want the agent to be able to end or suspend processes you ask about.

## Requirements and limits

- Windows 11, 64-bit. Built and tested there; Windows 10 should work but has not been tried.
- CPU temperature and fan speeds depend on the brand; see [Hardware support](#hardware-support).
- NVIDIA temperature and clocks need the NVIDIA driver. Every GPU gets usage and memory.
- Browser notifications were tested in Edge on Windows. Some Android skins (seen on Honor MagicOS) only
  show them while the dashboard is open.
- Remote access needs Tailscale, with HTTPS certificates turned on in its admin console.

## Security

- The API listens only on localhost and your Tailscale address.
- Tokens are stored hashed and carry scopes. The local CLI token is read-only.
- The dashboard asks for a password and a one-time code. Shutdown, restart and service changes ask for a
  fresh code every time.
- Every change goes into an audit log you can read in the dashboard.

## License

MIT. See [LICENSE](LICENSE). The libraries rms is built on keep their own licenses.

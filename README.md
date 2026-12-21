# rms

A small Windows monitor you can ask questions. It watches your PC (CPU, memory, GPU, disks, network,
battery, temperatures, fans, every process), keeps a year of history, warns you when something goes
wrong, and lets Claude Code read all of it through one plugin, with no MCP server.

```
> why is my laptop so loud right now?

  rms -f compact
  cpu 71% 4.1GHz 88C 41.2W fan 4380/3020 | ram 63% 20.1G/31.7G | gpu RTX 4060L 97% 79C | ...
  rms ps -f tsv -t 5 -s cpu

The game you started (game.exe) is keeping the GPU at 97% and the CPU at 88 °C, so both fans are
close to full speed. Nothing else is above 2% CPU.
```

This repository holds the Claude Code plugin. The monitor itself is one `rms.exe` (6 MB) that runs as a
Windows service.

## Why a skill and not an MCP server

Most "let the AI see my system" tools are MCP servers. Every MCP tool definition sits in the model's
context on every turn, whether you ask about your PC or not, and the tools usually answer in JSON.

This plugin is a skill. Until you ask about your PC, Claude sees one short description. When you do ask,
it reads the skill once and runs the same `rms` command you would type, choosing the smallest output
for the question.

Measured on my laptop (i7-12650H, RTX 4060 Laptop, Windows 11). Tokens are estimated at about 4 bytes each.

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

## What Claude can do with it

| Claude can | Using |
|---|---|
| Tell you how the PC is doing | live CPU and per-core load, memory, both GPUs, disks, network, battery, temperatures, fan RPM |
| Find what is slowing the PC down | processes sorted by CPU, memory, disk I/O, GPU or network |
| Look inside one process | command line, user, parent and children, open connections |
| Answer questions about the past | any metric over the last hour, day, month or year, with min and max |
| Explain alerts | what fired, when, the peak value, whether it is still going on |
| End, suspend, resume or reprioritise a process | only one you name, and only with a token that allows it |

What Claude never does, even when asked: shut down, restart or sleep the PC, start or stop Windows
services, create tokens or change the owner password. Those need an elevated terminal or a code from your
authenticator app, so they stay with you.

What Claude sees: the monitor's numbers plus process names, paths and command lines. It does not see your
screen, your files, your keystrokes or your browser history.

## What you can do yourself

- **Dashboard** at `http://127.0.0.1:8737`: live charts, a process manager, history from 15 minutes to a
  year, alerts, shutdown and restart with a countdown you can cancel, Windows services, API tokens and an
  audit log. You sign in with a password and an authenticator code.
- **From your phone**: `rms remote on` serves the dashboard over HTTPS inside your own Tailscale network.
  Add it to the home screen and it behaves like an app.
- **Notifications** when an alert fires or a shutdown countdown starts: a Windows toast on the PC, and
  browser push on devices you turn it on for.
- **Tray icon** with status, pause, cancel a pending shutdown, and a shortcut to the dashboard.
- **The same CLI Claude uses**, for scripts and quick checks.

## Install

1. Install the monitor. In an elevated terminal:

   ```
   rms install
   rms owner setup
   ```

   `install` registers the service and the tray icon and adds `rms` to PATH. `owner setup` sets the
   dashboard password and shows a QR code for your authenticator app.

2. Add the plugin to Claude Code:

   ```
   claude plugin marketplace add Doberlius/rms-marketplace
   claude plugin install rms@rms-marketplace
   ```

   Inside a session, the same is `/plugin marketplace add Doberlius/rms-marketplace` followed by
   `/plugin install rms@rms-marketplace`.

3. Ask about your PC. On the same machine there is nothing else to set up: the CLI picks up a read-only
   token the service made for you.

### A PC you are not sitting at

Claude Code can run anywhere in your Tailscale network and point the CLI at the PC:

```
rms token create claude --scope read      (on the PC, elevated)
set RMS_HOST=100.x.y.z:8737               (where Claude Code runs)
set RMS_TOKEN=rms_...
```

Use `--scope read,process:control` if you want Claude to be able to end or suspend processes you ask about.

## Commands worth knowing

```
rms                          everything, readable
rms -f compact               one line
rms ps -s mem -t 10          top memory users
rms proc 1234                one process in detail
rms kill 1234                end a process (asks first)
rms history cpu.temp_c --from -7d --points 24 --minmax
rms alerts
rms power restart --delay 120 --totp 123456
rms remote on
```

Every command takes `-f human|compact|tsv|json`, and `--fields a,b.c` trims JSON down to what you need.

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

## Requirements and limits

- Windows 11, 64-bit. Built and tested there; Windows 10 should work but has not been tried.
- CPU temperature and fan speeds come from MSI laptop firmware. Other machines show them as unavailable.
- NVIDIA temperature and clocks need the NVIDIA driver. Every GPU gets usage and memory.
- Browser notifications were tested in Edge on Windows. Some Android skins (seen on Honor MagicOS) only
  show them while the dashboard is open.
- Remote access needs Tailscale, with HTTPS certificates turned on in its admin console.

## Security

- The API listens only on localhost and your Tailscale address.
- Tokens are stored hashed and carry scopes: `read`, `process:control`, `service:control`, `power`, `admin`.
- The dashboard asks for a password and a one-time code. Shutdown, restart and service changes ask for a
  fresh code every time.
- Every change goes into an audit log you can read in the dashboard.

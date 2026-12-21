---
name: rms
description: Read a Windows PC's live health and history through the `rms` CLI. Use for the PC's CPU, memory, GPU, disk, network, battery, temperatures or fans; what is slowing it down or using resources; alerts; past usage ("last night", "this week"); and ending or suspending a process the user names.
---

# rms

`rms` is the CLI of the RMS monitor running on the user's Windows PC. Every call answers in about 65 ms from the background service, so call it freshly instead of reusing earlier output.

## Reach

- **This PC:** run `rms` directly. It reads the local service with a read-only token it finds on its own.
- **Another PC over Tailscale:** set `RMS_HOST=<tailscale-ip>:8737` and `RMS_TOKEN=<token>` in the environment of the call. The user creates the token on that PC with `rms token create <name> --scope read` (add `process:control` only if they want you to act on processes).

`rms` missing from PATH means the monitor is not installed on this machine: say so and stop.

## Pick the smallest output

| Question | Command |
|---|---|
| Overall state, "how is my PC" | `rms -f compact` (one line) |
| What is using CPU / memory / GPU / disk / network | `rms ps -f tsv -t 10 -s <cpu\|mem\|gpu\|io\|net>` |
| Processes matching a name | `rms ps -f tsv --name <text>` |
| One process in depth (command line, user, children, connections) | `rms proc <pid> -f json` |
| One domain | `rms <cpu\|mem\|disk\|net\|gpu\|battery> -f tsv` |
| Specific fields only | `rms -f json --fields cpu.temp_c,memory.load_pct` |
| Alerts now and recently | `rms alerts` (add `--from -7d` for older) |
| A metric over time | `rms history <metric,...> --from -24h --points 24 -f tsv` |
| Which metrics exist | `rms history --list` |
| Static hardware | `rms hw` |

History metric names are dotted and globbable: `cpu.usage_pct`, `cpu.temp_c`, `fan0.rpm` (CPU fan), `fan1.rpm` (GPU fan), `gpu*.temp_c`, `mem.load_pct`, `vol.C.free_pct`, `net.rx_bps`, `bat.pct`. Times: `now`, `-30s`, `-15m`, `-2h`, `-7d`. Each history row carries the average of its bucket; add `--minmax` when peaks matter.

A temperature whose JSON `quality` is `estimated` comes from the Windows thermal zone rather than a CPU sensor: mention that when it matters. Fan speeds exist only on some brands (`rms hw` names the sensor source).

Values marked `-` are unavailable (for example the NVIDIA GPU while it sleeps; it is never woken for monitoring). Report them as unavailable rather than zero.

## Acting on processes

Act only on a process the user asked you to act on, and name it back in your answer.

1. Resolve it to a PID with `rms ps -f tsv --name <text>`; a name matching several processes is refused without `--all`, so pick the PID the user meant (ask when it is ambiguous).
2. Run `rms <kill|suspend|resume> <pid> --yes`, or `rms priority <pid> <idle|below-normal|normal|above-normal|high>`. Add `--tree` to `kill` to include child processes.

Done when the command prints its result line, e.g. `chrome.exe (1234): killed`; listings lag by up to a second, so trust that line over an immediate `ps`. A `403 token lacks scope 'process:control'` means the token is read-only: tell the user which scope to grant. Critical system processes are refused by design.

Power (`rms power …`), Windows services (`rms svc start|stop|restart`), tokens and owner setup stay with the user: they need an elevated terminal or an authenticator code. Point the user to the command when they ask for one of these.

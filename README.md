# backpack

**`caffeinate`, but for the closed lid.** Keep an Apple Silicon MacBook awake
with the lid shut, on battery — so Claude Code (or anything) keeps running in
your bag.

```sh
sudo -v && backpack &     # lid can now be closed; fg / kill %1 to stop
```

## Why not just `caffeinate`?

`caffeinate` holds IOKit **power assertions**. By Apple's design those cannot
prevent **lid-close sleep** — close the lid on battery and the Mac sleeps
regardless. The only thing that stops it is the `SleepDisabled` flag in
`IOPMrootDomain`, set via `pmset -a disablesleep 1`. `backpack` is a thin,
caffeinate-shaped wrapper around exactly that flag — no kernel extension, no SIP
changes. (Same mechanism the Lidless app and Amphetamine's closed-display mode
use.)

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/wolf019/backpack/main/backpack \
  -o /usr/local/bin/backpack && chmod +x /usr/local/bin/backpack
```

(Use `sudo` or pick any dir on your `PATH` if `/usr/local/bin` isn't writable.)
Or clone and symlink:

```sh
git clone git@github.com:wolf019/backpack.git
ln -s "$PWD/backpack/backpack" /usr/local/bin/backpack
```

## Usage

```sh
backpack                  # keep awake (lid may be closed) until you kill it
sudo -v && backpack &     # background it; then  fg  /  kill %1  to stop
backpack -t 3600          # keep awake for one hour, then auto-restore
backpack -g               # ...with a thermal + low-battery auto-pause guard
backpack status           # show flag / thermal / battery (no sudo)
backpack off              # clear a stuck flag (e.g. after a kill -9); one-shot
```

| Flag / subcommand | Meaning |
|-------------------|---------|
| `-t SECONDS` | Stay awake this long, then restore and exit. |
| `-g`, `--guard` | Pause (let the Mac sleep to recover) when it runs hot or the battery hits the cutoff; re-arm on recovery. |
| `--min-battery N` | Guard cutoff percent on battery power (default `20`). |
| `status` | Print current flag state, thermal level, and battery. No sudo. |
| `off` | One-shot: clear the `SleepDisabled` flag and exit. |
| `-h`, `--help` | Help. |

It restores normal sleep on any clean exit — Ctrl-C, `kill`, terminal close, or
timeout — and a reboot resets the flag too. It needs `sudo` once (the flag is
root-only) and keeps that auth warm so it can restore without prompting again.
The process stays owned by **you**, so `kill %1` works like it does for
`caffeinate` (running it under `sudo` would break that).

## The `-g` guard

Without `-g`, `backpack` is pure caffeinate: you're responsible for killing it.

With `-g` it polls thermal state (`ProcessInfo.thermalState`) and battery every
15s. If the Mac reaches **serious** thermal pressure, or drops to/below the
battery cutoff on battery power, it **clears the flag** — so with the lid shut
the Mac simply sleeps and cools/preserves charge. Reopen the lid once it's
recovered and `backpack` re-arms automatically. No processes are killed; the
whole machine just pauses and resumes.

> The thermal reader is a tiny Swift helper compiled once to
> `~/.local/state/backpack/`, falling back to `notifyutil` if `swiftc` is absent.

## Two honest caveats

1. **Heat.** Lid-closed + battery + a sealed bag = little airflow: the Mac runs
   **hot** and drains fast. Use `-g`, or don't leave it unattended for long.
2. **`kill -9`.** SIGKILL can't be trapped, so a hard kill leaves the flag set
   until you run `backpack off` (or reboot, which also clears it).

## Verify (no lid needed)

While `backpack` runs, in another terminal:

```sh
pmset -g | grep -i SleepDisabled     # -> "SleepDisabled  1"
```

Kill it and the line returns to `0` / disappears. For the real test: start it,
close the lid on battery, and check it's still up (SSH in from your phone, or
look at `uptime` afterward).

## License

MIT — see [LICENSE](LICENSE).

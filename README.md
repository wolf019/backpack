# backpack

`caffeinate`, but for the **closed lid**. Keeps an Apple Silicon MacBook awake
with the lid shut, on battery — so Claude Code (or anything) keeps running in
your bag.

## Why not just `caffeinate`?

`caffeinate` holds IOKit **power assertions**. By Apple's design those cannot
prevent **lid-close sleep** — close the lid on battery and the Mac sleeps
regardless. The only thing that stops it is the `SleepDisabled` flag in
`IOPMrootDomain`, set via `pmset -a disablesleep 1`. `backpack` is a thin,
caffeinate-shaped wrapper around exactly that flag. (Same mechanism the Lidless
app and Amphetamine's closed-display mode use — no kext, no SIP changes.)

## Install

```sh
ln -s "$PWD/backpack" /usr/local/bin/backpack   # or ~/bin, anywhere on PATH
```

## Use

```sh
backpack                  # keep awake (lid may be closed) until you kill it
sudo -v && backpack &     # background it; then  fg  /  kill %1  to stop
backpack -t 3600          # keep awake for one hour, then auto-restore
```

It restores normal sleep on any clean exit — Ctrl-C, `kill`, terminal close, or
timeout — and a reboot resets the flag too. It needs `sudo` once (the flag is
root-only) and keeps that auth warm so it can restore without prompting again.
The process stays owned by **you**, so `kill %1` works like it does for
`caffeinate` (running it under `sudo` would break that).

## Verify (no lid needed)

While `backpack` runs, in another terminal:

```sh
pmset -g | grep -i SleepDisabled     # -> "SleepDisabled  1"
```

Kill `backpack`, run it again — the line goes back to `0` / disappears. For the
real test: start it, close the lid on battery, and check it's still up (e.g.
SSH in from your phone, or look at `uptime` after).

## No guard rails — on purpose

There is **no** thermal or battery cutoff. Lid-closed + battery + a sealed bag =
little airflow: the Mac gets **hot** and drains fast. You start it, you kill it.
Don't leave it unattended for long.

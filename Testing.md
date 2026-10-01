The source package `TESTING.md` contains the complete regression checklist for **v0.1.1**.

## Automated tests

Run:

```bash
./run_host_tests.sh
```

The suite covers the existing playback engine and sound registry plus Night Mode `HH:MM` parsing, same-day intervals, overnight intervals, equal-boundary full-day mute semantics, and the complete optional C bridge.

## Night Mode qualification

Already verified on hardware in pre-RC Night Mode testing:

- disabling Night Mode immediately restores playback while inside the configured quiet interval;
- re-enabling Night Mode immediately mutes playback again;
- Night Mode configuration persists across application/device reset.

Validate both a same-day interval and an interval that crosses midnight. Confirm that `From`/`To` are hidden while Night Mode is disabled, that all playback paths are blocked while muted, that an already-running sound is stopped when the interval begins, and that playback remains available if WLED has no valid local time yet.

## Bridge qualification

The optional bridge now includes `playRepeat`, `beep`, and `tone` in addition to the v0.1.0 operations. Repeat a minimal iDotMatrix consumer smoke test after compiling the development build.

## Stable-baseline regression

All 15 built-in sounds, active/passive playback, repeat/loop behavior and the existing UI remain inherited from v0.1.0 and should receive a short smoke test only. Do not retune qualified sounds unless a genuine regression is found.

See repository `TESTING.md` for the full matrix.

# Testing

The source package `TESTING.md` contains the complete release-validation checklist for **v0.1.0-rc.8**.

## Automated tests

Run:

```bash
./run_host_tests.sh
```

The suite covers playback sequencing, finite repeat, infinite loop, scheduler jitter, custom tone behavior, strict HTTP-input parsing and the exact 15-sound registry.

`tests/test_static.py` is also designed to run independently of the current working directory.

## Hardware qualification

All 15 built-in sounds have been approved on passive-buzzer hardware. Active-buzzer playback has also been validated. Before final release, perform a minimal regression on the intended WLED target covering trigger polarity, passive volume, Play/Stop and active/passive operation.

## API qualification

Verify one-shot playback, `repeat=N`, infinite `loop=1`, Stop, custom tone and beep. Negative tests must reject malformed, signed or out-of-range numeric values and ambiguous multi-command requests.

## Integration qualification

The final v0.1.0 gate is a real consumer usermod using `WLEDBuzzerService`. The planned iDotMatrix migration is the intended end-to-end consumer test.

See the repository `TESTING.md` for the full command matrix and promotion rule.


RC6 additionally verifies the optional weak-link C bridge used by consumers that must compile without the Buzzer Usermod.

## RC8 focused regression

Verify representative short and long sounds once and in repeat/loop mode. One-shot playback must preserve the validated audible sequence, while repeated playback must insert a clear silent separation between complete executions. Check at least `beep`, `triple_beep`, `victory`, and `alarm`. No note frequency, note duration, or internal-note gap is retuned in RC8.

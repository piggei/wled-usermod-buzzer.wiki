# Testing and release qualification

The source package `TESTING.md` is the canonical detailed checklist for **v0.1.0-rc.4**.

## Automated regression

```bash
./run_host_tests.sh
cd /tmp && python3 /path/to/wled-usermod-buzzer/tests/test_static.py
sha256sum -c MANIFEST.sha256
```

RC3 adds exact 15-ID registry validation and host tests for strict numeric/boolean parsing.

## Hardware baseline

All 15 built-in sounds have already been approved on passive hardware, and active-buzzer playback has been validated. RC3 does not modify any sound definition. Run a minimal regression for trigger polarity, passive volume, Play replacement and Stop.

## HTTP hardening cases

These must return `400` without unintended playback:

```bash
curl -i "http://<WLED-IP>/buzzer?tone=-1&duration=200"
curl -i "http://<WLED-IP>/buzzer?tone=1000&duration=-1"
curl -i "http://<WLED-IP>/buzzer?beep=abc"
curl -i "http://<WLED-IP>/buzzer?play=alarm&repeat=3abc"
curl -i "http://<WLED-IP>/buzzer?play=alarm&repeat=0"
curl -i "http://<WLED-IP>/buzzer?play=alarm&repeat=256"
curl -i "http://<WLED-IP>/buzzer?play=alarm&loop=1&repeat=3"
curl -i "http://<WLED-IP>/buzzer?play=alarm&tone=1000"
```

`loop=False` is accepted as false; unsupported boolean strings such as `loop=yes` are rejected.

## JSON hardening

Negative numbers, stringified numeric values, repeat outside 1-255, loop+repeat, and multiple command categories must be ignored. Valid JSON tone/beep limits are 20-20000 Hz and 1-60000 ms.

## Remaining release gates

1. Complete a real WLED build on the release target and record WLED commit/version, PlatformIO environment, MCU and Arduino-ESP32 version.
2. Exercise the C++ service from a real consumer usermod. The planned iDotMatrix migration is the primary integration gate.
3. Recheck active/passive hardware behavior after the RC3 hardening changes.
4. Confirm the corrected UI labels appear once each and refresh the screenshot if necessary from the real target.

See [RC3 audit](RC3-Audit) for finding-by-finding disposition.

## RC4 UI regression gate

On the real **Config -> Usermods -> Buzzer** page verify all of the following before promoting RC4:

- labels are exactly `Enabled:`, `GPIO Pin:`, `Buzzer Type:`, `Trigger level:`, `Volume:`, `Sound:`;
- no duplicate words are visible;
- the separator immediately below the Buzzer title is hidden;
- Active hides only Volume plus the explanatory line;
- Passive restores Volume plus the explanatory line;
- Sound, Play, Stop, save warning and Show API commands remain visible in both modes.

A new screenshot should be captured only after this gate passes.

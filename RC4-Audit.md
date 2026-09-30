# v0.1.0-rc.4 audit / RC3 UI regression disposition

RC4 is a focused corrective release candidate. It retains all RC3 hardening from the RC2 technical audit and rolls back only the configuration-page DOM changes that regressed the validated layout.

## What went wrong in RC3

RC3 extended the row-wrapping helper from the proven `Buzzer Type`/`Volume` handling to `Enabled`, `GPIO`, `Trigger` and `Sound`. On the real WLED Usermods page this changed the DOM structure enough to reintroduce the title separator, truncate/alter labels and cause the Active/Passive visibility logic to hide unrelated controls.

## RC4 corrective action

- restore the RC2/b009 structural approach;
- wrap/move only the passive Volume row because that row must be hidden as a unit;
- relabel all other fields in place without moving their DOM nodes;
- expected labels: `Enabled:`, `GPIO Pin:`, `Buzzer Type:`, `Trigger level:`, `Volume:`, `Sound:`;
- keep the title separator suppression used by the previously working UI;
- keep API/input/concurrency/diagnostic hardening from RC3 unchanged;
- keep all 15 qualified sound definitions byte-unchanged;
- do not ship a replacement screenshot until the RC4 rendering is confirmed on real WLED.

## RC2 audit finding status

The F-01 through F-06 and F-08 through F-11 hardening implemented in RC3 remains present. F-07 (UI labels) is re-opened by the RC3 regression and is addressed again in RC4 with the narrower implementation above.

## Gates before final

1. Real WLED build on the intended release target.
2. RC4 UI regression gate on the real Usermods page.
3. Minimal active/passive hardware regression.
4. Real C++ consumer integration through `WLEDBuzzerService` (planned via iDotMatrix).
5. Fresh screenshot only after the RC4 UI gate passes.

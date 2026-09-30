# v0.1.0-rc.1 audit

This page records the release audit performed against the v0.1.0-rc.1 source package and its documentation baseline.

## Audit scope

Reviewed:

- playback engine and finite/infinite repetition logic;
- active/passive hardware abstraction;
- GPIO and LEDC resource handling;
- ESP32 timer servicing and WLED-loop fallback;
- built-in sound registry;
- HTTP API;
- WLED JSON API;
- public C++ service;
- runtime configuration handling;
- configuration-page JavaScript;
- diagnostics;
- host/static tests;
- README, TESTING, CHANGELOG and package manifest;
- wiki/API consistency.

## Automated checks

The following pass on the RC1 package:

```text
./run_host_tests.sh
python3 tests/test_static.py
sha256sum -c MANIFEST.sha256
```

The package manifest validates successfully.

## Findings

### A1 — JSON explicit `repeat: 0` semantics differ from HTTP

**Severity:** Low / API consistency

HTTP correctly rejects:

```text
/buzzer?play=alarm&repeat=0
```

with `400`.

The RC1 JSON parser reads `repeat` with a default of zero and checks only whether the resulting value is greater than zero. Therefore an explicitly supplied:

```json
{"buzzer":{"play":"alarm","repeat":0}}
```

falls through to normal one-shot playback instead of being rejected/ignored as an invalid repeat count.

**Recommendation:** before final v0.1.0, distinguish an absent `repeat` member from an explicitly present value and accept only 1-255 when the member exists. Add a regression test.

### A2 — Active-buzzer hardware qualification remains a release gate

**Severity:** Qualification gap, not a static-code defect

The passive path has received extensive real-hardware use during sound tuning. RC1 documentation still requires a dedicated active-buzzer smoke test for High/Low trigger behavior and rhythm-only playback before final promotion.

### A3 — `success` and `attention` remain explicit sound-validation gates

**Severity:** Qualification gap

These registry entries are present and structurally valid, but they were not individually approved during the sound-tuning sequence that qualified the other principal sounds.

### A4 — Full consumer-usermod integration remains a release gate

**Severity:** Qualification gap

The public `WLEDBuzzerService` interface is present and statically reviewed. Final qualification should include a real consumer usermod calling `play`, `playRepeat`, `stop`, `beep` and/or `tone`. The intended iDotMatrix migration is an appropriate integration test.

## Non-blocking observations

- Playback is non-blocking; no `delay()` is used in the WLED integration.
- Finite repeat tests verify total-execution semantics.
- Infinite loop tests verify continued playback beyond three iterations.
- Resource teardown uses the stored active hardware configuration so a runtime config change does not release the wrong pin/channel.
- The direct HTTP API distinguishes unknown sounds and unavailable hardware with explicit status codes.
- Sound IDs are stable API identifiers shared by HTTP, JSON, UI and C++ consumers.

## Documentation finding corrected for the audit set

The source `CHANGELOG.md` contains a second `# Changelog` heading inherited from development history. It is cosmetic and does not affect firmware, but should be cleaned in the next package/documentation revision for a polished final history.

## RC1 disposition

RC1 is suitable for the planned release-candidate validation cycle. It should **not yet be promoted directly to final v0.1.0** until A1 is corrected and the remaining hardware/integration gates are completed.

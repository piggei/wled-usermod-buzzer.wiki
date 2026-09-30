# v0.1.0-rc.2 audit

This page records the release audit for **v0.1.0-rc.2**, incorporating the RC1 findings and the hardware validation completed after RC1.

## Audit scope

Reviewed:

- playback engine and one-shot / finite-repeat / infinite-loop behavior;
- active/passive hardware abstraction;
- GPIO and LEDC resource ownership;
- ESP32 timer servicing and WLED-loop fallback;
- complete built-in sound registry;
- HTTP API;
- WLED JSON API;
- public C++ service;
- runtime configuration handling;
- configuration-page JavaScript;
- diagnostics;
- host/static tests and package manifest;
- README, TESTING, CHANGELOG and wiki consistency.

## RC1 findings disposition

### A1 — explicit JSON `repeat:0`

**Status: FIXED in RC2.**

RC2 now distinguishes an omitted `repeat` member from an explicitly supplied value. When `repeat` is present, only values **1-255** are accepted. `repeat:0`, negative/out-of-range values, and `loop` combined with `repeat` are ignored and do not start playback. This now matches the HTTP API semantics.

### A2 — active-buzzer hardware qualification

**Status: BASIC HARDWARE GATE PASSED.**

Real active-buzzer playback has been tested successfully. High/Low trigger regression remains in the final qualification checklist so both supported polarity configurations are exercised where hardware permits.

### A3 — `success` and `attention` sound validation

**Status: CLOSED.**

Both sounds have now been explicitly approved on real passive-buzzer hardware. All 15 built-in sound IDs have hardware approval.

### A4 — consumer-usermod integration

**Status: OPEN RELEASE GATE.**

The public `WLEDBuzzerService` API is present and statically reviewed. A real consumer usermod still needs to exercise it. The planned iDotMatrix migration is the intended integration test before final v0.1.0 promotion.

## Additional qualification already completed

- Passive-buzzer sound library: all built-in sounds approved.
- Active-buzzer basic playback: passed on hardware.
- HTTP finite repeat (`repeat=N`): passed on hardware.
- HTTP infinite loop (`loop=1`) and explicit stop: passed on hardware.
- Configuration UI: frozen and exercised during development.
- `Victory`, `Fail`, `Yankee Doodle`, and `Star Wars` melody tuning: hardware-approved.

## Automated checks

The RC2 source package passes:

```text
./run_host_tests.sh
python3 tests/test_static.py
sha256sum -c MANIFEST.sha256
```

Static regression coverage now includes explicit JSON repeat-member detection and rejects the old RC1 implementation that defaulted an absent/present repeat to the same zero value.

## Code/documentation findings

- The duplicated `# Changelog` heading inherited by RC1 has been removed.
- README and wiki use quoted `curl` examples whenever an URL contains `&`.
- JSON and HTTP documentation now agree on finite-repeat limits and loop mutual exclusion.
- UI and sound definitions are unchanged from the hardware-qualified baseline.
- Playback remains non-blocking; no `delay()` is introduced.

## RC2 disposition

RC2 resolves the concrete RC1 API inconsistency and closes the outstanding sound/active-buzzer qualification items reported during the RC1 audit. It is suitable for the next release-candidate stage: target regression plus real C++ consumer integration through iDotMatrix. If that integration passes without code changes, RC2 is a strong candidate for promotion to final v0.1.0.

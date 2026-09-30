# v0.1.0-rc.3 audit and RC2 finding disposition

RC3 is a hardening release candidate produced from the technical audit of v0.1.0-rc.2. The qualified UI structure and all 15 sound definitions remain functionally unchanged; the changes are input validation, concurrency/lifecycle hardening, diagnostics consistency, UI-label cleanup, documentation and regression coverage.

## RC2 findings

| ID | RC2 finding | RC3 disposition |
|---|---|---|
| F-01 | signed -> unsigned clamp could turn negative values into maxima | **Fixed.** HTTP uses strict unsigned-decimal parsing before conversion; JSON rejects negative/out-of-range integers. |
| F-02 | stop result ignored by wrapper/API/teardown | **Fixed.** Engine stop takes the mutex with an indefinite wait; HTTP reports failure if stop cannot complete; teardown aborts instead of deallocating unsafely. `esp_timer_stop()` is checked. |
| F-03 | mutex-allocation failure left an unprotected fallback | **Fixed.** Playback fails closed when the mutex cannot be created. WLED-loop timing fallback is used only when the mutex exists. |
| F-04 | permissive `String::toInt()` accepted malformed prefixes | **Fixed.** Shared strict parser rejects signs, suffixes, empty values and overflow. Host regressions cover the cases. |
| F-05 | implicit multi-command precedence and case-sensitive flags | **Fixed.** HTTP rejects more than one command category; boolean text is strict and case-insensitive. JSON also ignores multi-command objects. |
| F-06 | diagnostics assembled from independent getter locks | **Fixed.** Engine exposes one mutex-protected `Snapshot`, used by `/buzzer`, `/json/info` and `/json/state`. |
| F-07 | duplicated UI labels (`Enabled Enabled`, `Pin GPIO`, `Sound Sound`) | **Fixed in code.** Label suffixes are no longer duplicated; the DOM normalizer sets one explicit label for each field. Documentation asset updated to the corrected labels. Real-target UI remains a release check. |
| F-08 | current wiki Web API example still showed `rc.1` | **Fixed.** Current examples show `rc.3`; historical RC1/RC2 audit pages intentionally retain their original version names. |
| F-09 | README used `ready` instead of actual `/json/info` idle terminology | **Fixed.** README/wiki list the actual textual states, including `idle` and `synchronization unavailable`. |
| F-10 | static test depended on the current working directory | **Fixed.** All source-document reads are rooted at the test file's repository path; direct execution from `/tmp` is part of the checklist. |
| F-11 | regression coverage omitted strict parsing, exact count and release consistency | **Improved.** Added host input-parser tests, exact 15-sound ID assertion, and RC3 static checks for hardening paths and labels. Wiki consistency is checked during packaging. |

## Input contract in RC3

HTTP numeric ranges are explicit and strict:

- frequency/tone: **20-20000 Hz**;
- duration/beep: **1-60000 ms**;
- finite repeat: **1-255** total executions.

HTTP accepts one command category per request (`stop`, `play`, `tone`, `beep`). Boolean text accepts only `0/1`, `false/true`, and `off/on`, case-insensitively.

## Synchronization/lifecycle model

A successfully created engine mutex is required for playback. The preferred scheduler remains `esp_timer` every 2 ms. If the timer cannot start but the mutex is valid, WLED-loop servicing is still safe. If mutex creation fails, `isReady()` is false and playback is disabled.

Teardown first stops the periodic timer and then stops the engine before detaching LEDC or releasing the GPIO. A failure to stop safely aborts teardown instead of continuing with resource deallocation.

## Diagnostics

RC3 takes one playback snapshot per response. This prevents combinations such as `playing=true` with a sound/note from a later state transition.

## Qualification status

Already established before RC3:

- all 15 built-in sounds approved on passive hardware;
- active-buzzer playback validated;
- HTTP finite repeat and infinite loop validated;
- qualified sound definitions frozen.

Still required before final v0.1.0:

1. Real WLED target build/regression of RC3 with release environment recorded.
2. HTTP/JSON hardening cases on-device.
3. Corrected UI-label check on the real Usermods page.
4. Real C++ consumer integration through `WLEDBuzzerService` (planned iDotMatrix migration).

## Release disposition

RC3 addresses the concrete code, UI, documentation and test-harness findings from the RC2 audit without changing the qualified sound library. Promotion to final should wait for the target and consumer gates above.

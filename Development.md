## Source layout

```text
BuzzerEngine.*          non-blocking playback engine
BuzzerSounds.*          built-in sound registry
BuzzerSchedule.h         host-testable Night Mode time/interval logic
WLEDBuzzerService.*     public C++ service interface + optional C bridge
usermod_buzzer.cpp      WLED integration, hardware backend, config and APIs
tests/                  host/static regression tests
docs/                   documentation assets
```

## Sound representation

Each passive-buzzer step is represented by:

```cpp
struct BuzzerNote {
  uint16_t frequencyHz;
  uint16_t durationMs;
  uint16_t gapMs;
};
```

A built-in sound has a stable ID, display label, note pointer and note count.

The same timing data is reused for active buzzers, while frequency is ignored by the active hardware backend.

## Timing model

Playback is non-blocking. On ESP32, the engine is serviced by a periodic 2 ms `esp_timer` after the mutex is created. If the timer cannot run, a mutex-protected WLED-loop fallback is used. If mutex creation itself fails, playback is disabled rather than exposing unprotected asynchronous access.

The scheduler attempts to preserve the nominal phase across small service delays instead of accumulating each delay into the complete melody.

## Resource ownership

GPIO and passive-buzzer LEDC resources are allocated and released through WLED `PinManager`.

The usermod intentionally uses the generic out-of-tree usermod owner rather than requiring a WLED core `const.h` patch.

## Versioning

The project has independent versioning. The current release exposes:

```text
BUZZER_VERSION = 0.1.1
BUZZER_BUILD   = final
```

Release archives keep the root directory fixed as `wled-usermod-buzzer/`.

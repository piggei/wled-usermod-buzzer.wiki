The usermod exposes diagnostics through WLED JSON and through its direct status endpoint.

## `/json/info`

The WLED info response includes usermod entries for:

- version and build;
- disabled / GPIO not configured / synchronization unavailable / GPIO unavailable / not ready / muted by night mode / idle / playing state;
- Night Mode interval and whether it is disabled, active, muted, or waiting for valid WLED time;
- current sound while playing;
- timing source;
- last scheduler lateness;
- maximum scheduler lateness.

On ESP32 the preferred timing source is:

```text
esp_timer 2ms
```

If the engine mutex cannot be created, playback is disabled (`synchronization unavailable`). If the mutex is valid but the periodic timer cannot run, timing falls back to the WLED loop while retaining mutex protection.

## `/json/state`

The `buzzer` state object includes:

```text
ready
muted
nightMode
nightFrom
nightTo
playing
sound
loop
repeatRemaining
note
notes
frequency
```

These fields are captured from one mutex-protected engine snapshot, avoiding mixed values from different playback instants.

## `/buzzer`

A plain GET with no command parameters returns a compact usermod-specific status object with version/build, playback state, Night Mode configuration and current `muted` state.

## Timing interpretation

`late` and `max` measure how late the playback engine serviced a scheduled transition. A small non-zero value is normal because servicing is periodic rather than continuous. Large or growing values can indicate scheduler load or contention worth investigating.

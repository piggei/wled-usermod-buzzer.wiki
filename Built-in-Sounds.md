v0.1.1 retains the qualified v0.1.0 registry with these stable IDs:

| ID | UI label | Intended use |
|---|---|---|
| `beep` | Beep | Generic short indication |
| `double_beep` | Double Beep | Generic two-pulse indication |
| `triple_beep` | Triple Beep | Alarm-style three-pulse indication |
| `notification` | Notification | Short notification |
| `success` | Success | Positive result |
| `victory` | Victory | Short victory fanfare |
| `yankee_doodle` | Yankee Doodle | Melody cue |
| `fail` | Fail | Failure cue |
| `star_wars` | Star Wars | Melody cue |
| `warning` | Warning | Warning indication |
| `error` | Error | Low two-tone error indication |
| `connect` | Connect | Connection established |
| `disconnect` | Disconnect | Connection ended |
| `attention` | Attention | Attention indication |
| `alarm` | Alarm | Repeating alarm pattern |

## Active vs passive reproduction

The same registry is used for both hardware types.

On a **passive buzzer**, each entry contains frequency, note duration and following gap, so the intended melody is reproduced.

On an **active buzzer**, pitch is ignored because the hardware generates its own tone. The same definitions are reduced to their on/off rhythm.

## API stability

Use the sound **ID**, not the display label, in integrations:

```text
victory
alarm
notification
```

The string IDs are the public interface and should remain stable even if a melody is tuned in a later version.

## Validation status

All built-in sounds have received explicit hardware approval on the passive-buzzer test setup:

`beep`, `double_beep`, `triple_beep`, `notification`, `success`, `victory`, `yankee_doodle`, `fail`, `star_wars`, `warning`, `error`, `connect`, `disconnect`, `attention`, and `alarm`.

Basic active-buzzer playback has also been validated on real hardware. Active buzzers intentionally reproduce rhythm only.

## Repeat and loop separation

Every built-in sound has a non-zero final `gapMs`. `BuzzerEngine` applies that final gap only when another complete execution follows, either through finite `repeat=N` playback or infinite `loop=1`.

This means one-shot playback is unchanged: the sound stops immediately after its final audible note. Repeated playback receives an intentional silent pause between complete executions so that short beeps and longer melodies do not run into each other.

The current inter-execution gaps are:

| ID | Final gap |
|---|---:|
| `beep` | 200 ms |
| `double_beep` | 250 ms |
| `triple_beep` | 550 ms |
| `notification` | 250 ms |
| `success` | 300 ms |
| `victory` | 100 ms |
| `yankee_doodle` | 400 ms |
| `fail` | 350 ms |
| `star_wars` | 400 ms |
| `warning` | 250 ms |
| `error` | 300 ms |
| `connect` | 250 ms |
| `disconnect` | 250 ms |
| `attention` | 300 ms |
| `alarm` | 180 ms |

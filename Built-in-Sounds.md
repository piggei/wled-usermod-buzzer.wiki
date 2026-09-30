# Built-in sounds

The v0.1.0-rc.4 registry exposes these stable IDs:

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

## RC3 validation status

All built-in sounds have received explicit hardware approval on the passive-buzzer test setup:

`beep`, `double_beep`, `triple_beep`, `notification`, `success`, `victory`, `yankee_doodle`, `fail`, `star_wars`, `warning`, `error`, `connect`, `disconnect`, `attention`, and `alarm`.

Basic active-buzzer playback has also been validated on real hardware. Active buzzers intentionally reproduce rhythm only.

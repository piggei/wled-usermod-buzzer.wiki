## The buzzer does not play

Check:

- the usermod is enabled;
- the GPIO is configured;
- `/json/info` does not report **GPIO unavailable**;
- another WLED function has not claimed the same pin;
- for passive mode, an LEDC resource is available;
- the selected trigger level matches the hardware interface.

Use:

```bash
curl "http://<WLED-IP>/buzzer"
```

and inspect `ready` and `playing`.

## `repeat=3` plays only once from Bash

Quote the URL:

```bash
curl "http://<WLED-IP>/buzzer?play=alarm&repeat=3"
```

Without quotes, Bash interprets `&` as a background operator and sends only the part before it.

## An active buzzer does not reproduce melodies

This is expected. Active buzzers generate their own fixed pitch. They reproduce the on/off rhythm of built-in sounds only.

Use a passive buzzer when note pitch is required.

## Some passive notes sound louder than others

The configured PWM volume can be identical while acoustic loudness differs. Piezo elements have frequency-dependent efficiency and can become much louder close to resonance.

This does not necessarily indicate that the sound definitions use different volume levels.

## Play button does not reflect a hardware change

Save the Usermods configuration first. Hardware changes are applied from the saved configuration; the page explicitly warns to save before testing hardware changes.

## `GPIO unavailable`

The requested pin could not be allocated through WLED `PinManager`. Choose a free pin and save again.

## Playback timing looks irregular

Check **Buzzer timing** in `/json/info`. The preferred source is `esp_timer 2ms`; the info entry also shows last and maximum scheduler lateness. If the state reports `synchronization unavailable`, mutex allocation failed and playback is intentionally disabled.


## Buzzer is ready but playback does not start

Check Night Mode. When the current WLED local time is inside the configured quiet interval, the service remains ready but playback requests are intentionally muted. `/buzzer`, `/json/state`, and `/json/info` expose this condition.

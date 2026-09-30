# Configuration

Open **Config -> Usermods -> Buzzer**.

> RC4 UI contract: the real WLED page must show exactly `Enabled:`, `GPIO Pin:`, `Buzzer Type:`, `Trigger level:`, `Volume:`, and `Sound:`. The separator directly under the Buzzer title must be hidden. Selecting **Active** must hide only the passive-only Volume row plus its explanatory text.

## Enabled

Enables or disables the usermod. Disabling it stops playback and releases its hardware resources.

## GPIO Pin

The GPIO connected to the buzzer interface.

The usermod requests the pin from WLED `PinManager`. If the pin cannot be allocated, the buzzer remains unavailable rather than silently sharing the pin.

## Buzzer Type

### Active

An active buzzer contains its own oscillator. The usermod can switch it on and off but cannot choose the acoustic pitch.

Built-in sounds therefore reproduce **rhythm only** on active buzzers.

### Passive

A passive buzzer is driven by ESP32 LEDC. The usermod controls both pitch and timing, so melodies reproduce their defined notes.

## Trigger level

Selects the electrical level that means "buzzer active":

- **High** — active level is HIGH.
- **Low** — active level is LOW.

The same setting is supported for active and passive configurations.

## Volume

Visible for passive buzzers only.

The 0-100 slider controls LEDC duty used for tone output. Perceived acoustic loudness is not necessarily linear: piezo buzzers can be substantially louder around their resonant frequencies even when the configured duty is unchanged.

## Sound test

Select any built-in sound and press **Play**. Press **Stop** to terminate playback.

**Save the configuration before testing hardware changes.** The Play button tests the active saved hardware configuration.

## Show API commands

Displays ready-to-use Web API examples for the current device and selected sound.

# WLED Buzzer Usermod

**WLED Buzzer Usermod** is a standalone sound service for WLED on ESP32-family targets. It supports active and passive buzzers, built-in melodies and notification sounds, direct Web/HTTP control, WLED JSON commands, and a small C++ service API that other usermods can call.

> Documentation baseline: **v0.1.0-rc.4**

> The configuration screenshot is intentionally omitted from RC4 until the corrected layout is revalidated on the real WLED Usermods page.


## What it provides

- Active buzzer output using static GPIO levels.
- Passive buzzer output using ESP32 LEDC tones.
- Configurable High/Low trigger level.
- Passive-buzzer volume slider.
- Fully non-blocking playback engine.
- 2 ms `esp_timer` scheduler with mutex-protected WLED-loop fallback if the timer cannot run.
- GPIO and LEDC allocation through WLED `PinManager`.
- Built-in sounds selected by stable string IDs.
- Play/Stop test controls in **Config -> Usermods -> Buzzer**.
- HTTP/Webhook, WLED JSON, and internal C++ APIs.
- One-shot, finite-repeat, and infinite-loop playback.
- Runtime playback and timing diagnostics.

## Start here

- [Installation](Installation)
- [Configuration](Configuration)
- [Built-in sounds](Built-in-Sounds)
- [Web API](Web-API)
- [WLED JSON API](JSON-API)
- [C++ integration for other usermods](Cpp-Integration)
- [Diagnostics](Diagnostics)
- [Testing and release qualification](Testing)
- [Troubleshooting](Troubleshooting)
- [RC4 audit](RC4-Audit)
- [RC3 audit](RC3-Audit)
- [RC2 audit](RC2-Audit)
- [RC1 audit](RC1-Audit)

## Design principle

The usermod owns buzzer hardware, playback timing and sound definitions. Other components should request a logical sound such as `alarm`, `notification` or `victory` rather than driving a GPIO or LEDC channel themselves.

This separation allows projects such as display, gesture, sensor or automation usermods to use sound without duplicating buzzer hardware code.

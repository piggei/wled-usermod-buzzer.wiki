**WLED Buzzer Usermod** is a standalone sound service for WLED on ESP32-family targets. It supports active and passive buzzers, built-in melodies and notification sounds, direct Web/HTTP control, WLED JSON commands, and a small C++ service API that other usermods can call.

> Current documentation baseline: **v0.1.1**
> This stable release starts from the stable v0.1.0 baseline and adds Night Mode plus a complete optional C bridge. Existing qualified sounds and playback behavior are unchanged.


![WLED Buzzer Usermod configuration](images/wled-buzzer-usermod-gui.png)

## What it provides

- Active buzzer output using static GPIO levels.
- Passive buzzer output using ESP32 LEDC tones.
- Configurable High/Low trigger level.
- Passive-buzzer volume slider.
- Fully non-blocking playback engine.
- 2 ms `esp_timer` scheduler with mutex-protected WLED-loop fallback if the timer cannot run.
- GPIO and LEDC allocation through WLED `PinManager`.
- 15 built-in sounds selected by stable string IDs.
- Play/Stop test controls in **Config -> Usermods -> Buzzer**.
- HTTP/Webhook, WLED JSON, and internal C++ APIs.
- One-shot, finite-repeat, and infinite-loop playback.
- Runtime playback and timing diagnostics.
- Configurable Night Mode with a daily quiet interval.
- Complete optional weak-link C bridge for independent consumer usermods.

## Start here

- [Installation](Installation)
- [Configuration](Configuration)
- [Built-in sounds](Built-in-Sounds)
- [Web API](Web-API)
- [WLED JSON API](JSON-API)
- [C++ integration for other usermods](Cpp-Integration)
- [Diagnostics](Diagnostics)
- [Testing](Testing)
- [Troubleshooting](Troubleshooting)
- [Development](Development)

## Design principle

The usermod owns buzzer hardware, playback timing and sound definitions. Other components should request a logical sound such as `alarm`, `notification` or `victory` rather than driving a GPIO or LEDC channel themselves.

This separation allows display, gesture, sensor and automation usermods to use sound without duplicating buzzer hardware code.

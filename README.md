# StandBy Clock

<img width="180" height="180" alt="apple-touch-icon" src="https://github.com/user-attachments/assets/3cb63a05-f9d2-47da-bb97-74ccb4fcf7eb" />

A full-screen web app and Progressive Web App (PWA) inspired by Apple iPhone StandBy mode. Built with zero-dependency vanilla HTML, CSS, and JavaScript, it turns any phone, tablet, or desktop into a bedside desk clock and smart display.

---

## Features

### 14 Interactive Screens
Swipe up or down (or use your mouse wheel / arrow keys) to cycle smoothly through 14 screens:

1. **Digital** — Large tabular clock with date, AM/PM indicator, and 5 customizable styles (`Bold`, `Thin`, `Outline`, `Glow`, `Gradient`).
2. **Bold** — Stacked, high-contrast hours and minutes with accent coloring.
3. **Analog** — Vector watch dial with smooth sweeping second hand and 4 dial presets (`Classic`, `Minimal`, `Color`, `Sport`).
4. **Solar** — Tracks the sun (6:00 AM–6:00 PM) and moon (6:00 PM–6:00 AM) along a horizon arc alongside a digital readout.
5. **Rings** — Three concentric activity-style progress rings representing hours, minutes, and seconds.
6. **Words** — Human-readable fuzzy time display (e.g., *"It’s quarter past three"*).
7. **Flip** — Classic 3D split-flap card animation on each minute and hour change.
8. **Aurora** — Slowly drifting, blurred multi-color gradient backdrop behind bold typography.
9. **Calendar** — Oversized weekday/date view, full monthly calendar highlighting today, and up to 3 upcoming custom events.
10. **Gallery** — Ken Burns animated photo slideshow with local image upload (`Add photos`), built-in gradient fallback scenes, and a corner clock.
11. **Ambient** — Procedural Web Audio API soundscape mixer (`Rain`, `Ocean`, `Wind`, `Brown`, `Fan`) that lets you layer multiple sounds, adjust master volume, and set an auto-off sleep timer (`15`, `30`, or `60` minutes).
12. **Run** — Stopwatch and lap timer featuring an animated stadium-track progress indicator with `Start`/`Pause`, `Lap`, and `Reset` controls.
13. **Weather** — Full-screen manual weather display with animated particle and sky effects (`Clear`, `Cloudy`, `Rain`, `Snow`) and `°C`/`°F` conversion.
14. **Modular** — Three-tile smart display dashboard combining the clock, upcoming events (`Next up`), and current weather at a glance.

### Customization & Smart Display Tools
* **7 Accent Tints:** `Orange`, `Red`, `Green`, `Blue`, `Purple`, `Yellow`, and `White`.
* **Red Night Mode:** Switches the entire interface—including a red multiply filter over gallery photos—to low-glare red for dark rooms.
* **12 / 24-Hour Time:** Toggle between 12-hour (with AM/PM) and 24-hour formats.
* **OLED Burn-In Protection:** Automatically detects OLED devices (`iPhone`, `Samsung`)—or lets you pick a device profile manually—and subtly shifts the stage every 60 seconds.
* **Screen Wake Lock:** Keeps the screen awake automatically while the clock is active.
* **Persistent Settings:** All preferences, custom events, and weather entries are saved locally via `localStorage`.
* **Reduced Motion Support:** Respects `prefers-reduced-motion` system settings.

---

## Controls & Shortcuts

| Action | Touch / Mouse | Keyboard |
| :--- | :--- | :--- |
| **Next Screen** | Swipe up / Scroll down | `ArrowDown` or `ArrowRight` |
| **Previous Screen** | Swipe down / Scroll up | `ArrowUp` or `ArrowLeft` |
| **Show / Hide Controls** | Tap screen / Move mouse (auto-hides after 4.5s) | — |
| **Toggle Night Mode** | Tap **Night** in top bar | `N` |
| **Toggle Full Screen** | Tap **Full screen** in top bar | `F` |

---

## Project Structure

```text
├── index.html              # Complete app markup, styles, clock faces, audio engine & state logic
├── manifest.webmanifest    # PWA metadata, fullscreen display config & icon definitions
├── sw.js                   # Service worker for offline caching (standby-v1)
├── icons/                  # App & Apple Touch icons (192x192, 512x512, apple-touch-icon)
└── README.md               # Project documentation

# Desk Widgets: Project Notes

Everything important about how this project works, why it's built this way, and how to maintain it.

---

## 1. Overview

**Desk Widgets** is a Windows 11 desktop app that shows four widgets directly on the desktop:

| Widget | What it shows | Data source |
|---|---|---|
| **Clock** | Analog clocks: yours with today's date, plus any cities or countries you add | System clock; Open-Meteo geocoding finds a place's time zone |
| **Now playing** | Turntable: current song, album art on the record, tonearm + progress arc, play/pause/skip, seek | Windows media session API |
| **Lyrics** | The words of the song playing on Spotify, line by line as it's sung; scroll, tap a line to play from there | LRCLIB (free, no key) + Windows media session API |
| **Weather** | Temperature, conditions, high/low, next 6 hours | Open-Meteo (free, no API key) |
| **Calendar** | Month view with navigation, upcoming events, add events to any of your calendars | Google Calendar API |

- **Repo:** https://github.com/sevensixteeeen/desk-widgets
- **Privacy/terms site (for Google):** https://sevensixteeeen.github.io/desk-widgets-site/

---

## 2. Features

- Widgets sit **behind all apps** on the desktop and **survive Win+D** (Show desktop).
- **Colours come from your wallpaper** and update automatically when the wallpaper changes.
- **World clock:** one dial per place, light by day and dark by night. Click **+** to add a city or country; point at a clock and click **×** to remove it.
- **Six clock faces** (Settings, or `clockStyle` in `config.js`): classic, numerals, rings, 24-hour sun (default), turning bezel, digital ring.
- **24-hour sun face:** one turn is a whole day (noon at the top, midnight at the bottom, the night shaded from that city's real sunset to sunrise). The hand ends in that city's current **weather** by day (sun, partly cloudy, cloud, rain, snow, storm, fog) and **tonight's moon** at night, drawn in its real phase so it changes shape every night.
- **Now playing** works with Spotify, YouTube in Chrome, or any app that reports media to Windows, with no login. It's drawn as a turntable: the record spins while playing, and the tonearm creeps inward as the song goes on. The real album cover is the record's label. It shows which app is playing (**Spotify** or **YouTube**), and the **full song name**: long names wrap and shrink to fit instead of being cut off.
- **Seek:** click or drag the arc around the record to jump anywhere in the song (only in apps that let Windows move their playback position).
- **Calendar** shows events from every calendar ticked in the Google Calendar sidebar (holidays, shared, work). Each event has a dot in its calendar's colour. The list under the grid follows the month on screen.
- **Simple calendar** (Settings → Calendar → Style): only this month's dates, big and clear, with today in a filled square. It works without Google.
- **Browse months** with ‹ ›, or the mouse wheel over the dates; **Today** jumps back.
- **Add events** from the desktop: click a day or **+**, pick which calendar, and leave the time empty for an all-day event.
- **Settings window** (tray → Settings…): clock face with live previews of all six, second hand, 12/24-hour time, calendar style, today's colour, week start, °C/°F, now-playing style and the size of every widget. Changes apply right away.
- **Updates itself:** a minute after it starts, and once a day, it looks for a new version on GitHub and asks before installing it. The widgets close for a few seconds and come back where they were. Tray → **Check for updates…** looks right away.
- **Tray menu:** Show widgets (tick/untick each one), Settings…, Check for updates…, Lock widgets, Open at login, Quit.
- **Ctrl+Alt+L** locks/unlocks dragging from anywhere, with a brief "Locked"/"Unlocked" message.
- **Drag to move.** Positions are remembered.
- **Everything you set up survives a restart** (sizes, added clocks, weather city, positions), even when Windows shuts down without the app being quit.
- **Resize any widget:** drag the grip in its bottom-right corner, or Ctrl + mouse wheel over it. It scales evenly and remembers its size; double-click the grip for the default size. Locked widgets can't be resized.
- **One setting sets the default size of everything** (Settings → Size, or `scale` in `config.js`).

---

## 3. Tech stack and why

| Choice | Why |
|---|---|
| **Tauri 2** | Uses about 150–250 MB of RAM, versus 400–600 MB for Electron. The UI is still plain HTML/CSS. |
| **Rust backend** | Direct access to Windows APIs (media, window ownership) and reliable background work. |
| **Plain HTML/CSS/JS, no bundler** | Nothing to compile on the frontend; `withGlobalTauri` exposes `window.__TAURI__`. |
| **WebView2** | Built into Windows 11, so nothing extra to install. |
| **Open-Meteo** | Free, no API key, supports browser requests directly. |
| **Jost (variable font)** | One geometric typeface, any weight from 100 to 900. Thin for the big numbers, bold for titles. Bundled locally (SIL Open Font License), so it works offline. |

Options considered and rejected: **Electron** (too heavy for always-on widgets) and **Python + PySide6** (glass/blur styling is harder and it's less polished).

---

## 4. Architecture

```
┌──────────────────────── Tauri app (one process) ────────────────────────┐
│                                                                          │
│  Rust core (src-tauri/src)                                               │
│   ├─ media.rs      → Windows media session (now playing, controls, seek) │
│   ├─ lyrics.rs     → song lyrics from LRCLIB, kept on disk               │
│   ├─ gcal.rs       → Google sign-in, list calendars, read/add events     │
│   ├─ wallpaper.rs  → reads the current wallpaper file                    │
│   ├─ settings.rs   → saved settings (lock, hidden/shown widgets)         │
│   ├─ store.rs      → saved widget setup (sizes, clocks, city)            │
│   ├─ update.rs     → looks for a new version on GitHub, installs it      │
│   └─ lib.rs        → commands, tray menu, shortcut, plugins, Win+D fix   │
│                                                                          │
│  5 windows (WebView2), all loading src/index.html                        │
│   clock │ nowplaying │ weather │ calendar                                │
│   main.js reads the window's *label* and mounts that widget              │
│                                                                          │
│  + settings window (WebView2), src/settings.html, made when you open it  │
└──────────────────────────────────────────────────────────────────────────┘
```

**JS ↔ Rust communication:**

- **JS → Rust:** `invoke("command_name", { args })`. Commands are defined with `#[tauri::command]` in `lib.rs`. JS camelCase arguments map automatically to Rust snake_case (`timeMin` → `time_min`).
- **Rust → JS:** `app.emit("event-name", payload)`, received in JS with `onEvent(...)` (e.g. `lock-changed`).
- **Rust only:** the tray menu, showing/hiding windows and the global shortcut never touch JS; Rust handles them directly.

**One page, four windows:** every widget window loads the same `index.html`. `main.js` checks the window's label (set in `tauri.conf.json`) and runs the matching widget's `mount` function. The settings window is the exception: it has its own `settings.html` and is only created when you open it from the tray.

---

## 5. Project structure

```
desk-widgets/
├─ .github/workflows/release.yml  Builds, signs and drafts a release when a v* tag is pushed
├─ src/                         Frontend
│  ├─ index.html                Shared page for every widget window
│  ├─ settings.html             The settings window (+ settings.js, settings.css)
│  ├─ main.js                   Widget selection, size (zoom), drag, lock
│  ├─ resize.js                 Resize grip (stretch / Shift to scale), Ctrl + wheel, each widget's saved size
│  ├─ store.js                  Saved sizes, clocks, city, last calendar (widgets.json via Rust)
│  ├─ api.js                    invoke / events / window helpers (resizeWindow applies scale) + sample data for browser preview
│  ├─ config.js                 Default settings; merges the settings window's choices on top at startup
│  ├─ theme.js                  Wallpaper → colour palette
│  ├─ lyrics.js                 Spotify lyrics as timed lines; which one is being sung
│  ├─ styles.css                Design system and all widget styles
│  ├─ fonts/jost.woff2          Bundled variable font (+ licence)
│  └─ widgets/
│     ├─ clock.js        world clocks: layout, time zones, adding cities, fetching weather
│     ├─ dials.js        the six clock faces (pick one with clockStyle)
│     ├─ sky.js          weather icons, weather codes, moon phase
│     ├─ nowplaying.js
│     ├─ lyrics.js
│     ├─ weather.js
│     └─ calendar.js
├─ src-tauri/
│  ├─ tauri.conf.json           Window definitions, app identifier, bundle config, updater (address + public key)
│  ├─ tauri.release.conf.json   Added on top for releases only: just the setup.exe, plus its update signature
│  ├─ Cargo.toml                Rust dependencies
│  ├─ capabilities/             Which Tauri APIs each window's JS may use (default.json: widgets, settings-window.json)
│  ├─ icons/                    App icons (generated with `npx tauri icon`)
│  └─ src/
│     ├─ main.rs                Entry point (hides the console in release builds)
│     ├─ lib.rs
│     ├─ media.rs
│     ├─ lyrics.rs
│     ├─ gcal.rs
│     ├─ wallpaper.rs
│     ├─ settings.rs
│     ├─ store.rs
│     └─ update.rs
├─ screenshots/                README images (preview.png, the main one, sits at the top level)
├─ .gitignore
├─ README.md
└─ package.json                 Only the Tauri CLI
```

---

## 6. How each part works

### Window setup (`tauri.conf.json`)

Each widget window is `decorations: false` (no frame), `transparent: true`, `shadow: false`, `resizable: false`, `skipTaskbar: true` (no taskbar button), `alwaysOnBottom: true` (behind other apps) and `visible: false`. Windows start invisible; at startup Rust shows only the ones you haven't hidden, so hidden widgets never flash on screen.

### Win+D fix (`lib.rs → pin_to_desktop`)

Win+D minimizes every normal window. Windows **owned by the desktop** (`Progman`, the system window that draws desktop icons) count as part of the desktop and stay visible. On startup, each widget's owner is set to `Progman` with `SetWindowLongPtrW(hwnd, GWLP_HWNDPARENT, progman)`.

### Size (`config.js → scale`, `api.js`, `resize.js`)

Widgets are designed at full size. The page gets CSS `zoom: scale`, and `resizeWindow()` in `api.js` shrinks the window by the same factor, so the card always fills its window. `scale` is `config.scale` (default `0.78`) times the widget's own size factor. Every widget has a fixed design size in `main.js` except the clock, which works out its own as clocks are added. `resizeWindow()` remembers the last design size it was given, so a new scale can re-apply it.

### Resize (`resize.js`)

Two kinds of size, both per widget:

- **Stretch** (drag the grip): width and height separately. Saved as `stretch.<label>`, `[width, height]` in full-size px added to the design size (`setStretch()` in `api.js`), so the window is `(design size + stretch) × scale`. The card gets more or less room; text and dials keep their size, and each widget fills the room itself (see **Filling a stretched card** below). Limits: up to twice the design size each way; the weather and calendar cards can also shrink 15% (`SQUEEZE`), the clock and the turntable can't, because their geometry is fixed. A drag is converted from screen px to full-size px by dividing by the current zoom.
- **Scale** (**Shift** + drag the grip, or Ctrl + wheel): everything grows and shrinks evenly. Saved as `size.<label>` (e.g. `size.calendar`): a factor on top of `config.scale`, where 1 = default, clamped to 0.6–1.8.
- `main.js` calls `restoreSize()` *before* mounting the widget, so the clock's first self-resize already uses both.
- **Grip:** a 26 px round button in the bottom-right corner, shown while you point at the widget and for 4 s after unlocking (`just-unlocked` on `<body>`, set in `main.js`), so it can be found. Its `zoom: var(--unzoom)` cancels the page zoom (`setScale()` sets `--unzoom` to 1 / scale), so it's the same size on every widget; before 0.7.0 it shrank with the zoom to about 6 px on a small widget. It lives on `<body>`, outside the card, so widgets that redraw their card can't remove it, and it doesn't start a window drag. Dragging uses pointer capture, and every move is measured from a snapshot taken at `pointerdown` (screen position, window size, and whether **Shift** is held, which picks scale over stretch), because the grip itself moves under the pointer as the window changes. A scale drag averages how much wider and how much taller the drag would make the window, so dragging along either edge works. Moves are applied once per animation frame. Double-click resets both, to the design size at 100%.
- **Ctrl + mouse wheel:** a `window` listener in the capture phase (`passive: false`), so it runs before the calendar's own wheel handler (which flips months) and can cancel it. The factor is multiplied by `exp(-deltaY × 0.0005)`: about 5% per mouse notch, and smooth for touchpad pinches, which arrive as many small Ctrl+wheel events.
- **When a resize ends** (pointer released, or 300 ms after the last wheel event): save the factor and the stretch (a stretch of 0 × 0 removes the key), `makeRoom()` so a bigger widget pushes others out of the way, and show the size as a toast: "110%" after scaling, the window's size ("460 × 220") after stretching.

### Filling a stretched card

Each widget fills extra room itself, so nothing is saved for it: a `ResizeObserver` on the card runs a `fit()` (once per animation frame), which measures and lays out again. Measurements use `offsetWidth` / `clientWidth`, which come back in the page's own full-size px, the same units as the CSS (`getBoundingClientRect()` comes back zoomed).

- **Weather:** one hourly column per 56 px of width (6 at the normal width, up to 24). In a taller card, a daily forecast (tomorrow onwards, up to 6 days) goes between the temperature and the hours: all the days are drawn, then removed from the end while the card overflows. Height still spare after that makes the bars taller (`--bar-range`, 28 px plus up to 60). The forecast is fetched for 7 days for this.
- **Calendar:** the events list shows as many as fit (up to 20), found the same way, by removing rows while the card overflows. The gap still left above the list (its `margin-top: auto`) is shared out over the grid's six weeks (`--day-h`, 32 px up to 54). `config.upcomingEvents` no longer limits the list. The simple style is CSS only: seven by seven equal cells, with the text sized from the card (`cqw` / `cqh`), so a bigger card has bigger dates.
- **Clock:** tries every number of columns and keeps the one that lets the dials grow most (a tall card stacks them, a wide one lines them up), then sets the grid's `zoom` to fill the card. The window's own size still comes from `gridSize()` with three to a row.
- **Now playing, turntable:** the record, progress arc and arm sit in `.tt-deck`, still drawn for 332 × 190, and grow by `--deck` (to the card's height, as far as the width allows while leaving the song info its 114 px). The song info starts right of the deck and takes all the width left, and half the extra height goes to the title's `max-height`. Seeking still works, because `fractionAt()` measures the arc's on-screen box.
- **Now playing, card design:** CSS only. The card is a size container (`container-type: size`) and the cover is `clamp(106px, 100cqh - 4px, 42cqw)` wide.
- **Lock** hides the grip and ignores Ctrl + wheel.

### Saved setup (`store.rs`, `store.js`)

Sizes, added clocks, the weather city and the last calendar used are kept in `%APPDATA%\com.deskwidgets.app\widgets.json`, one key each (`size.clock`, `clock.zones`, `weather.city`, `calendar.lastCalendar`, ...), with JSON values.

- **Why not `localStorage`** (where they lived until v0.5.0): WebView2 writes it to disk lazily, into a LevelDB log. Shutting the laptop down ended the app halfway through a write, which left a broken record in that log. From then on, WebView2 dropped everything written after it at every start, so new sizes and clocks were lost on *every* restart, not just once. Its `LOG` file said `dropping … bytes; Corruption: checksum mismatch`. Dev mode also had its own separate copy.
- **Rust writes the file** the moment something changes: to `widgets.json.tmp` first, flushed to disk, then renamed over the real file, so a shutdown mid-save leaves the old file whole. A file that isn't valid JSON is renamed to `widgets.corrupt.json` instead of being overwritten.
- **One key per save** (`store_set`), read-modify-write behind a `Mutex`: four windows save to one file, and sending whole snapshots would let one window overwrite another's keys. After saving, Rust emits `store-changed`, so every window's copy stays current (the clock reads the weather widget's city).
- **JS side:** `main.js` awaits `loadStore()` before `restoreSize()` and mounting, so `getSaved()` answers synchronously after that. `setSaved()` updates the copy and sends the key to Rust. In a browser preview it's plain `localStorage`.
- **Moving from older versions:** `loadStore()` sends whatever this window's `localStorage` still has for those keys; Rust copies in only keys the file doesn't have yet. `theme.*` stays in `localStorage`: it's only a cache.

**Positions and sizes** are saved by `tauri-plugin-window-state` (`REMEMBERED` in `lib.rs`), so each widget opens where it was and at the size it had, instead of at its `tauri.conf.json` size and then jumping when the page sets the size. The page (`config.js`, `resize.js`) still decides the size; the saved one is only last time's answer. Versions before 0.5.4 saved sizes as 0 × 0 (they didn't remember them), and the plugin restores a size without checking it, so `lib.rs` gives any widget that comes back 0 × 0 its `tauri.conf.json` size before showing it. The first start after updating therefore looks like before, with one last jump; every start after that opens at the saved size. The plugin only writes its file when the app quits. Windows shutting down doesn't quit it, so `lib.rs` also saves half a second after any widget stops moving or resizing (`save_state_after_changes`: one thread waits on a channel that every `WindowEvent::Moved` and `Resized` sends to). The save runs on the main thread, like the plugin's own; from the waiting thread it could deadlock with the plugin's move handler, which locks the same cache.

### Lock (`lib.rs → toggle_lock`, `settings.rs`, `main.js`)

Two ways in, one function: the tray's **Lock widgets** item and the global shortcut **Ctrl+Alt+L** both call `toggle_lock()`, which flips `locked` in `settings.json`, updates the tray tick, and emits `lock-changed`. Every widget then ignores drag and resize attempts.

- **Global shortcut:** `tauri-plugin-global-shortcut`, registered in Rust at startup with `on_shortcut(LOCK_SHORTCUT, ...)`. The handler acts only on `ShortcutState::Pressed` (Windows reports press and release). The library registers with Windows' no-repeat flag, so holding the keys doesn't flicker the lock.
- **If the shortcut is taken** by another app, registering fails; the error is logged and the app carries on (the tray item still works).
- **Feedback:** on `lock-changed`, each widget shows a "Locked"/"Unlocked" toast for 1.2 s. The toast sits on `<body>`, outside the card, so a widget redrawing its card can't remove it. No toast at startup.
- **Cursor:** ✥ move when unlocked, a normal arrow when locked. Dragging is started from JS with `startDragging()` on `mousedown`, skipping buttons, inputs, links and anything marked `data-no-drag` (the seek arc).

### Show / hide widgets (`lib.rs → toggle_widget`, `settings.rs`)

- Tray → **Show widgets** submenu, one tickbox per widget. The list lives in one constant, `WIDGETS` (label + menu name), so a new widget is a one-line addition.
- Menu item ids are `show:<label>` (e.g. `show:weather`). The click handler uses `strip_prefix("show:")`, so one piece of code handles every widget.
- `toggle_widget()` calls `window.hide()` / `window.show()` and keeps the list of hidden labels in `settings.json` (`"hidden": ["weather"]`), so the choice survives restarts.
- Hidden widgets are hidden, not closed: their pages keep running in the background. The lyrics widget checks `isShown()` (`api.js`) before every poll, so while hidden it asks nothing of Windows or LRCLIB.
- **Widgets that start hidden** (`STARTS_HIDDEN` in `settings.rs`, so far only `lyrics`): a new widget would otherwise appear on everyone's desktop after an update, since only hidden labels are listed. These are listed in `shown` once you turn them on instead. `is_hidden()` / `set_hidden()` hide the difference from `lib.rs`.

### Settings window (`settings.js`, `config.js`, `lib.rs → open_settings`)

- **Opening:** tray → **Settings…** calls `open_settings()`. If the window is open it's brought to the front; otherwise it's built from `settings.html` (500 × 720, not resizable) on an async task, because on Windows building a window inside an event handler can deadlock WebView2 (see `WebviewWindowBuilder::new` in Tauri's docs). It's an ordinary window: not pinned to the desktop, not in `tauri.conf.json`, and `makeRoom()` leaves it alone. It's left out of the window-state plugin (`with_denylist`), so it always opens centred at the size `open_settings()` gives it. Its permissions are `capabilities/settings-window.json` (`core:default` only).
- **Saving:** every choice goes into one key, `config` in `widgets.json`, holding only what differs from the defaults, so a default changed in a later version still reaches you. Back to all defaults removes the key. Saves wait 300 ms after the last change, so clicking through the faces reloads the clock once. Radio inputs carry their values as JSON, so `true`, `1` and `"card"` keep their types.
- **Applying:** `config.js` reads `config` with a top-level `await` before any other module runs, and `withDefaults()` merges it over the defaults (unknown keys and wrong types are ignored). Several modules use settings the moment they load (`scale` in `api.js`, the second hand in `dials.js`, the face in `clock.js`), so a widget applies a change by reloading. Each widget lists the settings it reads (`uses` in `main.js`) and reloads only when one of those or `scale` changed. It starts listening for `store-changed` before reading the saved setup and then compares once more, so a change made while it was starting isn't missed. A new setting must be added to the right `uses` lists, or widgets won't pick it up until they restart.
- **Face previews** are the real dials from `dials.js`, showing the local time and moving once a minute (second hands hidden).
- **Theme:** `startTheme()`, like the widgets, so it follows the wallpaper. The page is opaque (`--paper-solid`) where the widgets are see-through (`settings.css`).

### Clock (`clock.js`)

- **One analog dial per place:** yours first (its name line shows the weekday and date), then the ones you've added, three to a row (`PER_ROW`). The window grows to fit, using the same sizes as the CSS (`CELL`, `GAP`, `PAD` in `clock.js`). Up to 8 clocks; the **+** hides at the limit.
- **Making room:** after the clock grows (not on its first render at startup, while the other widgets are still settling into their saved spots), `makeRoom()` (`api.js`) moves any visible widget it now overlaps to just below it, or to its right when there's no room below on the screen. A moved widget can push the next one the same way. Only a real overlap counts: more than 40 px (`SLACK`) both across and down. Windows are a little bigger than their cards, so widgets placed side by side touch at the edges and would otherwise be shoved. It works in physical pixels, and needs the `core:window:allow-set-position` permission in `capabilities/default.json`.
- **No digits:** a dial is light from 6 am to 6 pm and dark at night (in both themes), so 3 am and 3 pm look different. The 24-hour sun face goes dark at each city's real sunset instead (see below). Under each added clock: "Today/Tomorrow/Yesterday" and how far it is from you (`+5h 30m`, `−4h`, `+15m`).
- **Time zones are left to `Intl`:** each zone's wall-clock time comes from `Intl.DateTimeFormat({ timeZone }).formatToParts()`, and the difference is measured between the two wall clocks. Nothing is calculated by hand, so daylight saving and half/quarter-hour zones (India, Nepal) just work.
- **Adding:** **+** opens a form. What you type is looked up with Open-Meteo's geocoder, which returns the place's time zone (`Japan` → `Asia/Tokyo`, `Dubai` → `Asia/Dubai`). Countries with several zones (United States, Russia, Australia) come back without one, and the form asks for a city instead. `UTC`, `GMT` and IDs with a slash (`Asia/Tokyo`) are used directly, without a network call; that check runs first, or the geocoder would read "UTC" as Utrecht. Plain names like "Japan" or "Singapore" are also old zone aliases, so they're deliberately left to the geocoder to keep the name you typed.
- **Saved** in `widgets.json` (`clock.zones`, as `[{name, timeZone, latitude, longitude}]`; the coordinates are for the sun face's weather, and zone IDs typed directly have none). Zones this PC doesn't recognise are dropped when loading. Names are inserted with `textContent`.
- Ticks every second (the second hand, and correct after sleep/resume). With `clockSeconds: false` it only touches the page once a minute.
- **Faces** live in `dials.js`. Each has `html` (an SVG drawn around (0, 0), so `rotate()` turns about the centre) and `bind(svg)`, which finds the moving parts once and returns `update(time, extra)`. `clock.js` doesn't know which face it's driving. To make a new face, copy an entry and change its drawing.
- **24-hour sun face:** the hand angle is `hours / 24 × 360 + 180` (the +180 puts midnight at the bottom). The icon on its tip is counter-rotated so it stays upright. The time text sits below the centre from 6 to 18 and above it otherwise: the half the hand isn't in. It follows the hand, not sunset, or a summer evening would put the text under the hand.
  - **Weather** (`sky.js`): one Open-Meteo request for all clocks at once (it accepts comma-separated latitudes and longitudes), every 20 minutes. The same request brings today's sunrise and hours of daylight. Your own clock uses the weather widget's city (`weather.city`); added clocks store their coordinates when added, and older ones are looked up by name once. The WMO weather code is mapped to one of 7 icons. Zone IDs typed directly (`UTC`) have no place, so they show the plain sun.
  - **Moon:** the phase is the time since a known new moon (6 Jan 2000, 18:14 UTC) divided by the 29.53-day lunar month. The lit part is drawn as half a circle (the side facing the sun) plus half an ellipse (the line between light and dark), whose width is `cos(phase × 2π) × r`. The phase is the same everywhere on Earth, so all night-time clocks show the same moon, but south of the equator it's seen the other way round (a waxing moon is lit on the left), so it's mirrored for clocks whose place has a negative latitude (`south`, passed in by `clock.js`).
  - **Sunrise and sunset:** the request asks for `daily=sunrise,daylight_duration` with `timezone=auto`, so each sunrise is in that place's own local time (read as text: `new Date()` would take it as this PC's zone). `isNight()` (`sky.js`) counts the hours since sunrise and compares them with the hours of daylight, which also covers a sunset after midnight, polar night (0 hours) and polar day (24). `clock.js` works it out once per clock and uses it for the dark dial, the shaded slice (sunset → midnight → sunrise, `nightShade()` in `dials.js`) and sun or moon, so the three always agree. Until the weather arrives, and for zone IDs with no place, it's 6 to 18. Your own clock pairs this PC's time with the weather city's sunrise, which is only off if the two are in different time zones.
  - The 12-hour faces don't fetch anything and stay light from 6 am to 6 pm: on them, light and dark stand in for am and pm.

### Now playing (`media.rs`, `nowplaying.js`)

- Uses the **Global System Media Transport Controls** (the same API as the Windows volume-key media flyout).
- WinRT calls block, so the commands run inside `spawn_blocking` to keep the main thread free.
- Apps report playback position only occasionally, so Rust adds the time elapsed since `LastUpdatedTime`, and JS interpolates between polls (4× a second). Result: smooth progress.
- JS polls every 1.5 s and fetches album art only when the track changes. The art is shown as-is (no theme tint).
- **Which app:** Windows gives each media session an app ID (`Spotify.exe`, `Chrome`, `MSEdge`...). `sourceOf()` turns it into a name: Spotify, YouTube for browsers and the installed YouTube / YouTube Music apps, otherwise a cleaned-up app name.
- **Full song name:** the title wraps instead of being cut off; `fitTitle()` starts at 17px and steps the font down until it fits its box. The full name is also the hover tooltip.
- **Two views,** picked by `nowPlayingStyle` in `config.js`. The data side (polling, controls, seeking) is shared; each view only draws.
  - `"turntable"` (default, 380×230 before scaling): the album art is the record's centre label. The record spins (CSS, 33⅓ rpm) only while playing. The tonearm is parked when paused, lowers onto the record when playing, and creeps from the outer groove (18°) towards the label (35°) as the song goes on. A progress arc runs around the top of the record, with a dot at the current position. The arm angles and arc are worked out in the SVG's own 332×190 units (`ARM` and `RING` in `nowplaying.js`), and the CSS positions match them. Materials (0.8.0): the platter shows a brushed-metal rim around the record (a `conic-gradient`), the arm, counterweight and pivot are polished metal (SVG gradients in the arm's own units, so the shine turns with it), and the headshell is graphite. The theme's accent stays small: the arc's dot, a thin line on the headshell, the bar beside the lyric. The arc and the play button use the text colour, so the turntable looks right on light and dark wallpapers.
  - `"card"` (the original compact design, 380×150): square album art, a progress bar, and the controls.
- **Seeking:** Windows reports per app whether outside controls may move the position; Rust passes that on as `canSeek`, and the arc (or bar) only reacts when it's true.
  - Turntable: click or drag the arc. Pointer capture keeps the drag going if the mouse slips off the thin arc, and a wide invisible stroke on top of it is what you actually grab. The seek is sent only when you let go, not on every pixel.
  - Card: click anywhere on the bar.
  - JS jumps the widget straight away, calls `media_seek`, then re-polls after 400 ms to see where the player really ended up.
  - Rust calls `TryChangePlaybackPositionAsync`, measured from the timeline's `StartTime` (it isn't always 0). It returns `false` if the app refuses.

### Lyrics (`lyrics.rs`, `lyrics.js`, `widgets/lyrics.js`)

- **Where from:** [LRCLIB](https://lrclib.net), free, no key, most songs with every line's time (LRC: `[01:02.50] words`). Spotify's own lyrics come from Musixmatch under licence and aren't available to other apps (the unofficial way needs your Spotify login cookie, against their terms). Only songs playing on Spotify (`app` contains "spotify") are looked up; LRCLIB sees their title, artist, album and length.
- **Finding a song** (Rust, `lyrics_get`): first `/api/get` with title, artist, album and length in seconds, which LRCLIB matches exactly. If that's a 404, `/api/search` with the plain title (cut at " - " or " (", so "Kesariya (From Brahmastra)" finds "Kesariya") and the first artist, keeping results within 3 s of the song's length and preferring timed lyrics. Sends a `User-Agent` with the app's name and version, as LRCLIB asks.
- **Kept:** found lyrics are saved as `lyrics\<FNV-1a hash>.json` in `%LOCALAPPDATA%\com.deskwidgets.app\` and remembered in memory (`SEEN`), so the second window asking for the same song, or a song played again, makes no request. "Not found" is remembered only until the app closes. Errors aren't remembered, so they're tried again (below).
- **When LRCLIB is busy:** it's often overloaded (for hours on 2026-11-01 and 11-02) and turns some requests away with 503 `{"name":"ServerOverloaded"}` and `retry-after: 1`, while answering others. So `send()` in `lyrics.rs` asks again after the time it gives (1 s, then up to 0.5 s longer each time, at most 4 s), up to 5 tries (`BUSY_TRIES`); the same goes for 429. Only then does the lookup fail, and `loadLyrics()` (`lyrics.js`) tries again after 5, 10, 20, then every 30 s while the same song plays. Before 0.8.1 it gave up at the first busy answer and waited 30 s, so a new song often showed no lyrics for a minute or more.
- **One lookup per song at a time** (`LOOKING_UP`, a lock per song): the lyrics widget and Now playing ask for a new song together, and the second waits and takes the first one's answer from `SEEN` (tested: both finished at 3.05 s). The lock is per song, not one for all: when you skip through songs, lookups for the ones you skipped keep running (an `invoke` can't be cancelled), and a single lock made the new song wait behind them (5.3 s instead of under 1).
- **Song changes:** Windows reports a new song's length a moment before its title and album (0.2 s apart on 2026-11-02, Spotify). The lookup starts when the title changes, so it already has the new song's length; the reverse order would have searched with the old length.
- **Following along:** `parseSynced()` turns LRC into `{ms, text}` lines; `lineAt()` finds the one being sung at the position plus 250 ms (`LEAD_MS`), since Spotify reports its position a little late. The position is worked out between polls the same way as in Now playing.
- **The widget** (360×260): the song name on top, then the lines, slid up with a CSS transform so the current one sits a little above the middle; the edges fade (`mask-image`). Only opacity changes between lines, so nothing re-wraps as the song moves. A taller card shows more lines without any fitting code. Lyrics without times scroll along by how far through the song it is, with nothing highlighted. It polls Windows itself every 1.5 s.
- **Scrolling** (2026-11-03): the mouse wheel or a touchpad scrolls the lines, and so does dragging them while the widgets are locked (a finger too: `touch-action: none` on the view). The lines stop at the first and last line, and it follows the song again 4 s after you leave it alone (`FOLLOW_AGAIN_MS`). While you scroll, the lines slide in 0.15 s (wheel) or not at all (drag) instead of the 0.55 s glide between sung lines. Pointer and wheel distances are divided by the page zoom (the widget's scale): without that, dragged lines moved only 78% as far as the pointer at a scale of 0.78. Ctrl + wheel still scales the widget, because `resize.js` takes it first.
- **Tap a line to play from there:** timed lyrics only (lines without times are all at 0 ms), and only when Spotify lets other apps seek (`canSeek`); the `can-tap` class shows the hand pointer then. It seeks to 150 ms before the line (`PRE_ROLL_MS`), so the first word isn't cut off, and if the song was paused it plays it: `media_control` with `"play"` (`TryPlayAsync`), not `"toggle"`, which would pause a song that's playing. Like the arc in Now playing, the highlight jumps straight away and it checks again with Windows after 400 ms.
- **Press: tap, scroll or move the widget.** Each line has `data-no-drag`, so `main.js` doesn't start moving the widget on a press there; the widget's own pointer code decides instead. Let go within 5 px (`MOVE_PX`) and it's a tap. Move further and, while locked, the lines scroll; while unlocked, it calls `startDrag()`, so you can still move the widget by dragging its lines. A press on the view's empty space, unlocked, moves the widget straight away as before. Calling `startDragging()` from `pointermove` (button still held) works on Windows: tested with a real mouse press.
- **Tested** on 2026-11-03. Browser preview (sample lyrics): wheel scrolling, both ends, following again after 4 s, a tap, a locked drag 1:1 with the pointer at 0.78 zoom, and a 2 px wobble still counting as a tap. Real app with Spotify: a tap on a line two ahead moved Spotify to that line and started it from paused, with the line highlighted at once; an unlocked drag on a line moved the widget and didn't seek.
- **In Now playing** (Settings → Now playing → Spotify lyrics, `nowPlayingLyrics`, off by default): with timed lyrics, the current line replaces the "Playing on" label (turntable, up to two lines) or the app label above the title (card), in the accent colour. Before the first line it shows the label as usual.
- **Tested** on 2026-11-01 with a song playing on Spotify: the highlighted line matched the LRC times (118.8 s into the song: the line starting at 118.5 s), both windows showed the same line, and one file was saved for both. Tauri freezes `window.__TAURI__`, so commands can't be faked from the DevTools console.

### Weather (`weather.js`)

- The city is typed once, geocoded with Open-Meteo, and saved to `widgets.json` as `{name, latitude, longitude, region}` (cities saved before 0.5.4 have no `region`). Click the city name to change it; Esc goes back. Pointing at the name shows the region ("Gurugram, Haryana, India").
- **Same-named places:** the search asks for 10 matches. One match, or a first one more than ten times bigger than every other (Lisbon, Portugal vs Lisbon, Maine), is saved straight away (`obvious()`). Otherwise up to 4 are listed with district, state and country to pick from. The search can miss a city's old name entirely: "Gurgaon" only finds villages, Gurugram is found under its official name, which is what the "Not listed?" line is for. Each choice is a `<button>`, because `main.js` starts a window drag on mousedown anywhere else.
- Refreshes every 15 minutes.
- Weather codes (WMO) are mapped to words.

### Calendar (`gcal.rs`, `calendar.js`)

- **Sign-in:** the OAuth "loopback" flow for desktop apps with **PKCE**. Rust starts a temporary local server on `127.0.0.1:<random port>`, opens Google sign-in in the browser, catches the returned `code`, and exchanges it for a **refresh token**. PKCE plus a random `state` value stop an intercepted code from being used by anyone else.
- **Reading:** lists all calendars (`calendarList`, via the shared `calendar_list()` helper), keeps the ones that are `selected` (ticked in Google Calendar) and not hidden, then fetches events from each one. A calendar that fails is skipped rather than breaking the whole widget. JS sorts the merged list.
- **Month navigation:** JS keeps the month on screen (`view`) separate from today.
  - The **list under the grid follows the month on screen**. On the current month it shows upcoming events from now on (looking 45 days ahead, so it can include early next month). On any other month it shows that month's events from the 1st, with a "+N more this month" line when they don't all fit. It shows `upcomingEvents` rows (`config.js`).
  - Each refresh makes one request covering the current month's grid plus the next 45 days, for both the grid dots and the upcoming list.
  - **Other months** are fetched only when you open them, then cached (`monthCache`). A short 250 ms wait means clicking › five times quickly fetches one month, not five.
  - Everything is re-fetched every 10 minutes and after adding an event, so the cache never goes stale.
  - At midnight, if you were on the current month and a new month starts, the view follows.
- **Header:** two lines, with the year and a **Today** button (visible only on other months) above the month name and the ‹ › + controls.
- **Adding:**
  - `gcal_calendars` returns the calendars you can write to (`accessRole` owner or writer, ticked in the sidebar), with your main calendar first.
  - The form shows a picker with the calendar's colour dot, only when there's more than one. Your last choice is remembered in `widgets.json`; the first time, your main calendar is chosen.
  - `create_event` posts to the chosen calendar ID. IDs contain `@` and `#`, so the URL is built with `path_segments_mut()`, never by pasting text together.
  - All-day events use `{"date"}` with the end date set to the **next day** (Google treats the end date as exclusive). Timed events use `{"dateTime"}`.
  - The duration box says **All day** until a time is typed. The message line (saving, errors) only appears when needed, stays on one line, and shows the full text on hover.
- **Size:** the calendar widget is 320×490 before scaling (280×270 in the simple style), tall enough that the add form and an error line always fit.
- **Two styles** (`calendarStyle`): `mountCalendar()` starts `mountFull()` (everything above) or `mountSimple()`. The simple one:
  - shows only the current month: weekday initials and six weeks, weekends greyer, other months' days faint. No month buttons, because there's no month name to say where you are.
  - never calls Google, so there's no sign-in message on it.
  - uses plain text for the dates, not buttons, because `main.js` doesn't start a drag on a button and the dates cover the whole card.
  - keeps its own size (`size.calendar-simple`, `stretch.calendar-simple`; `sizeName` in `resize.js`). With the full calendar's stretch, a card widened for events came out squashed.
- **Today's colour** (`calendarToday`) sets `--today` and `--on-today` on the card, for both styles.
- **Scope versioning:** the saved token records `scope_version`. When scopes change (v1 read-only → v2 read + add), the widget shows **Reconnect** instead of failing.
- An expired or revoked sign-in (`invalid_grant`) deletes the token and asks you to connect again.
- Event titles and calendar names are inserted as plain text (`textContent`, `new Option(name, id)`), never with `innerHTML`, so they can't inject HTML.

### Wallpaper theme (`wallpaper.rs`, `theme.js`)

1. Rust reads Windows' copy of the current wallpaper at `%APPDATA%\Microsoft\Windows\Themes\TranscodedWallpaper`, only if its modified time changed (cheap to poll).
2. Rust shrinks it to fit 160×90 px with the `image` crate (`thumbnail()` averages pixels) and sends a small PNG, about 35 KB instead of about 650 KB for a 1080p wallpaper. JS draws it onto a 160×90 canvas.
3. **Average brightness** decides dark or light cards.
4. **Average colour** tints the cards.
5. Vivid pixels are grouped into 36 hue buckets. The strongest becomes **ink A**, and the strongest hue at least 50° away becomes **ink B**.
6. Lightness is fixed per mode, so text stays readable on any wallpaper.
7. It checks every 30 s and caches the palette in `localStorage` to avoid a colour flash on startup.

### Autostart (`lib.rs`)

`tauri-plugin-autostart` adds or removes the app in the Windows startup list. Tray → **Open at login**. Turn it on in the **installed** app only; in dev mode it would register the temporary debug build.

### Updates (`update.rs`, `.github/workflows/release.yml`)

- **Where it looks:** `tauri.conf.json → plugins.updater.endpoints`, which is `releases/latest/download/latest.json` on GitHub. `latest.json` names the newest version, the installer's address and its signature. GitHub's "latest" skips drafts, so a release only reaches people once it's published.
- **When:** `check_daily()` waits a minute after startup (Wi-Fi is often still connecting after login), then checks once a day, because the widgets stay open for days. Tray → **Check for updates…** (`check_now()`) checks right away and, unlike the daily check, also says "You have the latest version" or why it failed. `BUSY` stops the two from asking at once. When an update is found, the tray item changes to **Update to x.y.z…**, in case the dialog went unnoticed.
- **Installing:** "Install / Later" is a native message box (`tauri-plugin-dialog`). On Install, widget positions and sizes are saved first (the installer ends the app without quitting it, so the window-state plugin's save at quit never runs). Then the plugin downloads the installer, checks its signature against `plugins.updater.pubkey`, and runs it in passive mode (`installMode`): a small progress bar, no questions, and it opens the app again when it's done. Saved setup in `%APPDATA%` isn't touched.
- **Signing:** each release's `setup.exe` is signed with the private key at `C:\Users\HARSHIT\.tauri\desk-widgets.key`, which GitHub has as the secret `TAURI_SIGNING_PRIVATE_KEY` (no password). The app refuses an update whose signature doesn't match, so nobody else can push one, even with a copy of the installer. **If the key is lost**, installed copies can never update again: you'd need a new key, a release with the new public key, and everyone reinstalling by hand. Keep a backup outside the repo; never commit it.
- **Building:** pushing a `v*` tag runs `release.yml` on GitHub's Windows machines. It builds with `--config src-tauri/tauri.release.conf.json`, which adds `createUpdaterArtifacts` (the `.sig`) and limits the bundle to NSIS. It then makes a **draft** release with the setup.exe, its `.sig` and `latest.json`. Local `npm run tauri build` doesn't use that file, so it works without the key.


### Security (`tauri.conf.json → app.security.csp`, `release.yml`)

- **Content Security Policy:** the pages may only run the app's own scripts (no inline code, no `eval`, nothing from other sites), show images from the app or `data:` URLs (album art, the wallpaper), and connect only to Tauri's IPC and Open-Meteo (weather and the city search). Google, LRCLIB and GitHub are reached from Rust, which the CSP doesn't cover. Inline `style="…"` attributes are allowed (`style-src-attr 'unsafe-inline'`) because the weather bars, event dots and clock grid set a value or two that way; style sheets must still be the app's own. At build time Tauri adds `sha256-…` hashes of its own injected scripts to `script-src`.
- **A new outside service called from JS** must be added to `connect-src`, or its `fetch` fails with "Refused to connect…" in the console. Calling it from Rust instead needs no change.
- **Only the release build applies the CSP.** `tauri dev` serves the pages from its own server without it, so check a CSP change with `npx tauri build --no-bundle` and `src-tauri\target\release\desk-widgets.exe`, started with `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS=--remote-debugging-port=9333` to watch each window's console.
- **Tested** on 2026-11-02 in the release build: an injected `onerror` handler, a script from a CDN, `eval` and a `fetch` to an unlisted site were all refused, while every widget and the Settings window loaded with nothing blocked.
- **Release workflow:** every action in `release.yml` is pinned to the commit of a release (its version is in a comment), because the job holds the update signing key and a tag like `@v1` can be moved to other code. Each pin was checked against the official repo's release tag on 2026-11-02 (a commit hash alone isn't proof: GitHub serves commits from forks under the original repo's name). To update one, look up the commit its new release tag points to and replace both the hash and the comment. `dtolnay/rust-toolchain` is pinned to a commit on its `stable` branch, whose `action.yml` defaults to the stable toolchain, so it needs no `toolchain:` input.
- **Dependencies:** `rustls`, `rustls-webpki`, `webpki-roots` and `tokio` were updated on 2026-11-02 for RustSec advisories (among them, trust in certificate issuers browsers have dropped). The other advisories in `Cargo.lock` that day were for Linux-only crates or features this app doesn't use (checked with `cargo tree --target x86_64-pc-windows-msvc`).
---

## 7. Design system

**Concept: minimal.** The big numbers (time, temperature) are set thin and large in a single colour. The wallpaper's two inks appear only as small accents; everything else stays quiet.

| CSS variable | Role |
|---|---|
| `--paper` | Card background (slightly transparent when themed) |
| `--paper-solid` | Same colour, opaque (text on accent fills) |
| `--ink` | Main text and the big numbers |
| `--muted` | Secondary text |
| `--accent-a` | Ink A: buttons, today; on the turntable only small touches (the progress arc's dot, the line on the headshell, the bar beside the lyric) |
| `--accent-b` | Ink B: weather bars, event dots, record label background, focus rings |
| `--blend` | Still set by `theme.js` (`multiply` on light, `screen` on dark), but no style uses it since the off-register numbers were removed |
| `--rule` | Hairlines (ink at 15%) |

- Default (no wallpaper): cool paper `#eceef0`, riso blue `#0078bf`, fluorescent pink `#ff48b0`.
- Paper texture: an SVG noise layer with `mix-blend-mode: overlay`, which works on both light and dark cards.
- Motion respects Windows' **Animation effects** setting (`prefers-reduced-motion`): when it's off, the record doesn't spin, the tonearm jumps instead of swinging, the toast fades without moving, and calendar months don't slide.

**Typography:** Jost only. Weight 200 with tabular digits for the big numbers (so they don't shift as they change); 300 for the month name; 500–700 for titles and labels.

**Clock dials:** only theme colours. Day dials use the lighter of paper/ink, night dials the darker, with the other one for the hands; ink B for the second hand and centre dot.

---

## 8. Configuration

**Settings window** (tray → Settings…) changes everything below except `upcomingEvents`. Your choices are saved in `widgets.json` under `config`, only where they differ from the defaults.

**`src/config.js`** holds the defaults: what a new install starts with, and what **Reset to defaults** goes back to. Rebuild after changing them.

| Setting | Default | Meaning |
|---|---|---|
| `scale` | `0.78` | Default widget size (1 = original). Each widget's own size (grip / Ctrl + wheel) multiplies it |
| `hour12` | `false` | 12h or 24h times in the calendar |
| `clockSeconds` | `true` | Second hand on the clocks |
| `clockStyle` | `"sun"` | Clock face: `classic`, `numerals`, `rings`, `sun`, `bezel` or `digital` |
| `weekStartsOn` | `1` | 0 = Sunday, 1 = Monday |
| `calendarStyle` | `"full"` | or `"simple"`: only this month's dates, without Google Calendar |
| `calendarToday` | `"wallpaper"` | Today's colour: the wallpaper's accent, or `"red"` |
| `temperatureUnit` | `"celsius"` | or `"fahrenheit"` |
| `upcomingEvents` | `3` | Not used since 0.7.0: the calendar lists as many events as fit its height |
| `nowPlayingStyle` | `"turntable"` | or `"card"` for the original compact design (the window resizes itself to match) |
| `nowPlayingLyrics` | `false` | The line being sung, for Spotify songs, in place of the app label (see Lyrics) |

**Lock shortcut:** `LOCK_SHORTCUT` at the top of the Lock section in `src-tauri/src/lib.rs` (default `"ctrl+alt+L"`). It's registered in Rust at startup, so it lives there rather than in `config.js` or the settings window; change it, then rebuild. Also update the menu label text (`Some("Ctrl+Alt+L")`) to match.

**`%APPDATA%\com.deskwidgets.app\settings.json`** (written by the app): `locked`, `hidden` (labels of widgets you've hidden) and `shown` (widgets that start hidden, like `lyrics`, that you've turned on).

**`src-tauri/tauri.conf.json`:** window labels, default positions, and base window sizes (already multiplied by `scale`; the clock's is the one-clock size, and it resizes itself from there). Default positions and sizes only matter on first run (after that, the saved ones win, and the page sets the size anyway), but if a widget's height changes, check the one below it still clears it. App identifier: `com.deskwidgets.app`. Don't change the identifier; it decides the AppData folder where the Google files live.

---

## 9. Data and file locations

| What | Where | In Git? |
|---|---|---|
| Google OAuth client | `%APPDATA%\com.deskwidgets.app\google_client.json` | **Never** |
| Google sign-in token | `%APPDATA%\com.deskwidgets.app\google_token.json` | **Never** |
| Settings (lock, hidden widgets) | `%APPDATA%\com.deskwidgets.app\settings.json` | No |
| Widget positions and sizes | `%APPDATA%\com.deskwidgets.app\.window-state.json` (window-state plugin) | No |
| Weather city, added clocks, widget sizes, last calendar used, settings-window choices (`config`) | `%APPDATA%\com.deskwidgets.app\widgets.json` | No |
| Theme cache | WebView `localStorage` | No |
| Update signing key (private) | `C:\Users\HARSHIT\.tauri\desk-widgets.key` + a backup; GitHub secret `TAURI_SIGNING_PRIVATE_KEY` | **Never** |
| Update signing key (public) | `tauri.conf.json → plugins.updater.pubkey` (also `desk-widgets.key.pub`) | Yes |

- Dev mode and the installed app share the files in `%APPDATA%`, so they show the same clocks, sizes and city. Only the theme cache is separate (`localStorage` is per origin: `127.0.0.1:1430` in dev, `tauri.localhost` installed).
- `.gitignore` blocks `node_modules/`, `src-tauri/target/`, `src-tauri/gen/`, `google_client.json`, `google_token.json`, `client_secret*.json`, `.env*`, private keys (`*.key`, `*.pem`, `*.p12`, `*.pfx`; the signing key's `.pub` half isn't matched), `settings.json`, and editor clutter. That `settings.json` rule matches the name in any folder, which is why the settings window's capability file is called `settings-window.json`.

---

## 10. Google Cloud setup

**Google Cloud project:** Calendar API enabled. The API is free and no billing account is needed.

**Google Auth Platform:**

| Page | Setting |
|---|---|
| Branding | App name "Desk Widgets", home page, privacy policy and terms links (below). **No logo.** |
| Audience | External, **published (In production)** |
| Data Access | `.../auth/calendar.readonly` and `.../auth/calendar.events` |
| Clients | Desktop app client, whose JSON was downloaded as `google_client.json` |

**Branding links** (hosted on GitHub Pages from the `desk-widgets-site` repo):

- Home: `https://sevensixteeeen.github.io/desk-widgets-site/`
- Privacy: `https://sevensixteeeen.github.io/desk-widgets-site/privacy.html`
- Terms: `https://sevensixteeeen.github.io/desk-widgets-site/terms.html`
- Authorized domain: `sevensixteeeen.github.io`

**Lessons learned:**

- In **Testing** mode, refresh tokens expire after **7 days**. Publishing fixes that.
- **Publishing requires** a home page, privacy policy and authorized domain on the Branding page.
- **Uploading a logo triggers brand verification.** Leave it empty.
- The **"Google hasn't verified this app"** screen is expected for a personal app: Advanced → Go to Desk Widgets.
- On the permission screen, **tick every checkbox**, because Google lets you grant scopes one by one.
- If the scopes change, update the **privacy page** too. It must describe what the app actually does.

---

## 11. Development workflow

Run from the project root (the folder with `package.json`):

```powershell
npm install            # once, installs the Tauri CLI
npm run tauri dev      # run with auto-rebuild
npm run tauri build    # release build + installers
cargo fmt              # (inside src-tauri) format Rust code
```

- **Frontend changes:** click a widget and press `Ctrl+R` to reload it.
- **Rust changes:** rebuild automatically in dev mode.
- **Dev tools:** right-click a widget → **Inspect** (dev mode only).
- **Design in a normal browser:** serve `src/` with any static server and open `index.html?w=clock` (or `nowplaying`, `weather`, `calendar`). `api.js` fills in sample data. Add `&wp=image.jpg` to test the wallpaper theme with any image, and `&zones=Asia/Tokyo,Europe/London` to preview extra clocks. Any setting from `config.js` can go in the address too: `index.html?w=calendar&calendarStyle=simple&weekStartsOn=0`.
- **README screenshot (`preview.png`):** the four browser previews side by side in iframes at their real window sizes, on `#3a405c`, captured with headless Chrome at 2× (`--force-device-scale-factor=2`). Uses sample data, so no real events end up in it. Add `--force-prefers-reduced-motion` so the tonearm is already on the record when the shot is taken, and set a weather city in `localStorage` first. The clock shows three dials with `&zones=Europe/London,America/New_York&sky=clear,partly,clear` at 374×159 (its 3-clock size), with the calendar to its right; the whole shot is 660×558.

**Prerequisites on a new PC:** Visual Studio Build Tools with **Desktop development with C++**, Rust (`rustup`), and Node.js LTS.

---

## 12. Build, install and update

1. `npm run tauri build` (5–15 minutes the first time; about a minute after that).
2. The installer is at `src-tauri\target\release\bundle\nsis\Desk Widgets_<version>_x64-setup.exe` (an MSI is also made in `bundle\msi\`).
3. Run it. On **"Windows protected your PC"** (the app isn't code-signed), click **More info → Run anyway**.
4. Tray → tick **Open at login**.

**Trying a change on your own PC:** change the code → `npm run tauri build` → run the new installer (it replaces the old one). Don't publish that installer: it has no update signature.

**Publishing a release** (GitHub builds it; see Updates in §6):

1. Bump `version` in **three** places: `package.json`, `src-tauri/Cargo.toml`, `src-tauri/tauri.conf.json`.
2. Commit and push.
3. Tag the commit and push the tag: `git tag v0.6.0`, then `git push origin v0.6.0`. GitHub Actions builds the installer (about 10 minutes the first time; watch it in the repo's **Actions** tab) and makes a **draft** release with `Desk.Widgets_<version>_x64-setup.exe`, its `.sig` and `latest.json`.
4. Write the notes and publish the draft: on GitHub (**Releases → the draft → Edit → Publish release**) or `gh release edit v0.6.0 --notes-file notes.md --draft=false --latest`.
5. Publishing is what updates people: installed copies (0.6.0 and later) find it within a day, or right away with **Check for updates…**.
6. GitHub renames the space in the file name to a dot (`Desk.Widgets_0.6.0_x64-setup.exe`), so release notes should say "the file ending in `x64-setup.exe`" rather than the exact name.
7. The README's Download link always points to the newest release (`/releases/latest`), so it never needs editing.

**Don't create or publish the release by hand while the build is running.** A release without `latest.json` becomes GitHub's "latest" and every installed copy's update check fails (this happened with v0.9.0). The build also leaves a published release alone and puts its files in a second draft with the same tag. If it happens: upload the draft's three files to the published release, with the links in `latest.json` fixed as below, and delete the draft.

If the build fails, fix it, delete the tag (`git tag -d v0.6.0`, `git push origin :refs/tags/v0.6.0`) and the draft, and tag again.

**Before publishing, fix the download link in the draft's `latest.json`:** tauri-action points it at GitHub's API address for the asset, which allows only 60 unauthenticated requests an hour per network. Download `latest.json` from the draft, change both `url`s to `https://github.com/sevensixteeeen/desk-widgets/releases/download/v<version>/Desk.Widgets_<version>_x64-setup.exe`, and `gh release upload v<version> latest.json --clobber`.

**Setting the signing-key secret again** (new PC, new key): pass the key as an argument. Piping it in Windows PowerShell 5.1 adds an invisible BOM, and the build then fails with "failed to decode base64 secret key: Invalid symbol 239, offset 0".

```powershell
$key = (Get-Content -Raw "$env:USERPROFILE\.tauri\desk-widgets.key").Trim()
gh secret set TAURI_SIGNING_PRIVATE_KEY -R sevensixteeeen/desk-widgets --body $key
```

Don't run `npm run tauri dev` while the installed app is open, or you'll get two sets of widgets.

**README images** (`preview.png`, `screenshots/`) are the browser preview with its sample data, not a real desktop: serve `src/` (`python -m http.server`), frame `index.html?w=clock&dial=…&zones=…&sky=…&wp=…` and `settings.html?wp=…` at their real sizes (design size × 0.78), and screenshot at 2× in headless Edge (`--force-device-scale-factor=2 --screenshot`). `?wp=` themes them from any image; the ones in `screenshots/themes.jpg` are generated gradients, not someone's artwork. `?pos=86` holds the sample song paused at 86 s (`api.js`), so a lyrics picture always shows the same line; without it the song plays on from 1:23 and the line depends on when the shot is taken. The calendar, now-playing and weather pictures use the settings-in-the-address option (`calendarStyle=simple&calendarToday=red`, `nowPlayingStyle=card`, `nowPlayingLyrics=true`); a frame bigger than the widget's normal size shows it stretched.

---

## 13. Git and GitHub

- The app repo is `sevensixteeeen/desk-widgets`, which is separate from `desk-widgets-site` (the privacy site). **Never push the app into the site repo.**
- Commit and push changes:

```powershell
git add .
git commit -m "Describe the change"
git push
```

- **Check for secrets before pushing:**

```powershell
git grep --cached -n -e "GOCSPX" -e "apps.googleusercontent.com" -e "gmail.com"
```

  No output means it's clean. `GOCSPX` is the prefix of Google client secrets.

---

## 14. Sharing with other Windows users

**Share the download link:** `https://github.com/sevensixteeeen/desk-widgets/releases/latest`. It always points to the newest installer. You can also send the `.exe` directly (about 3 MB).

**What the other person does:**

1. Run the installer. On SmartScreen, click **More info → Run anyway**.
2. Open **Desk Widgets** from the Start menu.
3. Tray → **Open at login** (optional).
4. Type their city into the weather widget.

**Requirements:** 64-bit Windows 10 or 11. Windows 11 already has WebView2; on Windows 10 the installer downloads it if missing (needs internet).

**Calendar for other people:**

| Option | How | Trade-off |
|---|---|---|
| **A. Share your client file** | Send `google_client.json` **privately** (never in a public release). They save it to `%APPDATA%\com.deskwidgets.app\` and sign in with their own Google account. | They see the "unverified app" screen. Each person counts toward Google's 100-user limit for unverified apps. Only share with people you trust. |
| **B. Their own client** | They follow the Google Cloud setup in the README. | Fully independent, but about 20 minutes of setup. |

Each person's calendar data goes directly between their PC and Google; nobody else can see it.

**Keep in mind:** the app is only tested on one PC (Windows 11, single monitor), and updates are manual. They run the new installer, which replaces the old version.

---

## 15. Troubleshooting (issues already hit and fixed)

| Symptom | Cause | Fix |
|---|---|---|
| `npm install` → ENOENT package.json | Terminal in the wrong folder (zip extracted into a nested folder) | `cd` into the folder that contains `package.json` |
| `cargo metadata … program not found` | Rust not installed, or terminal opened before installing | Install Rust, then restart VS Code |
| winget Build Tools "exit code 1" | Already installed; the upgrade failed | Visual Studio Installer → Modify → tick **Desktop development with C++** |
| Widgets not visible | Win+D or Show desktop hides them; they sit behind other windows | Minimize apps normally (fixed permanently by the Win+D fix) |
| ♪ icon shown over album art | CSS `display` overrode the `hidden` attribute | `[hidden] { display: none !important; }` |
| Google "Publish app" greyed out | Branding page incomplete | Add home page, privacy, terms and authorized domain |
| Branding verification issues | A logo was uploaded, and the home page didn't exist yet | Remove the logo; publish the GitHub Pages site |
| `git push` → Repository not found | The GitHub repo hadn't been created | Create it at github.com/new (no README), push again |
| VS Code opens the `.exe` as text | VS Code can't run programs | Run it from the terminal with `& ".\path\to\setup.exe"` or from File Explorer |
| Rust error "`X` is defined multiple times" / "redefined here" | Pasted new code next to the old code instead of replacing it | Delete the duplicate; use **Ctrl+Shift+O** in VS Code to spot items listed twice |
| Sizes, added clocks or moved widgets gone after restarting the laptop (v0.5.0 and earlier) | Shutdown ended the app mid-write and broke WebView2's `localStorage` log, so every later change was dropped at startup; positions were only saved on **Quit** | v0.5.1 saves to `widgets.json` and saves positions after each move (see Saved setup) |
| Calendar and now playing jump below the clock after a restart or resize | `makeRoom()` treated widgets whose windows just touched as overlapping, and also ran at startup | Ignore overlaps under 40 px; skip it on the clock's first render (see Clock) |
| A new feature does nothing | Edits weren't saved (white dot on the tab), or were made in another copy of the project | Save all (**Ctrl+K, S**); check the tab's path is the inner `desk-widgets\desk-widgets` folder |
| `cargo` fails with "transfer too slow" / "connection was reset" while downloading crates | A slow or flaky connection to crates.io; cargo then sits on a stalled download | Stop it and run again with `CARGO_HTTP_MULTIPLEXING=false` (one download per connection), or switch network |
| Pushing `.github/workflows/release.yml` is refused | The GitHub CLI's login, which `git` uses, lacked the `workflow` permission | `gh auth refresh -h github.com -s workflow` in your own PowerShell window (it needs the browser) |
| Release build fails: "failed to decode base64 secret key: Invalid symbol 239, offset 0" | The key secret was set by piping it into `gh` in Windows PowerShell 5.1, which adds an invisible BOM (byte 239) at the start | Set it again with `--body $key` (see Publishing a release), then **Re-run** the failed workflow; the tag stays |

---

## 16. Known limitations

- **Windows only:** the media API, Win+D fix and wallpaper path are Windows-specific.
- On the current month, the list looks 45 days ahead. Events further out show up (in the grid and the list) once you navigate to their month.
- Seeking only works in apps that let Windows move their playback position; in others the arc just shows progress.
- Windows reports the app that's playing, not the website, so anything playing in a browser is labelled **YouTube**.
- The 24-hour face uses 6 am / 6 pm until the first weather fetch, and always for zone IDs typed directly (`UTC`), which have no place to get a sunrise for.
- Changing the lock shortcut means editing `lib.rs` and rebuilding (it isn't in the settings window).
- A settings change reloads the widgets it affects, so they redraw once (and the calendar asks Google again if it's one of them).
- A bigger size in Settings can make widgets overlap; nothing moves them apart, so drag them.
- Hidden widgets keep running in the background (their windows are hidden, not closed).
- When the wallpaper changes, each of the 4 widgets asks Rust separately, so Rust decodes it 4 times (about 16 ms each). Caching the result in Rust would make it once.
- The installer is **unsigned**, so SmartScreen shows a warning on install. (The update signature is a different thing: it proves an update came from this repo, but Windows doesn't know about it.)
- Versions before 0.6.0 can't update themselves; they need one last manual install.
- The update downloads silently before the installer's progress bar appears, so on a slow connection nothing seems to happen for a few seconds after clicking Install.
- Adding a clock by place name needs internet (zone IDs like `UTC` or `Asia/Tokyo` don't). Once added, clocks work offline.
- When the clock grows, widgets it covers are moved out of the way, but they don't move back when it shrinks again.
- Adding a clock city still takes the search's first match (the weather city has a picker). It rarely matters: places sharing a name are usually in the same time zone, though the 24-hour face's sunrise would be for the wrong one.

---

## 17. Performance

Typical RAM is **~150–250 MB** in total: Rust core ~10–20 MB, WebView2 shared processes ~60–100 MB, and ~20–40 MB per widget.

This is normal as long as it stays **flat over time**. If it climbs by hundreds of MB over a day, that's a leak worth investigating.

Options if you want it lower:

| Option | Effect |
|---|---|
| ~~Resize the wallpaper in Rust before sending it to JS~~ | Done (2026-09-28): 19× less data per widget |
| Poll now-playing every 3 s instead of 1.5 s | Less CPU |
| Merge all widgets into one window | ~30–40% less RAM, but much more complex |

---

## 18. Decisions made along the way

- **Design:** deliberately *not* a macOS copy. It started as a light risograph look and became wallpaper-adaptive.
- **Alarms and DND:** built, then dropped, because Windows' own Clock app and Focus already do this well.
- **Brand verification:** skipped; the app is for personal use.
- **Code-signing:** skipped. It only removes the SmartScreen warning for people downloading the installer, which doesn't matter for personal use. Revisit only if the app is ever distributed widely.
- **Typography:** went from Archivo with an off-register two-ink effect on the big numbers to Jost, set thin in a single colour, with the inks kept for small accents.
- **Clock:** digits replaced by analog dials so it can also be a world clock. Light/dark dials stand in for am/pm.
- **Now playing:** the turntable became the default; the original card design is kept as an option (`nowPlayingStyle: "card"`).
- **Calendar header on two lines:** "September 2027" plus five controls didn't fit in one line of a 250 px-wide card.
- **Shared functions for shared actions:** the tray item and the shortcut both call `toggle_lock()`; `events()` and `calendars()` both use `calendar_list()`.
- **Settings apply by reloading** the widgets they affect, rather than redrawing in place: several modules read settings as they load, and a reload can't leave a widget half on the old values.
- **Updates (0.6.0), why at all:** three releases went out on 2026-10-20, and each one meant every copy (including this PC's) had to be reinstalled by hand, so installed copies lagged behind. Now publishing a release is enough.
- **Updates, why Tauri's updater:** it's the official plugin, works with the NSIS installer we already ship, and checks a signature before installing. A homemade "download the newest setup.exe" would have had no way to know the file really came from this repo.
- **Updates, why signed:** without a signature, anyone who could swap the file (or the network in between) could make every copy install their program. The private key never leaves this PC and GitHub's secret store; the public key in `tauri.conf.json` lets the app check.
- **Updates, why ask instead of updating silently:** installing closes the widgets for a few seconds, so the user picks the moment. "Later" just asks again tomorrow.
- **Updates, why a minute after startup and then daily:** right after login Wi-Fi is often not connected yet, and the widgets run for days without restarting, so a startup-only check could miss a release for a long time.
- **Updates, why a native message box:** no new window, page or permissions to build; `tauri-plugin-dialog` is a few lines from Rust. The tray item also changes to **Update to x.y.z…**, in case the box goes unnoticed.
- **Updates, why passive install:** a small progress bar and no questions (the normal installer asks to confirm and has a Finish page). It also restarts the app afterwards.
- **Releases built by GitHub Actions, why:** the build runs from the tagged commit on a clean machine, so the installer always matches the code on GitHub, and the signing key is used there instead of on whichever PC builds. It also took the build-and-upload steps off this laptop.
- **Why a separate `tauri.release.conf.json`:** creating update signatures needs the private key. If that setting were in `tauri.conf.json`, every local `npm run tauri build` would fail without the key. It's not named `tauri.windows.conf.json`, because Tauri would merge that one into every Windows build.
- **Why drafts:** the build makes a draft, so the notes can be written and `latest.json` checked before anyone is offered the update. Installed copies only see published releases.
- **Why no password on the signing key:** one file to back up instead of a file plus a password, and nothing to type during builds. The file itself has to stay private either way.
- **Why 0.6.0 and not 0.5.5:** it changes how the app is installed and kept up to date, and it's the line between "reinstall by hand" and "updates itself". 0.5.5 was only a local test version.
- **How it was tested before release:** two local builds, a "0.5.4" that looked for updates at `http://127.0.0.1:8765/latest.json` (a test-only config, never committed) and a signed "0.5.5" served from this PC with `python -m http.server`. The 0.5.4 found the update, installed it and restarted itself as 0.5.5, with the widgets back in place. The release config was also built from a fresh clone, as GitHub would. That 0.5.5 then updated itself to the real 0.6.0 from GitHub.
- **Learning approach:** later features were built partly by hand (typing the change, then a line-by-line review) to learn Rust and Tauri, not just copy code.

---

## 19. Changelog

| Date | Change |
|---|---|
| 2026-09-25 | First version: 4 widgets, wallpaper theme, lock, Win+D fix, Google Calendar read + add, installer, autostart |
| 2026-09-27 | Calendar month navigation (‹ ›, mouse wheel, Today) |
| 2026-09-28 | Show/hide widgets from the tray, calendar picker for new events, lock shortcut (Ctrl+Alt+L) with toast; wallpaper shrunk in Rust before sending |
| 2026-09-29 | v0.2.0: first public release on GitHub Releases; README leads with Download |
| 2026-10-06 | Calendar list follows the month on screen |
| 2026-10-07 | v0.3.0: minimal typography (Jost), turntable now-playing with progress arc and seeking, weather's default position no longer overlaps now playing; released on GitHub with a new README screenshot |
| 2026-10-07 | v0.3.1: real album cover on the record (no theme tint) |
| 2026-10-09 | Analog clock with extra clocks for other cities and countries (add with +, remove with ×) |
| 2026-10-09 | Six clock faces; 24-hour sun face with each city's weather by day and the real moon phase at night. Now playing shows Spotify/YouTube and the full song name |
| 2026-10-09 | v0.4.0: world clock, clock faces, weather and moon, now-playing source; released on GitHub with a new README screenshot |
| 2026-10-09 | Resize any widget: grip in the bottom-right corner or Ctrl + mouse wheel, saved per widget, double-click for default |
| 2026-10-09 | v0.5.0: resize any widget; released on GitHub |
| 2026-10-09 | Sizes, clocks, city and positions survive shutting the laptop down: saved to `widgets.json` instead of `localStorage`, and positions saved after each move |
| 2026-10-09 | v0.5.1: widget setup survives shutting the laptop down; released on GitHub |
| 2026-10-20 | Widgets no longer shove each other out of place when the clock grows; default layout: calendar top-left, clock beside it, now playing below the clock |
| 2026-10-20 | 24-hour sun face follows each city's real sunrise and sunset: the shaded night, sun or moon, and the dark dial |
| 2026-10-20 | v0.5.2: widgets stay where you put them, real sunrise and sunset on the 24-hour face; released on GitHub |
| 2026-10-20 | Settings window (tray → Settings…): clock face with live previews, second hand, 12/24-hour, week start, °C/°F, now-playing style and widget size; changes apply right away |
| 2026-10-20 | README: screenshots of the six clock faces, wallpaper themes and the settings window |
| 2026-10-20 | v0.5.3: settings window; released on GitHub |
| 2026-10-20 | Weather city: pick from a list when several places share the name, region shown on the city name. Fixed a saved "Gurgaon" that was a village in Maharashtra, not Gurugram |
| 2026-10-20 | Widgets open at their saved size instead of jumping to it after startup (the window-state plugin remembers sizes too) |
| 2026-10-20 | The moon is drawn the right way round for clocks south of the equator |
| 2026-10-20 | v0.5.4: weather city list, no size jump at startup, southern moon; released on GitHub |
| 2026-10-22 | Updates itself: checks GitHub at startup and daily, tray → Check for updates…, signed updates installed in passive mode. Releases are built by GitHub Actions on a version tag |
| 2026-10-22 | v0.6.0: updates itself; the first release built by GitHub Actions |
| 2026-11-01 | v0.7.0: set each widget's width and height separately; a bigger card shows more (forecast days, more hours and events, bigger clocks and turntable); a bigger grip that shows after unlocking |
| 2026-11-01 | Spotify lyrics from LRCLIB: a lyrics widget (starts hidden) and the current line in Now playing (Settings, off by default) |
| 2026-11-01 | A classier turntable: metal platter rim and tonearm, the arc and buttons in the text colour, the accent only in small touches |
| 2026-11-01 | v0.8.0: Spotify lyrics, classier turntable |
| 2026-11-02 | Security: a Content Security Policy, the release workflow's actions pinned to release commits, rustls / rustls-webpki / webpki-roots / tokio updated for RustSec advisories, calendar messages shown as text, private keys in `.gitignore` |
| 2026-11-02 | Lyrics come much sooner when LRCLIB is busy: quick retries as LRCLIB asks, then 5/10/20/30 s instead of 30 s; one lookup per song, and a skipped song no longer holds up the next |
| 2026-11-02 | v0.8.1: security hardening, lyrics sooner when LRCLIB is busy; the first release built with pinned actions |
| 2026-11-03 | Lyrics widget: scroll with the wheel, touchpad, or a drag while locked (back to following after 4 s); tap a line to play the song from there |
| 2026-11-03 | v0.8.2: scroll the lyrics, tap a line to play from there |
| 2026-11-04 | README: new pictures in the current design (the metal turntable, settings with Spotify lyrics) and one of the lyrics widget; `?pos=` holds the preview's sample song still |
| 2026-12-28 | Simple calendar style (only this month's dates, no Google needed) and a choice of today's colour, both in Settings; any setting can go in the browser preview's address |
| 2026-12-28 | v0.9.0: a simple calendar style, and a choice of today's colour |
| 2026-12-28 | README: a section and a picture for each widget, tables for settings, controls, help and privacy, and pictures of the simple calendar, both now-playing styles and a stretched weather card |

## 20. Ideas for later

- Poll now-playing less often if CPU use matters.
- Use it for a few days and note what's missing, before adding new widgets.

## 21. If it ever becomes a product

Not planned right now; these notes are here so the thinking isn't lost.

**Market:** crowded with free options (Rainmeter, Lively Wallpaper, free Microsoft Store widget apps, Windows' own Widgets board). People do pay for polished desktop customization (Wallpaper Engine on Steam). The differentiator would be zero-config polish: wallpaper-adaptive themes, now playing with any app, a two-way calendar, low RAM.

**Blockers before selling:**

- ~~A settings window (no editing `config.js`).~~ Done (2026-10-20); the lock shortcut still needs a place in it.
- Google OAuth verification (`calendar.events` is a sensitive scope; unverified apps are capped at 100 users).
- Open-Meteo's free tier is non-commercial; a paid app needs their commercial plan or another provider.
- Code-signing or Microsoft Store distribution, so there's no SmartScreen warning.
- ~~Auto-updates (Tauri updater plugin).~~ Done (2026-10-22).
- Testing on Windows 10, multiple monitors and different display scaling.
- Don't market it as a "Spotify widget" (trademark); say "works with any music app".

**Best-fit model:** freemium with a one-time Pro unlock (~$3–5), or one-time paid on Steam or the Microsoft Store. Subscriptions are a poor fit.

**Steam basics:** Steamworks signup, $100 fee per app (returned after $1,000 in sales), tax/bank/identity paperwork, a waiting period of roughly 3–4 weeks after paying, a public Coming Soon page for at least 2 weeks, 3–5 business days of review per submission, and Steam keeps 30% of sales. Register as **Software** and upload the built app folder with SteamPipe, not the installer.

**Validate first:** record a 30-second demo (changing the wallpaper and the widgets recolouring), post it to r/desktops, r/Windows11 and r/Rainmeter with a waitlist link (or use Steam wishlists), and set a threshold in advance, such as 300+ signups in 2 weeks.

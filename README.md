# Desk Widgets

[![Latest version](https://img.shields.io/github/v/release/sevensixteeeen/desk-widgets?label=version&color=0078bf)](https://github.com/sevensixteeeen/desk-widgets/releases/latest)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-1c2340)
[![MIT License](https://img.shields.io/badge/license-MIT-ff48b0)](LICENSE)

Desktop widgets for Windows: an analog world clock, now playing with Spotify lyrics, weather, and Google Calendar, themed from your wallpaper.

![The clock with three cities, the turntable, the weather and the calendar](preview.png)

**[Download](#download)** · [Features](#features) · [Settings](#settings) · [Using it](#using-it) · [Google Calendar](#connect-google-calendar-optional) · [Your data](#your-data) · [For developers](#for-developers)

## Download

**[⬇ Download the latest version](https://github.com/sevensixteeeen/desk-widgets/releases/latest)**. Under **Assets**, pick the file ending in `x64-setup.exe` (about 4 MB).

1. Run the installer. Windows shows **"Windows protected your PC"** because the app isn't code-signed; click **More info → Run anyway**.
2. Open **Desk Widgets** from the Start menu. The widgets appear on your desktop, behind your other windows.
3. Optional: right-click the tray icon and tick **Open at login**.

**Needs:** 64-bit Windows 10 or 11. Nothing else to install.

**Works right away:** clock, now playing, lyrics and weather (type your city once). The **calendar** needs a one-time Google setup to show your events, described [below](#connect-google-calendar-optional); its simple style needs nothing.

**Updates:** from 0.6.0 on, the app checks for new versions by itself and asks before installing one. Older versions need this one last manual install; your widgets keep their positions, sizes and clocks.

**Uninstall:** Settings → Apps → Installed apps → Desk Widgets.

## What's new

**0.9.0** adds a [simple calendar](#calendar) that needs no Google setup, and lets you choose today's colour: your wallpaper's, or red. Both are in Settings → Calendar.

Everything before that is on the [releases page](https://github.com/sevensixteeeen/desk-widgets/releases).

## Features

| Widget | Shows | Needs |
|---|---|---|
| **[Clock](#clock)** | Your time, plus any cities you add | Nothing. Internet to add a city, and for the weather on its dial |
| **[Now playing](#now-playing)** | The song or video that's playing, with controls | An app that reports media to Windows, like Spotify or Chrome |
| **[Lyrics](#lyrics)** | The words of the song, line by line | Spotify and internet. Starts hidden |
| **[Weather](#weather)** | Now, the next hours, and the days ahead in a taller card | Internet and your city |
| **[Calendar](#calendar)** | This month, or your events too | Nothing for the simple style; a Google setup for events |

### Clock

A dial for your time and any cities or countries you add, light by day and dark by night, with how far ahead or behind each one is.

![The six clock faces: classic, numerals, rings, 24-hour sun, turning bezel and digital ring](screenshots/faces.png)

- **Six faces**, picked in Settings.
- **The 24-hour face** (the default) goes round once a day. It shades each city's real night, from sunset to sunrise, and shows its weather by day (sun, cloud, rain...) and tonight's moon, in its real phase, at night.

### Now playing

Whatever is playing in Spotify, YouTube in Chrome, or any app that reports media to Windows. No Spotify login needed.

![Now playing as a turntable with a lyrics line, and as a compact card with a progress bar](screenshots/nowplaying.jpg)

- **Turntable:** the record spins while music plays, the album cover is its centre label, and the tonearm moves inward as the song goes on.
- **Card:** a compact design with the cover and a progress bar.
- **Controls:** play, pause, skip, and click or drag the arc (or the bar) to jump anywhere in the song, in apps that let Windows control the position.
- **Lyrics line:** for Spotify songs, the line being sung can replace the app's name (Settings → Now playing).

### Lyrics

The words of the song playing on Spotify, from [LRCLIB](https://lrclib.net) (free, no account). It starts hidden: turn it on from the tray.

![The turntable and the lyrics widget playing the same song, with the line being sung highlighted](screenshots/lyrics.jpg)

- **Follows the song:** the line being sung is bright, and the lines move up as it goes on.
- **Scroll** to look back or ahead. It follows the song again a few seconds after you stop.
- **Tap a line** to play the song from there.

### Weather

Current conditions and the next hours, from [Open-Meteo](https://open-meteo.com) (no API key). Stretch the card and it adds the days ahead and more hours.

![The weather card at its normal size with six hours, and stretched with four days and eight hours](screenshots/weather.jpg)

### Calendar

Two styles, picked in Settings → Calendar.

![The simple calendar four times: dark and light, with today in red and in the wallpaper's colour](screenshots/calendar.jpg)

| | Simple (above) | Full (in the picture at the top) |
|---|---|---|
| This month's dates | Big and clear, filling the card | Yes |
| Today in the wallpaper's colour or red | Yes | Yes |
| Your events, and adding new ones | | Yes, from every calendar ticked in Google Calendar |
| Browsing other months | | Yes, with ‹ › or the mouse wheel |
| Google setup | Not needed | [Once](#connect-google-calendar-optional), for the events |

Each style remembers its own size, so you can switch between them freely. In the full one, the list under the month follows what's on screen: upcoming events for this month, that month's events when you browse to another.

### Everywhere

![Clock and now playing themed from a light wallpaper (left) and a dark wallpaper (right)](screenshots/themes.jpg)

- **Themed from your wallpaper:** the cards, text and accent colours all come from the picture behind them, and update when you change it.
- **Stays on the desktop:** behind your apps, and still visible after Win+D.
- **Resizable:** set any widget's width and height, or make it bigger or smaller all over. Each one remembers its size, and a bigger card shows more.
- **Updates itself:** checks once a day and asks before installing.

## Settings

Right-click the tray icon → **Settings…**. Changes apply right away, and the window follows your wallpaper too.

![The settings window in a light theme and a dark theme: clock face, calendar style, today's colour, temperature, now-playing style and size](screenshots/settings.png)

| Setting | Choices (default first) |
|---|---|
| **Clock face** | 24-hour sun, classic, numerals, rings, turning bezel, digital ring |
| **Second hand** | On, off |
| **Time** | 24-hour, 12-hour |
| **Calendar style** | Full, simple |
| **Today's colour** | Wallpaper, red |
| **Week starts on** | Monday, Sunday |
| **Temperature** | °C, °F |
| **Now-playing style** | Turntable, card |
| **Spotify lyrics** on now playing | Off, on |
| **Size of all widgets** | 100%, from 70% to 130% |

Only the widgets a change affects reload. **Reset to defaults** undoes everything in this window.

## Using it

- **Move a widget:** drag it. Positions are remembered.
- **Resize a widget:** drag the round grip in its bottom-right corner (it appears when you point at the widget, and for a few seconds after you unlock) to set its width and height. Hold **Shift** while dragging, or hold **Ctrl** and scroll the mouse wheel over it, to make it bigger or smaller all over. Double-click the grip to go back to the default size. Locked widgets can't be resized: unlock with **Ctrl+Alt+L**.
- **Lock them in place:** tray → **Lock widgets**, or **Ctrl+Alt+L** from anywhere.
- **Hide a widget:** tray → **Show widgets** → untick it.
- **Spotify lyrics:** tray → **Show widgets** → tick **Lyrics** for the lyrics widget, and/or Settings → Now playing → **Spotify lyrics** for the current line on the turntable. Only Spotify songs are looked up; LRCLIB sees the song's title, artist, album and length.
- **Scroll the lyrics, or play from a line:** scroll with the mouse wheel or touchpad (or drag the lines while the widgets are locked); a few seconds after you stop, it goes back to the line being sung. Tap a line and Spotify jumps there, and starts playing if it was paused.
- **Change settings:** tray → **Settings…**. Only the widgets a change affects reload; **Reset to defaults** undoes everything.
- **Jump to a point in the song:** click or drag the arc around the record.
- **Change the weather city:** click the city name and type a new one. If several places share the name, pick yours from the list, which shows each one's district, state and country.
- **Add a clock for another country:** click **+** on the clock and type a city or country (e.g. Tokyo, Dubai, Japan). Point at a clock and click **×** to remove it.
- **Update now:** tray → **Check for updates…**.
- **Quit:** tray → **Quit widgets**.

## Connect Google Calendar (optional)

The app needs your **own** Google OAuth client. None is included in this repo.

1. In [Google Cloud Console](https://console.cloud.google.com), create a project and enable the **Google Calendar API**.
2. In **Google Auth Platform**, set the audience to **External** and add yourself as a test user.
3. Under **Data Access**, add the scopes `calendar.readonly` and `calendar.events`.
4. Under **Clients**, create a **Desktop app** client and download its JSON.
5. Save it as `%APPDATA%\com.deskwidgets.app\google_client.json`.
6. Click **Connect Google Calendar** in the widget.

To stay signed in for more than 7 days, publish the app from the **Audience** page. This needs a home page and a privacy policy on the **Branding** page. Don't upload a logo, because that triggers Google's verification review.

## Your data

Everything stays on your PC. The Google client file and sign-in token live in `%APPDATA%\com.deskwidgets.app\` and are never part of this repo. Calendar events go straight between your PC and Google. The weather widget sends only the city name you type to Open-Meteo. With lyrics turned on, the title, artist, album and length of the song playing on Spotify go to LRCLIB to find its words.

## For developers

### Project map

```
src/                   Frontend (plain HTML/CSS/JS, no bundler)
  config.js            Default settings: size, 12/24h, calendar style, week start, °C/°F, clock face, now-playing style
  settings.*           The settings window (tray → Settings…), saved on top of those defaults
  main.js              Picks the widget for each window; size, drag and lock
  resize.js            Resize grip (stretch, or Shift to scale) and Ctrl + wheel; remembers each widget's size
  theme.js             Turns the wallpaper into a colour palette
  api.js               Talks to Rust, or returns sample data in a normal browser
  lyrics.js            Spotify lyrics as timed lines, for the lyrics widget and Now playing
  styles.css           Design system and all widget styles
  widgets/*.js         One file per widget
src-tauri/
  tauri.conf.json      The 5 widget windows: start position, frameless, pinned to desktop
  src/lib.rs           Commands exposed to JS, tray menu, plugins, Win+D fix
  src/media.rs         Now playing (Windows media session API)
  src/lyrics.rs        Song lyrics from LRCLIB, kept on disk
  src/gcal.rs          Google sign-in, reading and adding events
  src/wallpaper.rs     Reads and shrinks the current wallpaper
  src/settings.rs      Saved settings (lock, hidden widgets, widgets that start hidden)
```

### Build from source

Only needed to change the code. To just use the app, see [Download](#download).

**Prerequisites:** [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with "Desktop development with C++", [Rust](https://rustup.rs), and Node.js LTS.

```
npm install
npm run tauri dev      # run in development
npm run tauri build    # make an installer in src-tauri/target/release/bundle/
```

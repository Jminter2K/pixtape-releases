# pixtape

![pixtape](cover.png)

**pixtape** is a minimalist music player for Android handhelds with a 4:3 screen and physical buttons, such as the KONKR Pocket Block or the Retroid Pocket 2S.

No touch gestures, no clutter: just your music library in a crisp pixel look, controlled entirely with the D-pad and a few buttons. One thumb is enough.

## Screenshots

<p>
  <img src="screenshots/nowplaying_dither.png" width="49%" alt="Now Playing with dithered cover (CLASSIC theme)">
  <img src="screenshots/nowplaying_color.png" width="49%" alt="Now Playing with color cover (PAPER theme)">
</p>
<p>
  <img src="screenshots/artists.png" width="32%" alt="Artist list (CYBER theme)">
  <img src="screenshots/albums.png" width="32%" alt="Album list (SYNTH theme)">
  <img src="screenshots/settings.png" width="32%" alt="Settings (AMBER theme)">
</p>

<sub>Cover art in the screenshots is a placeholder.</sub>

## Download

👉 **[Latest version](https://github.com/Jminter2K/pixtape-releases/releases/latest)**

Download the `.apk` file and open it on your device. Android will ask you once to allow installing apps from this source. New versions install right over the old one, your settings stay.

This repository only hosts the downloads, the source code is not public.

## Features

- Artists → Albums → Tracks, albums sorted by release year
- Now Playing screen with dithered progress bars and an animated tape icon
- 10 color themes: PAPER · AMBER · PHOSPHOR · ORANGE · CYBER · CLASSIC · LED · SYNTH · LAGOON · C64
- Album covers: off, dithered in the theme colors, or in full color
- Simple equalizer presets (on devices that offer an equalizer)
- Sleep timer, shuffle and repeat
- Resumes where you left off
- Background playback with notification, lock screen and Bluetooth controls

## Controls

| Button | Lists | Now Playing | Settings |
|---|---|---|---|
| ▲ ▼ | navigate | volume | navigate |
| ◀ ▶ | back / open | short: previous/next track · hold: seek | change value |
| A | open / play | play / pause | change |
| B | back | back | back |
| X / Y | shuffle / repeat | shuffle / repeat | shuffle / repeat |
| L / R | scroll page | previous / next track | scroll page |
| Start | settings | settings | close |
| Select | Now Playing | back | Now Playing |

If A and B are swapped on your device: **Settings → Swap A/B**.

## Good to know

- **Requirements:** Android 8 or later. Made for 4:3 screens (e.g. 640 × 480, 1024 × 768 or higher). The layout scales to any resolution.
- **Covers:** pixtape uses the cover embedded in your music files. If there is none, it looks for an image like `folder.jpg` in the album folder. For that, Android asks once for "All files access".
- **Volume:** If the volume does not change on your device (e.g. AYN Thor with pixtape on the second screen), set **Settings → Volume** to **APP**. pixtape then controls the volume itself.

## Credits

(C) 2026 B0wMaN

Fonts: VT323 and Pixelify Sans, both under the SIL Open Font License.

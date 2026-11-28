
<div align="center">

# LyriGlow

**Real-Time Animated Lyrics Overlay for Windows**


[![License:
MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-lightgrey?style=flat-square)](../../releases)
[![Python](https://img.shields.io/badge/python-3.10%2B-yellow?style=flat-square)](https://python.org)
![Python](https://img.shields.io/badge/Language-Python-blue?logo=python&logoColor=white)

</div>

## Overview

LyriGlow is a lightweight Windows desktop application that displays
synchronized song lyrics in a transparent, always-on-top overlay. It
detects the currently playing track through Windows media controls,
retrieves synchronized lyrics, and presents them with animated visual
effects that respond to playback in real time.

LyriGlow supports popular media players such as Spotify, YouTube Music,
and VLC, along with other players that are compatible with the Windows
System Media Transport Controls (SMTC).

The application is free and open source, with no advertisements, account
registration, or subscription required.

## Features

| Feature                       | Description                                                                                    |
|-------------------------------|------------------------------------------------------------------------------------------------|
| Automatic Lyrics              | Retrieves synchronized LRC lyrics from [LRCLIB](https://lrclib.net).                           |
| Playback Rate Synchronization | Maintains lyric timing across playback speeds, including 0.25×, 0.5×, 1×, 1.5×, and 2×.        |
| Album Cover Glow              | Extracts album artwork and uses its dominant colors to generate the visual glow palette.       |
| Background Modes              | Choose between Black, Cover, and White backgrounds.                                            |
| Color Themes                  | Includes 12 themes, with automatic colors based on album artwork.                              |
| Luminary Glow Modes           | Provides 20 animated border effects with smooth, solid-color rendering.                        |
| Visual Effects                | Includes more than 60 effects across six categories.                                           |
| Bengali Language Support      | Supports Bengali lyrics and song searches, with Noto Sans Bengali and Nirmala UI font support. |
| Settings Panel                | Provides controls for themes, effects, glow modes, animation speed, and thickness.             |
| Persistent Settings           | Saves selected effects, themes, glow modes, and lyric timing adjustments between sessions.     |
| Keyboard Shortcuts            | Allows access to the main controls directly from the keyboard.                                 |
| Portable Application          | Download and run the executable without installing Python or additional development tools.     |

## Visual Effects

LyriGlow includes more than 60 visual effects organized into six
categories. Use `D` and `Shift + D` to cycle through them.

### Path Effects

Animated lyrics arranged along geometric paths.

| Effect         | Effect           | Effect         | Effect          |
|----------------|------------------|----------------|-----------------|
| Constellation  | Spiderweb        | Galaxy Spiral  | Orbit Ring      |
| DNA Helix      | Lightning ZigZag | Pendulum Arc   | Rain Cascade    |
| Infinity Loop  | Diamond Lattice  | V-Wing Flight  | 3D Ferris Wheel |
| Neon Staircase | Target Lock      | Tornado Funnel | Double Prism    |

### Line Effects

Classic scrolling and editorial lyric layouts.

| Effect        | Effect          | Effect         |
|---------------|-----------------|----------------|
| Spotify Card  | Frosted Glass   | Cinema Credits |
| Vertical Rail | Right Editorial | Split Focus    |
| Minimal Zen   |                 |                |

### Karaoke Effects

Word-by-word lyric highlighting synchronized with playback.

| Effect       | Effect      | Effect          |
|--------------|-------------|-----------------|
| Neon Karaoke | Laser Sweep | Laser Underline |
| Pill Badge   | Typewriter  | Terminal Code   |

### Kinetic Effects

Large-scale animated lyric displays.

| Effect       | Effect          | Effect         |
|--------------|-----------------|----------------|
| Wave Orbit   | Heartbeat Pulse | Center Pop     |
| Echo Ghost   | 3D Vortex       | Starfield Warp |
| Solar System |                 |                |

### Bar Effects

Compact lyric bars positioned on the screen.

| Effect       | Effect           |
|--------------|------------------|
| Subtitle Bar | Top Floating Bar |

### FX Effects

Additional cinematic and experimental visual effects.

| Effect          | Effect           | Effect          | Effect           |
|-----------------|------------------|-----------------|------------------|
| Editorial Serif | Stage Marquee    | Poster Stacked  | Split Diagonal   |
| Neon Frame Box  | Cinema Depth     | Spinning Vinyl  | Broadcast Bar    |
| Cyber Glitch    | Matrix Rain      | Stage Spotlight | Audio Equalizer  |
| Elastic Bounce  | Hollow Neon      | Firefly Swarm   | Water Reflection |
| Sonar Radar     | Shockwave Ripple | Neon Rain       | Minimal Orb      |
| Cockpit HUD     | Dynamic Island   |                 |                  |

## Luminary Glow Modes

Luminary adds an animated glow border around the screen. It offers 20
distinct modes rendered with smooth, solid-color effects.

Use `G` and `Shift + G` to switch between modes.

| Mode          | Mode        | Mode          | Mode          | Mode            |
|---------------|-------------|---------------|---------------|-----------------|
| Flow Orbit    | Dual Mirror | Quad Corners  | Beat Pulse    | Full Halo       |
| Laser Scanner | Twin Comets | Side Pillars  | Cinema Bars   | HUD Corners     |
| EQ Segments   | Ripple Wave | Heartbeat     | Club Strobe   | Starlight       |
| Split Horizon | Pendulum    | Aurora Ribbon | Marquee Chase | Crossfade Drift |

Adjust border thickness with `T` and `Shift + T`. Adjust animation speed
with `S` and `Shift + S`.

## Color Themes

LyriGlow includes 12 color themes.

| Theme          | Description                                                                             |
|----------------|-----------------------------------------------------------------------------------------|
| Auto (Cover)   | Extracts colors from the current album artwork and updates them when the track changes. |
| Rainbow RGB    | Cycles through the full color spectrum.                                                 |
| Crimson Fire   | Deep red and burning orange tones.                                                      |
| Cyber Neon     | Teal, hot pink, and electric purple.                                                    |
| Ocean Aurora   | Sky blue, aqua green, and deep blue.                                                    |
| Royal Violet   | Purple, magenta, and indigo.                                                            |
| Sunset Gold    | Amber, scarlet, and crimson.                                                            |
| Emerald Mint   | Mint green, seafoam, and sky blue.                                                      |
| Electric Blue  | Cobalt, royal blue, and indigo.                                                         |
| Cherry Blossom | Rose pink, light pink, and violet.                                                      |
| Solar Lime     | Electric green, teal, and gold.                                                         |
| Ice Mono       | Soft white and blue tones with a minimal appearance.                                    |

Use `C` and `Shift + C` to move between themes.

## Background Modes

| Mode  | Description                                                                                           |
|-------|-------------------------------------------------------------------------------------------------------|
| Black | A pure black background that provides strong contrast for visual effects.                             |
| Cover | Uses blurred album artwork as the background and automatically matches the glow palette to the cover. |
| White | A clean white background designed for a bright, minimal appearance and clear lyric presentation.      |

Press `B` to cycle through the background modes. Your selection is saved
automatically.

## Keyboard Shortcuts

| Shortcut          | Action                                                  |
|-------------------|---------------------------------------------------------|
| `B`               | Cycle through Black, Cover, and White background modes. |
| `C` / `Shift + C` | Select the next or previous color theme.                |
| `D` / `Shift + D` | Select the next or previous visual effect.              |
| `G` / `Shift + G` | Select the next or previous Luminary glow mode.         |
| `L`               | Enable or disable the Luminary glow border.             |
| `T` / `Shift + T` | Increase or decrease glow border thickness.             |
| `S` / `Shift + S` | Increase or decrease glow animation speed.              |
| `[`               | Move lyric timing earlier by 0.5 seconds.               |
| `]`               | Move lyric timing later by 0.5 seconds.                 |
| `F`               | Toggle fullscreen mode.                                 |
| `M`               | Minimize the application window.                        |
| `Q`               | Exit LyriGlow.                                          |

## Getting Started

### Option 1: Download the Executable

This is the recommended option for most users. Python is not required.

1.  Open the [Releases](../../releases) page.
2.  Download `LyriGlow.exe` from the latest release.
3.  Run the executable.
4.  Start playing music in Spotify, YouTube Music, VLC, or another
    SMTC-compatible media player.
5.  LyriGlow will detect the track and display its synchronized lyrics
    automatically.

### Option 2: Run from Source

To run LyriGlow from source, Python 3.10 or later is required.

``` bash
git clone https://github.com/YOUR_USERNAME/LyriGlow.git
cd LyriGlow
pip install -r requirements.txt
python lyriglow.py
```
## Troubleshooting

| Issue                                  | Suggested Solution                                                                                                      |
|----------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| Lyrics are not appearing               | Confirm that music is playing and that the media player supports Windows SMTC.                                          |
| Incorrect lyrics are displayed         | Use `[` or `]` to adjust lyric timing. The application also retries lyric retrieval automatically.                      |
| Bengali lyrics are unavailable         | LyriGlow uses an expanded search strategy for Bengali tracks. Spotify may provide better search results for some songs. |
| Lyrics become unsynchronized           | Make sure you are using the latest release, which includes playback-rate synchronization improvements.                  |
| Album-cover background looks incorrect | Press `B` to switch to Black or White mode, then return to Cover mode.                                                  |
| Application window is not visible      | Check whether the application is minimized. Press `M` to minimize or restore the window as applicable.                  |
| High CPU usage                         | Try a less resource-intensive effect, such as Minimal Zen or Subtitle Bar. Some Path effects require more processing.   |

## License

LyriGlow is distributed under the MIT License.

See the [LICENSE](LICENSE) file for details.

## Credits

LyriGlow uses the following open-source projects, services, and
resources:

- [LRCLIB](https://lrclib.net): Free synchronized lyrics API.
- [pywebview](https://pywebview.flowrl.com): Provides the transparent
  desktop overlay window.
- [winrt-python](https://github.com/pywinrt/python-wrappers): Provides
  Python bindings for Windows Runtime APIs.
- [Instrument Sans](https://fonts.google.com/specimen/Instrument+Sans):
  Primary display font.
- [Noto Sans
  Bengali](https://fonts.google.com/noto/specimen/Noto+Sans+Bengali):
  Bengali script rendering.
- [Nirmala
  UI](https://learn.microsoft.com/en-us/typography/font-list/nirmala-ui):
  Indic script fallback font.

<div align="center">

**LyriGlow**

A desktop lyrics experience built for music lovers.

If you find LyriGlow useful, consider giving the repository a star.

</div>

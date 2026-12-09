# SNAG

**[▶ Open the app](https://shoogaze.github.io/snag-fm/)**  ·  works in the browser, installs to the Home Screen

A single-file pocket internet radio for people who dig for music, drawn as a small hardware receiver: telescopic antenna, backlit LCD, preset keys and knurled thumbwheels. Hear something good, press **CATCH**, find it later.

## Features

- **Tune**: pull the antenna to power on, spin the TUNE wheel, or use previous / play / next and RANDOM
- **Volume**: a VOL thumbwheel on computers and Android; on iPhone and iPad the system only allows the side buttons, so the wheel is not fitted there
- **Presets**: ten number keys, hold one to store the current station
- **Bands**: BAND steps through six bands and favourites, the wheel then tunes inside that band; MENU opens the full station list, shown on a large backlit screen in the same colour as the radio
- **Now playing**: track or show title on the screen for the stations that publish it
- **Catch**: save what is playing, then open FINDS to search it on Bandcamp or Discogs, copy the whole list or delete entries
- **Favourites and sleep timer**: ★ FAV keeps a station, SLEEP stops after 15, 30 or 60 minutes
- **Backlight**: teal or amber, switched with LIGHT or by tapping the screen
- **Reconnects by itself**: a dropped stream or a change of network is retried before the radio reports no signal
- **Sound**: recorded clicks for keys, wheels, antenna and switch, a power-on thump, soft static between stations, a tone on a catch
- **Start-up**: the screen runs a short self-test; touch it to skip
- **How to**: a one-page card on the first visit, again with **?** in the menu
- **Easy on the battery**: the case is redrawn only while something moves, and the click engine sleeps when untouched
- **Local**: presets, favourites and finds stay in your browser, no account

37 stations · 6 bands · interface in EN / RU · portrait and landscape · lock screen controls where the browser supports them.

## Screenshots

<p align="center">
  <img src="screenshots/00-start.png" alt="Start-up" width="30%">
  <img src="screenshots/01-off.png" alt="Off" width="30%">
  <img src="screenshots/02-teal.png" alt="Teal" width="30%">
  <img src="screenshots/03-amber.png" alt="Amber" width="30%">
</p>
<p align="center"><sub>Start-up &nbsp;·&nbsp; Off &nbsp;·&nbsp; Teal &nbsp;·&nbsp; Amber</sub></p>

<p align="center">
  <img src="screenshots/04-catch.png" alt="Catch" width="30%">
  <img src="screenshots/05-stations.png" alt="Stations" width="30%">
  <img src="screenshots/06-finds.png" alt="Finds" width="30%">
</p>
<p align="center"><sub>Catch &nbsp;·&nbsp; Stations &nbsp;·&nbsp; Finds</sub></p>

<p align="center">
  <img src="screenshots/08-help.png" alt="How it works" width="30%">
</p>
<p align="center"><sub>How it works</sub></p>

### Landscape

<p align="center">
  <img src="screenshots/07-landscape.png" alt="Landscape" width="75%">
</p>

<sub>Track titles in the screenshots are sample data. The screenshots show the VOL wheel; on iPhone and iPad its place reads S-115.</sub>

## Stations

| Band | Stations |
|---|---|
| Freeform | WFMU, Give the Drummer, Sheena's Jungle Room, FIP, NTS 1, NTS 2, Noods, LYL Radio |
| Club | NTS 4 To The Floor, Rinse FM, Kool FM, Old Skool Rave Tapes, Kiosk Radio, Refuge Worldwide, Operator, Intergalactic FM |
| Experimental | Dub Ninja, dublab, Resonance FM, Cashmere Radio, NTS Slow Focus, The Tube, Memory Lane |
| Global & Jazz | Worldwide FM, NTS Expansions, Sweat, Island Time |
| Hip-Hop & Soul | 90s90s Hip-Hop, NTS Rap House, Low Key, FIP Hip-Hop, NTS Feelings |
| Guitar | Ignore Radio Shoegaze, KEXP, KALX, DKFM, WFMU Rock'n'Soul |

Track titles are available for FIP, FIP Hip-Hop, NTS 1, NTS 2 (show names) and KEXP. Streams and metadata belong to their stations and can change or go offline. The frequency on the screen is decorative.

## Run

Live build: https://shoogaze.github.io/snag-fm/

Open `index.html` in a browser. No build step. An internet connection is needed to listen. For GitHub Pages: Settings → Pages → deploy from branch `main`, root.

**Install on iPhone:** open the site in Safari → Share → Add to Home Screen. Keep `manifest.webmanifest` and both icon files next to `index.html`.

## License

[MIT](LICENSE) © 2026 Kirill Kinderhart

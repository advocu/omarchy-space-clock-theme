# Space Clock

A full dark Omarchy theme in pure black and silver, made to match the true black of the space wallpapers and the smoked-glass clock. Neutral charcoal steps give panels and menus a smoked-glass depth, text is crisp silver and white, and the accent is silver. No blue tint, no gold, no glow.

![Space Clock Omarchy theme preview](preview.png)

Omarchy builds every app's colours from one file, `colors.toml` (dark mode). That covers the bar, menu, notifications, lock screen, window borders, terminals, btop, Neovim, Helix, VS Code and more, so the same palette runs through all of them.

## Install

```bash
omarchy theme install https://github.com/advocu/omarchy-space-clock-theme
```

The theme installs as `space-clock` (the repo name without the `omarchy-` prefix and `-theme` suffix). Switch to it later with `omarchy theme set space-clock` or Super + Ctrl + T. Cycle the ten backgrounds with `omarchy theme bg next` or Super + Ctrl + W.

## Files

| File | What it is |
| --- | --- |
| `colors.toml` | the palette (`mode = "dark"`) |
| `backgrounds/` | 10 static wallpapers, each 3840x2160. `1-goods-south.jpg` to `5-goods-north.jpg` have the clock and date drawn in, plus a small caption in the bottom-left corner. `1-goods-south.jpg` is the default. `6-goods-south-plain.jpg` to `10-goods-north-plain.jpg` are the same 5 pictures with no clock, no date and no caption |
| `preview.png` | 1920x1080 screenshot of the theme in use |
| `CREDITS.md` | sources and licences for the wallpapers and font |
| `LICENSE` | MIT, for the theme files (see Licences below for the images) |

## Wallpapers

| # | Clock version (clock, day/date, caption) | Plain version (no clock, no text) | Picture |
| --- | --- | --- | --- |
| 1 | `backgrounds/1-goods-south.jpg` (default) | `backgrounds/6-goods-south-plain.jpg` | GOODS South field, Hubble |
| 2 | `backgrounds/2-abell-3128.jpg` | `backgrounds/7-abell-3128-plain.jpg` | Abell 3128, NASA Roman |
| 3 | `backgrounds/3-cross-section-cosmos.jpg` | `backgrounds/8-cross-section-cosmos-plain.jpg` | Hubble's cross-section of the cosmos |
| 4 | `backgrounds/4-sea-of-galaxies.jpg` | `backgrounds/9-sea-of-galaxies-plain.jpg` | A sea of galaxies, Hubble |
| 5 | `backgrounds/5-goods-north.jpg` | `backgrounds/10-goods-north-plain.jpg` | GOODS-North field, Webb |

`backgrounds/intros/1-goods-south.mp4` is a short intro that plays before the default still.

## About the wallpapers

All five pictures are real telescope observations, not artwork. Each comes as a clock version (`1` to `5`, with the clock, day/date and a small caption) and a plain version (`6` to `10`, the same picture with no clock or text). The descriptions below are taken from each official source page.

### 1 · 6 · GOODS South field (Hubble), the default

Files: `backgrounds/1-goods-south.jpg` (clock), `backgrounds/6-goods-south-plain.jpg` (plain).

This image was taken by the NASA/ESA Hubble Space Telescope and covers a portion of the southern field of GOODS, the Great Observatories Origins Deep Survey, in the constellation Fornax. GOODS is "a large galaxy census, a deep-sky study by several observatories to trace the formation and evolution of galaxies." Scientists used the galaxies visible in GOODS to recalculate the total number of galaxies in the observable Universe.

- Source page: https://esahubble.org/images/heic1620a/
- Credit: NASA, ESA/Hubble
- Licence: CC BY 4.0 (ESA/Hubble)

### 2 · 7 · Abell 3128 (NASA Roman)

Files: `backgrounds/2-abell-3128.jpg` (clock), `backgrounds/7-abell-3128-plain.jpg` (plain).

This deep-field image from NASA's Nancy Grace Roman Space Telescope (Wide Field Instrument) centres on Abell 3128, a galaxy cluster with a few hundred members located about 800 million light-years away, in the constellation Horologium. A handful of foreground stars in our own galaxy, visible by their pointy diffraction spikes, sit in front of hundreds of thousands of galaxies strewn throughout the background, some of them interacting with each other. The image captures a small section of the cosmic web, which Roman will image over a much larger area in its upcoming High-Latitude Wide-Area Survey to probe dark matter and dark energy.

- Source page: https://science.nasa.gov/asset/roman/abell-3128/
- Credit: Image: NASA, Caltech/IPAC, STScI; Image Processing: Robert Hurt (Caltech/IPAC), Alyssa Pagan (STScI), Joseph DePasquale (STScI), Dario Fadda (STScI), Vihang Mehta (Caltech/IPAC), Maxime Rizzo (NASA-GSFC)
- Licence: NASA media usage guidelines

### 3 · 8 · Hubble's cross-section of the cosmos

Files: `backgrounds/3-cross-section-cosmos.jpg` (clock), `backgrounds/8-cross-section-cosmos-plain.jpg` (plain).

An image of a galaxy cluster taken by the NASA/ESA Hubble Space Telescope that gives "a remarkable cross-section of the Universe, showing objects at different distances and stages in cosmic history", from cosmic near neighbours to objects seen in the early years of the Universe. The 14-hour exposure shows objects around a billion times fainter than can be seen with the naked eye, and lets us see more than halfway to the edge of the observable Universe. Most of the galaxies are members of a huge cluster called CLASS B1608+656, about five billion light-years away, in Draco. The field also holds a quasar, QSO-160913+653228, so distant that its light has taken nine billion years to reach us.

- Source page: https://esahubble.org/images/heic1408a/
- Credit: NASA , ESA
- Licence: CC BY 4.0 (ESA/Hubble)

### 4 · 9 · A sea of galaxies (Hubble)

Files: `backgrounds/4-sea-of-galaxies.jpg` (clock), `backgrounds/9-sea-of-galaxies-plain.jpg` (plain).

While one Hubble instrument observed the galaxies NGC 4302 and NGC 4298 for the telescope's 27th anniversary, another instrument observed a nearby patch of sky. Such parallel field observations make better use of the telescope's time. This parallel field, in Coma Berenices, is "awash largely with spiral galaxies like our Milky Way". Most of the prominent galaxies look different only because they are tilted at various angles to Earth, from edge-on to face-on, and a few are interacting or merging. The objects with diffraction spikes are foreground stars in our own galaxy.

- Source page: https://esahubble.org/images/heic1709b/
- Credit: NASA, ESA, and M. Mutchler (STScI)
- Licence: CC BY 4.0 (ESA/Hubble)

### 5 · 10 · GOODS-North field (Webb)

Files: `backgrounds/5-goods-north.jpg` (clock), `backgrounds/10-goods-north-plain.jpg` (plain).

This image from the NIRCam (Near-Infrared Camera) of the NASA/ESA/CSA James Webb Space Telescope shows a portion of the GOODS-North field of galaxies, in the constellation Ursa Major. It holds thousands of galaxies of various shapes and colours on the black background of space: some are spirals, face-on or edge-on, others are blobby ellipticals, and many are too small to show any structure. One prominent foreground star at top centre shows Webb's signature eight-point diffraction spikes.

- Source page: https://esawebb.org/images/weic2406d/
- Credit: NASA, ESA, CSA, B. Robertson (UC Santa Cruz), B. Johnson (CfA), S. Tacchella (Cambridge), M. Rieke (University of Arizona), D. Eisenstein (CfA)
- Licence: CC BY 4.0 (ESA/Webb)

## Palette

| Role | Colour | Used for |
| --- | --- | --- |
| background | `#000000` | pure black, window and bar background |
| darker_background | `#000000` | deepest shade, also pure black |
| dark_background | `#08080a` | neutral near-black panels, editor tabs |
| lighter_background | `#101013` | raised smoked-glass panels, title bars |
| selection | `#2c2c30` | neutral graphite, selected text and menu rows |
| foreground | `#e4e4e4` | silver, main text |
| light_foreground | `#c0c0c0` | mid silver, secondary text |
| bright_foreground | `#ffffff` | white, cursor and highlights |
| dark_foreground | `#6a6a6a` | dim details, disabled text |
| muted | `#8a8a8a` | comments, line numbers, bright black |
| accent | `#d9d9d9` | silver, active borders, selected menu text, highlights |
| red | `#cf9595` | muted dusty rose |
| orange | `#cbaa95` | muted clay |
| yellow | `#d3c49e` | pale sand |
| green | `#a9c2a4` | muted sage |
| cyan | `#9fbfbd` | muted silver-teal |
| blue | `#a3b3cc` | muted steel blue |
| magenta | `#b8a8c6` | muted lilac-grey |
| brown | `#a08a7c` | muted taupe |

The ANSI colours are kept soft and slightly grey so they stay readable on pure black without breaking the black-and-silver look. The bright ANSI variants are lighter versions of the same tones.

## Optional: live wallpaper

The static wallpapers already have the clock drawn in. A separate Omarchy shell plugin, `suyash.space-clock`, can show the same clock running on real time on top of the matching picture. It is not installed with the theme and has to be installed on purpose. It only runs while the `space-clock` theme is active.

Download `space-clock-live.tar.gz` and `INSTALL.md` from the [latest GitHub Release](https://github.com/advocu/omarchy-space-clock-theme/releases/latest). `INSTALL.md` has the install and remove steps.

If you pick one of the plain backgrounds (`6-goods-south-plain.jpg` to `10-goods-north-plain.jpg`), the live clock hides itself automatically and uses about 0% CPU, so you see only the plain picture. On the clock backgrounds, the verified idle load is 0.30–0.80% CPU and 0.27% Intel GPU.

## Optional: sounds

An optional, quiet observatory sound pack is included in `extras/sounds/`. Sounds are off by default, never play unless you install the sample hook and turn them on, and can be muted easily. A marketplace install does not check out scripts.

## Image credits

All five wallpapers are real telescope observations. The plain versions (6 to 10) are the same five pictures, so the same credits apply. Please keep these credit lines.

| Wallpaper | Credit |
| --- | --- |
| 1 · GOODS South field (Hubble, default) | NASA, ESA/Hubble |
| 2 · Abell 3128 (NASA Roman) | Image: NASA, Caltech/IPAC, STScI; Image Processing: Robert Hurt (Caltech/IPAC), Alyssa Pagan (STScI), Joseph DePasquale (STScI), Dario Fadda (STScI), Vihang Mehta (Caltech/IPAC), Maxime Rizzo (NASA-GSFC) |
| 3 · Hubble's cross-section of the cosmos | NASA , ESA |
| 4 · A sea of galaxies (Hubble) | NASA, ESA, and M. Mutchler (STScI) |
| 5 · GOODS-North field (Webb) | NASA, ESA, CSA, B. Robertson (UC Santa Cruz), B. Johnson (CfA), S. Tacchella (Cambridge), M. Rieke (University of Arizona), D. Eisenstein (CfA) |

The Hubble and Webb images are CC BY 4.0 (ESA/Hubble, ESA/Webb). NASA Roman image: NASA media usage guidelines. Day + date font: Jost Italic, SIL Open Font License 1.1. Full details in the theme's CREDITS.md.

## Licences

The theme files (`colors.toml`, docs) are under the MIT License, see `LICENSE`. The NASA/ESA/CSA wallpapers are not relicensed by the MIT License: the Hubble and Webb images stay under CC BY 4.0 and the NASA Roman image stays under NASA's media usage guidelines, with the credits above.

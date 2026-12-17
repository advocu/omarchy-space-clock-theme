# Credits: space-clock theme and live wallpaper

Shipped media assets (5 NASA/ESA deep-space wallpapers in clock and plain versions, the Jost Italic font, the 4K intro video, and optional off-by-default CC0 sounds) are listed in full below with their source URLs, authors, licences, and dates. The clock dial, hands, and procedural shaders (`live/scene/shaders/`, QML Canvas and Shapes) are drawn in code written for this project; clock numerals use the system sans-serif font.

| What | Source | Author | Licence | Date |
| --- | --- | --- | --- | --- |
| Fullscreen-window check in `live/SpaceClockLayer.qml` (`fullscreenOn`), adapted | https://github.com/omacom/omarchy/blob/quattro/shell/plugins/notifications/Service.qml | Omarchy contributors (omacom) | MIT | 2026-12-16 |
| `hash12` / `hash22` noise functions in the shaders, re-typed from memory of the well-known "Hash without Sine" pattern | https://www.shadertoy.com/view/4djSRW | David Hoskins | MIT | 2026-12-16 |
| Numerals: Inter font, used by family name only if installed on the system, not bundled (falls back to the system sans-serif) | https://github.com/rsms/inter | Rasmus Andersson | SIL Open Font License 1.1 | 2026-12-16 |
| Frosted dial uses Qt Quick's built-in MultiEffect (Qt 6) | https://doc.qt.io/qt-6/qml-qtquick-effects-multieffect.html | The Qt Company | LGPL-3.0 (Qt runtime, not shipped) | 2026-12-16 |

## Fonts bundled in the plugin (added 16 Dec 2026, revision 5; replaced in revisions 6 and 7)

| What | Source | Author | Licence | Date |
| --- | --- | --- | --- | --- |
| Jost Italic (live/scene/fonts/Jost-Italic.ttf); day + date text since revision 7. Licence text shipped as OFL.txt. | https://github.com/indestructible-type/Jost (https://fonts.google.com/specimen/Jost; from the box system copy of Google Fonts) | The Jost Project Authors (indestructible type*) | SIL Open Font License 1.1 | 2026-12-17 |
| Day + date text halo uses Qt Quick's built-in MultiEffect (Qt 6) | https://doc.qt.io/qt-6/qml-qtquick-effects-multieffect.html | The Qt Company | LGPL-3.0 (Qt runtime, not shipped) | 2026-12-16 |

Font trials not shipped (kept in `assets/font-trials/`): Outfit Bold, Josefin Sans Bold, Montserrat Bold (shipped in rev 5, replaced in rev 6), Cormorant Garamond SemiBold Italic (shipped in rev 6, replaced in rev 7), Playfair Display Medium Italic, Bodoni Moda Medium Italic, Fraunces Medium Italic, Josefin Sans Medium Italic, Inter Tight Medium Italic. All SIL OFL 1.1.

## NASA Nancy Grace Roman Space Telescope images (added 16 Dec 2026, updated revision 5)

All are **real observations** by Roman, released 7 Dec 2026 as part of Roman's first images. None are simulations or artist's concepts.
Licence check: NASA's Images and Media Usage Guidelines (https://www.nasa.gov/nasa-brand-center/images-and-media/, read 16 Dec 2026) say NASA content is "generally … not subject to copyright in the United States" and may be used for educational or informational purposes; NASA should be acknowledged as the source, and use must not imply NASA endorsement. Credit lines below are copied exactly from each image page. No NASA logo is used.
Edits made for the wallpaper: cropped to 16:9, converted to sRGB where the file had a colour profile.

### Shipped in the plugin: Abell 3128

| File | Source page | Download used | Credit line (as on page) | Licence | Real/sim | Accessed |
| --- | --- | --- | --- | --- | --- | --- |
| Abell 3128: `live/scene/images/wall-2-abell-3128.jpg` (3840x2160, shipped; #2 since rev 13) and still `backgrounds/2-abell-3128.jpg` (3840x2160, with the clock); full res `assets/wallpapers/abell-3128-full.jpg` (28634x13289, not shipped) | https://science.nasa.gov/asset/roman/abell-3128/ | Full Res (For Print), cropped to the sky area | Image: NASA, Caltech/IPAC, STScI; Image Processing: Robert Hurt (Caltech/IPAC), Alyssa Pagan (STScI), Joseph DePasquale (STScI), Dario Fadda (STScI), Vihang Mehta (Caltech/IPAC), Maxime Rizzo (NASA-GSFC) | NASA media usage guidelines (not subject to US copyright; credit NASA) | Real | 2026-12-16 |

### Set aside, NOT shipped (moved to `assets/set-aside/` in revision 5, kept on the box)

| File | Source page | Credit line (as on page) | Licence | Real/sim | Accessed |
| --- | --- | --- | --- | --- | --- |
| Large Magellanic Cloud core: `lmc-core-full.jpg`, `wall-2-lmc-core.jpg` | https://science.nasa.gov/asset/roman/large-magellanic-cloud/ | Image: NASA, STScI, Caltech/IPAC; Image Processing: Alyssa Pagan (STScI), Joseph DePasquale (STScI), Robert Hurt (Caltech/IPAC), Dario Fadda (STScI), Maxime Rizzo (NASA-GSFC), Rachel Akeson (Caltech/IPAC), Andrea Bellini (STScI) | NASA media usage guidelines | Real | 2026-12-16 |
| Fornax A: `fornax-a-full.jpg`, `wall-3-fornax-a.jpg` | https://science.nasa.gov/asset/roman/fornax-a/ | Image: NASA, STScI, Caltech/IPAC; Image Processing: Alyssa Pagan (STScI), Joseph DePasquale (STScI), Robert Hurt (Caltech/IPAC), Dario Fadda (STScI), Maxime Rizzo (NASA-GSFC) | NASA media usage guidelines | Real | 2026-12-16 |
| Carina Nebula Complex: `carina-nebula-full.jpg`, `wall-4-carina-nebula.jpg` | https://science.nasa.gov/asset/roman/carina-nebula-complex/ | Image: NASA, STScI, Caltech/IPAC; Image Processing: Joseph DePasquale (STScI), Alyssa Pagan (STScI), Robert Hurt (Caltech/IPAC), Dario Fadda (STScI), Maxime Rizzo (NASA-GSFC) | NASA media usage guidelines | Real | 2026-12-16 |

### Other candidates, NOT shipped (kept in `assets/candidates/`)

| File | Source page | Credit line | Licence | Real/sim | Notes | Accessed |
| --- | --- | --- | --- | --- | --- | --- |
| `galactic-center.jpg` (3617x4000) | https://science.nasa.gov/asset/roman/galactic-center/ | Image: NASA, STScI, Caltech/IPAC; Image Processing: Alyssa Pagan (STScI), Joseph DePasquale (STScI), Robert Hurt (Caltech/IPAC), Dario Fadda (STScI), Maxime Rizzo (NASA-GSFC) | NASA media usage guidelines | Real | Portrait shape, bright dusty field | 2026-12-16 |
| `orion-nebula.jpg` (6695x7000) | https://science.nasa.gov/asset/roman/orion-nebula/ | Image: NASA, STScI, Caltech/IPAC; Image Processing: Joseph DePasquale (STScI), Robert Hurt (Caltech/IPAC), Alyssa Pagan (STScI), Dario Fadda (STScI), Maxime Rizzo (NASA-GSFC) | NASA media usage guidelines | Real | Portrait shape, medium bright | 2026-12-16 |
| `beta-carinae-coronagraph.jpg` (2512x1413 thumbnail) | https://science.nasa.gov/asset/roman/roman-cancels-out-beta-carinaes-light/ | NASA, Caltech/IPAC, STScI; Image Processing: Garreth Ruane (JPL), Joon Seo (JPL) | NASA media usage guidelines | Real (coronagraph instrument demo) | Dark, but a small pixelated detector view of one star; too low-res and plain for a wallpaper | 2026-12-16 |

## Revision 8 wallpapers, SHIPPED since revision 9 (accessed 17 Dec 2026)

Status: **Shipped (revision 9, 17 Dec 2026)**, together with Abell 3128. Suyash approved them in revision 9 ("rest wallpapers are great").
All four are listed by ESA as "Type: Observation" (real telescope images, not artist's concepts or simulations).
Licence: ESA/Hubble and ESA/Webb images are released under the Creative Commons Attribution 4.0 International licence (esahubble.org/copyright and esawebb.org/copyright, read 17 Dec 2026). The full credit line must be shown, readable and unaltered. Credit lines below are copied exactly from each image page.
Edits: centre-cropped to 16:9, TIFF converted to JPEG (quality 90), downscaled to 3840x2160 (except GOODS-North, see below).
Revision 9 (17 Dec 2026): Suyash asked for every wallpaper at 4K. GOODS-South, Cross-section of the cosmos and Sea of galaxies were already 3840x2160 and were left unchanged. GOODS-North's 16:9 crop (3486x1961) was upscaled to 3840x2160 with Lanczos resampling plus a light unsharp mask (local Pillow, no network service), saved as `assets/wallpapers/4k/goods-north-webb-4k.jpg`. Abell 3128 was already 3840x2160. Each shipped picture also has a matching 3840x2160 still with the clock in `backgrounds/`.
Brightness = mean of the greyscale 16:9 crop, 0–255. Reference: shipped Abell 3128 4k = 17.5 (the 13.2 figure is from the small Roman preview).

| Shipped file | Title | Telescope | Source page | Files | Credit line (exact) | Licence | Real/sim | Mean brightness | Accessed |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| dark-2, now #1 (`live/scene/images/wall-1-goods-south.jpg`, still `backgrounds/1-goods-south.jpg`, default since rev 13) | GOODS South field (heic1620a, released 13 Oct 2016) | Hubble | https://esahubble.org/images/heic1620a/ | Original `assets/wallpapers/goods-south-hubble-full.tif` (31813x19425); `assets/wallpapers/4k/goods-south-hubble-4k.jpg` | NASA, ESA/Hubble | CC BY 4.0 | Real observation | 11.5 | 2026-12-17 |
| dark-3 (`live/scene/images/wall-3-cross-section-cosmos.jpg`, still `backgrounds/3-cross-section-cosmos.jpg`) | Hubble's cross-section of the cosmos (heic1408a, released 17 Apr 2014) | Hubble | https://esahubble.org/images/heic1408a/ | Original `assets/wallpapers/cross-section-cosmos-hubble-full.tif` (3910x3912, nearly square); `assets/wallpapers/4k/cross-section-cosmos-hubble-4k.jpg` (crop was 3910 wide) | NASA , ESA | CC BY 4.0 | Real observation | 10.0 | 2026-12-17 |
| dark-4 (`live/scene/images/wall-4-sea-of-galaxies.jpg`, still `backgrounds/4-sea-of-galaxies.jpg`) | A sea of galaxies (heic1709b, released 20 Apr 2017) | Hubble | https://esahubble.org/images/heic1709b/ | Original `assets/wallpapers/sea-of-galaxies-hubble-full.tif` (4012x4023, nearly square); `assets/wallpapers/4k/sea-of-galaxies-hubble-4k.jpg` (crop was 4012 wide) | NASA, ESA, and M. Mutchler (STScI) | CC BY 4.0 | Real observation | 12.0 | 2026-12-17 |
| dark-5 (`live/scene/images/wall-5-goods-north.jpg`, still `backgrounds/5-goods-north.jpg`) | GOODS-North field (clean) (weic2406d, released 4 Mar 2024) | Webb (NIRCam, JADES) | https://esawebb.org/images/weic2406d/ | Original `assets/wallpapers/goods-north-webb-full.tif` (4049x1961); native 16:9 crop `assets/wallpapers/4k/goods-north-webb-3486x1961.jpg` (3486x1961); shipped as `assets/wallpapers/4k/goods-north-webb-4k.jpg`, upscaled to 3840x2160 (Lanczos + light unsharp mask, revision 9) | NASA, ESA, CSA, B. Robertson (UC Santa Cruz), B. Johnson (CfA), S. Tacchella (Cambridge), M. Rieke (University of Arizona), D. Eisenstein (CfA) | CC BY 4.0 | Real observation | 15.5 | 2026-12-17 |

Runners-up (not saved as wallpaper files): COSMOS Field (NIRCam clean image), Webb, https://esawebb.org/images/weic2603c/, credit "NASA, ESA, CSA, STScI, R. Naidu (MIT), Image Processing: J. DePasquale (STScI)", mean 16.3 (just over the ~16 limit), 24568x10240, CC BY 4.0.
Rejected: Hubble Ultra Deep Field heic0611b (mean 22), eXtreme Deep Field heic1214a (mean ~20, 2382 px wide), Webb's First Deep Field weic2209a (mean 35), COSMOS UltraVISTA heic1313b (ground-based ESO image), several small dark fields under 2900 px wide, and images with labels/insets.
Renders for review: `renders/dark-2-goods-south.png`, `renders/dark-3-cross-section-cosmos.png`, `renders/dark-4-sea-of-galaxies.png`, `renders/dark-5-goods-north.png`, `renders/dark-sheet.png` (Abell 3128 + the 4).

## Intros and sounds (Drift, 17 Dec 2026)

| File | Source / author | Licence | Date |
| --- | --- | --- | --- |
| `backgrounds/intros/1-goods-south.mp4` | self-made by Drift from the locked still `backgrounds/1-goods-south.jpg` (subtle zoom-settle, 6 s, silent) | same as the source still (see entries above) | 2026-12-17 |
| `extras/sounds/theme-set.wav` | self-made, numpy synthesis (soft chime) | original work, CC0 | 2026-12-17 |
| `extras/sounds/glass-ping.wav` | self-made, numpy synthesis (soft bell ping) | original work, CC0 | 2026-12-17 |
| `extras/sounds/soft-tick.wav` | self-made, numpy synthesis (soft tick) | original work, CC0 | 2026-12-17 |

## Revision 13 (17 Dec 2026): renumbering, captions, breathing, neutral clock

No new media. Suyash picked Hubble GOODS-South as the new default (#1) wallpaper, so the files were renamed (same pictures, same credits as above):

| New name | Old name | Picture | Bottom-left caption |
| --- | --- | --- | --- |
| `backgrounds/1-goods-south.jpg`, `live/scene/images/wall-1-goods-south.jpg` (default) | `2-goods-south.jpg`, `wall-2-goods-south.jpg` | GOODS South field, Hubble | Hubble · GOODS-South Deep Field |
| `backgrounds/2-abell-3128.jpg`, `live/scene/images/wall-2-abell-3128.jpg` | `1-abell-3128.jpg`, `wall-1-abell-3128.jpg` | Abell 3128, NASA Roman | NASA Roman · Abell 3128 Galaxy Cluster |
| `backgrounds/3-cross-section-cosmos.jpg`, `live/scene/images/wall-3-cross-section-cosmos.jpg` | unchanged | Hubble's cross-section of the cosmos | Hubble · Cross-Section of the Cosmos |
| `backgrounds/4-sea-of-galaxies.jpg`, `live/scene/images/wall-4-sea-of-galaxies.jpg` | unchanged | A sea of galaxies, Hubble | Hubble · A Sea of Galaxies |
| `backgrounds/5-goods-north.jpg`, `live/scene/images/wall-5-goods-north.jpg` | unchanged | GOODS-North field, Webb | JWST · GOODS-North Deep Field |

The captions are drawn with the bundled Jost Italic font (SIL OFL 1.1). The #1 intro is now `backgrounds/intros/1-goods-south.mp4` (GOODS-South, made by Drift); it replaces the old Abell 3128 intro.

## Revision 5 plain wallpapers (Palette, 17 Dec 2026)

No new media. Suyash asked for plain versions of the same 5 deep-space wallpapers, without the clock, the day/date or the bottom-left caption. Each plain file is a re-encode of the matching clean picture already shipped in the live plugin, `live/scene/images/wall-{1..5}-*.jpg` (3840x2160, sources and credits as listed above). They were saved as progressive JPEG, quality 86, optimised, 4:2:0 chroma. No crop, resize or other edit.

| Plain file | Source file | Clock still of the same picture | Picture | Credit line (exact) | Licence | Date | Source page |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `backgrounds/6-goods-south-plain.jpg` | `live/scene/images/wall-1-goods-south.jpg` | `backgrounds/1-goods-south.jpg` | GOODS South field, Hubble | NASA, ESA/Hubble | CC BY 4.0 | 2026-12-17 | https://esahubble.org/images/heic1620a/ |
| `backgrounds/7-abell-3128-plain.jpg` | `live/scene/images/wall-2-abell-3128.jpg` | `backgrounds/2-abell-3128.jpg` | Abell 3128, NASA Roman | Image: NASA, Caltech/IPAC, STScI; Image Processing: Robert Hurt (Caltech/IPAC), Alyssa Pagan (STScI), Joseph DePasquale (STScI), Dario Fadda (STScI), Vihang Mehta (Caltech/IPAC), Maxime Rizzo (NASA-GSFC) | NASA media usage guidelines | 2026-12-17 | https://science.nasa.gov/asset/roman/abell-3128/ |
| `backgrounds/8-cross-section-cosmos-plain.jpg` | `live/scene/images/wall-3-cross-section-cosmos.jpg` | `backgrounds/3-cross-section-cosmos.jpg` | Hubble's cross-section of the cosmos | NASA , ESA | CC BY 4.0 | 2026-12-17 | https://esahubble.org/images/heic1408a/ |
| `backgrounds/9-sea-of-galaxies-plain.jpg` | `live/scene/images/wall-4-sea-of-galaxies.jpg` | `backgrounds/4-sea-of-galaxies.jpg` | A sea of galaxies, Hubble | NASA, ESA, and M. Mutchler (STScI) | CC BY 4.0 | 2026-12-17 | https://esahubble.org/images/heic1709b/ |
| `backgrounds/10-goods-north-plain.jpg` | `live/scene/images/wall-5-goods-north.jpg` | `backgrounds/5-goods-north.jpg` | GOODS-North field, Webb | NASA, ESA, CSA, B. Robertson (UC Santa Cruz), B. Johnson (CfA), S. Tacchella (Cambridge), M. Rieke (University of Arizona), D. Eisenstein (CfA) | CC BY 4.0 | 2026-12-17 | https://esawebb.org/images/weic2406d/ |

## What the five pictures show (added 17 Dec 2026, verified from the source pages)

Summaries below use only what each official source page says (read 17 Dec 2026). Credit lines are unchanged from the tables above.

| Picture | Files | Source page | What it shows and represents | Credit line (exact) | Licence | Date |
| --- | --- | --- | --- | --- | --- | --- |
| GOODS South field | `backgrounds/1-goods-south.jpg`, `backgrounds/6-goods-south-plain.jpg` | https://esahubble.org/images/heic1620a/ | NASA/ESA Hubble Space Telescope (ACS), portion of the southern GOODS field in Fornax. GOODS (Great Observatories Origins Deep Survey) is a deep-sky galaxy census tracing how galaxies form and evolve; its galaxies were used to recalculate the total number of galaxies in the observable Universe. | NASA, ESA/Hubble | CC BY 4.0 | 2026-12-17 |
| Abell 3128 | `backgrounds/2-abell-3128.jpg`, `backgrounds/7-abell-3128-plain.jpg` | https://science.nasa.gov/asset/roman/abell-3128/ | NASA Nancy Grace Roman Space Telescope (Wide Field Instrument) deep field centred on Abell 3128, a galaxy cluster with a few hundred members about 800 million light-years away, in Horologium. Foreground stars show diffraction spikes; hundreds of thousands of background galaxies fill the field, some interacting. It captures a small section of the cosmic web, which Roman will map more widely to probe dark matter and dark energy. | Image: NASA, Caltech/IPAC, STScI; Image Processing: Robert Hurt (Caltech/IPAC), Alyssa Pagan (STScI), Joseph DePasquale (STScI), Dario Fadda (STScI), Vihang Mehta (Caltech/IPAC), Maxime Rizzo (NASA-GSFC) | NASA media usage guidelines | 2026-12-17 |
| Hubble's cross-section of the cosmos | `backgrounds/3-cross-section-cosmos.jpg`, `backgrounds/8-cross-section-cosmos-plain.jpg` | https://esahubble.org/images/heic1408a/ | NASA/ESA Hubble Space Telescope, 14-hour exposure of galaxy cluster CLASS B1608+656 (about five billion light-years away, Draco). A cross-section of the Universe showing objects at different distances and stages in cosmic history, from near neighbours to the early Universe, including a quasar whose light took nine billion years to reach us. | NASA , ESA | CC BY 4.0 | 2026-12-17 |
| A sea of galaxies | `backgrounds/4-sea-of-galaxies.jpg`, `backgrounds/9-sea-of-galaxies-plain.jpg` | https://esahubble.org/images/heic1709b/ | NASA/ESA Hubble Space Telescope parallel-field observation near NGC 4302 and NGC 4298 (Coma Berenices), made during Hubble's 27th anniversary observations. Mostly spiral galaxies like the Milky Way, seen from edge-on to face-on; a few are interacting or merging; spiked objects are foreground stars in our galaxy. | NASA, ESA, and M. Mutchler (STScI) | CC BY 4.0 | 2026-12-17 |
| GOODS-North field (clean) | `backgrounds/5-goods-north.jpg`, `backgrounds/10-goods-north-plain.jpg` | https://esawebb.org/images/weic2406d/ | NASA/ESA/CSA James Webb Space Telescope, NIRCam (Near-Infrared Camera), portion of the GOODS-North field in Ursa Major: thousands of galaxies of various shapes and colours, with one prominent foreground star showing Webb's eight-point diffraction spikes. | NASA, ESA, CSA, B. Robertson (UC Santa Cruz), B. Johnson (CfA), S. Tacchella (Cambridge), M. Rieke (University of Arizona), D. Eisenstein (CfA) | CC BY 4.0 | 2026-12-17 |

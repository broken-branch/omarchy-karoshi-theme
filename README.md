# Karoshi

**This theme has three moving backgrounds.** Rain runs down a window over night traffic, rain falls on a fog-bound port, and a robot works at its stall, each in a short loop. They stop on battery or when you turn animations off.

![Karoshi's backgrounds in motion](motion.gif)

The full videos: [Rainy Glass City](backgrounds/loops/1-rainy-glass-city.mp4) · [Dystopian City Port](backgrounds/loops/2-dystopian-city-port.mp4) · [Robot Repair Stall](backgrounds/loops/3-robot-repair-stall.mp4)

An Omarchy theme of the city after hours: wet concrete under teal fog, cold
monitor white for text, sodium-lamp amber for the accent, and neon red and
hologram cyan where something wants attention. It comes with three animated
backgrounds.

![Karoshi](preview.png)

Made for Omarchy 4.6.1.

## Install

```bash
omarchy theme install https://github.com/broken-branch/omarchy-karoshi-theme
```

That installs Karoshi and switches to it. Pick the theme again, or
`omarchy theme bg next`, to move to its next background.

## Remove

```bash
omarchy theme remove karoshi
```

## What is in it

| File | What it is |
|---|---|
| `colors.toml` | The palette every app's colors are generated from |
| `backgrounds/` | Three backgrounds: a still of each, and in `loops/` the video Omarchy plays over it |
| `motion.gif` | The moving picture at the top, a few seconds of each loop |
| `preview.png` | The desktop picture above |

## The backgrounds

**Rainy Glass City**

![Rainy Glass City](backgrounds/1-rainy-glass-city.jpg)

**Dystopian City Port**

![Dystopian City Port](backgrounds/2-dystopian-city-port.jpg)

**Robot Repair Stall**

![Robot Repair Stall](backgrounds/3-robot-repair-stall.jpg)

The palette was sampled from the three backgrounds. Each video has been cut
to a length that joins end to start and re-encoded so that it loops; the
stills are the first frame of each loop.

| Background | Where it is from | Terms |
|---|---|---|
| Rainy Glass City | [City at night through rainy glass](https://pixabay.com/videos/city-night-rain-window-glass-16224/) by Gam-Ol on Pixabay, published 18 May 2018 | Pixabay's terms put content published before 9 January 2019 under CC0 |
| Dystopian City Port | [Dystopian City Port](https://motionbgs.com/dystopian-city-port), a live wallpaper from motionbgs.com | The site offers it for download and states no license for passing it on |
| Robot Repair Stall | [Robot at a futuristic market](https://pixabay.com/videos/robot-android-futuristic-market-118091/) by didzisrubenis on Pixabay | [Pixabay Content License](https://pixabay.com/service/license-summary/) |

The page for Dystopian City Port names no maker. motionbgs.com offers its wallpapers
for download and states no license for passing them on. The background is
included here with credit to its source. It remains the work of its artist
and is not covered by this repository's license. If you made it and want it
credited differently or taken out, open an issue.

The other two are included with credit to their makers, under the terms
above. They remain their makers' work and are not covered by this
repository's license either.

## License

The palette (`colors.toml`) is MIT: see [LICENSE](LICENSE). The
backgrounds are not covered by that license; see above.

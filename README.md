# Gradient Map — recolour any poster to match your space

Got a poster you love that clashes with everything else on the wall? Drop it in, pick a palette, export it, print it. Done.

**[▶ Open the app](https://sarimichailides.github.io/Gradient_Map/)** — free, nothing to install, works in your browser.

![App icon](icons/icon-192.png)

## Why I made this

I had a poster on my wall that didn't fit with the rest of the room. Opening Photoshop just to recolour one image felt like overkill, so I built a small tool that does one thing well: it takes any image and repaints it in the colours **you** choose, keeping all the shapes and detail.

If you do graphic design, make prints, or just want your walls to match, this is for you.

## How it works

1. **Upload** your poster — click *Upload image*, drag it in, or paste it.
2. **Pick colours** — start from one of 24 presets, or set your own. Click the colour bar to add a colour, drag to move it, pick any shade.
3. **Fine-tune** — the sliders sit right next to the image, so you see every change live.
4. **Export** — PNG or JPEG at the **full original resolution**, ready to print.

Tip: grab the hex codes from the other posters in your room (or your paint swatches) and use them as your stops. Everything will tie together instantly.

## What you can do

- **Three looks**
  - *Threshold* — bold, flat colour bands (screen-print / poster style)
  - *Smooth* — soft blends between your colours (duotone / tritone)
  - *Posterize* — 2–16 even steps
- **24 ready palettes** — Riso, Sunset, Blueprint, Cyanotype, Gameboy, Pop art, Desert, Pastel and more
- **Reverse, Random, Undo** — try ideas fast (Ctrl/Cmd+Z works too)
- **Brightness, contrast and gamma** — decide which parts of the image land on which colour
- **Dither** — a retro, printed-dot texture
- **Strength** — blend the new colours with the original
- **Hold to compare** — flick back to the original anytime
- **Histogram** — shows where the image's tones sit, so you know where to place your colours
- **Private** — your images never leave your computer
- **Installable** — add it to your phone's home screen or your computer's dock, and it works offline

## Run it yourself

No build step, no dependencies. Download the repo and open `index.html`, or serve it:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

(Installing as an app and offline use need it served over http(s).)

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `manifest.webmanifest` | Lets it be installed as an app |
| `sw.js` | Makes it work offline |
| `icons/` | App icons |

## License

MIT — use it, change it, share it.

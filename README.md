<h3> Direct link: https://colourpickpsb.oneapp.dev/#c-735dfc</h3>
<H1>🎨 Colour Pick: Color Studio</H1>

A color picker and palette studio in a single HTML file. It runs entirely in the browser, with no backend, build step or installation.

## Features

**Picker**
- Accepts HEX, RGB, HSL, HSV, CMYK, OKLCH and CSS color names, with clear error messages
- Gradient square with hue and opacity sliders
- Large live preview, closest color name and one-click copy
- "Code to color": paste several codes or a block of CSS

**Tools**
- Palette generator (complementary, analogous, triadic, tetradic, monochrome) with color locking
- Shades and tints from 50 to 950
- WCAG AA/AAA contrast checker with a readable alternative
- Color blindness simulator
- Linear, radial and conic gradient maker with CSS output
- Image upload: extract a palette or pick any pixel
- Color mixer with Delta E 2000 comparison
- Screen eyedropper (supported browsers only)
- Interface preview with buttons, cards and a hero section

**Save and share**
- Favorites and history saved in your browser
- Shareable color links
- Export as CSS variables, Tailwind config, JSON, HTML or PNG

**Design**
- Light and dark mode, responsive layout
- Animated "PSB" intro

## Getting started

```bash
git clone https://github.com/parthasarathibhowmik2003-bit/colour-pick.git
cd colour-pick
```

Then open `index.html` in your browser.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Space` | New random palette |
| `C` | Copy HEX |
| Arrow keys | Move in the color square or uploaded image |
| `Shift` + arrows | Move faster |

## Deploy with GitHub Pages

1. Make sure `index.html` is in the root of the `main` branch.
2. Open **Settings → Pages**.
3. Choose **Deploy from a branch**, then `main` and `/ (root)`.
4. After a minute or two, the site should be at `https://parthasarathibhowmik2003-bit.github.io/colour-pick/`.

## Notes

- CMYK values are approximate because no print profile is applied.
- Your images never leave your device.

## Built with

HTML, CSS and vanilla JavaScript.

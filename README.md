# ~/startpage

**Browser startpage:** a dark cyberpunk terminal startpage with two themes: **vi** and a true-black **amoled**.

![preview](image26.png)

## Two versions

| Version | Where | Look |
|---|---|---|
| Terminal | this folder (`index.html`) | the dark cyberpunk page described below |
| Pixel PC | [`pixel-pc/`](pixel-pc/index.html) | the [itmeron.de](https://itmeron.de) design: a pixel computer showing the random pictures, a big clock and liquid-glass bookmark buttons |

![Pixel PC version preview](pixel-pc/preview.png)

The Pixel PC version uses the same six pictures from this folder, so keep the folder structure. Its fonts ([IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono), [Silkscreen](https://fonts.google.com/specimen/Silkscreen)) are included.

## Features

- Categorized bookmarks
- DuckDuckGo search line below the bookmarks (`ddg>`): focused on load, press `/` anywhere to jump to it, `Esc` to leave
- Live clock with date, fixed at bottom-center
- Neon `> cd ~/_` heading with a slight RGB split, an occasional flicker and a blinking cursor
- Custom favicon (`favicon.ico`)
- A random picture on every reload, picked from six animated pixel-art scenes (never the same one twice in a row)
- Theme switch: a two-stop pill (**vi**, **amoled**) in the top-right. The knob slides to the chosen theme and all colors fade over instead of snapping. Your choice is saved with `localStorage`
- Magnetic links: a bookmark leans toward the cursor when you get close and springs back when you leave
- Neon cursor: the pointer is a glowing dot in the theme's colors, and colored sparks fade out along the path the mouse takes (off on touch screens)
- Cursor dot grid: a soft patch of dots appears around the mouse in the theme's accent color and ripples away from it
- Animated pixel-art image with scanlines, a soft gradient tint to match the active theme and HUD-style corner brackets
- Ambient glow behind the image: a blurred copy of the animation bleeds out around the frame, so the glow changes color as the scene moves
- Small `tyrell terminal 07` tag in the top-left corner
- Responsive: below 1250px wide the image stacks above the links
- Respects `prefers-reduced-motion` (flicker, cursor blink, magnetic links and the moving dot grid are switched off; the cursor sparks stay on because they only move when you move the mouse)

## Themes

Dark mode only.

| Theme | Class | Background | Accent | Secondary | Description |
|---|---|---|---|---|---|
| vi | `vice` | `#141022` | `#e13fbd` pink | `#ffbc53` orange | Default. GTA VI style blue, pink and orange sunset |
| amoled | `amoled` | `#000000` | `#cba6f7` mauve | `#fab387` peach | True black for OLED screens, with [Catppuccin Mocha](https://catppuccin.com) pink links, mauve accent and peach titles. No scanlines and a softer picture glow, so the black stays black |

## Fonts

- [Sora](https://fonts.google.com/specimen/Sora): links and category titles
- [Share Tech Mono](https://fonts.google.com/specimen/Share+Tech+Mono): clock, date, theme switch and corner tag
- [VT323](https://fonts.google.com/specimen/VT323): heading only, for the retro terminal look

All loaded via Google Fonts, no install needed.

## Usage

Clone or download the repo, then open `index.html` in your browser. Set it as your browser's homepage or use an extension like [New Tab Redirect](https://chromewebstore.google.com/detail/new-tab-redirect/icpgjfneehieebagbmdbhnlpiopdcmna).

```
git clone https://github.com/OD728/startge
```

File structure:

```
startge/
├── index.html
├── style.css
├── favicon.ico
└── cyber001.webp … cyber006.webp   ← the pictures, one is picked at random
```

### Changing the pictures

The pictures are listed in the `pics` array in the script at the bottom of `index.html`:

```js
const pics = ['cyber001.webp', 'cyber002.webp', 'cyber003.webp', 'cyber004.webp', 'cyber005.webp', 'cyber006.webp'];
```

Add or remove file names there. The blurred glow behind the frame follows the chosen picture automatically.

The frame is set to a 460×575 portrait ratio, and other shapes are cropped to fit. Animated webp works well, but file size adds up, so resize to the display size and compress.

## Customization

Edit bookmark links directly in `index.html`. To add a new category, copy an existing `.category` block and update the title and links.

**Colors.** Each theme is a block of CSS variables in `style.css`:

```css
body.vice {
  --bg: #141022;      /* page background */
  --fg: #f3e6f1;      /* body text */
  --link: #b7a2cc;    /* link color, grid dots */
  --accent: #e13fbd;  /* heading, hover, brackets, clock, dot glow */
  --accent2: #ffbc53; /* category titles, cursor */
  --dim: #3f3260;     /* muted details */
}
```

The cursor sparks use three more colors per theme:

```css
body.vice { --spark1: #ff4fd8; --spark2: #ffbc53; --spark3: #ff8a5c; }
```

The glowing pointer itself is a small SVG in the `cursor:` rule for each theme in `style.css`.

**Adding a theme.** Add a `body.yourtheme { ... }` block with the same variables, add its name to the `themes` array in the script at the bottom of `index.html`, add a `<button role="radio" data-theme="yourtheme">` to the `.switch`, and widen the switch (`grid-template-columns` in `.switch`, plus a `translateX` rule for the new knob position). Give it `--spark1`–`--spark3` and a `cursor:` rule too.

**Dot grid.** In the `grid()` function in `index.html`, `gap` is the space between dots and `reach` is how far around the cursor they show.

## Credits

[Gif artwork by alphacoders.com](https://gifs.alphacoders.com/gifs/view/215468)

[Startpage inspired by kencx](https://github.com/kencx/startpage)

Theme switch and magnetic links inspired by demos in [Takagi-Dev-content/Contents-Code](https://github.com/Takagi-Dev-content/Contents-Code) (rewritten from scratch).

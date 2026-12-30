# Starri-Night-Theme
Based on one of my old usernames "Starri" I have created this theme which takes inspiration from a few of my fav themes. 

## Dark palette

| Role | Hex |
|---|---|
| base | `#1c202e` |
| mantle | `#171a26` |
| crust | `#12151f` |
| surface0 | `#252a3a` |
| surface1 | `#2f3547` |
| surface2 | `#3b4258` |
| overlay0 | `#565f7a` |
| overlay1 | `#6b7491` |
| overlay2 | `#8089a8` |
| subtext | `#a3adc9` |
| text | `#cdd5ee` |
| red | `#ec7b8f` |
| orange | `#e8a27c` |
| yellow | `#e6c888` |
| green | `#a6cf8e` |
| teal | `#82d0c4` |
| cyan | `#88c8e6` |
| blue | `#86a7ee` |
| purple | `#b79df0` |
| pink | `#e8a0c8` |

## Light palette

| Role | Hex |
|---|---|
| base | `#eef1f7` |
| mantle | `#e4e8f1` |
| crust | `#d9deea` |
| surface0 | `#dde2ee` |
| surface1 | `#cdd4e4` |
| surface2 | `#bcc5da` |
| overlay0 | `#8a93ad` |
| overlay1 | `#747d99` |
| overlay2 | `#5f6985` |
| subtext | `#4a5372` |
| text | `#2b3250` |
| red | `#b93656` |
| orange | `#a85a2a` |
| yellow | `#8a6508` |
| green | `#3f7428` |
| teal | `#17766f` |
| cyan | `#17708f` |
| blue | `#3558b8` |
| purple | `#6a47bd` |
| pink | `#a83f84` |

## CSS tokens (fow websites)

```css
:root, [data-theme="dark"] {
  --sn-base: #1c202e;     --sn-mantle: #171a26;   --sn-crust: #12151f;
  --sn-surface0: #252a3a; --sn-surface1: #2f3547; --sn-surface2: #3b4258;
  --sn-overlay0: #565f7a; --sn-overlay1: #6b7491; --sn-overlay2: #8089a8;
  --sn-subtext: #a3adc9;  --sn-text: #cdd5ee;
  --sn-red: #ec7b8f;      --sn-orange: #e8a27c;   --sn-yellow: #e6c888;
  --sn-green: #a6cf8e;    --sn-teal: #82d0c4;     --sn-cyan: #88c8e6;
  --sn-blue: #86a7ee;     --sn-purple: #b79df0;   --sn-pink: #e8a0c8;
}

[data-theme="light"] {
  --sn-base: #eef1f7;     --sn-mantle: #e4e8f1;   --sn-crust: #d9deea;
  --sn-surface0: #dde2ee; --sn-surface1: #cdd4e4; --sn-surface2: #bcc5da;
  --sn-overlay0: #8a93ad; --sn-overlay1: #747d99; --sn-overlay2: #5f6985;
  --sn-subtext: #4a5372;  --sn-text: #2b3250;
  --sn-red: #b93656;      --sn-orange: #a85a2a;   --sn-yellow: #8a6508;
  --sn-green: #3f7428;    --sn-teal: #17766f;     --sn-cyan: #17708f;
  --sn-blue: #3558b8;     --sn-purple: #6a47bd;   --sn-pink: #a83f84;
}

/* Semantic aliases uwu */
:root {
  --bg: var(--sn-base);
  --bg-subtle: var(--sn-mantle);
  --surface: var(--sn-surface0);
  --surface-hover: var(--sn-surface1);
  --border: var(--sn-surface2);
  --muted: var(--sn-overlay2);
  --fg-secondary: var(--sn-subtext);
  --fg: var(--sn-text);
  --accent: var(--sn-blue);
  --accent-alt: var(--sn-purple);
  --success: var(--sn-green);
  --warning: var(--sn-yellow);
  --danger: var(--sn-red);
  --info: var(--sn-cyan);
}
```

## Code syntax mapping ^^

| Token | Color |
|---|---|
| Comments | overlay1, italic |
| Strings | green |
| Numbers, constants | orange |
| Keywords, storage | purple |
| Operators, punctuation | cyan |
| Functions | blue |
| Types, classes | yellow |
| Variables | text |
| Parameters | pink, italic |
| Properties, object keys | teal |
| HTML tags | red |
| Attributes | orange, italic |
| Markdown headings | blue, bold |
| Links | cyan |

## Terminal (ANSI)

| Color | Normal | Bright |
|---|---|---|
| black | `#2f3547` | `#6b7491` |
| red | `#ec7b8f` | `#ec7b8f` |
| green | `#a6cf8e` | `#a6cf8e` |
| yellow | `#e6c888` | `#e6c888` |
| blue | `#86a7ee` | `#86a7ee` |
| magenta | `#b79df0` | `#e8a0c8` |
| cyan | `#88c8e6` | `#82d0c4` |
| white | `#a3adc9` | `#cdd5ee` |

The terminal background is `#1c202e` and foreground is `#cdd5ee`!!

## Preview page

`preview.html` is written in [Blood](https://github.com/anomalyco/blood). The source is in `src/`: the markup, styles and night sky are rendered when you build it, and the buttons, tabs and scroll effects run as WebAssembly. A few lines of JavaScript in `src/loader.blood` start the WebAssembly, because browsers can't load it any other way.

To rebuild it you need Blood 0.0.27, Clang 16+ and `wasm-ld`:

```sh
cd src
blood test
blood run
```

Edit the `.blood` files, not `preview.html`.

they said i cant say uwu and meow too much itherwise people won't want to use the theme :c
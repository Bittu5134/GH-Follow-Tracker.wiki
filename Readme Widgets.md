<p align="center">
    <a href="https://follow.lazybittu.workers.dev/editor" target="_blank">
    <img src="https://img.shields.io/badge/Web_Editor-8A2BE2?style=for-the-badge" />
  </a> 
    <a href="https://follow.lazybittu.workers.dev/themes" target="_blank">
    <img src="https://img.shields.io/badge/Demo_Page-909692?style=for-the-badge&labelColor=232925" />
  </a>
</p>

The **Readme Widget** feature allows you to showcase your GitHub follower count and historical growth trends as a beautifully rendered, SVG image directly on your profile.

> [!IMPORTANT]
> **Requirement:** You must [Star this Repository](https://github.com/Bittu5134/GH-Follow-Tracker) to opt into the tracking system. Historical data collection can take upto an hour after you star the repo.

> [!TIP]
> Use the **[Web Editor](https://follow.lazybittu.workers.dev/editor)** to visually adjust and customize your widget quickly. The later part of this page contains steps for if you want to do it manually.

---

## Quickstart
To use the default style, simply embed this URL in your markdown:

```md
[![Follow Tracker](https://follow.lazybittu.workers.dev/user/<USERNAME>.svg)](https://follow.lazybittu.workers.dev/user/<USERNAME>)
```

While the one-liner works great, we **highly recommend using the [Web Editor](https://follow.lazybittu.workers.dev/editor)** to fine-tune your widget with custom presets, themes, and geometry settings.

[![Follow Tracker](https://follow.lazybittu.workers.dev/user/Bittu5134.svg)](https://follow.lazybittu.workers.dev/user/Bittu5134)

---

## Theme Presets

You can change themes by adding the `?theme=` parameters.  
All the themes can be seen here: [Themes Demo](https://follow.lazybittu.workers.dev/themes)

```md
[![Follow History](https://follow.lazybittu.workers.dev/user/Bittu5134.svg?theme=nightowl)](https://follow.lazybittu.workers.dev/user/Bittu5134)
```
___
GitHub allows you to specify different images for light and dark mode users. You can use the `#gh-light-mode-only` and `#gh-dark-mode-only` fragment identifiers to make your widget adapt to the viewer's theme.

```html
<a href="https://follow.lazybittu.workers.dev/user/Bittu5134">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://follow.lazybittu.workers.dev/user/Bittu5134.svg?theme=dark">
    <source media="(prefers-color-scheme: light)" srcset="https://follow.lazybittu.workers.dev/user/Bittu5134.svg?theme=light">
    <img alt="Follow History" src="https://follow.lazybittu.workers.dev/user/Bittu5134.svg?theme=light">
  </picture>
</a>
```
<a href="https://follow.lazybittu.workers.dev/user/Bittu5134">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://follow.lazybittu.workers.dev/user/Bittu5134.svg?theme=dark">
    <source media="(prefers-color-scheme: light)" srcset="https://follow.lazybittu.workers.dev/user/Bittu5134.svg?theme=light">
    <img alt="Follow History" src="https://follow.lazybittu.workers.dev/user/Bittu5134.svg?theme=light">
  </picture>
</a>

____
or alternatively you can use the transparent theme that easily blends into all kinds of backgrounds

```md
[![Follow History](https://follow.lazybittu.workers.dev/user/Bittu5134.svg?theme=transparent)](https://follow.lazybittu.workers.dev/user/Bittu5134)
```
[![Follow History](https://follow.lazybittu.workers.dev/user/Bittu5134.svg?theme=transparent)](https://follow.lazybittu.workers.dev/user/Bittu5134)

---

## Shape Presets

Quickly change the layout of your widget using the `?preset=` parameter. 

| Preset | Description |
| :--- | :--- |
| `default` | Standard rectangle (optimized for 2-column READMEs) |
| `banner` | Slim, wide strip for headers |
| `square` | Balanced 1:1 ratio for stat grids |
| `circle` | High-roundness pill or circular look |
| `diamond` | Rotated geometric focal point |

```md
[![Follow History](https://follow.lazybittu.workers.dev/user/Bittu5134.svg?preset=banner)](https://follow.lazybittu.workers.dev/user/Bittu5134)
```
[![Follow History](https://follow.lazybittu.workers.dev/user/Bittu5134.svg?preset=banner)](https://follow.lazybittu.workers.dev/user/Bittu5134)

If presets don't fit, you can manually define your own shape using parameters like: width, height, rotation, padding, etc...

> [!TIP]
> Use the **[Web Editor](https://follow.lazybittu.workers.dev/editor)** to visually adjust these sliders and see the results instantly.


## Default Parameters

These are the deafult settings for all the possible url parameters

```js
export const DEFAULT_STATE = {
	theme: 'default', // any one of the 70+ built in themes
	preset: 'default', // [default, square, banner, circle, diamond]
	username: 'Octocat',
	time: 'six_months', // [week, fortnight, month, three_months, six_months, year]
	font: 'sans-serif',
	bWidth: 2,
	width: 495,
	height: 195,
	smooth: 0.7,
	density: 15,
	round: 1.5,
	rotate: 0,
	border: true,
	subtitleText: 'FOLLOWERS',
  // col_ properties define colorr and they override the theme preset, meaning you can set a theme and then override a specefic color in that theme
    col_title: 'ff652f',
    col_line: 'ff652f',
    col_area: 'FFE400',
    col_sub: 'ffffff',
    col_bg: '09131B',
    col_border: 'ffffff',
	textSize: 70,
	textPosX: 20,
	textPosY: 45,
	paddingT: 5.13,
	paddingB: 3.59,
	paddingL: 24.24,
	paddingR: 0,
};
```
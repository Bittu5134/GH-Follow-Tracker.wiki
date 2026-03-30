# Readme Widgets

[TOC]

[🚀 Web Editor](https://follow.lazybittu.workers.dev/editor) | [📊 Live Demo](https://follow.lazybittu.workers.dev/themes)

The **Readme Widget** allows you to showcase your GitHub follower count and historical growth trends as a beautifully rendered, high-performance SVG image directly on your profile.

> [!IMPORTANT]
> **Requirement:** You must [Star this Repository](https://github.com/Bittu5134/GH-Follow-Tracker) to opt into the tracking system. Historical data collection begins the moment you star the repo.

> [!TIP]
> Use the **[Web Editor](https://follow.lazybittu.workers.dev/editor)** to visually adjust and customize your widget quickly.

---

## Quick Start
To use the default style, simply embed this URL in your markdown:

```md
[![Follow Tracker](https://follow.lazybittu.workers.dev/user/<USERNAME>.svg)](https://follow.lazybittu.workers.dev/user/<USERNAME>)
```

While the one-liner works great, we **highly recommend using the [Web Editor](https://follow.lazybittu.workers.dev/editor)** to fine-tune your widget with custom presets, themes, and geometry settings.

[![Follow Tracker](https://follow.lazybittu.workers.dev/user/Bittu5134.svg)](https://follow.lazybittu.workers.dev/user/Bittu5134)


<table>
  <tr>
    <td width="60%">
      <strong>Interactive Web Editor</strong><br>
      Use the <a href="https://follow.lazybittu.workers.dev/editor">Online Editor</a> to quickly generate a widget with your own customization, featuring built-in themes, presets, and much more.
    </td>
    <td width="40%" align="center">
      <img src="./public/assets/showcase_widgets.webp" alt="Interactive Web Editor" />
    </td>
  </tr>
  <tr>
    <td width="60%">
      <strong>User Profile Pages</strong><br>
      Every tracked user gets a dedicated public page at<br><code>https://follow.lazybittu.workers.dev/user/&lt;Username&gt;</code><br> This page provides a full-screen view of your growth dashboard and easier access to your specific SVG links.
    </td>
    <td width="40%" align="center">
      <img src="https://via.placeholder.com/400x200?text=Profile+Page+Mockup" width="400" alt="Profile Page Mockup" />
    </td>
  </tr>
</table>

---

## Themes, Transparency and Light & Dark Mode Support


You can change themes by adding the `?theme=` parameters.  
All the themes can be seen here: [Themes Demo](https://follow.lazybittu.workers.dev/themes)

```md
[![Follow History](https://follow.lazybittu.workers.dev/user/Bittu5134.svg?theme=nightowl)](https://follow.lazybittu.workers.dev/user/Bittu5134)
```

GitHub allows you to specify different images for light and dark mode users. You can use the `#gh-light-mode-only` and `#gh-dark-mode-only` fragment identifiers to make your widget adapt to the viewer's theme.

```md
[![Follow History](https://follow.lazybittu.workers.dev/user/Bittu5134.svg?theme=dark#gh-dark-mode-only)](https://follow.lazybittu.workers.dev/user/Bittu5134)
[![Follow History](https://follow.lazybittu.workers.dev/user/Bittu5134.svg?theme=light#gh-light-mode-only)](https://follow.lazybittu.workers.dev/user/Bittu5134)
```

or alternatively you can use the transparent theme that easily blends into all kinds of backgrounds

```md
[![Follow History](https://follow.lazybittu.workers.dev/user/Bittu5134.svg?theme=transparent)](https://follow.lazybittu.workers.dev/user/Bittu5134)
```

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
[![Follow History](https://follow.lazybittu.workers.dev/user/Bittu5134.svg?preset=circle)](https://follow.lazybittu.workers.dev/user/Bittu5134)
```
---

### Custom Geometry
If presets don't fit, you can manually define your own shape using these parameters:

* **`width` & `height`**: Define exact pixel dimensions.
* **`round`**: Corner radius (e.g., `round=100` for a circle).
* **`rotate`**: Tilt the widget (-180° to 180°).

> [!TIP]
> Use the **[Web Editor](https://follow.lazybittu.workers.dev/editor)** to visually adjust these sliders and see the results instantly.


## Default Parameters

These are the deafult settings for all the possible url parameters

```js
export const DEFAULT_STATE = {
	theme: 'default',
	preset: 'default',
	username: 'Octocat',
	time: 'six_months',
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
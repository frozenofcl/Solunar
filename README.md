# 🌟 Solunar

<p align="center">
  <img src="preview/WingsofSilence_Prv.png" alt="Solunar Wings of Silence Theme Preview" width="800px" style="border-radius: 8px; box-shadow: 0 4px 20px rgba(0, 0, 0, 0.35);" />
</p>

<p align="center">
  <a href="https://solunarofcl.github.io"><img src="https://img.shields.io/badge/Website-solunarofcl.github.io-8A2BE2?style=for-the-badge" alt="Solunar Website"></a>
  <a href="https://github.com/solunarofcl/Solunar/stargazers"><img src="https://img.shields.io/github/stars/solunarofcl/Solunar?style=for-the-badge&color=8A2BE2" alt="GitHub stars"></a>
  <a href="https://github.com/solunarofcl/Solunar/blob/main/LICENSE"><img src="https://img.shields.io/github/license/solunarofcl/Solunar?style=for-the-badge&color=blue" alt="License"></a>
  <img src="https://img.shields.io/badge/Vencord-Compatible-success?style=for-the-badge&logo=discord&logoColor=white&color=5865F2" alt="Vencord Compatible">
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-darkgreen?style=for-the-badge" alt="Platforms">
</p>

---

**Solunar** is a premium, highly customizable, modern CSS theme framework for Discord client modifications (like **Vencord** and **Vesktop**). Built with high-performance glassmorphism, responsive variables, and elegant animations, Solunar transforms your Discord UI into a sleek, clean, and distraction-free workspace.

This repository features the core Solunar base styles alongside ten pre-configured presets:
* 🪶 **Wings of Silence**: Minimalist dark-slate glass with white silhouette contrast.
* 🌌 **Starlit Bonsai**: Deep indigo Milky Way sky over a calm bonsai rock reflection.
* 🏔️ **Obsidian Peak**: Stark monochrome mountain peak rising over dark sand dunes.
* 🏜️ **Golden Mirage**: Warm desert sand dunes reflected in a golden oasis lake.
* 🌿 **Emerald Bloom**: Luminous jade-emerald flower against deep botanical charcoal.
* ⚡ **Violet Tempest**: Violet-orchid lightning arcing across towering storm clouds.
* 🌸 **Nocturne Lily**: Neon orchid-rose lily glowing against obsidian black.
* 🌹 **Crimson Rose**: Selective-color blood-crimson rose against matte noir monochrome.
* 🌙 **Lunar Dunes**: Pale full moon suspended over charcoal and blush-taupe dunes.
* 🌩️ **Cobalt Storm**: Electric cobalt storm clouds colliding with violet-white lightning.

---

## ✨ Features

* **🎭 True Glassmorphism:** Features high-performance frosted-glass blur effects (`backdrop-filter`) across sidebars, popouts, and user profile modals.
* **🌓 Adaptive Shading:** Comes with native variables designed to adapt perfectly to all of Discord's default themes:
  * *Midnight* (deep, ultra-dark overlays)
  * *Darker* (high-contrast dark mode)
  * *Dark* (standard sleek dark styling)
  * *Light* (clean and soft light-glass aesthetics)
* **🎨 Complete Customization:** Tweak colors, fonts, wallpapers, margins, and layout behavior easily by editing a few CSS variables in your `:root`.
* **🖌️ Custom Scrollbars:** Sleek, minimalist, color-matched scrollbars that blend smoothly into the interface.
* **💬 Redefined Chat UI:** Replaces boxy inputs and borders with elegant floating panels, custom reactions, and clean separators.
* **📢 Gorgeous Voice Interface:** The customized voice channel grid and status badges display elegantly with custom glow effects.

---

## 📸 The Themes

| Theme | Style & Palette | Wallpaper | Theme File |
|:---|:---|:---|:---|
| **Wings of Silence** | Minimalist dark-slate glass (`#53565A`) | [WingsofSilence.png](images/WingsofSilence.png) | [WingsofSilence.css](vencord_themes/WingsofSilence.css) |
| **Starlit Bonsai** | Midnight Milky Way indigo (`#6b8ec4`) | [StarlitBonsai.jpg](images/StarlitBonsai.jpg) | [StarlitBonsai.css](vencord_themes/StarlitBonsai.css) |
| **Obsidian Peak** | Monochrome slate & charcoal (`#7d838e`) | [ObsidianPeak.jpg](images/ObsidianPeak.jpg) | [ObsidianPeak.css](vencord_themes/ObsidianPeak.css) |
| **Golden Mirage** | Warm desert sand & gold (`#c99b52`) | [GoldenMirage.jpg](images/GoldenMirage.jpg) | [GoldenMirage.css](vencord_themes/GoldenMirage.css) |
| **Emerald Bloom** | Botanical jade & emerald (`#4ca366`) | [EmeraldBloom.jpg](images/EmeraldBloom.jpg) | [EmeraldBloom.css](vencord_themes/EmeraldBloom.css) |
| **Violet Tempest** | Storm plum & orchid lightning (`#a668a3`) | [VioletTempest.jpg](images/VioletTempest.jpg) | [VioletTempest.css](vencord_themes/VioletTempest.css) |
| **Nocturne Lily** | Luminous magenta-orchid (`#d9467f`) | [NocturneLily.jpg](images/NocturneLily.jpg) | [NocturneLily.css](vencord_themes/NocturneLily.css) |
| **Crimson Rose** | Selective-color crimson noir (`#b51d2e`) | [CrimsonRose.jpg](images/CrimsonRose.jpg) | [CrimsonRose.css](vencord_themes/CrimsonRose.css) |
| **Lunar Dunes** | Lunar slate & blush stone (`#9e8688`) | [LunarDunes.jpg](images/LunarDunes.jpg) | [LunarDunes.css](vencord_themes/LunarDunes.css) |
| **Cobalt Storm** | Electric storm cobalt (`#1f87d6`) | [CobaltStorm.jpg](images/CobaltStorm.jpg) | [CobaltStorm.css](vencord_themes/CobaltStorm.css) |

---

## 🚀 Installation Guide

### Vencord / Vesktop (Recommended)

You can load any preset dynamically into Vencord by importing its jsDelivr CDN link. This ensures your theme stays up-to-date automatically whenever the base files are updated.

#### Method 1: Quick Online Import (Recommended)
1. Open Discord and go to **User Settings** -> **Themes**.
2. Under **Online Themes**, paste any of the following URLs:
   * **Wings of Silence:** `https://cdn.jsdelivr.net/gh/solunarofcl/Solunar@main/vencord_themes/WingsofSilence.css`
   * **Starlit Bonsai:** `https://cdn.jsdelivr.net/gh/solunarofcl/Solunar@main/vencord_themes/StarlitBonsai.css`
   * **Obsidian Peak:** `https://cdn.jsdelivr.net/gh/solunarofcl/Solunar@main/vencord_themes/ObsidianPeak.css`
   * **Golden Mirage:** `https://cdn.jsdelivr.net/gh/solunarofcl/Solunar@main/vencord_themes/GoldenMirage.css`
   * **Emerald Bloom:** `https://cdn.jsdelivr.net/gh/solunarofcl/Solunar@main/vencord_themes/EmeraldBloom.css`
   * **Violet Tempest:** `https://cdn.jsdelivr.net/gh/solunarofcl/Solunar@main/vencord_themes/VioletTempest.css`
   * **Nocturne Lily:** `https://cdn.jsdelivr.net/gh/solunarofcl/Solunar@main/vencord_themes/NocturneLily.css`
   * **Crimson Rose:** `https://cdn.jsdelivr.net/gh/solunarofcl/Solunar@main/vencord_themes/CrimsonRose.css`
   * **Lunar Dunes:** `https://cdn.jsdelivr.net/gh/solunarofcl/Solunar@main/vencord_themes/LunarDunes.css`
   * **Cobalt Storm:** `https://cdn.jsdelivr.net/gh/solunarofcl/Solunar@main/vencord_themes/CobaltStorm.css`
3. Click **Add Theme** or press Enter. The theme will load instantly!

#### Method 2: Custom CSS (Direct Paste)
If you'd rather copy the code directly:
1. Open Discord and navigate to **User Settings** -> **Custom CSS** (under Vencord).
2. Copy the full CSS code from any preset in [vencord_themes/](vencord_themes/).
3. Paste it directly into the editor and click **Enable**.

---

## 🛠️ Customization Guide

You can easily customize the theme by overriding the default CSS variables. Simply wrap your changes in a `:root` block at the bottom of your Custom CSS editor.

Here is a list of the primary variables you can adjust:

| CSS Variable | Description | Example Value |
|:---|:---|:---|
| `--main-color` | The accent color of the theme (badges, unread dots, active buttons). | `#53565A` *(Slate)* |
| `--hover-color` | The hover state of accent elements. | `#3a3d40` *(Deep Slate)* |
| `--background-image` | The URL of your main background wallpaper. | `url('https://example.com/wallpaper.jpg')` |
| `--background-filter` | Filters applied to the background image (blur, brightness, saturation). | `saturate(1) brightness(0.75)` |
| `--background-shading-percent` | Controls the opacity layer of your theme shading. | `100%` / `80%` |
| `--main-font` | The primary font family used throughout the app. | `"gg sans", sans-serif` |
| `--code-font` | The font used in code block formatting. | `Consolas, monospace` |
| `--border-color` | Border lines styling (separators, margins). | `rgba(255, 255, 255, 0.15)` |

### Customization Example:
```css
/* Customizing accent colors, typography & backdrop filter */
:root {
  --main-color: #3498db;         /* Change accent color to bright blue */
  --hover-color: #2980b9;        /* Hover color to darker blue */
  --main-font: "Outfit", sans-serif; /* Modern sans-serif typography */
  --background-filter: saturate(1) brightness(0.5) blur(4px); /* Add blur & dim backdrop */
}
```

---

## 📂 Repository Structure

```files
├── addons/
│   ├── gradients.css         # Compiled gradient addon
│   └── serversize.css        # Compiled server-size addon
├── addons-src/
│   ├── gradients.scss        # Gradient addon SCSS source
│   └── serversize.scss       # Server-size addon SCSS source
├── icons/
│   ├── discord.svg           # Default home icon asset
│   ├── pill.svg              # Slider/voice notch mask icon asset
│   └── solunar.svg           # Solunar watermark icon
├── images/
│   ├── CobaltStorm.jpg       # Cobalt Storm wallpaper
│   ├── CrimsonRose.jpg       # Crimson Rose wallpaper
│   ├── EmeraldBloom.jpg      # Emerald Bloom wallpaper
│   ├── GoldenMirage.jpg      # Golden Mirage wallpaper
│   ├── LunarDunes.jpg        # Lunar Dunes wallpaper
│   ├── NocturneLily.jpg      # Nocturne Lily wallpaper
│   ├── ObsidianPeak.jpg      # Obsidian Peak wallpaper
│   ├── StarlitBonsai.jpg     # Starlit Bonsai wallpaper
│   ├── VioletTempest.jpg     # Violet Tempest wallpaper
│   └── WingsofSilence.png    # Wings of Silence wallpaper
├── preview/
│   └── WingsofSilence_Prv.png # Main visual preview of the layout
├── src/                      # Complete standalone SCSS source & Discord class maps
├── theme/
│   ├── betterdiscord.css     # BetterDiscord-specific compiled styles
│   ├── main.css              # Core structural style overrides for Discord
│   └── vencord.css           # Vencord-specific elements (plugins, settings, etc.)
└── vencord_themes/
    ├── CobaltStorm.css       # Theme preset: Cobalt Storm
    ├── CrimsonRose.css       # Theme preset: Crimson Rose
    ├── EmeraldBloom.css      # Theme preset: Emerald Bloom
    ├── GoldenMirage.css      # Theme preset: Golden Mirage
    ├── LunarDunes.css        # Theme preset: Lunar Dunes
    ├── NocturneLily.css      # Theme preset: Nocturne Lily
    ├── ObsidianPeak.css      # Theme preset: Obsidian Peak
    ├── StarlitBonsai.css     # Theme preset: Starlit Bonsai
    ├── VioletTempest.css     # Theme preset: Violet Tempest
    └── WingsofSilence.css    # Theme preset: Wings of Silence
```

> 🌐 **Official Website:** [solunarofcl.github.io](https://solunarofcl.github.io) (source hosted in [solunarofcl/solunarofcl.github.io](https://github.com/solunarofcl/solunarofcl.github.io)).

---

## 🔧 Building from Source

Solunar ships with its full standalone Sass/PostCSS build setup (`src/` and `addons-src/`), with no external ClearVision dependencies:

```bash
npm install
npm run build
```

* `npm run build:theme` — Compiles `src/` into minified, autoprefixed `theme/main.css`, `theme/vencord.css`, and `theme/betterdiscord.css`.
* `npm run build:addons` — Compiles `addons-src/` into `addons/gradients.css` and `addons/serversize.css`.

---

## 🤝 Contributing & Support

If you run into any layout issues, broken selectors (due to Discord client updates), or want to suggest new customizations:
1. Check the [Issues](https://github.com/solunarofcl/Solunar/issues) page to see if someone has already reported the bug.
2. Submit a Pull Request if you'd like to update selectors in `src/backend/_classes.scss` or add features to the core theme files.

<hr>

<p align="center">
  <a href="https://frozenn.in">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/frozenofcl/Archive/main/frozen-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/frozenofcl/Archive/main/frozen-light.svg">
      <img alt="Frozen" src="https://raw.githubusercontent.com/frozenofcl/Archive/main/frozen-light.svg">
    </picture>
  </a>
</p>

<hr>

---

### 📜 License & Attribution
This project is licensed under the [MIT License](LICENSE). Solunar's core SCSS foundation and select assets are adapted from [ClearVision v7](https://github.com/ClearVision/ClearVision-v7) under the [Apache License 2.0](LICENSE-CLEARVISION) (see [NOTICE](NOTICE)).

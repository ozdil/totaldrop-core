# Design rules

The full brand book lives in the TotalDrop design system. This file holds the binding rules to follow when writing code. Its public summary is the site's brand page (`site/public/brand/`, totaldrop.app/brand); when a rule for the mark, colour, type or buttons changes, that page and the downloadable files (`site/tools/brand-files.mjs --png`) are updated in the same PR.

## 1. Match the system one hundred percent

On every platform, TotalDrop looks like part of that system. Colour, the light or dark theme, the accent colour, the text scale, icons and window behaviour come from the system. The only thing that stays Monochrome Ink is the mark (Beam Drop, ADR 0030 in `totaldrop-app/totaldrop`) and its Obsidian Ink / Chalk White colours.

When you change the system theme, the app switches to the new theme without a restart.

| Environment | Colour source | Control style and icons | Window |
|---|---|---|---|
| Android 15 and later | Material You (dynamic_color) | Material 3; Expressive pieces as the official `material_ui` package brings them ([decision 0011](decisions/0011-android-material-3-expressive.md)). Enabled today: the icon buttons (Settings, Paste, Remove, Back): pressing turns them into a rounded square, and with "Remove animations" on, the change is instant. The icon buttons in a text field and in a list row are wrapped with `KeepIconButtonVariant`; `material_ui` 1.8.0 drops the variant in these places ([#259](https://github.com/totaldrop-app/totaldrop/issues/259)) | System |
| Omarchy | `~/.local/state/omarchy/current/theme/colors.toml`; read again live when the theme changes | Fusion, colours from the theme | Hyprland draws it; the app draws no frame of its own |
| Hyprland (without Omarchy) | The Qt palette if there is one (hyprqt6engine or qt6ct); otherwise the GTK theme (`gtk.css` by the `gtk-theme` name, with `~/.config/gtk-4.0/gtk.css` on top), light/dark and the accent from the portal (the theme's own accent wins if it has one) | The system Qt style, otherwise Fusion in the GTK manner | Hyprland draws it |
| KDE Plasma | Plasma's Qt palette and `kdeglobals` (accent included) | `org.kde.desktop` (qqc2-desktop-style), Breeze icons | KWin draws it (server-side decorations) |
| GNOME and others | On GNOME the libadwaita palette, elsewhere the GTK theme; on both, `~/.config/gtk-4.0/gtk.css` on top. Light/dark and the accent from the portal; if `gtk.css` gives an accent, it wins. Read again live when the theme or `gtk.css` changes | Fusion in the GTK manner (buttons, fields and switches are drawn like GTK, icons in the text colour) | System |
| Windows 11 (x86-64 & ARM64, [decision 0016](decisions/0016-windows-microsoft-store.md)) | WinUI 3 / Windows App SDK 1.8: Fluent 2 system brushes, live accent and high contrast (`UISettings`, `ThemeSettings`) | Native WinUI 3 Fluent 2 controls, `Segoe UI Variable`, `Segoe Fluent Icons`, dual-theme File Explorer context menu icons | `MicaBackdrop` with `DesktopAcrylicBackdrop` and solid Fluent 2 fallback; `AppWindowTitleBar` tall custom title bar with dynamic LTR/RTL DPI insets and neutral Fluent 2 caption buttons |

After every change, this is checked with screenshots in all of these environments, in the light and the dark theme.

### Language and region

The language, the regional formats and the text direction also come from the system ([decision 0008](decisions/0008-languages-and-regions.md)):

- The interface opens in the system's preferred language; if there is no translation, it falls back to the closest variant, and if there is none, to English.
- Numbers and sizes are formatted by the regional setting, plurals by the rules of the language shown. The code does not use `toStringAsFixed`, a hand-written decimal separator, or hand-written plurals such as "1 file / 2 files".
- In right-to-left languages (Arabic, Persian, Hebrew, Urdu) the layout is mirrored. Icons that show a direction (the back arrow) are mirrored; the mark (Beam Drop) and logos are not.
- Text boxes grow with long translations: in German and Finnish, text can be 30–40% longer than in English; no fixed width is given.
- The transfer code and the verification words are shown in English in every language and isolated left to right (in Flutter `Directionality(textDirection: ltr)` and FSI…PDI inside a sentence; in Qt kept out of `LayoutMirroring`). Automatic capitalisation and correction are off in the code field.
- File names from the other side enter a sentence with direction isolation; the directional control characters in them are made visible.

Besides the light and the dark theme, interface changes are tried in at least one right-to-left language (Arabic) and one CJK language (Japanese).

## 2. The mark: Beam Drop (ADR 0030)

A monochrome droplet bisected by a 45° diagonal beam slit on a 112-unit canvas (governed by ADR 0030, `docs/kararlar/0030-monochrome-beam-drop-mark.md` in `totaldrop-app/totaldrop`, [totaldrop#856](https://github.com/totaldrop-app/totaldrop/pull/856)). The unified silhouette is wholeness (*Total*); the diagonal beam slit conveys direct point-to-point transfer (*Drop*). While a transfer runs in the native apps, the two halves breathe gently apart diagonally (**Beam Pulse**) with zero rotation.

- **Construction (a 112-unit canvas):** an upright geometric droplet (`70 × 84.5` units) formed from a base circle centred at `(56, 62.5)` with radius `35` and 90° tangents rising from `(31.25, 37.75)` and `(80.75, 37.75)` to apex `(56, 13.00)`, cleanly bisected by a 45° negative-space transfer beam (`x + y = 118.5`, `9.5` units perpendicular width) separating the upper-left sender half from the lower-right receiver half:
  - Upper-left half: `M56.00 13.00L77.39 34.39L28.12 83.66A35.00 35.00 0 0 1 31.25 37.75Z`
  - Lower-right half: `M83.88 41.34A35.00 35.00 0 0 1 34.84 90.38Z`
  - Done state (unified droplet): `M56.00 13.00L80.75 37.75A35.00 35.00 0 1 1 31.25 37.75Z`
  - Done checkmark: `M41 63L52 74L72 52` (inverse colour, stroke width `9`, round caps and joins)
- **Colours (Monochrome Ink):** Obsidian Ink (`#14161D`) on light backgrounds (`16.8:1` on `#F7F7F5`), Chalk White (`#F2F4F8`) on dark backgrounds (`17.2:1` on `#0F1116`), and `SystemColorWindowTextColor` / `SystemColorWindowColor` in Windows High Contrast. One flat solid colour; no shadow, gradient, blur, outline, or legacy violet fills.
- **App icon & press tile:** the Chalk White mark (`#F2F4F8`) centred on an Obsidian Ink (`#14161D`) rounded squircle (`0.68` scale, `rx="28"` on the `128 × 128` desktop squircle; `0.59` scale on Android's `108 dp` adaptive launcher canvas so the apex stays `25.37 dp` from centre, `> 10 dp` inside the `72 dp` circle mask; square opaque tile for `apple-touch-icon.png`).
- **Clear space and minimum size:** keep at least `21` units of clear space on every side (`112`-unit grid, landing exactly on `[0, 112]` horizontally); minimum size is `16 px` (browser tab favicon). The same vector path works at every scale.
- **Never:** fill in or delete the 45° diagonal beam, stretch or squash the droplet out of proportion, put it in an unapproved frame or ring, apply gradients/shadows/outlines, rotate it at rest, or place it on low-contrast or busy imagery.
- **Direction:** upright in every script; never mirrored in right-to-left languages (`FlowDirection="LeftToRight"`); the 45° diagonal beam slit always runs from bottom-left to top-right.

### Motion

The website hero and the native apps use distinct, purpose-built animations that share the same Monochrome Ink Beam Drop geometry:

- **Website hero (`site/public/index.html`, `site/public/app.js`):** a `3.55 s` **one-shot** physical droplet transfer animation (`Phone ↓ PC`) on page load that sculpts the Beam Drop mark and then stops `requestAnimationFrame` completely at rest (`0%` idle CPU, under the WCAG 2.2.2 five-second persistent-motion threshold); clicking or activating the hero replays the transfer drop on demand. When `prefers-reduced-motion: reduce` is active or scripts are disabled, the static centred Beam Drop mark renders immediately with zero animation.
- **Native apps — Beam Pulse (Android `mark.dart`, Linux `Mark.qml`, Windows 11 `BeamPulseStoryboard` in `MainWindow.xaml` / `SendPage.xaml` / `ReceivePage.xaml`):** while a transfer runs, the upright droplet never rotates (`0°` rotation). Instead, the upper-left half translates `(-2, -2)` and the lower-right half translates `(+2, +2)` on the 112-unit canvas in an endless `2.4 s` loop (`0.8 s` open on `cubic-bezier(0.65, 0, 0.35, 1)`, `0.8 s` close on `cubic-bezier(0.65, 0, 0.35, 1)`, `0.8 s` rest).
- **Reduce motion & resting states:** the native mark stays completely motionless when idle, when `done` (unified droplet with inverse checkmark), or when system animations are disabled (`UISettings.AnimationsEnabled == false` on Windows 11).

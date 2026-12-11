# Taskbar Keyboard Layout Flag

Replaces the Windows taskbar input language and keyboard layout indicator with a crisp, minimalist country flag.

## Overview
| Disabled | Enabled |
| :---: | :---: |
| ![Disabled](https://i.imgur.com/eS8PeBa.png) | ![Enabled](https://i.imgur.com/HYsZyxR.png) |

By default, Windows displays a two-line text abbreviation in the system tray to indicate the active input language and keyboard layout. This mod replaces that text indicator with a high-resolution, properly proportioned country flag while preserving native taskbar transparency, acrylic effects, and hover/click highlights.

## Supported Country Flags

Includes 24 custom-rendered flags in an authentic 3:2 aspect ratio (shown with **Rounded Corners** enabled), with a clean two-letter ISO fallback badge for any other locale:

![Supported Country Flags](https://i.imgur.com/ctzxW7I.png)

`TR`, `US`, `UK`, `CA`, `AU`, `DE`, `CH`, `AT`, `FR`, `BE`, `IT`, `ES`, `PT`, `BR`, `RU`, `UA`, `AZ`, `JP`, `KR`, `CN`, `NL`, `PL`, `SE`, `GR`

## Features

- **4x Supersampled Vector Rendering**: Flags are rendered at 4x resolution and downsampled with high-quality bicubic filtering for sharp edges and fine emblem details on any DPI scale.
- **Native Taskbar Visual Integration**: Composites directly onto the taskbar's native buffered surface so background transparency, blur, and pointer hover/click states remain intact.
- **Accurate Layout & Regional Detection**: Identifies both cross-language keyboard layouts and regional language variants that share a base keyboard layout (such as `English (Australia)` for `AU` and `German (Austria)` for `AT`).
- **UK Flag Option for US Layout**: Optional setting to display the United Kingdom flag whenever the English (US) keyboard layout is active.
- **3:2 Scale Presets**: Five size presets (1 to 5) that scale proportionally while maintaining a strict 3:2 flag ratio.
- **Optional Dark Mode Palette**: Transforms shape-distinctive flags (`TR`, `US`, `UK`, `CA`, `KR`, `GR`) into a sleek deep dark grey and white monochrome palette while keeping color-dependent flags in their standard colors.
- **Dark Mode Sample** (for UK Layout): ![Dark Mode Country Flags](https://i.imgur.com/K8tdMiB.png)

## Settings

- **Flag Scale (1 - 5)**: Controls the size of the taskbar flag (`3` by default).
- **Rounded Corners**: Applies subtle rounded corners and a hairline border to the flag (`true` by default).
- **Dark Mode**: Renders supported monochrome-friendly flags (`TR`, `US`, `UK`, `CA`, `KR`, `GR`) in a deep dark grey and white theme.
- **Use UK Flag for US Layout**: Displays the UK flag instead of the US flag when the English (US) layout is active.

## Compatibility

- Supports **Windows 10** taskbar input indicators (`TrayInputIndicatorWClass`), including multi-monitor secondary taskbars and per-monitor DPI scaling.
- Supports **Windows 11** taskbar XAML input indicators (`SystemTray::IconView`) as well as Windows 10-style taskbar implementations.

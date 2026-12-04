<img width="1242" height="1211" alt="image" src="https://github.com/user-attachments/assets/ca527c6a-5aea-422c-a660-445dc9257685" /># Tabler Theme for phpMyAdmin

A clean, modern [Tabler](https://tabler.io/)-inspired theme for **phpMyAdmin 5.1 / 5.2**, combining the Tabler Design System (`@tabler/core` v1.7.5) and crisp [Tabler Icons](https://tabler.io/icons) into a unified, distraction-free database management interface.

> **Note:** This is an unofficial theme for phpMyAdmin and is not affiliated with or endorsed by the official Tabler or phpMyAdmin teams.

## Preview
<img width="2210" height="1438" alt="msedge_1BqrTdf4OC" src="https://github.com/user-attachments/assets/ffec9b4a-18c7-4a20-8023-6b4880d1133d" />
<img width="2210" height="1438" alt="msedge_kP4z8uU0UH" src="https://github.com/user-attachments/assets/5ab0655d-16b4-4b48-8990-acb2bf5d498c" />
<img width="2210" height="1438" alt="msedge_B0e2bKFQJr" src="https://github.com/user-attachments/assets/8b4dabdd-2740-42a4-b186-c12a77a24d0f" />


## Features

- **Tabler Design System**: Clean white card surfaces, subtle borders (`#e6e7e9`), `#f6f8fb` canvas background, and Inter typography.
- **Tabler Icons & Custom Logo**: Crisp SVG/PNG Tabler icons across navigation, tables, toolbars, and action buttons, plus a custom Tabler-styled `phpMyAdmin` vector logo (`img/logo_tabler.svg`).
- **Polished Data Tables**: Sticky table headers (`top: 0`), full-row zebra striping, clean hover/selected row highlights, and sortable column indicators.
- **Unified Controls & Forms**: Consistent Tabler buttons, aligned `input-group` toolbars, pill-style toggle switches (`.form-switch` and phpMyAdmin AJAX toggles), and styled file inputs.
- **Modernized Designer View**: Floating Tabler-styled side menu with full-text hover labels, white canvas background, and compact ER diagram table cards.
- **RTL Support**: Includes compiled `css/theme.rtl.css` generated via RTLCSS.

## Requirements

- **phpMyAdmin**: `5.1.x` or `5.2.x`

## Installation

1. Download or clone this repository into your phpMyAdmin `themes/` directory (for example, `phpMyAdmin/themes/tabler/`).
2. Open phpMyAdmin in your browser.
3. Under **Appearance settings** on the home page, select **Tabler** from the **Theme** dropdown.
4. Perform a hard refresh (`Ctrl + F5` / `Cmd + Shift + R`) if older cached styles persist.

## Development (Compiling SCSS)

The compiled stylesheets (`css/theme.css` and `css/theme.rtl.css`) are already included. If you modify any files inside `scss/`, recompile them from the theme directory using `sass`, `postcss` (`autoprefixer`), and `rtlcss`:

```bash
npx sass --style=compressed --no-source-map scss/theme.scss:css/theme.css
npx postcss css/theme.css --use autoprefixer --replace
npx rtlcss css/theme.css css/theme.rtl.css
```

## Directory Structure

```text
.
├── css/
│   ├── theme.css          # Compiled stylesheet (LTR)
│   └── theme.rtl.css      # Compiled stylesheet (RTL)
├── img/                   # Tabler icons, sprites, and logo_tabler.svg
├── jquery/                # jQuery UI theme assets
├── scss/                  # SCSS source files (theme.scss, _tabler.scss, _designer.scss, etc.)
├── theme.json             # phpMyAdmin theme metadata
└── README.md
```

## Credits & Licenses

- **phpMyAdmin Base Theme**: From phpMyAdmin theme sources (`phpMyAdmin developers`), licensed under the **GNU General Public License v2.0 (GPL-2.0)**.
- **Tabler UI & Tabler Icons**: Uses design tokens, styles, and icons from [Tabler](https://tabler.io/) (`@tabler/core` & `@tabler/icons`, Copyright © Paweł Kuna), licensed under the **MIT License**.
- **Disclaimer**: All third-party trademarks, logos, and icons remain the property of their respective owners.

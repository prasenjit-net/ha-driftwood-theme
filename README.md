# Driftwood theme pack

Three themes for Home Assistant in one download. Each has light and dark modes and follows the Auto / Light / Dark setting in your profile.

| Theme | Look |
|---|---|
| **Driftwood** | Warm paper and charcoal neutrals, teal primary, amber accent, soft rounded cards |
| **Gecko** | Flat, hard-edged cards in True Black and Greptile Green with a lime accent, inspired by Greptile's brand |
| **Canopy** | Colorful and modern, inspired by the jungle: six matched accents, soft glow behind dashboards, rounded cards |

## Driftwood

![Driftwood light mode](https://raw.githubusercontent.com/prasenjit-net/ha-driftwood-theme/main/images/preview-light.png)

![Driftwood dark mode](https://raw.githubusercontent.com/prasenjit-net/ha-driftwood-theme/main/images/preview-dark.png)

- Rounded 18 px cards with a hairline border and a soft shadow
- Teal toggles and buttons, amber accent, warm lamp color for lights that are on

## Gecko

![Gecko dark mode](https://raw.githubusercontent.com/prasenjit-net/ha-driftwood-theme/main/images/preview-gecko-dark.png)

![Gecko light mode](https://raw.githubusercontent.com/prasenjit-net/ha-driftwood-theme/main/images/preview-gecko-light.png)

- Colors from Greptile's published brand palette: True Black, Greptile Green, Gecko lime, Basalt, Sandbank, Tree Frog, Newt, Bloom, Pond and Sky
- Flat cards with 4 px corners, a thin border and no shadow
- Dark mode uses the bright brand green; light mode uses a deeper shade of it so text and toggles stay readable on white
- Uses DM Sans and Space Mono when they're loaded (see [Fonts for Gecko](#fonts-for-gecko)), otherwise falls back to Roboto

Gecko is a fan-made theme and isn't affiliated with or endorsed by Greptile.

## Canopy

![Canopy dark mode](https://raw.githubusercontent.com/prasenjit-net/ha-driftwood-theme/main/images/preview-canopy-dark.png)

![Canopy light mode](https://raw.githubusercontent.com/prasenjit-net/ha-driftwood-theme/main/images/preview-canopy-light.png)

- Six jungle accents: Parrot green, Lagoon blue, Orchid, Hibiscus, Mango and Banana. In each mode they share the same lightness and color intensity (picked in OKLCH), so they look like one family
- Each kind of device gets its own color: lights in Banana or Mango, fans and vacuums in Lagoon, media players and covers in Orchid, locks in Parrot (locked) or Hibiscus (unlocked), heating in Mango or Hibiscus, cooling in Lagoon
- Leaf-tinted neutrals and a soft canopy glow behind dashboards (`lovelace-background`)
- Rounded 22 px cards with a hairline border and a soft green-tinted shadow

## Shared features

- Form fields styled with the 2026 frontend tokens (`ha-color-form-background`), so text boxes don't turn white in dark mode
- Matching sidebar, header, dialogs, tables and code editor
- Text contrast meets WCAG AA in both modes

## Installation

### Home Assistant 2026.11 and later (Marketplace)

1. Go to **Settings → Marketplace**.
2. Select **Add from link** and enter `prasenjit-net/ha-driftwood-theme`. If asked for a type, choose **Theme**.
3. Open **Driftwood Theme Pack** and select **Download**. This installs all three themes.
4. Go to your **Profile → Theme**, choose **Driftwood**, **Gecko** or **Canopy**, then choose Auto, Light or Dark.

Once the pack is listed in the default catalog, you can search for it in the Marketplace instead of adding the link.

### Home Assistant 2026.10 and earlier (HACS)

1. Open **HACS**, select the **⋮** menu in the top right, then **Custom repositories**.
2. Enter `https://github.com/prasenjit-net/ha-driftwood-theme`, choose the type **Theme**, and select **Add**.
3. Search for **Driftwood Theme Pack** in HACS and select **Download**.
4. Run **Frontend: Reload themes** from **Developer tools → Actions** (or restart).
5. Go to your **Profile → Theme** and choose **Driftwood**, **Gecko** or **Canopy**.

### Manual

1. Copy `themes/driftwood.yaml` into the `themes` folder in your Home Assistant configuration folder.
2. Run **Frontend: Reload themes** or restart Home Assistant.
3. Go to your **Profile → Theme** and choose **Driftwood**, **Gecko** or **Canopy**.

### Required configuration

Themes need this in `configuration.yaml`. Home Assistant adds it to new installations; if it's missing, add it and restart once:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

## Fonts for Gecko

Home Assistant doesn't load web fonts by itself. To see Gecko with DM Sans and Space Mono:

1. Go to **Settings → Dashboards**, select the **⋮** menu, then **Resources**.
2. Select **Add resource**, choose **Stylesheet**, and enter:
   ```
   https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;700&family=Space+Mono&display=swap
   ```
3. Refresh the page.

Without this, Gecko uses Roboto and everything else still works.

## Set a theme as the default for everyone

To use a theme for every user and device (change `Driftwood` to `Gecko` or `Canopy` if you prefer), create an automation that runs when Home Assistant starts:

```yaml
alias: Set Driftwood theme
triggers:
  - trigger: homeassistant
    event: start
actions:
  - action: frontend.set_theme
    data:
      name: Driftwood
      mode: light
  - action: frontend.set_theme
    data:
      name: Driftwood
      mode: dark
```

## Customizing

Every color is a plain variable in `themes/driftwood.yaml`, which holds all three themes. In each theme, shared values sit at the top, and the light and dark values sit under `modes`. To change the main color, edit `primary-color` in both modes. Your changes are replaced when you update the theme, so keep a copy if you edit it.

## License

[MIT](LICENSE)

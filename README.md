# Driftwood

A warm, calm theme for Home Assistant: warm paper and charcoal neutrals, a teal primary color and an amber accent. It has light and dark modes and follows the Auto / Light / Dark setting in your profile.

![Driftwood light mode](https://raw.githubusercontent.com/prasenjit-net/ha-driftwood-theme/main/images/preview-light.png)

![Driftwood dark mode](https://raw.githubusercontent.com/prasenjit-net/ha-driftwood-theme/main/images/preview-dark.png)

## Features

- Light and dark modes in one theme, using the `modes` block
- Rounded 18 px cards with a hairline border and a soft shadow
- Form fields styled with the 2026 frontend tokens (`ha-color-form-background`), so text boxes don't turn white in dark mode
- Matching sidebar, header, dialogs, tables and code editor
- Text contrast meets WCAG AA in both modes

## Installation

### Home Assistant 2026.11 and later (Marketplace)

1. Go to **Settings → Marketplace**.
2. Select **Add from link** and enter `prasenjit-net/ha-driftwood-theme`. If asked for a type, choose **Theme**.
3. Open **Driftwood** and select **Download**.
4. Go to your **Profile → Theme**, choose **Driftwood**, then choose Auto, Light or Dark.

Once Driftwood is listed in the default catalog, you can search for it in the Marketplace instead of adding the link.

### Home Assistant 2026.10 and earlier (HACS)

1. Open **HACS**, select the **⋮** menu in the top right, then **Custom repositories**.
2. Enter `https://github.com/prasenjit-net/ha-driftwood-theme`, choose the type **Theme**, and select **Add**.
3. Search for **Driftwood** in HACS and select **Download**.
4. Run **Frontend: Reload themes** from **Developer tools → Actions** (or restart).
5. Go to your **Profile → Theme** and choose **Driftwood**.

### Manual

1. Copy `themes/driftwood.yaml` into the `themes` folder in your Home Assistant configuration folder.
2. Run **Frontend: Reload themes** or restart Home Assistant.
3. Go to your **Profile → Theme** and choose **Driftwood**.

### Required configuration

Themes need this in `configuration.yaml`. Home Assistant adds it to new installations; if it's missing, add it and restart once:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

## Set Driftwood as the default for everyone

To use Driftwood for every user and device, create an automation that runs when Home Assistant starts:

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

Every color is a plain variable in `themes/driftwood.yaml`. Shared values sit at the top, and the light and dark values sit under `modes`. To change the main color, edit `primary-color` in both modes. Your changes are replaced when you update the theme, so keep a copy if you edit it.

## License

[MIT](LICENSE)

# Christmas Theme for Home Assistant

A festive Christmas theme featuring festive red and green colors with optional background image support.

## Setup Instructions

### 1. Install the Theme

The Christmas theme is located in `/themes/christmas/christmas.yaml`

**Option A: Automatic Installation (via HACS)**
- Add this repository to HACS
- Search for "Christmas" theme
- Install and restart Home Assistant

**Option B: Manual Installation**
1. Copy the `christmas` folder to your Home Assistant `themes` directory
2. Ensure your `configuration.yaml` includes:
   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```
3. Restart Home Assistant
4. Go to **Settings → Appearance → Themes** and select "Christmas"

### 2. Add Background Image (Optional)

The Christmas theme supports a background image. To add it:

#### Create the Images Directory

In your Home Assistant configuration folder, create the following directory structure:

```
<home-assistant-config>/
├── www/
│   └── christmas/
│       └── christmas-bg.webp
├── themes/
│   └── christmas/
│       └── christmas.yaml
└── configuration.yaml
```

#### Copy the Background Image

Copy the `julradio.webp` file from the theme folder to:
```
<home-assistant-config>/www/christmas/christmas-bg.webp
```

> **Note:** The `www` folder is exposed to Home Assistant's web server via `/local/` URL path.

#### Verify the Setup

After copying the image:
1. Restart Home Assistant (or reload themes via Developer Tools → YAML → Frontend)
2. The Christmas theme should now display the festive background

### 3. File Structure Reference

Your final Home Assistant configuration should look like:

```
config/
├── www/                          # Served at /local/ in Home Assistant
│   └── christmas/
│       └── christmas-bg.webp     # Background image for the theme
├── themes/
│   ├── rose-pine/
│   ├── rose-pine-moon/
│   └── christmas/
│       └── christmas.yaml
├── configuration.yaml
└── ...other files
```

## Theme Features

- **Dark Mode**: Deep burgundy background with bright red accents and festive green highlights
- **Light Mode**: Light cream background with darker red text and green accents
- **Festive Colors**:
  - Primary Red: `rgb(228, 0, 20)` (dark) / `rgb(191, 0, 15)` (light)
  - Festive Green: `rgb(5, 223, 114)` (dark) / `rgb(1, 102, 48)` (light)
  - Gold Accent: `rgb(237, 178, 0)`
  - Blue Accent: `rgb(20, 71, 230)`

## Customization

To customize the background image:

1. Edit `themes/christmas/christmas.yaml`
2. Find the `lovelace-background` lines (around line 10 and 134)
3. Change the path from `/local/images/christmas-bg.webp` to your custom image location:
   ```yaml
   lovelace-background: url('/local/images/your-custom-image.webp') center / cover no-repeat fixed
   ```

## Troubleshooting

### Background image not showing:
- Ensure the image file exists in `www/images/christmas-bg.webp`
- Check that Home Assistant has permission to read the file
- Verify `/local/` path works by visiting `http://your-ha-url:8123/local/images/christmas-bg.webp` in your browser
- Clear browser cache and restart Home Assistant

### Theme not applying:
- Ensure `frontend: themes: !include_dir_merge_named themes` is in `configuration.yaml`
- Restart Home Assistant after making changes
- Check Home Assistant logs for YAML errors

## Mushroom Custom Card Support

This theme includes full support for Mushroom custom cards with festive styling throughout.

## Additional Resources

- [Home Assistant Themes Documentation](https://www.home-assistant.io/docs/frontend/custom-ui/themes/)
- [Rosé Pine Theme](https://rosepinetheme.com/) - Base theme inspiration

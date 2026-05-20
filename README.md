# myxiadaoforadmob-remote-config

Static config hosting for myxiadaoforAdmob via GitHub Pages.

## Structure

- `docs/app_config.json`: Remote runtime ads config consumed by `AdvertisingSample` and `AdsOrchestrator`.
- `docs/cross_promo/config.json`: Cross-promo data for the More Games panel.
- `docs/cross_promo/icons/`: Hosted PNG icons referenced by the cross-promo config.
- `.nojekyll`: Disables Jekyll processing so raw JSON and PNG files are served directly.

## GitHub Pages Base URL

If this repository is created under the `gxhdky2345` account with the exact repo name `myxiadaoforadmob-remote-config`, the expected Pages base URL is:

`https://gxhdky2345.github.io/myxiadaoforadmob-remote-config/`

## Important URLs

- App config: `https://gxhdky2345.github.io/myxiadaoforadmob-remote-config/app_config.json`
- Cross promo config: `https://gxhdky2345.github.io/myxiadaoforadmob-remote-config/cross_promo/config.json`

## Publish

1. Create a public GitHub repository named `myxiadaoforadmob-remote-config`.
2. Copy this folder's contents to the repository root.
3. In GitHub Pages settings, publish from the `main` branch `/docs` folder.
4. Push changes to `main`.

After Pages finishes publishing, the game will load `app_config.json` from the URL configured in `AdvertisingSample`.

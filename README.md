# Amber for WhatsApp Web

Dark userstyle for WhatsApp Web with the amber palette of
[FoxOne](https://github.com/Firnschnee/FoxOne) and
[BirdOne](https://github.com/Firnschnee/BirdOne): warm Gruvbox greys, amber accent,
dark ink on amber surfaces. Sister of the Amber themes for Standard Notes and Spicetify.

It only recolours WhatsApp's own dark theme, so the layout stays the same.

## Install

1. Install [Stylus](https://github.com/openstyles/stylus) in your browser.
2. Open `amber.user.css` (raw) in that browser. Stylus shows its install page.
3. In WhatsApp Web, set Settings > Chats > Theme to "Dark".

Works the same in an installed web app window (for example Edge: Apps > Install
this site as an app), because extensions run there too.

## When colours break after a WhatsApp update

WhatsApp builds its CSS with StyleX, so most class and variable names are hashes.
The style depends on three things, in order of how likely they are to change:

1. Hashed `:root` tokens (last block). Stale names do nothing, they don't break anything.
2. The companion class `.xoeyzqq` that every WDS theme variant carries. If the
   `--WDS-*` colours stop applying, search the JS bundle for `WDSDarkTheme` and take
   the new class from there.
3. The `dark` class on `body` and the `--WDS-*` variable names. These are stable.

## Licence

MIT

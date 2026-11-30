# Europa

A calm graphite theme for [Omarchy](https://omarchy.org) with an ice-white accent, glassy panels and soft rounded windows. Named after Jupiter's icy moon, a white shell crossed by dark lines, and inspired by [Pond](https://www.butterfly.so/pond).

![Europa on Omarchy: a workspace over the Europa wallpaper, the launcher, calendar, emoji picker, Bluetooth panel, palette and wallpapers](docs/bento.jpg)

## Install

```sh
omarchy-theme-install https://github.com/donnes/omarchy-europa-theme
```

Omarchy doesn't load Lua from a theme it installs, so that gives you the colors, shell styling and wallpapers, but not the window gaps, rounding and shadows from `hyprland.lua`. For the full look, clone the theme yourself and link it:

```sh
git clone https://github.com/donnes/omarchy-europa-theme ~/omarchy-europa-theme
rm -rf ~/.config/omarchy/themes/europa
ln -s ~/omarchy-europa-theme ~/.config/omarchy/themes/europa
omarchy-theme-set europa
```

## What it changes

- **Palette:** graphite backgrounds, a cool blue-white foreground and pastel terminal colors. The accent is ice white (`#e1ebf7`).
- **Shell:** translucent bar, menus, launcher and notifications, with quiet hover and focus states.
- **Hyprland** (linked install only): 12px outer and 6px inner gaps, 14px rounded corners, soft shadows and blur behind menus and notifications.
- **Wallpapers:** Europa's ice crescent against Jupiter's night side, and two dark space walls of light streaks, Ringrise and Blue Lagrange.

The screenshot shows the bar on the left edge, which is a shell setting rather than part of the theme.

## Other accents

`variants/` holds five more accents, each a full theme: Lime (`#cef058`), Seafoam (`#8fd8d2`), Periwinkle (`#93b6f2`), Apricot (`#ff9f67`) and Purple (`#cba6f7`). With the clone from the full install above, link one as its own theme and give it the wallpapers:

```sh
ln -s ~/omarchy-europa-theme/variants/lime ~/.config/omarchy/themes/europa-lime
mkdir -p ~/.config/omarchy/backgrounds/europa-lime
cp ~/omarchy-europa-theme/backgrounds/* ~/.config/omarchy/backgrounds/europa-lime/
omarchy-theme-set europa-lime
```

## Credits

- Europa, Ringrise and Blue Lagrange were made with OpenAI's image generation and upscaled to 4K with [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN).

## License

The theme files and wallpapers are MIT licensed.

# Omarchy Dock

The app dock from [Omarchy](https://omarchy.org), with a small dot under every open app. The dot is hollow while the app has a minimized window.

<img src="screenshots/dock.png" width="580" alt="The dock, with filled dots under four open apps and a hollow one under the terminal, which has a minimized window">

Super+M minimizes a window; clicking the app in the dock brings it back.

The dot sits on the screen-edge side of the icon wherever the dock is: under it at the bottom, beside it on the left or right, above it at the top. It takes its colour from the theme.

## Install

```bash
omarchy plugin add https://github.com/h0pped/omarchy-dock.git --enable
```

This turns Omarchy's own dock off. The settings stay the same: pinned apps, position and visibility are still read from `dock` in `~/.config/omarchy/shell.json`.

## Remove

```bash
omarchy plugin disable h0pped.dock
omarchy plugin remove h0pped.dock
```

Omarchy's own dock comes back.

## What is different

It is a copy of the dock in Omarchy 4.6.3, so later changes to that one don't arrive here by themselves. The first commit is the unchanged original; everything after it is what this version changes:

- `DockWindow.qml` draws the dot.
- `Dock.qml` reads `shell.json` and keeps the list of apps itself, because the shell hands those only to its own dock.

## Licence

[MIT](LICENSE), like Omarchy, which most of this code comes from.

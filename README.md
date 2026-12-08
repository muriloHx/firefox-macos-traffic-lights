# macOS-style window buttons for Firefox (Linux)

A `userChrome.css` theme that turns Firefox's minimize, maximize/restore, and close buttons into macOS-style "traffic lights" while keeping them on the right.

## What it changes

- 16 px circles with 10 px gaps between them.
- Classic macOS colors: red for close, yellow for minimize, and green for maximize/restore.
- `×`, `−`, and `+` glyphs appear on hover.
- Unfocused windows: the buttons turn gray.
- The buttons stay on the right and keep the order defined by your desktop's GTK decoration layout (minimize, maximize, close).

## Requirements

- Firefox **140 or newer** on Linux. Starting with that version, Firefox draws its own title bar buttons, which is what makes them styleable with CSS.
- The `toolkit.legacyUserProfileCustomizations.stylesheets` preference set to `true`.

## Installation

1. Open `about:support` in Firefox and click **Open Directory** next to *Profile Directory*.
2. Create a folder named `chrome` inside the profile if it doesn't already exist.
3. Copy `userChrome.css` into that folder.
4. Open `about:config`, search for `toolkit.legacyUserProfileCustomizations.stylesheets`, and make sure it is set to `true`.
5. Close all Firefox windows and reopen the browser.

### Quick install (terminal)

```bash
PROFILE="$HOME/.mozilla/firefox/YOUR_PROFILE"
mkdir -p "$PROFILE/chrome"
cp userChrome.css "$PROFILE/chrome/userChrome.css"
```

> Some distributions use a different path, such as `~/.config/mozilla/firefox/YOUR_PROFILE`. Check the exact path in `about:support`.

## Customization

The colors are CSS variables at the top of the file:

```css
--mac-close-bg: #FF605C;
--mac-min-bg: #FFBD44;
--mac-max-bg: #00CA4E;
```

The size and spacing are adjustable too:

```css
.titlebar-buttonbox {
  --titlebar-button-size: 13px;
  --titlebar-button-spacing: 5px;
  --titlebar-button-end-spacing: 10px;
}
```

### Hover

This theme shows the glyph only on the button under the cursor. In original macOS, the three buttons share the hover state and reveal all glyphs together. To restore that behavior, move the `:hover` from the individual buttons (`.titlebar-close:hover`, `.titlebar-min:hover`, etc.) to the container (`.titlebar-buttonbox:hover`).

## Notes

- `widget.gtk.non-native-titlebar-buttons.enabled` no longer has any effect in Firefox 140+ and does not need to be changed.
- If Firefox is using the system title bar (drawn by KDE, GNOME, etc.), this CSS will not apply. The buttons must be drawn by Firefox itself.
- Tested with Firefox 161.0.1 on KDE Plasma (Wayland), running CachyOS.

## Credits

Visual inspired by macOS and the WhiteSur theme for KDE. Not affiliated with Apple or Mozilla.

# Changelog

## 2026.06.22

### What Changed
- Initial package. Ships Kiro's default Kitty terminal config (Tokyo Night) via
  `/etc/skel/.config/kitty/kitty.conf`, using Kiro's Tokyo Night terminal scheme.

### Technical Details
- Config delivered to `/etc/skel` so only newly created users inherit it; existing
  users are untouched (same delivery model as `kiro-shells`).
- Tokyo Night palette, `Hack Nerd Font Mono` 14 (regular/bold/italic/bold-italic),
  0.8 opacity, blur off, 100×30 window, 10px padding, 50000-line scrollback,
  `F11` fullscreen.
- Window size uses Kitty cell units (`100c` × `30c`) to match Alacritty's
  columns/lines geometry.

### Files Modified
- README.md, CHANGELOG.md, CLAUDE.md (created)
- etc/skel/.config/kitty/kitty.conf (created)

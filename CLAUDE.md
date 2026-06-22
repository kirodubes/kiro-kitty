# CLAUDE.md — kiro-kitty

## Project overview

See [README.md](./README.md) for the user-facing description. Ships Kiro's default
Kitty terminal config (Tokyo Night) to `/etc/skel/.config/kitty/kitty.conf`.

## Current state

Standard Kiro scaffold (`setup.sh`, `up.sh`) plus the three required markdown files
and the single config payload under `etc/skel/`.

## Patterns & decisions

- Config ships to `/etc/skel` (new users only) — same model as [kiro-shells]; never
  to `/etc/xdg`, because a terminal config belongs in the user's home.
- Tokyo Night palette is kept in sync with the Alacritty and Ghostty configs — change
  all three together if the scheme is updated.
- Window geometry uses Kitty cell units (`100c` × `30c`) to mirror Alacritty's
  columns/lines.
- Bash scripts follow the canonical `up.sh` / `setup.sh` template from Kiro-HQ.

## Companion

- [kiro-ghostty](https://github.com/kirodubes/kiro-ghostty) — matching Ghostty config.

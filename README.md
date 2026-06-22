<p align="center">
  <img src="kiro.jpg" alt="Kiro" width="220" />
</p>

# kiro-kitty

Kiro's default [Kitty](https://sw.kovidgoyal.net/kitty/) terminal config — a Tokyo
Night colour scheme with sensible window, font and scrollback defaults, dropped into
`/etc/skel` so every newly created user inherits it.

## What's in this repo

- `etc/skel/.config/kitty/kitty.conf` — the Kitty config that lands in
  `/etc/skel/.config/kitty/` and is copied into each new user's home.
- `setup.sh`, `up.sh` — standard Kiro bash scaffold.

## What it sets

- Tokyo Night palette (16 colours + indexed extras 16/17).
- `Hack Nerd Font Mono` at size 14 (regular / bold / italic / bold-italic).
- 80%-opacity window, blur off, 100×30 initial size, 10px padding.
- 50000-line scrollback and `F11` to toggle fullscreen.

## Installation

### From `nemesis_repo` (recommended)

```ini
[nemesis_repo]
SigLevel = Never
Server = https://erikdubois.github.io/$repo/$arch
```

```bash
sudo pacman -Syu
sudo pacman -S kiro-kitty
```

You'll also need the terminal itself:

```bash
sudo pacman -S kitty
```

### Manual

```bash
git clone https://github.com/kirodubes/kiro-kitty.git
cd kiro-kitty
sudo cp -r etc/skel/. /etc/skel/
```

Existing users can pull the config into their own home:

```bash
cp -rT /etc/skel ~/
```

## Companion repos

- [kiro-ghostty](https://github.com/kirodubes/kiro-ghostty) — matching Tokyo Night config for the Ghostty terminal.

## Websites

Information : https://kiroproject.be

## Social Media

Youtube : https://www.youtube.com/erikdubois

<!-- KIRO-FUNDING-FOOTER:START — managed by Kiro-HQ/cascade-readme-footer.sh -->
## Help fund Kiro

Everything I build here stays free and open — always. If Kiro or any of these
tools have ever saved you time or taught you something, a small monthly
contribution helps keep the work going. Donations target break-even, nothing
more — the core always stays free for everyone.

- GitHub Sponsors: https://github.com/sponsors/erikdubois
- Patreon: https://www.patreon.com/c/kiroproject
- YouTube memberships: https://www.youtube.com/@ErikDubois/join
- Ko-fi: https://ko-fi.com/erikdubois
- PayPal: https://www.paypal.me/erikdubois
<!-- KIRO-FUNDING-FOOTER:END -->

## License

See [LICENSE](./LICENSE).

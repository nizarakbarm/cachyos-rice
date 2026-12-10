# Provenance

Where the configs come from, so you can decide what to trust.

## This fork

- Fork of [`mejivith/cachyos-rice`](https://github.com/mejivith/cachyos-rice), forked at
  commit `1e1daed` (2026-11-05), MIT.
- Changes in this fork are listed in `git log` and in the "Fork changes" section of the README.

## The Niri configs are CachyOS's

The upstream repo's `niri/` tree is a recolour of the config that ships inside CachyOS's
signed package `cachyos-niri-noctalia`, installed under `/etc/skel/.config/`. It is not
written from scratch.

| Repo file | Diff lines vs `/etc/skel/.config/` |
|---|---|
| `niri/cfg/autostart.kdl` | 0 — identical |
| `niri/cfg/display.kdl` | 0 — identical |
| `noctalia/config.toml` | 0 — identical |
| `niri/cfg/input.kdl` | 6 |
| `niri/cfg/layout.kdl` | 14 |
| `niri/cfg/animation.kdl` | 18 |
| `niri/cfg/rules.kdl` | 18 |
| `niri/config.kdl` | 18 (mostly the machine-specific output block) |
| `niri/cfg/keybinds.kdl` | 62 |

Added on top by the upstream author: `niri/noctalia.kdl` (Kanagawa colours), `kitty/`,
`fastfetch/`, `wallpapers/`, `assets/`, `screenshots/`.

## Consequence

You do not need this repository to get the Niri setup. CachyOS ships it, signed:

```bash
sudo pacman -S cachyos-niri-noctalia     # writes /etc/skel only, never your $HOME
cp -an /etc/skel/.config/niri /etc/skel/.config/noctalia ~/.config/
```

Use the fork for the colour work and the kitty/fastfetch configs; use the package for the
base layout.

## Re-derive the table yourself

```bash
pkg=$(pacman -Sp cachyos-niri-noctalia | tail -1)
curl -sSL -H 'User-Agent: pacman/7.0.0 (Linux x86_64) libalpm/15.0.0' -o /tmp/rice.pkg.tar.zst "$pkg"
bsdtar -xf /tmp/rice.pkg.tar.zst -C /tmp/rice etc/skel
for f in $(cd niri && find . -name '*.kdl'); do
  diff -u "/tmp/rice/etc/skel/.config/niri/${f#./}" "niri/${f#./}" | grep -c '^[+-][^+-]'
done
```

If the package version moved, the numbers move with it. The package's `.INSTALL` only
prints notices; it writes nothing to any home directory.

## License and credit

Upstream MIT. Base configs are CachyOS's, packaged by `CachyOS <admin@cachyos.org>`.
Compositor: [Niri](https://github.com/YaLTeR/niri), shell:
[Noctalia](https://github.com/noctalia-dev/noctalia-shell), palette:
[Kanagawa](https://github.com/rebelot/kanagawa.nvim).

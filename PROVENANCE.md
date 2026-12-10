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

Measured against `cachyos-niri-noctalia` 1.4.0-1 with
`diff <pkg-file> <repo-file> | grep -c '^[<>]'` — both sides of every hunk, blank lines
included (`diff -u` plus `grep -c '^[+-][^+-]'` silently drops them and undercounts: 12
instead of 18 for `config.kdl`). A snapshot, not a contract: re-run it after any config edit.

| Repo file | Diff lines vs `/etc/skel/.config/` |
|---|---|
| `niri/cfg/autostart.kdl` | 0 — identical |
| `niri/cfg/display.kdl` | 0 — identical |
| `noctalia/config.toml` | 0 — identical |
| `niri/cfg/input.kdl` | 6 |
| `niri/cfg/misc.kdl` | 10 — indentation, plus the cursor theme |
| `niri/config.kdl` | 18 — the `output` block, `workspace` list, final `include` |
| `niri/cfg/layout.kdl` | 14 |
| `niri/cfg/animation.kdl` | 18 |
| `niri/cfg/rules.kdl` | 18 |
| `niri/cfg/keybinds.kdl` | 62 |

`niri/noctalia.kdl` is not part of the package at all; it was added on top by the upstream
author (Kanagawa colours), together with `kitty/`, `fastfetch/`, `wallpapers/`, `assets/`,
`screenshots/`.

Added by this fork: `SECURITY.md`, `PROVENANCE.md`, `xdg-desktop-portal/niri-portals.conf`
(extends the copy `niri` ships in `/usr/share`, it is not from the CachyOS package),
`.github/workflows/validate.yml`.

## Consequence

You do not need this repository to get the Niri setup. CachyOS ships it, signed:

```bash
sudo pacman -S cachyos-niri-noctalia     # writes /etc/skel only, never your $HOME
cp -an /etc/skel/.config/niri /etc/skel/.config/noctalia ~/.config/
```

Use the fork for the colour work and the kitty/fastfetch configs; use the package for the
base layout.

## Re-derive the table yourself

Run from the repo root:

```bash
repo=$PWD
mkdir -p /tmp/rice
pkg=$(pacman -Sp cachyos-niri-noctalia | tail -1)
curl -sSL -H 'User-Agent: pacman/7.0.0 (Linux x86_64) libalpm/15.0.0' -o /tmp/rice.pkg.tar.zst "$pkg"
bsdtar -xf /tmp/rice.pkg.tar.zst -C /tmp/rice etc/skel
skel=/tmp/rice/etc/skel/.config
for f in $(cd "$skel" && find niri -name '*.kdl' | sort); do
  printf '%3s  %s\n' "$(diff "$skel/$f" "$repo/$f" | grep -c '^[<>]')" "$f"
done
printf '%3s  %s\n' "$(diff "$skel/noctalia/config.toml" "$repo/noctalia/config.toml" | grep -c '^[<>]')" noctalia/config.toml
```

If the package version moved, the numbers move with it. The `-H 'User-Agent: pacman…'`
matters: some CachyOS mirrors serve a JavaScript challenge page to a plain `curl`, and you
would extract an HTML file.

The package ships no `.INSTALL` script (`bsdtar -tf /tmp/rice.pkg.tar.zst | grep INSTALL`
prints nothing). Its payload touches `/etc/skel` and `/etc/dconf`; nothing in a home
directory.

## License and credit

Upstream MIT. Base configs are CachyOS's, packaged by `CachyOS <admin@cachyos.org>`.
Compositor: [Niri](https://github.com/YaLTeR/niri), shell:
[Noctalia](https://github.com/noctalia-dev/noctalia-shell), palette:
[Kanagawa](https://github.com/rebelot/kanagawa.nvim).

# Security notes

This repository is a set of **text config files**. It ships no code, so the only
thing it can execute is what a config file tells a program to run.

Verified by hand on the fork commit:

```bash
git ls-files | wc -l                                   # files
git ls-files '*.sh' '*.fish' 'PKGBUILD' 'Makefile'     # must print nothing
file $(git ls-files)
```

## What is in here

| Question | Answer |
|---|---|
| Install scripts | none |
| `PKGBUILD` / build step | none |
| Binaries or archives | none — only `.kdl`, `.toml`, `.conf`, `.jsonc`, `.md`, `.svg`, `.png`, `.jpg`, plus `.gitignore` and `LICENSE` |
| AUR packages | none requested |
| `curl … \| sh` or `eval` | none |
| Network access during install | none |
| Files written outside `~/.config/{niri,noctalia,kitty,fastfetch}` | none |

## What it does ask

The compositor runs commands from exactly two places. Both are plain text you can
read in one screen.

`niri/cfg/autostart.kdl`

```kdl
spawn-at-startup "noctalia"
```

`niri/cfg/keybinds.kdl` — `spawn` of `kitty`, `firefox`, `nautilus` and `noctalia msg …`
subcommands. If you would not run one of those, edit that line before you copy anything.

Noctalia itself is a compiled package that depends on `curl` and `git`. That is a
capability of the shell, not of this repository.

## Where the packages come from

```bash
pacman -Si niri kitty fastfetch noctalia | grep -E 'Repository|Packager'
```

All four resolve in `extra` or `cachyos-extra-v4`, signed by an Arch or CachyOS
packager key already in your keyring. Nothing here needs `yay`, `paru`, or a
manually cloned `PKGBUILD`.

## Check before you copy

```bash
# 1. nothing executes
git ls-files '*.sh' '*.fish' 'PKGBUILD' 'Makefile'

# 2. nothing fetches: the only hits are the $schema hint in fastfetch/config.jsonc
#    and wiki links in comments
rg -n 'curl|wget|http://|https://|eval|base64|sudo|pkexec' --glob '!*.md' --glob '!*.svg'

# 3. see every command the config can start
rg -n 'spawn' niri/
```

## Rollback

```bash
backup=$(ls -d ~/.config-backup/*/ 2>/dev/null | tail -1)   # newest backup
[ -n "$backup" ] || { echo "no backup under ~/.config-backup, nothing restored"; exit 1; }
cp -a "$backup". ~/.config/
```

Or drop the session: remove `~/.config/niri` and log back into the desktop you
were using before. Nothing else was modified.

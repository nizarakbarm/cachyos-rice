<div align="center">

<img src="assets/banner.svg" alt="CachyOS rice with Niri, Noctalia and the Kanagawa Dragon color palette" width="100%">

<br>

<img src="assets/stack.svg" alt="Stack: CachyOS, Niri, Noctalia, Kitty, Fastfetch, Kanagawa Dragon" width="100%">

<br>

<img src="assets/pills.svg" alt="Wayland, dotfiles, MIT license, work in progress">

<br><br>

**[Preview](#preview)** &nbsp;·&nbsp; **[What's inside](#whats-inside)** &nbsp;·&nbsp; **[Structure](#structure)** &nbsp;·&nbsp; **[Install](#install)** &nbsp;·&nbsp; **[Palette](#palette)** &nbsp;·&nbsp; **[FAQ](#faq)**

</div>

<br>

My first proper Linux rice, built right after moving to **CachyOS**. It's a quiet **Wayland** desktop on the **Niri** scrollable-tiling compositor with the **Noctalia** shell, painted in **Kanagawa Dragon** colors: dark, a bit warm, nothing screaming for attention.

I wanted a setup that stays out of the way. The configs are split into small files, so you can steal single pieces without pulling in the whole thing.

> [!NOTE]
> Fork of [mejivith/cachyos-rice](https://github.com/mejivith/cachyos-rice). The Niri configs descend from CachyOS's own signed `cachyos-niri-noctalia` package, not from scratch — [PROVENANCE.md](PROVENANCE.md) shows the diff, so you can take the distro package instead of trusting a stranger's fork.

> [!NOTE]
> It's a work in progress. I'm new to ricing, so expect things to change as I figure out what I like.

<br>

<h2 id="preview"><img src="assets/h-preview.svg" alt="Preview" width="100%"></h2>

<div align="center">

<img src="screenshots/overview.png" alt="CavaTerminalLazyvimCmatrixOverview" width="100%">

<sub>Cmatrix - Terminal - Lazyvim - Cava</sub>

<br><br>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="screenshots/preview-desktop.png" alt="Niri overview desktop">
      <br><sub>Desktop Preview</sub>
    </td>
    <td width="50%" align="center">
      <img src="screenshots/preview-terminal.png" alt="Kitty terminal with Fastfetch on Kanagawa Dragon theme">
      <br><sub>Kitty + Fastfetch</sub>
    </td>
  </tr>
    <tr>
    <td width="50%" align="center">
      <img src="screenshots/preview-controlpanel.png" alt="Preview Control Center">
      <br><sub>Preview Control Center</sub>
    </td>
    <td width="50%" align="center">
      <img src="screenshots/preview-applauncher.png" alt="Preview AppLauncher">
      <br><sub>Preview App Launcher</sub>
    </td>
  </tr>
</table>

</div>

<!--
  More screenshots later? Drop the files into /screenshots and add another <tr> above:
  <tr>
    <td width="50%" align="center"><img src="screenshots/your-file.png" alt="Short description of what is on screen"><br><sub>Caption</sub></td>
    <td width="50%" align="center"><img src="screenshots/your-file-2.png" alt="Short description of what is on screen"><br><sub>Caption</sub></td>
  </tr>
-->

<br>

<h2 id="whats-inside"><img src="assets/h-inside.svg" alt="What's inside" width="100%"></h2>

| | |
|:--|:--|
| **OS** | [CachyOS](https://cachyos.org/), Arch-based, tuned for speed |
| **Compositor** | [Niri](https://github.com/YaLTeR/niri), a scrollable-tiling Wayland compositor |
| **Shell** | [Noctalia](https://github.com/noctalia-dev/noctalia-shell), bar, launcher, notifications and the rest |
| **Terminal** | [Kitty](https://sw.kovidgoyal.net/kitty/) |
| **System info** | [Fastfetch](https://github.com/fastfetch-cli/fastfetch) with a custom config |
| **Colors** | [Kanagawa Dragon](https://github.com/rebelot/kanagawa.nvim) |
| **Session** | Wayland |

### Why Niri?

Windows in Niri live on an endless horizontal strip instead of being squeezed into a grid. Opening a new window never resizes the ones you already have, you just scroll sideways. If you've never tried it, [the Niri README](https://github.com/YaLTeR/niri) is a good place to start.

<br>

<h2 id="structure"><img src="assets/h-structure.svg" alt="Structure" width="100%"></h2>

The Niri config is split into small files instead of one giant `config.kdl`, so it's easy to find things and easy to borrow only what you need.

```text
cachyos-rice/
├── niri/
│   ├── config.kdl          # entry point, just includes the rest
│   ├── noctalia.kdl        # Noctalia integration
│   └── cfg/
│       ├── animation.kdl
│       ├── autostart.kdl
│       ├── display.kdl
│       ├── input.kdl
│       ├── keybinds.kdl
│       ├── layout.kdl
│       ├── misc.kdl
│       └── rules.kdl
├── noctalia/
│   └── config.toml
├── xdg-desktop-portal/
│   └── niri-portals.conf   # screen share and file dialogs under niri
├── kitty/
│   ├── kitty.conf
│   └── themes/noctalia.conf
├── fastfetch/
│   └── config.jsonc
├── wallpapers/
│   └── wallpaper.jpg
└── screenshots/
```

<br>

<h2 id="install"><img src="assets/h-install.svg" alt="Install" width="100%"></h2>

> [!WARNING]
> These are my personal dotfiles and they're written for my machine. Monitor names, keybinds and autostart commands **will** need adjusting on yours. Read before you copy.

**1. Install the basics**

```bash
sudo pacman -S niri kitty fastfetch noctalia wl-clipboard brightnessctl playerctl
```

`wl-clipboard`, `brightnessctl` and `playerctl` are what the bar's clipboard, brightness and
media widgets call; without them those widgets render but do nothing.

`noctalia msg brightness-*` takes a **monitor** name, not a backlight device, and defaults to
the focused monitor — on a laptop plus external screen that means the brightness keys fail as
soon as the external output has focus. `noctalia msg brightness-down eDP-1` names it
explicitly.

All of them come from the Arch or CachyOS repos. There is **no AUR, no `curl | bash`, no build step and no script in this repo** — [SECURITY.md](SECURITY.md) lists what to check before you copy anything.

**2. Clone the repo**

```bash
git clone https://github.com/nizarakbarm/cachyos-rice.git
cd cachyos-rice
```

**3. Back up what you have**

```bash
backup=~/.config-backup/$(date +%F_%H%M%S)
mkdir -p "$backup"
for d in niri noctalia kitty fastfetch; do
  [ -d ~/.config/$d ] && cp -a ~/.config/$d "$backup/"
done
echo "rollback: cp -a $backup/. ~/.config/"
```

**4. Copy the configs you want**

```bash
cp -an niri noctalia kitty fastfetch ~/.config/
```

`-n` refuses to overwrite an existing file, so nothing of yours disappears silently. To replace a directory on purpose, delete it first (`rm -r ~/.config/niri`) so the command you ran says what you meant.

Only want the terminal? Copy just `kitty` and `fastfetch`. Only curious about the Niri layout? Take `niri/cfg/layout.kdl` and `animation.kdl`. Nobody says you need everything.

**5. Fix the machine-specific parts**

`niri/config.kdl` pins one output and one mode. Print yours:

```bash
niri msg outputs
```

`niri/cfg/keybinds.kdl` spawns `firefox` (<kbd>Mod</kbd>+<kbd>B</kbd>) and `nautilus` (<kbd>Mod</kbd>+<kbd>E</kbd>). Point them at what you actually run.

Screencast and screenshot go through `xdg-desktop-portal`. `niri` ships
`/usr/share/xdg-desktop-portal/niri-portals.conf`, which prefers `gnome;gtk;` — but the
gnome backend is Mutter-based and cannot run under niri, so out of the box OBS and
browser screen share find nothing. Install the backend that speaks niri's protocol:

```bash
sudo pacman -S --needed xdg-desktop-portal-wlr
mkdir -p ~/.config/xdg-desktop-portal
cp -n xdg-desktop-portal/niri-portals.conf ~/.config/xdg-desktop-portal/
```

The stock file also wants `gnome-keyring` for `Secret`. On a KDE-based install you already
have the replacement: `ksecretd` serves the same portal and `org.freedesktop.secrets`, and
`kwallet-pam` unlocks the wallet at login. The copy in this repo routes `Secret` to
`kwallet` instead, so `gnome-keyring` stays out. Change that line back if you do run it.

`xdg-desktop-portal/niri-portals.conf` keeps every key of the stock file and only routes
`ScreenCast` / `Screenshot` to `wlr` (niri implements `zwlr_screencopy_manager_v1`).
Check it resolved:

```bash
XDG_CURRENT_DESKTOP=niri dbus-run-session -- /usr/lib/xdg-desktop-portal --verbose 2>&1 |
  grep -i 'portal configuration\|Preferred'
```

The wallpaper lives in [`wallpapers/`](wallpapers). Set your own through Noctalia; it persists
per output in `settings.toml`:

```bash
noctalia msg wallpaper-set ~/Pictures/Wallpapers/mine.jpg    # every output
noctalia msg wallpaper-set DP-3 ~/Pictures/Wallpapers/mine.jpg
noctalia msg config-get wallpaper.fill_mode                  # crop is the default
```

**6. Give GTK and Qt apps the same dark theme**

`cfg/misc.kdl` sets `QT_QPA_PLATFORMTHEME "gtk3"`, so Qt apps follow the GTK theme instead of
Kvantum. The theme CachyOS ships with this rice is the libadwaita GTK3 port:

```bash
sudo pacman -S --needed adw-gtk-theme
gsettings set org.gnome.desktop.interface gtk-theme adw-gtk3-dark
```

Pair it with a dark icon theme, since the icon setting is separate from the theme and often
defaults to a light set:

```bash
gsettings set org.gnome.desktop.interface icon-theme Papirus-Dark
```

Qt and KDE apps read their own settings file, not gsettings:

```bash
kwriteconfig6 --file kdeglobals --group Icons --key Theme Papirus-Dark
```

The GTK settings are per user, not per session, so GTK apps in your KDE session change too. If you
want Qt apps styled by Kvantum instead, set `QT_QPA_PLATFORMTHEME "kvantum"` in `cfg/misc.kdl`
and skip this step — but then GTK and Qt apps will not match each other.

The cursor is a separate setting: `cfg/misc.kdl` declares
`xcursor-theme "capitaine-cursors"`, which CachyOS ships, but GTK apps read
`org.gnome.desktop.interface cursor-theme` instead. If those disagree you get two cursors in
one session. Check the pair and make them match:

```bash
gsettings get org.gnome.desktop.interface cursor-theme
grep xcursor-theme ~/.config/niri/cfg/misc.kdl
```

**7. Log out and back in** if you replaced your Niri config. Before you do, make sure Niri can parse it:

```bash
niri validate
```

Your current desktop is untouched: Niri adds a session at the login screen, it does not remove one.

<br>

<h2 id="palette"><img src="assets/h-palette.svg" alt="Palette" width="100%"></h2>

I'm using the [Kanagawa Dragon](https://github.com/rebelot/kanagawa.nvim) variant. Here's the palette I built the look around:

<img src="assets/palette.svg" alt="Kanagawa Dragon color palette with hex codes" width="100%">

<br>

<h2 id="faq"><img src="assets/h-faq.svg" alt="FAQ" width="100%"></h2>

<details>
<summary><b>Will this work on Arch, Fedora or another distro?</b></summary>
<br>
Probably, yes. As far as I know nothing in here is CachyOS-specific. If Niri, Kitty, Fastfetch and Noctalia run on your system, the configs should too. The only thing that changes between distros is how you install the packages.
</details>

<details>
<summary><b>Is this a Hyprland rice?</b></summary>
<br>
No, it's Niri. It's a different kind of compositor: scrollable tiling instead of a classic grid. If you're coming from Hyprland, the keybind and layout files are the best place to see how the two differ.
</details>

<details>
<summary><b>Which Noctalia version is this for?</b></summary>
<br>
The one I'm running at the time of writing. Noctalia moves fast, so if something looks off, check the config format in <a href="https://github.com/noctalia-dev/noctalia-shell">their repo</a> first.
</details>

<details>
<summary><b>Why do windows have no titlebar or close button?</b></summary>
<br>
<code>cfg/misc.kdl</code> sets <code>prefer-no-csd</code>, which asks clients not to draw their own
decorations, and Niri draws none of its own either — in a tiling layout a titlebar is wasted
space. Close with the compositor instead:

| Action | Binding |
|---|---|
| Close the focused window | <kbd>Mod</kbd>+<kbd>Q</kbd> |
| Close a terminal tab / split | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>W</kbd> |
| Close the window from inside the app | <kbd>Alt</kbd>+<kbd>F4</kbd> (unbound in Niri, so it reaches the app) |

Want the decorations back anyway? <code>window-decoration = client</code> in the terminal's own
config forces a client-side header bar, but Niri will still tile it.
</details>

<details>
<summary><b>How do I make the bar auto-hide?</b></summary>
<br>
Noctalia keeps bar state in <code>~/.local/state/noctalia/settings.toml</code>, not in the
<code>config.toml</code> this repo ships. Set it through IPC so that file stays consistent:

```bash
noctalia msg config-set bar.default.auto_hide true
noctalia msg config-set bar.default.auto_hide_delay_ms 300        # optional grace period
noctalia msg config-set bar.default.auto_hide_reserve_space true  # gap only while visible
```

Smart mode hides only when the active workspace has windows and stays visible on an empty
one. It needs <code>auto_hide</code> off:

```bash
noctalia msg config-set bar.default.auto_hide false
noctalia msg config-set bar.default.smart_auto_hide true
```

Runtime only, never written to the config: <code>noctalia msg bar-hide</code>,
<code>bar-show</code>, <code>bar-toggle</code>, <code>bar-reserve-toggle</code>, and
<code>bar-layer-set overlay</code> to peek the bar above a fullscreen window. Per-monitor
overrides go under <code>[bar.default.monitor."DP-3"]</code> in the same file.
</details>

<details>
<summary><b>Can I use your wallpaper?</b></summary>
<br>
Sure, grab it from <a href="wallpapers"><code>wallpapers/</code></a>.
</details>

<br>

<h2 id="fork"><a href="#fork">#</a> Fork changes</h2>

This fork keeps the look and removes the parts that made the upstream repo awkward to trust or to install.

| Change | Why |
|---|---|
| `fastfetch/config.jsonc` uses the built-in `CachyOS` logo | the shipped config pointed at `~/.config/fastfetch/logo.png`, which the repo never contained, so the logo silently vanished |
| `Mod`+`Return` hotkey title says *kitty*, not *Alacritty* | the overlay advertised a terminal the binding does not start |
| Cursor theme declared once (`niri/cfg/misc.kdl`) | `niri/config.kdl` declared a second `cursor` block, and niri keeps the last one, so the theme came down to include order. The one left standing is `capitaine-cursors`; the old `niri/config.kdl` block asked for `Bibata-Modern-Classic` ([`capitaine-cursors`](https://archlinux.org/packages/extra/any/capitaine-cursors/) is in Arch `extra`) |
| `.github/workflows/validate.yml` | every `niri/**/*.kdl` goes through `niri validate` in an Arch container on push, so a broken KDL no longer ships silently |
| Install steps use `cp -an` with a timestamped backup and a printed rollback | `cp -a` silently replaced existing configs |
| `noctalia` is in the install one-liner | it is in `extra` and `cachyos-extra-v4`; the AUR step upstream implied is not needed |
| Machine-specific bits are called out as steps, not as a warning | the pinned `output "HDMI-A-1"` block breaks every other machine |
| Qt icon theme step added | `gsettings icon-theme` is GTK-only; Qt/KDE apps read `kdeglobals [Icons] Theme`, which was still on the light `Papirus` |
| Cursor-theme consistency step added | `cfg/misc.kdl` sets the X cursor while GTK apps read the gsettings value; on a KDE base they differ (`capitaine-cursors` vs `Bibata-Modern-Ice`) |
| GTK theme step added, Kvantum left to KDE | `QT_QPA_PLATFORMTHEME "gtk3"` means Qt apps read the GTK theme; without `adw-gtk-theme` the session falls back to Breeze while the rice's palette is Kanagawa |
| `screenshot-path` points at `~/Pictures/Screenshots` | it was `null`, so `CTRL+Shift+1/2/3` put the shot on the clipboard and saved nothing |
| `xdg-desktop-portal/niri-portals.conf` added | niri ships one preferring the Mutter-only gnome backend, so ScreenCast/Screenshot had no working implementation; this copy keeps its keys and routes those two to `wlr` |
| Dead `output "HDMI-A-1"` block commented out | that connector and 100 Hz mode exist on one machine only; Niri otherwise ignores it silently |
| [`SECURITY.md`](SECURITY.md) and [`PROVENANCE.md`](PROVENANCE.md) | state what the repo can execute, and that the base configs are CachyOS's own |

<br>

<h2 id="credits"><img src="assets/h-credits.svg" alt="Credits" width="100%"></h2>

None of this exists without the people behind these projects:

[CachyOS](https://cachyos.org/) · [Niri](https://github.com/YaLTeR/niri) · [Noctalia](https://github.com/noctalia-dev/noctalia-shell) · [Kitty](https://sw.kovidgoyal.net/kitty/) · [Fastfetch](https://github.com/fastfetch-cli/fastfetch) · [Kanagawa](https://github.com/rebelot/kanagawa.nvim)

<br>

<div align="center">

If something here helped you, a ⭐ is always nice. Found a bug or have a tip? [Open an issue](https://github.com/mejivith/cachyos-rice/issues), I'm still learning.

<sub>made by <a href="https://github.com/mejivith">mejivith</a> 🪡</sub>

</div>

---
title: Development
layout: default
nav_order: 8
---

# Development

## Repository structure

```
antergos-iso/
├── buildiso                    # Modified buildiso with --overwrite='*' and branding
├── iso-profiles/
│   ├── antergos/
│   │   ├── profile.yaml        # Packages, services (rootfs + livefs), compression
│   │   ├── root-overlay/       # Merged into rootfs → live session + offline install
│   │   └── live-overlay/       # Merged into live environment only
│   ├── antergos-minimal/       # Minimal profile (unmaintained)
│   └── common/
│       └── common.yaml         # Shared base packages (kernel, firmware, filesystem)
├── pacman.conf.d/
│   └── iso-x86_64.conf         # Pacman config for ISO build with [antergos-pkgs]
└── .github/workflows/
    ├── build.yml               # ISO build (IA upload step disabled)
    ├── ai-moderator.yml        # Groq-powered community moderator
    └── pages.yml               # Docs deployment to GitHub Pages
```

## Building locally

```bash
export WORKSPACE_DIR="$PWD"
sudo -E ./buildiso -p antergos
```

See [Building the ISO](building) for full setup instructions and troubleshooting.

## Critical gotchas

### `./buildiso` vs `buildiso`

Always use the repo's `./buildiso`, **not** the system Artix `/usr/bin/buildiso`. The system version lacks `--overwrite='*'` and will fail with file conflicts between `calamares` and `calamares-branding-antergos-next`.

### `sudo -E` is required

Without `-E`, `WORKSPACE_DIR` is stripped and `load_profile()` returns empty `HAS_LIVE`/`LIVEUSER`, causing build failures immediately.

### Pacman config must be user-overridden

`buildiso` reads from `~/.config/artools/pacman.conf.d/iso-x86_64.conf`. If missing, it falls back to the Artix default at `/usr/share/artools/pacman.conf.d/iso-x86_64.conf` which lacks `[jtadlock-pkgs]`.

This path **must be a symlink** to this repo's copy, not a `cp`. A plain
copy goes stale the moment this repo's file is edited again — the build
keeps reading the old snapshot with no visible error, which cost a real
confusing debugging round on 2026-08-22 after the repo directory was
recreated post-disk-wipe and an earlier symlink didn't carry over.

```bash
mkdir -p ~/.config/artools/pacman.conf.d
ln -sf "$PWD/pacman.conf.d/iso-x86_64.conf" ~/.config/artools/pacman.conf.d/iso-x86_64.conf
```

CI does this automatically (a fresh checkout each run, so it never hits the stale-copy problem).

### No custom Calamares branding package

`calamares-branding-antergos-next` and `antergos-release` (which used
`--overwrite='*'` to replace `/usr/lib/os-release`'s "Artix Linux" with
"Antergos NeXT") were both only ever available from the now-dead
`antergos-pkgs` repo, and were removed on 2026-08-22 along with the rest of
Antergos NeXT's branding packages (see git history). `settings.conf` now
sets `branding: default`, the generic distro-agnostic branding component
shipped by `calamares-extensions` (already in `livefs.packages`) — no
custom logo, name, or slideshow. The installed system now shows "Artix
Linux" in `/usr/lib/os-release`, same as any other Artix install; this is
intentional, not a regression to fix.

### Squashfs compression

If `$COMPRESSION` is unset in `profile.yaml`, `mksquashfs` produces a sparse zero file instead of a valid squashfs. The ISO will be tiny and unbootable. Always verify compression is set, or remove stale images before retrying.

### Calamares module precedence

`/etc/calamares/modules/` overrides `/usr/share/calamares/modules/`. The `calamares-next` launcher copies the online settings file to `/etc/calamares/settings.conf`, and the `modules-search: [ local ]` directive in that file resolves modules from `/etc/calamares/modules/`. Module configs placed in `calamares-online/modules/` are not used directly during installation — only `calamares/modules/` is consulted.

### GRUB config overwrite must be enabled

The Artix `grub` package ships a default `/etc/default/grub` file. When Calamares's `grubcfg` module runs during installation, this file already exists on the target system. With `overwrite: false`, the module reads the existing file and only modifies `GRUB_CMDLINE_LINUX_DEFAULT` and `GRUB_DISTRIBUTOR` — all other keys from the `defaults` block (including `GRUB_THEME` and `GRUB_TERMINAL_OUTPUT`) are silently ignored.

The active configuration at `live-overlay/etc/calamares/modules/grubcfg.conf` **must** set `overwrite: true` to replace Artix's shipped defaults with the distribution's intended values. Without this, the installed system will use the bare Artix GRUB configuration with no theme.

### `GRUB_TERMINAL_OUTPUT` must be "gfxterm" for themed GRUB

Setting `GRUB_TERMINAL_OUTPUT: "console"` in `grubcfg.conf` forces GRUB into text mode and disables the graphical theme. The theme requires `GRUB_TERMINAL_OUTPUT: "gfxterm"` to render.

### Live-overlay is not overlay-mounted

Live-overlay files are copied via `cp -LR` in `make_livefs()`. Deleting a file from live-overlay exposes the package version underneath. Use `NoDisplay=true` in `.desktop` files to hide entries.

### `plasma-wayland-session` does not exist on Artix

Artix bundles the Wayland session into `plasma-workspace` itself. Do not add it to package lists.

### SDDM theme

The installed system uses the **pixie** theme (`pixie-sddm-git`). The `antergos-layan-theme` package vendors its own `kde_settings.conf` at `/etc/sddm.conf.d/kde_settings.conf` with `Current=pixie` plus dinit halt/reboot commands — this overrides KDE's SDDM KCM setting. The live session deliberately uses `breeze` for autologin.

> The `antergos-sddm-theme` PKGBUILD still exists in `antergos-packages` but is **not built** (not in `packages.yaml`) and not used.

### Pipewire launcher on dinit

`artix-pipewire-launcher` detects the init system and only proceeds on supported ones. For dinit, the upstream script returns `SUPPORT=''` (unsupported). The forked version in `[antergos-pkgs]` patches this to `dinit|runit|s6) SUPPORT='YES'`. The XDG autostart entry (`pipewire.desktop` at `/etc/xdg/autostart/`) then starts pipewire on login.

### File conflicts

- `calamares` and `calamares-branding-antergos-next` both install to `/usr/share/calamares/branding/default/` — handled by `--overwrite='*'`
- `filesystem` and `antergos-release` both claim `/usr/lib/os-release` — handled by including `antergos-release` in basestrap operations

### `calamares-next.sh SetConfig()`

Must `rm -f` the existing file before `cp`, otherwise `cp` follows any existing symlink to the settings file.

### CI does not trigger on push

The `build.yml` workflow only runs on `workflow_dispatch` (manual trigger from GitHub Actions tab). This prevents accidental ISO builds on every push.

### Internet Archive bucket naming

ISO identifier format: `antergos-next-YYYYMMDD-<run_number>`. The `-<run_number>` ensures uniqueness even for multiple builds on the same day.

## Testing a build

Boot the resulting ISO in a VM. Verify:

- Wayland is the default display server (SDDM session is `plasma.desktop`)
- No "Install Artix Linux" entry in the app menu
- Wallpaper is set on first login
- DE selector works
- Slideshow renders correctly
- Audio works after installation (pipewire should auto-start)
- After install, `/usr/lib/os-release` shows "Antergos NeXT"
- SDDM shows the Antergos theme, not Breeze

## Custom packages repo

Custom PKGBUILDs live in the companion [antergos-packages](https://github.com/Antergos-NeXT/antergos-packages) repo. The CI there builds them and publishes to GitHub Pages as a pacman repository:

```ini
[antergos-pkgs]
SigLevel = Optional TrustAll
Server = https://antergos-next.github.io/antergos-packages
```

---
title: Installer
layout: default
nav_order: 5
---

# Calamares Installer

Antergos NeXT uses [Calamares](https://codeberg.org/calamares/calamares) as its installer, with a custom launcher (`calamares-next`) that launches Calamares directly in online mode.

## Install mode

Online-only (since v2026.07.16). The so-called "Offline Install" was removed from Calamares — it was never truly offline: the rootfs only contained live session essentials, and all DE packages were still downloaded via basestrap. All Calamares installs now use the full netinstall flow with desktop selection.

A BYODE (Bring Your Own Desktop Environment) offline installer script is available on the live desktop for users who want a bare system installed from the ISO. See [BYODE](byode). It is experimental.

## Fixed issues

### Audio on installed systems

The upstream `artix-pipewire-launcher` doesn't support dinit. The XDG autostart entry was also missing from the upstream package.

**Fix**: The `pipewire` package in `[antergos-pkgs]` now includes `pipewire.desktop` installed to `/etc/xdg/autostart/`, and the `artix-pipewire-launcher` script is patched to recognize dinit (`dinit|runit|s6) SUPPORT='YES'`).

### SDDM theme showing Breeze

KDE's SDDM KCM writes a `kde_settings.conf` with `Current=breeze`, and the old `antergos` theme entry didn't win.

**Fix**: The installed system uses the **pixie** SDDM theme (`pixie-sddm-git`, Material Design 3). The `antergos-layan-theme` package vendors its own `kde_settings.conf` at `/etc/sddm.conf.d/kde_settings.conf` with `Current=pixie` (plus dinit halt/reboot commands). The live session uses the `breeze` theme for autologin — the pixie theme applies to the installed system after login.

### OS identity: "Antergos NeXT" on the live session, "Artix Linux" after install

As of 2026-08-24, this is a deliberate split, not a bug — worth knowing about since it's asymmetric.

The **live session** identifies as "Antergos NeXT" via `os-release` files shipped directly in `root-overlay/etc/os-release` (and mirrored in `live-overlay/etc/os-release`) — this is what `branding.desc`'s `productName: "${NAME}"` reads, which is why the Calamares welcome screen correctly says "Antergos NeXT."

The **installed system** does not inherit this. Per `docs/overlays.md`, neither overlay is copied to the Calamares install target — `basestrap` builds it fresh from packages — and `antergos-release` (the package that would set `NAME="Antergos NeXT"` on the target) isn't in `basestrap.conf`'s `operations` list. It was previously, and was deliberately removed: `antergos-release` is itself sourced from `[antergos-pkgs]`, whose GitHub Pages hosting is unreachable (see `pacman.conf` comments), and restoring it would mean self-hosting yet another dead-repo package. The call made was to let the installed system honestly identify as Artix Linux rather than fight for Antergos branding on unmaintained upstream packages — consistent with how Calamares branding, the GRUB theme, and the tiling-WM configs were all handled the same session.

Net effect: the installer welcomes you as Antergos NeXT; the system it hands you afterward calls itself Artix Linux. If that inconsistency ever matters enough to fix, the options are the same as everywhere else this came up — self-host `antergos-release` via `[jtadlock-pkgs]`, or make the live session's `os-release` match by dropping to plain Artix identity there too.

## Key differences from upstream Calamares

- `dracut`/`dracutlukscfg` replaced with `initcpiocfg`/`initcpio`/`luksopenswaphookcfg` (Artix uses mkinitcpio, not dracut)
- `services-artix` module instead of `services-systemd` (uses `artix-service` which detects init and runs the right commands)
- `removeuser` step removed, `postcfg` added
- `packagechooser` module compiled in (upstream Calamares skips it by default)

## Init system

Antergos NeXT ships **Dinit** as the default and only install-time init. OpenRC, Runit, and S6 are available in the Artix repos and are supported — but they are not offered as install-time options; you switch after installation. See [Changing init on an installed system](changing-init) for instructions. Note that **OpenRC** is known to have issues with service enabling on installed systems; Runit and S6 switch cleanly.

## Desktop selector

The install flow begins with a dedicated desktop environment picker (`packagechooser@de`) before the package selection tree. This replaces the old netinstall-based "Desktop" group that installed all DEs when the parent checkbox was clicked.

The selector uses `method: netinstall-add` — the chosen DE's package group is dynamically added to the netinstall tree. This means users can still refine their DE packages in the subsequent netinstall step, seeing only their selected DE rather than all available options.

| Step | Module | Description |
|------|--------|-------------|
| 1 | `packagechooser@de` | Pick one DE (required, default: Plasma) |
| 2 | `packagechooser@dm` | Pick a display manager (required, default: SDDM) |
| 3 | `netinstall` | Refine package selection, add optional groups |

### Available desktops

| Desktop | Repo | Type | Notes |
|---------|------|------|-------|
| **KDE Plasma** | world | Full DE | Default. Wayland + X11. Listed as individual packages in the active config; the reference copy in `calamares-online/modules/` uses the `plasma` meta-group + `antergos-next-desktop-settings` |
| **Xfce** | galaxy | Full DE | Lightweight. GTK-based. Individual packages; reference copy uses `xfce4` group |
| **Cinnamon** | galaxy | Full DE | Traditional layout. GNOME-based |
| **MATE** | galaxy | Full DE | GNOME 2 continuation. Individual packages; reference copy uses `mate` + `mate-extra` |
| **LXQt** | galaxy | Full DE | Lightweight Qt desktop. Individual packages; reference copy uses `lxqt` group |
| **i3** | world | Tiling WM | Keyboard-driven. Individual packages (i3-wm, i3blocks, i3lock, i3status). No config package — see note below |
| **Sway** | world | Tiling WM | i3-compatible Wayland compositor. No config package — see note below |
| **Hyprland** | world | Tiling WM | Dynamic Wayland compositor with eye candy. No config package — see note below |
| **COSMIC** | galaxy | Full DE | Rust-based desktop from System76. Alpha quality. Select **greetd** as display manager |

### Not available

- **Budgie** — not in any Artix repo (system, world, galaxy, lib32). Slideshow entries removed.
- **GNOME** — dropped non-systemd support upstream. "You really think you can get GNOME here?"

### Tiling WMs and default configs

i3, Sway, and Hyprland are offered as install options but will present a black screen on first boot with no configuration file. This used to be solved by `antergos-i3-config` / `antergos-sway-config` / `antergos-hyprland-config`, auto-included from `[antergos-pkgs]` — that repo's hosting is unreachable (see the OS identity note above for the same underlying cause), and as of 2026-08-24 these packages were dropped from `packagechooser_de.conf` entirely rather than left as dead references. Selecting one of these three DEs now installs a genuinely bare, unconfigured session — there's no config package left in the netinstall tree to deselect. Users choosing these options are expected to bring their own config, or build one after first login.

The source for the old configs (dark-Antergos-themed) still exists in the `antergos-packages` repo if self-hosting them via `[jtadlock-pkgs]` is ever worth the effort — see the OS identity note above for why that wasn't done here.

## Display manager selector

The DM selector (`packagechooser@dm`) uses `method: netinstall-select`. Available options:

- **SDDM** — KDE's QML-based display manager (default). Ships with `pixie-sddm-git` theme.
- **LightDM** — GTK-based, cross-desktop
- **LXDM** — Lightweight (LXDE)
- **greetd** — Minimal, recommended for COSMIC
- **LY** — TUI-based, minimal

The selected DM's group is marked as checked in the netinstall tree automatically.

## Branding

As of 2026-08-24, `branding.desc` ships directly via `live-overlay/usr/share/calamares/branding/default/branding.desc` — not a package. `calamares-branding-antergos-next` (which used to provide it) is removed; without a replacement, Calamares fell back to its own upstream placeholder branding, which visibly read "Welcome to the Fancy GNU/Linux 2023.3 LTS 'Venomous Vole' installer" until this was caught and fixed. The current file keeps Calamares' own default images/slideshow/layout and only overrides the text strings (`productName`, `versionedName`, etc.) to describe this build honestly. The `componentName` in `branding.desc` must match its directory name — this is enforced by Calamares (see `Branding.cpp`).

## GRUB configuration

The installation sequence runs `grubcfg` before `bootloader`. The `grubcfg` module writes `/etc/default/grub` on the target system; the `bootloader` module then runs `grub-install` and `grub-mkconfig -o /boot/grub/grub.cfg`.

The Artix `grub` package ships its own default `/etc/default/grub`. Because this file exists on the target at module runtime, the module's `defaults` block is only applied when `overwrite` is set to `true`. The `grubcfg.conf` at `live-overlay/etc/calamares/modules/grubcfg.conf` therefore sets `overwrite: true` to ensure `GRUB_THEME`, `GRUB_TERMINAL_OUTPUT`, and `GRUB_DISTRIBUTOR` are written.

`GRUB_TERMINAL_OUTPUT` must be `"gfxterm"` for the GRUB theme to render; `"console"` disables graphical output and prevents theme loading.

## Bootloader target detection

The `bootloader` module auto-detects the GRUB target architecture using the system's EFI bitness and CPU type. For UEFI x86_64, it installs with `--target=x86_64-efi`. For Legacy BIOS boots, it falls back to `--target=i386-pc`. There is no configuration key to override this — a system booted in BIOS mode will always receive an i386-pc bootloader.

## Installation flow

The full Calamares sequence is defined in `live-overlay/etc/calamares-online/settings.conf`:

**Show phase:**
1. `welcome` — branding and language
2. `locale` — timezone, locale
3. `keyboard` — keyboard layout
4. `packagechooser@de` — desktop environment selection
5. `packagechooser@dm` — display manager selection
6. `netinstall` — package refinement, optional groups
7. `partition` — disk partitioning
8. `users` — user account creation
9. `summary` — confirmation

**Exec phase:**
10. `partition` — write partitions
11. `mount` — mount target
12. `basestrap` — bootstrap base system
13. `machineid` — generate machine ID
14. `packages` — install all selected packages (DE, DM, optional groups)
15. `fstab` — generate fstab
16. `locale` — apply locale
17. `keyboard` — apply keyboard config
18. `localecfg` — locale configuration
19. `luksopenswaphookcfg` — LUKS config
20. `luksbootkeyfile` — LUKS boot key
21. `initcpiocfg` — mkinitcpio config
22. `initcpio` — generate initramfs
23. `users` — create user
24. `displaymanager` — configure SDDM/greetd/etc.
25. `networkcfg` — network configuration
26. `hwclock` — hardware clock
27. `services-artix` — enable dinit services
28. `grubcfg` — write GRUB defaults
29. `bootloader` — install GRUB
30. `postcfg` — post-install configuration
31. `umount` — unmount and finish

**Show phase:**
32. `finished` — reboot prompt

## Launcher

The `calamares-next` script (`/usr/local/bin/calamares-next`, shipped via `live-overlay` — not a package, see [Launcher](launcher) for why) handles the installer boot flow:

1. **Configuration** — copies `calamares-online/settings.conf` to `/etc/calamares/settings.conf`
2. **Launch** — runs `calamares -D8` with the online config, output piped to `~/antergos-install.log`

The original script's branded notice/splash steps and pacman-log-to-`~/pacman-install.log` monitoring are not reimplemented in the current minimal version.

Launched via the desktop entry in the live session: `Exec=sudo -E calamares-next`.

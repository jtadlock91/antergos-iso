# antergos-iso — notes

## `~/.config/artools/pacman.conf.d/iso-x86_64.conf` must be a symlink

`buildiso` reads pacman config for the ISO build from
`~/.config/artools/pacman.conf.d/iso-x86_64.conf` (see `docs/building.md`).
This path **must be a symlink** to this repo's own
`pacman.conf.d/iso-x86_64.conf`:

```bash
mkdir -p ~/.config/artools/pacman.conf.d
ln -sf "$PWD/pacman.conf.d/iso-x86_64.conf" ~/.config/artools/pacman.conf.d/iso-x86_64.conf
```

**Real incident (2026-08-22):** this repo directory had been recreated after
a prior disk wipe, and the symlink from an earlier fix didn't carry over —
`~/.config/artools/pacman.conf.d/iso-x86_64.conf` had silently become an
independent, stale real file again instead of pointing back at the repo.
Edits to the repo's copy (e.g. removing a dead repo section) then had no
effect on the actual build, causing a confusing repeated failure that looked
like the edit hadn't taken. The docs' own setup instructions (`cp
pacman.conf.d/iso-x86_64.conf ~/.config/artools/pacman.conf.d/`) are
themselves the trap — `cp` produces exactly this kind of stale copy. Always
use a symlink (`ln -sf`, as above) instead of `cp` here, and if this repo is
ever re-cloned to a new path, re-run the `ln -sf` — don't assume a config
directory that already exists is still correctly wired up.

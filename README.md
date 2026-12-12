## Description

Collection of hooks for the `pacman` package manager.

## Hooks

| Hook | Description | Depends on |
|------|-------------|------------|
| `00-arch_audit.hook` | Reports upgradable packages with known vulnerabilities (needs network access). | `arch-audit` |
| `20-overdue_libraries_upgrade.hook` | Lists processes still using outdated libraries after an upgrade. | `overdue` (AUR) |
| `30-kernel_reboot.hook` | Warns when the running kernel has been upgraded or removed and a reboot is required. | — |
| `40-update_mirrorlist.hook` | Regenerates `/etc/pacman.d/mirrorlist` with `reflector` when `pacman-mirrorlist` is upgraded, discarding the `.pacnew`. Adjust `--country` to your location. | `reflector` |
| `91-list_pacnew.hook` | Lists unmerged `.pacnew`/`.pacsave` files after a transaction. | `pacman-contrib` |
| `95-sync_bootpart.hook` | Flushes `/boot` to disk after kernel, initramfs or microcode changes. | — |
| `98-sync_rootpart.hook` | Flushes `/` to disk after every transaction. | — |
| `99-clean_package_cache.hook` | Keeps the last 2 versions of installed packages in the cache and removes all cached versions of uninstalled packages. | `pacman-contrib` |

## Usage

Place any of these files under `/etc/pacman.d/hooks/`.

```sh
sudo install -Dm644 -t /etc/pacman.d/hooks/ hooks/*.hook
```

### Ordering

pacman runs hooks from `/etc/pacman.d/hooks/` and `/usr/share/libalpm/hooks/` together, sorted by file name. The numeric prefixes are chosen to fit around the system hooks:

- `91`/`95`/`98` run after `90-mkinitcpio-install.hook`, so `/boot` is synced once the kernel and initramfs have been written.
- `99` runs last, once everything else is done.

A hook in `/etc/pacman.d/hooks/` with the same file name as a system hook overrides it.

If you rename a hook, remove the old file from `/etc/pacman.d/hooks/`, or both versions will run.

### Avoiding reboots after kernel upgrades

`30-kernel_reboot.hook` only warns. To keep the running kernel's modules usable until the next reboot, see [`kernel-modules-hook`](https://archlinux.org/packages/extra/any/kernel-modules-hook/).

+INFO: https://wiki.archlinux.org/title/pacman#Hooks

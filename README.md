# claude-desktop

Desktop application for [Claude.ai](https://claude.ai).

Arch Linux PKGBUILD that downloads the official `.deb` from Anthropic's apt repository and repackages it for pacman.

## Installation

```bash
git clone https://github.com/YOUR_USER/claude-desktop.git
cd claude-desktop
makepkg -si
```

## Dependencies

All listed in `depends` in the PKGBUILD. Installed automatically with `makepkg -si`:

- `qemu-system-x86`, `edk2-ovmf`, `virtiofsd` — required for the Cowork VM feature
- GTK3, NSS, xdg-utils, and other Electron runtime deps

On install, the package creates symlinks so Claude can find OVMF firmware and virtiofsd on Arch (the app hardcodes Debian paths).

## Updating

Update `pkgver` in the PKGBUILD and regenerate checksums:

```bash
sed -i '/sha256sums/d' PKGBUILD
makepkg -g >> PKGBUILD
makepkg -si
```

## Notes

- The `.deb` is extracted and repackaged as-is. No modifications are made to the original binaries.
- License: custom (proprietary). See Anthropic's terms at https://claude.ai.

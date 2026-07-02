# Maintainer: Pablo Androetto <androettop@gmail.com>
# Contributor: Pablo Androetto

pkgname=claude-desktop
pkgver=1.17377.2
pkgrel=1
pkgdesc="Desktop application for Claude.ai"
arch=('x86_64')
url="https://claude.ai"
license=('custom')
depends=(
  'gtk3'
  'libnotify'
  'nss'
  'xdg-utils'
  'at-spi2-core'
  'libdrm'
  'mesa'
  'libxcb'
  'libsecret'
  'glib2'
  'libxtst'
  'util-linux'
  'xdg-desktop-portal'
  'xdg-desktop-portal-gtk'
  'qemu-system-x86'
  'edk2-ovmf'
  'virtiofsd'
)
optdepends=(
  'pulseaudio: audio support'
  'libappindicator-gtk3: system tray indicator'
  'ca-certificates: certificate support'
  'gnome-keyring: keyring integration'
)
install="${pkgname}.install"
source=("${pkgname}_amd64.deb::https://downloads.claude.ai/claude-desktop/apt/stable/pool/main/c/claude-desktop/claude-desktop_${pkgver}_amd64.deb")
noextract=("${pkgname}_amd64.deb")
sha256sums=('ec08d41aa7988d2d3a3f5f4ffdf38d207b412e662639f40d7a265b8afae212ab')

package() {
  bsdtar -xf "${srcdir}/${pkgname}_amd64.deb"
  bsdtar -xf data.tar.xz -C "${pkgdir}"
}

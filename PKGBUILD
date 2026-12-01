# Maintainer: neodius
pkgname=army-avd
pkgver=0.4.1
pkgrel=1
pkgdesc="Unofficial Linux launcher for Army Remote Workspace (AVD on Azure Government) with CAC passthrough"
url='https://github.com/neodius/army-avd'
arch=('any')
license=('MIT')
depends=('python' 'freerdp>=2:3.16' 'pcsclite' 'ccid' 'opensc' 'nss' 'libnotify' 'zenity' 'python-gobject' 'gtk4' 'gtk4-layer-shell' 'wl-clipboard')
optdepends=('hyprland: auto-hiding session menu'
            'google-chrome: CAC sign-in window (or chromium)'
            'chromium: CAC sign-in window')
source=('army-avd' 'army-avd-menu' 'army-avd.desktop' 'army-avd.svg')
sha256sums=('SKIP' 'SKIP' 'SKIP' 'SKIP')

package() {
  install -Dm755 army-avd "$pkgdir/usr/bin/army-avd"
  install -Dm755 army-avd-menu "$pkgdir/usr/lib/army-avd/army-avd-menu"
  install -Dm644 army-avd.desktop "$pkgdir/usr/share/applications/army-avd.desktop"
  install -Dm644 army-avd.svg "$pkgdir/usr/share/icons/hicolor/scalable/apps/army-avd.svg"
}

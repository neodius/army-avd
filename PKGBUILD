# Maintainer: neodius
pkgname=army-avd
pkgver=0.1.0
pkgrel=1
pkgdesc="Unofficial Linux launcher for Army Remote Workspace (AVD on Azure Government) with CAC passthrough"
url='https://github.com/neodius/army-avd'
arch=('any')
license=('MIT')
depends=('python' 'freerdp>=2:3.16' 'pcsclite' 'ccid' 'opensc' 'nss' 'libnotify' 'zenity')
optdepends=('google-chrome: CAC sign-in window (or chromium)'
            'chromium: CAC sign-in window')
source=('army-avd' 'army-avd.desktop' 'army-avd.svg')
sha256sums=('SKIP' 'SKIP' 'SKIP')

package() {
  install -Dm755 army-avd "$pkgdir/usr/bin/army-avd"
  install -Dm644 army-avd.desktop "$pkgdir/usr/share/applications/army-avd.desktop"
  install -Dm644 army-avd.svg "$pkgdir/usr/share/icons/hicolor/scalable/apps/army-avd.svg"
}

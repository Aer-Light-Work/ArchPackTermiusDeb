# Maintainer: CodeBuddy <codebuddy@example.com>
pkgname=termius-deb
pkgver=10.4.1
pkgrel=1
pkgdesc='Cross-platform SSH client (official Debian package repackaged for Arch Linux)'
arch=('x86_64')
url='https://www.termius.com/'
license=('LicenseRef-Termius')
# Hard requirements: Debian Depends + every DT_NEEDED soname of termius-app
# (readelf -d). Mirrors the canonical AUR termius-deb 10.4.1-1 (maintainers inetol/ynnsn).
# NOTE: libcups provides libcups.so.2 (direct DT_NEEDED for Electron/Chromium printing);
#       the full "cups" daemon package is NOT needed. libgbm.so.1 comes from mesa.
depends=('alsa-lib' 'at-spi2-core' 'cairo' 'dbus' 'expat' 'gcc-libs'
         'glib2' 'glibc' 'gtk3' 'libcups' 'libdrm' 'libnotify' 'libsecret'
         'libx11' 'libxcb' 'libxcomposite' 'libxdamage' 'libxext' 'libxfixes'
         'libxkbcommon' 'libxrandr' 'libxss' 'libxtst' 'mesa' 'nspr' 'nss'
         'pango' 'systemd-libs' 'util-linux-libs' 'xdg-utils')
# libappindicator-gtk3 (tray) and a keyring service are only used at runtime.
optdepends=('libappindicator-gtk3: AppIndicator system-tray support'
            'org.freedesktop.secrets: credential storage service')
makedepends=('binutils' 'libarchive')
options=('!strip')  # Prebuilt Electron binaries must not be stripped.
install=termius.install

_debname="${pkgname}-${pkgver}-amd64.deb"
source=("${_debname}::https://deb.termius.com/pool/main/t/termius-app/termius-app_${pkgver}_amd64.deb")
noextract=("${_debname}")  # .deb is an ar archive; makepkg must not try to untar it.
sha256sums=('0bae28fa4e89b8824ea7901331457f313927f0ceaa16523c5732657db8f40df5')

prepare() {
  cd "$srcdir"
  ar x "$_debname"                                   # Extract data.tar.* and control.tar.*
  # Read-only audit of Debian control data. Maintainer scripts (postinst/postrm)
  # are NEVER executed — that is the core safety rule of this repackaging.
  bsdtar -xOf control.tar.* ./control || true
  mkdir -p stage
  bsdtar -xf data.tar.* -C stage                     # Only unpack the payload.
}

package() {
  cd "$srcdir/stage"

  # The actual Electron app tree (main binary is /opt/Termius/termius-app).
  install -d "$pkgdir/opt"
  cp -a --no-preserve=ownership opt/Termius "$pkgdir/opt/Termius"

  # Desktop entry: Exec=/opt/Termius/termius-app %U, Icon=termius-app (already correct).
  install -d "$pkgdir/usr/share/applications"
  cp -a --no-preserve=ownership usr/share/applications/*.desktop "$pkgdir/usr/share/applications/"

  # Icon theme (hicolor/*/apps/termius-app.png).
  [[ -d usr/share/icons ]] && cp -a --no-preserve=ownership usr/share/icons "$pkgdir/usr/share/"

  # Convenience launcher. The upstream binary is named termius-app, not Termius.
  install -d "$pkgdir/usr/bin"
  ln -sfn /opt/Termius/termius-app "$pkgdir/usr/bin/termius"

  # Licenses: the deb has no usr/share/doc/*/copyright; the actual license texts
  # ship inside /opt/Termius.
  install -d "$pkgdir/usr/share/licenses/$pkgname"
  install -Dm644 opt/Termius/LICENSE.electron.txt "$pkgdir/usr/share/licenses/$pkgname/LICENSE.electron.txt"
  install -Dm644 opt/Termius/LICENSES.chromium.html "$pkgdir/usr/share/licenses/$pkgname/LICENSES.chromium.html"

  # Electron's setuid sandbox helper must be root:root 4755.
  # namcap will warn about the setuid bit; this is intentional and required
  # (otherwise Electron aborts with FATAL:setuid_sandbox_host.cc).
  chmod 4755 "$pkgdir/opt/Termius/chrome-sandbox"

  find "$pkgdir" -type d -exec chmod 755 {} +        # Directories only; setuid file untouched.
}

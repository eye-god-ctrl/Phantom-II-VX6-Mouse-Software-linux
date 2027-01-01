pkgname=vx6-control
pkgver=1.0.0
pkgrel=1
pkgdesc="Linux control software for the Fantech Phantom II VX6 gaming mouse"
arch=('any')
url="https://github.com/eye-god-ctrl/Phantom-II-VX6-Mouse-Software-linux"
license=('custom')
depends=('python' 'python-gobject' 'gtk4' 'libadwaita')
optdepends=(
  'pipewire-audio: Music-Lighting audio capture via pw-record'
  'libpulse: system audio monitor detection via pactl'
)
source=(
  '60-fantech-vx6.rules'
  'fantech-vx6.desktop'
)
sha256sums=('SKIP' 'SKIP')

package() {
  install -d "$pkgdir/usr/lib/vx6-control/vx6_control"
  install -m644 "$startdir/vx6_control/"*.py "$pkgdir/usr/lib/vx6-control/vx6_control/"
  install -Dm644 "$srcdir/fantech-vx6.desktop" "$pkgdir/usr/share/applications/fantech-vx6.desktop"
  install -Dm644 "$srcdir/60-fantech-vx6.rules" "$pkgdir/usr/lib/udev/rules.d/60-fantech-vx6.rules"

  install -d "$pkgdir/usr/bin"
  cat > "$pkgdir/usr/bin/vx6-control" <<'EOF'
#!/usr/bin/python3
"""Launcher for Fantech Phantom II VX6 Linux Control."""

import os
import sys

prefix = os.path.dirname(os.path.dirname(os.path.realpath(__file__)))
sys.path.insert(0, os.path.join(prefix, "lib", "vx6-control"))
from vx6_control.app import main

if __name__ == "__main__":
    raise SystemExit(main(sys.argv[1:]))
EOF
  chmod 755 "$pkgdir/usr/bin/vx6-control"
}

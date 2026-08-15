# Maintainer: Mark Wagie <mark at manjaro dot org>
# Contributor: luytan <luytan@khora.me>

pkgname=(
  'cardwire'
  'cardwire-gui'
)
pkgbase=cardwire
_app_id="org.opengamingcollective.$pkgbase"
pkgver=0.12.1
pkgrel=1
_toolchain=nightly-2026-08-12
pkgdesc="GPU manager for Linux using eBPF LSM hooks to block GPUs"
arch=('x86_64')
url="https://opengamingcollective.github.io/cardwire"
license=('GPL-3.0-or-later')
depends=(
  'dbus'
  'hwdata'
  'sqlite'
  'systemd'
  'upower'
)
makedepends=(
  'bpf-linker'
  'libxcb'
  'rustup'
)
checkdepends=(
  'appstream'
  'desktop-file-utils'
)
source=("$pkgbase-$pkgver.tar.gz::https://github.com/OpenGamingCollective/cardwire/archive/refs/tags/v$pkgver.tar.gz")
sha256sums=('eba92c952f002767abead1391d9d2d229e3637a756ac4786759a0012b7e96649')

prepare() {
  cd "$pkgbase-$pkgver"

  # NOTE: the repo bpf-linker (0.11.0-1) is linked against stable llvm-libs (22.x)
  # and cannot lower the trunk-LLVM bitcode emitted by the rustup nightly this
  # package builds the eBPF crate with ("A call to built-in function 'memset' is
  # not supported"). Until it is rebuilt against a matching LLVM, build bpf-linker
  # from source with the same nightly
  rustup toolchain install "${_toolchain}" --component rust-src
  export RUSTUP_TOOLCHAIN="${_toolchain}"
  cargo +"${_toolchain}" install --locked bpf-linker@0.10.4
  cargo fetch --locked --target host-tuple
}

build() {
  cd "$pkgbase-$pkgver"
  export RUSTUP_TOOLCHAIN="${_toolchain}"
  export LIBSQLITE3_SYS_USE_PKG_CONFIG=1
  export CARGO_TARGET_DIR=target
  export RUSTFLAGS="${RUSTFLAGS} --remap-path-prefix=$srcdir=/usr/src"
  cargo build --frozen --release --bins
}

check() {
  cd "$pkgbase-$pkgver"
  appstreamcli validate --no-net "assets/${_app_id}.metainfo.xml" || :
  desktop-file-validate "assets/$pkgname-gui.desktop"
}

package_cardwire() {
  pkgdesc+=" (CLI & daemon)"
  optdepends=(
    'cardwire-gui: GUI and tray icon'
    'gnome-shell-extension-cardwire-toggle: Quick Settings toggle'
  )
  conflicts=(
    'bbswitch'
    'envycontrol'
    'optimus-manager'
    'supergfxctl'
  )
  install="$pkgname.install"

  cd "$pkgbase-$pkgver"
  install -Dm755 target/release/{"$pkgname","${pkgname}d"} -t "$pkgdir/usr/bin/"
  install -Dm644 "assets/${pkgname}d.service" -t "$pkgdir/usr/lib/systemd/system/"
  install -Dm644 "assets/99-${pkgname}d.preset" -t "$pkgdir/usr/lib/systemd/system-preset/"
  install -Dm644 assets/${_app_id}.conf -t "$pkgdir/usr/share/dbus-1/system.d/"
}

package_cardwire-gui() {
  pkgdesc+=" (GUI)"
  depends=(
    'cardwire'
    'hicolor-icon-theme'
  )

  cd "$pkgbase-$pkgver"
  install -Dm755 target/release/"$pkgname" -t "$pkgdir/usr/bin/"
  install -Dm644 "assets/$pkgname.desktop" -t "$pkgdir/usr/share/applications/"
  install -Dm644 "assets/${_app_id}.metainfo.xml" -t "$pkgdir/usr/share/metainfo/"
  install -Dm644 assets/icons/*.svg -t "$pkgdir/usr/share/icons/hicolor/scalable/apps/"
}

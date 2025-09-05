pkgname=libxinerama
pkgver=1.1.5
pkgrel=1
pkgdesc="X11 Xinerama extension library"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=(
    'MIT'
    'MIT-open-group'
    'X11'
)
depends=(
    'glibc'
    'libx11'
    'libxext'
    'xorgproto'
)
makedepends=('xorg-util-macros')
source=(https://www.x.org/pub/individual/lib/libXinerama-${pkgver}.tar.xz)
sha256sums=(5094d1f0fcc1828cb1696d0d39d9e866ae32520c54d01f618f1a3c1e30c2085c)

build() {
    cd libXinerama-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-static
        --docdir=/usr/share/doc/libXinerama-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd libXinerama-${pkgver}

    make DESTDIR=${pkgdir} install
}


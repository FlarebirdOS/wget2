pkgname=wget2
pkgver=2.2.0
pkgrel=1
pkgdesc="An advanced file and recursive website downloader"
arch=('x86_64')
url="https://gitlab.com/gnuwget/wget2"
license=(
    'GPL-3.0-or-later'
    'LGPL-3.0-or-later'
    'GFDL-1.3-or-later'
)
depends=(
    'brotli'
    'bzip2'
    'ca-certificates'
    'gnutls'
    'gpgme'
    'libidn2'
    'libpsl'
    'lzip'
    'nghttp2'
    'pcre2'
    'xz'
    'zlib'
    'zstd'
)
makedepends=(
    'curl'
    'gettext'
    'gperf'
    'python'
)
source=(https://ftp.gnu.org/gnu/wget/${pkgname}-${pkgver}.tar.gz)
sha256sums=(2b3b9c85b7fb26d33ca5f41f1f8daca71838d869a19b406063aa5c655294d357)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --disable-static
        --enable-ipv6
        --with-openssl=no 
        --with-ssl=gnutls 
        --without-libhsts 
        --without-libidn 
        --without-pcre
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    rm -vf ${pkgdir}/usr/bin/wget2_noinstall
}


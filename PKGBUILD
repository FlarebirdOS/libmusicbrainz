pkgname=libmusicbrainz
pkgver=5.1.0
pkgrel=1
pkgdesc="Library That Provides Access to the MusicBrainz Server"
arch=('x86_64')
url="https://musicbrainz.org/doc/libmusicbrainz"
license=('LGPL-2.1-or-later')
depends=(
    'gcc-libs'
    'glibc'
    'neon'
    'libxml2'
)
makedepends=(
    'cmake'
    'doxygen'
    'ninja'
)
source=(https://github.com/metabrainz/libmusicbrainz/releases/download/release-${pkgver}/${pkgname}-${pkgver}.tar.gz
        libmusicbrainz-5.patch
        libmusicbrainz-16.patch
        libmusicbrainz-19.patch)
sha256sums=(6749259e89bbb273f3f5ad7acdffb7c47a2cf8fcaeab4c4695484cef5f4c6b46
    1e412f8e89183f1a70be530809b34ce3f3cb880ce731d8c7253f6bfe9cc8b7b6
    5ad7e45b191cceca3bb71c92adb6c767ae8079bf2814354341fae829d4328ae9
    c8defc41681b1ba7c93af93f73207bf1666c78e98d22a1a5f16c9e20b947f787)

prepare() {
    cd ${pkgname}-${pkgver}

    # https://github.com/metabrainz/libmusicbrainz/pull/5
    patch -Np1 -i ${srcdir}/libmusicbrainz-5.patch

    # https://github.com/metabrainz/libmusicbrainz/pull/16
    patch -Np1 -i ${srcdir}/libmusicbrainz-16.patch

    # https://github.com/metabrainz/libmusicbrainz/pull/19
    patch -Np1 -i ${srcdir}/libmusicbrainz-19.patch
}

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D LIB_SUFFIX=64
        -D BUILD_SHARED_LIBS=ON
        -D CMAKE_POLICY_VERSION_MINIMUM=3.5
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
    cmake --build flarebird-build --target docs
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build

    install -vdm755 ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
    cp -vr flarebird-build/docs/ ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
}

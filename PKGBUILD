pkgname=glew
pkgver=2.2.0
pkgrel=1
pkgdesc="The OpenGL Extension Wrangler Library"
arch=('x86_64')
url="https://github.com/nigels-com/glew"
license=('LicenseRef-glew')
depends=(
    'glibc'
    'glu'
    'libglvnd'
)
source=(https://downloads.sourceforge.net/glew/${pkgname}-${pkgver}.tgz
    glew-install.patch
    egl+glx.patch
    glew-lib64-library.patch)
sha256sums=(d4fc82893cfb00109578d0a1a2337fb8ca335b3ceccf97b97e5cc7f08e4353e1
    ef864c1e673f6a8fab4d3f5bc3c3eb9596cd225c24765de9dff2064e72f350d5
    206dc53e185aa2bd64b21107dcaafccb3207a8185ccd1c02a87ed9783c25cc61
    c3c5df0ba58fcaeb49ab764221e79a17b8394d3d523e0cadebadd623181655fc)

prepare() {
    cd ${pkgname}-${pkgver}

    patch -Np1 -i ${srcdir}/glew-install.patch
    patch -Np1 -i ${srcdir}/egl+glx.patch
    patch -Np1 -i ${srcdir}/glew-lib64-library.patch

    sed -i '/^.PHONY: .*\.pc$/d' Makefile
}

build() {
    cd ${pkgname}-${pkgver}

    make CC="${CHOST}-gcc" STRIP= glew.bin
    mv bin/glewinfo bin/glxewinfo
    rm glew.pc

    make CC="${CHOST}-gcc" STRIP= SYSTEM=linux-egl glew.lib.shared bin/glewinfo
    mv bin/glewinfo bin/eglewinfo

}

package() {
    cd ${pkgname}-${pkgver}

    make GLEW_DEST=${pkgdir}/usr STRIP= SYSTEM=linux-egl install

    install -D -m755 -t ${pkgdir}/usr/bin bin/eglewinfo bin/glxewinfo bin/visualinfo
    ln -s eglewinfo ${pkgdir}/usr/bin/glewinfo
}

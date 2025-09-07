pkgname=(
    pango
    pango-docs
)
pkgbase=pango
pkgver=1.56.4
pkgrel=1
pkgdesc="A library for layout and rendering of text"
arch=('x86_64')
url="https://www.pango.org"
license=('LGPL-2.1-or-later')
depends=(
    'cairo'
    'fontconfig'
    'freetype2'
    'fribidi'
    'glib2'
    'glibc'
    'harfbuzz'
    'libx11'
    'libxft'
    'libxrender'
)
makedepends=(
    'glib2-devel'
    'gobject-introspection'
    'help2man'
    'meson'
    'python-gi-docgen'
    'python-docutils'
)
source=(https://download.gnome.org/sources/pango/${pkgver%.*}/${pkgbase}-${pkgver}.tar.xz)
sha256sums=(17065e2fcc5f5a5bdbffc884c956bfc7c451a96e8c4fb2f8ad837c6413cb5a01)

build() {
    cd ${pkgbase}-${pkgver}

    local meson_args=(
        -D documentation=true
        -D man-pages=true
        -D sysprof=disabled
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package_pango() {
    cd ${pkgbase}-${pkgver}

    ${meson_install} ${pkgdir}

    _pick pango-docs ${pkgdir}/usr/share/doc
}

package_pango-docs() {
    pkgdesc+=" (documentation)"
    depends=()

    mv ${pkgname}/* ${pkgdir}
}

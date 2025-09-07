pkgname=rrdtool
pkgver=1.9.0
pkgrel=1
pkgdesc="Data logging and graphing application"
arch=('x86_64')
url="https://www.rrdtool.org"
license=('GPL-2.0-or-later')
depends=(
    'dejavu-fonts-ttf'
    'libxml2'
    'pango'
)
makedepends=(
    'intltool'
    'lua51'
    'python-setuptools'
    'ruby'
    'systemd'
    'tcl'
)
options=('!emptydirs' '!makeflags')
source=(https://github.com/oetiker/rrdtool-1.x/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(5e65385e51f4a7c4b42aa09566396c20e7e1a0a30c272d569ed029a81656e56b)

prepare() {
    cd ${pkgname}-${pkgver}

    # fix FS#28521 make ruby install to vendor_ruby instead of site_ruby
    sed -e 's/$(RUBY) ${abs_srcdir}\/ruby\/extconf.rb/& --vendor/' -i bindings/Makefile.am

    # https://github.com/oetiker/rrdtool-1.x/issues/1135
    autoreconf -vi
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --localstatedir=/var
        --disable-rpath
        --enable-perl
        --enable-perl-site-install
        --with-perl-options='INSTALLDIRS=vendor'
        --enable-ruby
        --enable-ruby-site-install
        --enable-python
        --enable-lua
        --enable-lua-site-install
        --enable-tcl
        --disable-libwrap
        ${configure_options}
    )

    LUA=/usr/bin/lua5.1                          \
    LUA_CFLAGS="-I/usr/include/lua5.1 -llua5.1"  \
    LUA_INSTALL_CMOD="/usr/lib64/lua/5.1"        \
    CFLAGS+=" -Wno-incompatible-pointer-types"   \
    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} includedir=/usr/include install
}

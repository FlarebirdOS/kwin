pkgname=kwin
pkgver=6.5.0
pkgrel=1
pkgdesc="An easy to use, but flexible, Wayland compositor"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'aurorae'
    'breeze'
    'gcc-libs'
    'glibc'
    'kauth'
    'kcmutils'
    'kcolorscheme'
    'kconfig'
    'kcoreaddons'
    'kcrash'
    'kdbusaddons'
    'kdeclarative'
    'kdecoration'
    'kglobalaccel'
    'kglobalacceld'
    'kguiaddons'
    'ki18n'
    'kidletime'
    'kirigami'
    'kitemmodels'
    'knewstuff'
    'knighttime'
    'knotifications'
    'kpackage'
    'kquickcharts'
    'kscreenlocker'
    'kservice'
    'ksvg'
    'kwayland'
    'kwidgetsaddons'
    'kwindowsystem'
    'kxmlgui'
    'lcms2'
    'libcanberra'
    'libdisplay-info'
    'libdrm'
    'libei'
    'libepoxy'
    'libinput'
    'libpipewire'
    'libplasma'
    'libqaccessibilityclient'
    'libxcb'
    'libxcvt'
    'libxkbcommon'
    'mesa'
    'pipewire-session-manager'
    'plasma-activities'
    'qt6-qt5compat'
    'qt6-qtbase'
    'qt6-qtdeclarative'
    'qt6-qtsensors'
    'qt6-qtsvg'
    'qt6-qttools'
    'systemd-libs'
    'wayland'
    'xcb-util-keysyms'
    'xcb-util-wm'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'kdoctools'
    'krunner'
    'plasma-wayland-protocols'
    'python'
    'wayland-protocols'
    'xorg-xwayland'
)
install=${pkgname}.install
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz
    https://invent.kde.org/plasma/kwin/-/commit/24d1db00.patch)
sha256sums=(e0eaa67980266fe27fe32d15c9f18f8206776919f81d4e1a889d34c5f65cf982
    de4d752d87cdb4304318887227adc000bf3ce7f078fabb18fbfa174f0ce56587)

prepare() {
    cd ${pkgname}-${pkgver}

    # Fix broken cursor
    patch -p1 < ${srcdir}/24d1db00.patch
}

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D CMAKE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}

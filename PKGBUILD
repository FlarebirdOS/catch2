pkgname=catch2
pkgver=3.11.0
pkgrel=1
pkgdesc="Modern, C++-native, header-only, test framework for unit-tests, TDD and BDD"
arch=('x86_64')
url="https://github.com/catchorg/catch2"
license=('BSL-1.0')
makedepends=(
    'cmake'
    'git'
    'python'
)
options=('!lto')
source=(git+ssh://git@github.com/catchorg/Catch2#tag=v${pkgver})
sha256sums=(3d274b6718679c4c90b8a516198618a47398f02ffebd6af66a1850fffd74914a)

build() {
    cd Catch2

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D CATCH_BUILD_EXAMPLES=OFF
        -D CATCH_ENABLE_COVERAGE=OFF
        -D CATCH_ENABLE_WERROR=OFF
        -D BUILD_TESTING=ON
        -D CATCH_DEVELOPMENT_BUILD=ON
        -D BUILD_SHARED_LIBS=ON
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd Catch2

    DESTDIR=${pkgdir} cmake --install flarebird-build

}

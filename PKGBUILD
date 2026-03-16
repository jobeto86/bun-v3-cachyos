# Maintainer: Roberto Ramirez (jobeto86) <https://github.com/jobeto86>

# Optimized for CachyOS (x86-64-v3) based on upstream Arch bun PKGBUILD.
# https://bun.sh/
# https://gitlab.archlinux.org/archlinux/packaging/packages/bun

pkgname=bun-v3
pkgver=1.3.10
pkgrel=1
pkgdesc='Incredibly fast JavaScript runtime, bundler, test runner, and package manager - optimized for x86-64-v3'
arch=('x86_64')
url='https://bun.sh'
license=('MIT')
depends=('gcc-libs'
         'glibc'
         'icu'
         'sqlite')
makedepends=('cargo'
             'clang'
             'cmake'
             'git'
             'lld'
             'llvm'
             'ninja'
             'python'
             'ruby'
             'ruby-getoptlong')
optdepends=('bash-completion: bash completions'
            'zsh-completions: zsh completions')
provides=("bun=${pkgver}")
conflicts=('bun' 'bun-bin')
options=('!lto')
source=("git+https://github.com/oven-sh/bun.git#tag=bun-v${pkgver}")
sha256sums=('SKIP')

build() {
  cd bun

  # x86-64-v3 optimization flags for C/C++ stages (WebKit, linking)
  export CFLAGS="${CFLAGS} -march=x86-64-v3 -O3"
  export CXXFLAGS="${CXXFLAGS} -march=x86-64-v3 -O3"

  # Stage 1: WebKit (JavaScriptCore)
  cmake -B build-webkit -G Ninja \
    -DPORT=JSCOnly \
    -DENABLE_FTL_JIT=ON \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_C_FLAGS="${CFLAGS}" \
    -DCMAKE_CXX_FLAGS="${CXXFLAGS}"
  ninja -C build-webkit

  # Stage 2: Zig (target native with v3 CPU features)
  cmake -B build-zig -G Ninja \
    -DZIG_TARGET_TRIPLE=x86_64-linux.6.6-gnu.2.40 \
    -DZIG_TARGET_MCPU=x86_64_v3
  ninja -C build-zig

  # Stage 3: Bun final link
  cmake -B build-bun -G Ninja \
    -DENABLE_CANARY=OFF \
    -DUSE_STATIC_SQLITE=OFF \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_C_FLAGS="${CFLAGS}" \
    -DCMAKE_CXX_FLAGS="${CXXFLAGS}"
  ninja -C build-bun
}

package() {
  cd bun

  install -Dm755 build-bun/bun "${pkgdir}/usr/bin/bun"
  ln -s bun "${pkgdir}/usr/bin/bunx"

  install -Dm644 LICENSE.md -t "${pkgdir}/usr/share/licenses/${pkgname}/"

  # Shell completions
  install -Dm644 completions/bun.bash "${pkgdir}/usr/share/bash-completion/completions/bun"
  install -Dm644 completions/bun.fish "${pkgdir}/usr/share/fish/vendor_completions.d/bun.fish"
  install -Dm644 completions/bun.zsh "${pkgdir}/usr/share/zsh/site-functions/_bun"
}

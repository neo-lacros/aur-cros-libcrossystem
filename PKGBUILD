# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-libcrossystem
pkgver=0.0.1
pkgrel=1
pkgdesc='ChromiumOS crossystem library for reading system properties'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/libcrossystem'
license=('BSD-3-Clause')
depends=('cros-vboot-reference' 'cros-libchrome' 'cros-libbrillo' 'gcc-libs' 'glibc')
makedepends=('clang' 'cros-common-mk' 'git' 'gn' 'lld' 'llvm' 'compiler-rt' 'ninja' 'pkgconf' 'python')
options=('!lto')

_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  local base=""
  [[ -n "${CROS_LOCAL_SRC:-}" ]] || return 0
  base="$(cd "${startdir:-$PWD}" && cd "${CROS_LOCAL_SRC}" 2>/dev/null && pwd)" || return 0
  [[ -d "${base}/tree/src/platform2/libcrossystem" ]] && _local_src_dir="${base}/tree/src/platform2"
  [[ -z "${_local_src_dir}" && -d "${base}/src/platform2/libcrossystem" ]] && _local_src_dir="${base}/src/platform2"
  [[ -z "${_local_src_dir}" && -d "${base}/platform2/libcrossystem" ]] && _local_src_dir="${base}/platform2"
  return 0
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=()
  sha256sums=()
else
  source=(
    'platform2::git+https://chromium.googlesource.com/chromiumos/platform2.git#branch=main'
  )
  sha256sums=(
    'SKIP'
  )
fi

prepare() {
  local src_dir="${srcdir}/platform2"

  _resolve_local_src
  [[ -z "${_local_src_dir}" ]] || src_dir="${_local_src_dir}"

  rm -rf "${srcdir}/work"
  mkdir -p "${srcdir}/work"

  install -Dm644 "${src_dir}/LICENSE" "${srcdir}/work/LICENSE"
  tar -C "${src_dir}/libcrossystem" \
    --exclude='./.git' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    --exclude='*.pyo' \
    -cf - . | tar -C "${srcdir}/work" -xf -
}

build() {
  # Some build images ship protobuf.pc and protobuf-lite.pc with a Conflicts
  # rule for identical versions; the conflict is spurious here.
  export PKG_CONFIG_IGNORE_CONFLICTS=1
  cd "${srcdir}/work"
  export CC=clang
  export CXX=clang++
  export AR=llvm-ar

  rm -rf "${srcdir}/out"
  platform2-arch-build \
    --pkg libcrossystem \
    --src "${srcdir}/work" \
    --out "${srcdir}/out" \
    --libdir /usr/lib \
    --use-flags "" \
    --action deviterate \
    -- libcrossystem libcrossystem_pc
}

package() {
  # Deterministic, explicit installation only: NO `if` blocks, NO `|| true`.
  install -Dm755 "${srcdir}/out/out/Default/lib/libcrossystem.so" \
    "${pkgdir}/usr/lib/libcrossystem.so"
  install -Dm644 "${srcdir}/out/out/Default/obj/libcrossystem/libcrossystem.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libcrossystem.pc"
  install -Dm644 "${srcdir}/work/crossystem.h" \
    "${pkgdir}/usr/include/libcrossystem/crossystem.h"
  install -Dm644 "${srcdir}/work/crossystem_fake.h" \
    "${pkgdir}/usr/include/libcrossystem/crossystem_fake.h"
  install -Dm644 "${srcdir}/work/crossystem_vboot_interface.h" \
    "${pkgdir}/usr/include/libcrossystem/crossystem_vboot_interface.h"
  install -Dm644 "${srcdir}/work/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}

# Maintainer: Alex-G <https://github.com/Alex-G>
# Based on godot-beta-bin by Vitalii Kuzhdin and Nova Bürky

_pkgbase="godot-physx"
_pkgname=(
  "${_pkgbase}"
  "${_pkgbase/godot/godot-mono}"
)
pkgbase="${_pkgbase}-bin"
pkgname=(
  "${_pkgname[@]/%/-bin}"
  "${_pkgbase}-export-templates-linux-bin"
  "${_pkgbase}-export-templates-windows-bin"
  "${_pkgbase}-export-templates-android-bin"
  "${_pkgbase/godot/godot-mono}-export-templates-linux-bin"
  "${_pkgbase/godot/godot-mono}-export-templates-windows-bin"
)
# upstream tag with '-' replaced by '_', e.g. 4.8-physx-0.4.0-beta -> 4.8_physx_0.4.0_beta
pkgver=4.8_physx_0.4.0_beta
_tag="${pkgver//_/-}"
_godotver="${_tag%%-*}"
pkgrel=1
pkgdesc="Godot Engine with the NVIDIA PhysX 5 module (GPU physics, Blast, Flow, water, hair)"
arch=(
  'x86_64'
)
url="https://github.com/uno1982/godot"
license=(
  'MIT'
  'BSD-3-Clause'
)
makedepends=(
  'desktop-file-utils'
)
options=(
  '!strip'
  '!debug'
)
_pkgsrc="godot-${_tag}"
_rel="${url}/releases/download/${_tag}"
_raw="https://raw.githubusercontent.com/uno1982/godot/${_tag}"
_tpz=(
  "${_pkgsrc}-linux-x86_64-export-templates.tpz"
  "${_pkgsrc}-windows-x86_64-export-templates.tpz"
  "${_pkgsrc}-android-arm64-export-templates.tpz"
  "${_pkgsrc}-linux-x86_64-dotnet-export-templates.tpz"
  "${_pkgsrc}-windows-x86_64-dotnet-export-templates.tpz"
)
source=(
  "${_pkgsrc}-org.godotengine.Godot.desktop::${_raw}/misc/dist/linux/org.godotengine.Godot.desktop"
  "${_pkgsrc}-org.godotengine.Godot.xml::${_raw}/misc/dist/linux/org.godotengine.Godot.xml"
  "${_pkgsrc}-godot.6::${_raw}/misc/dist/linux/godot.6"
  "${_pkgsrc}-icon.svg::${_raw}/misc/logo/icon.svg"
  "${_tpz[@]/#/${_rel}/}"
)
source_x86_64=(
  "${_rel}/${_pkgsrc}-linux-x86_64-editor.zip"
  "${_rel}/${_pkgsrc}-linux-x86_64-dotnet-editor.zip"
)
noextract=(
  "${source_x86_64[@]##*/}"
  "${_tpz[@]}"
)
# https://github.com/uno1982/godot/releases (SHA256SUMS.txt)
sha256sums=('e62c1dda56eae7464d8bcefa1af6604d95b2219f2fa56e528cf7ffdce82ed6c3'
            '16f3c4bbb80ccadde2bf4ab5681b60418aeab91ec98fc156a286af192890d891'
            '945ea46cded50c1b6efb521efc7a77b9596f79dc8ec55374c4a523f9810c5590'
            '1443ae974842b81765d5b50e6a729ebbf41eba2e9e515ab0919f2ea5c8b8f475'
            'bc8f629b6c63b9d9bcb8d917721fa96be457d2f71a2f2c546a56c77c12f5d56a'
            '0a817c56cc7297ff60150e9efc2230cd7fac18dadb336cde9e5a4e0d6091218a'
            'f8342a698b7a819066a5de0f775c6f26dfe603cf3d9f8304e551b6020cc1a56f'
            '5134ff86f392e24e0ced7909338006faf52086be08718f7899d80c0b2c8786d5'
            'ec1951a3370d305264d4a72152d4d9d3852d07e81dec049fa3106923f412c31b')
sha256sums_x86_64=('d84b801ae4700e11649ff0226c124e43be6d7fbd83455d8eed7af08dbea001d9'
                   '573c7896ee761019351ef288c208ff8f2c05943ecfcae1f3cb3de5463fbcdf25')

prepare() {
  cd "${srcdir}"

  # Both zips are flat (binary + bundled NVIDIA libs at the top level): unpack each into its own dir.
  local _zip
  for _zip in "${source_x86_64[@]##*/}"; do
    rm -rf "${_zip%.zip}"
    mkdir "${_zip%.zip}"
    bsdtar -xf "${_zip}" -C "${_zip%.zip}"
  done

  # Every .tpz holds templates/ with its own version.txt and licenses: same, one dir each.
  local _t
  for _t in "${_tpz[@]}"; do
    rm -rf "${_t%.tpz}"
    mkdir "${_t%.tpz}"
    bsdtar -xf "${_t}" -C "${_t%.tpz}"
  done

  # godot-physx-bin replaces the official godot package, so it keeps upstream's desktop entry
  # (Exec=godot, Icon=godot) and file names; the .NET editor gets its own.
  cp -f "${_pkgsrc}-org.godotengine.Godot.desktop" "org.godotengine.Godot.desktop"
  cp -f "${_pkgsrc}-org.godotengine.Godot.desktop" "org.godotengine.Godot-mono-physx.desktop"
  desktop-file-edit --set-key="Exec" --set-value="godot-mono-physx %f" "org.godotengine.Godot-mono-physx.desktop"
  desktop-file-edit --set-icon="godot-mono-physx" "org.godotengine.Godot-mono-physx.desktop"
  desktop-file-edit --set-name="Godot Engine Mono (PhysX)" "org.godotengine.Godot-mono-physx.desktop"
}

# $1: index into source_x86_64, $2: editor binary name inside the zip,
# $3: command, icon and man page name, $4: desktop file ID (also names the MIME file)
_package_common() {
  local source_array="source_${CARCH}[$1]"
  local source_url="${!source_array}"
  local source_artifact="${source_url##*/}"
  local _bin="$2"
  local _cmd="$3"
  local _id="$4"
  local _name="${pkgname%-bin}"

  # The editor finds the PhysX/Blast/Flow libs (and GodotSharp/) next to itself via $ORIGIN,
  # so the whole zip goes into one private dir per package.
  cd "${srcdir}/${source_artifact%.zip}"
  install -vd "${pkgdir}/usr/lib/${_name}"
  cp -aT --no-preserve=ownership . "${pkgdir}/usr/lib/${_name}"
  rm -v "${pkgdir}/usr/lib/${_name}/"{LICENSE.txt,COPYRIGHT.txt,godot_physx-LICENSE.txt,PHYSX-LICENSE.md,ALEMBIC-LICENSE.md}
  chmod -v 755 "${pkgdir}/usr/lib/${_name}/${_bin}"

  install -vDm644 -t "${pkgdir}/usr/share/licenses/${pkgname}" \
    LICENSE.txt COPYRIGHT.txt godot_physx-LICENSE.txt PHYSX-LICENSE.md ALEMBIC-LICENSE.md

  cd "${srcdir}"
  install -vDm644 "${_pkgsrc}-icon.svg" "${pkgdir}/usr/share/icons/hicolor/scalable/apps/${_cmd}.svg"
  install -vDm644 "${_pkgsrc}-godot.6" "${pkgdir}/usr/share/man/man6/${_cmd}.6"
  install -vDm644 "${_pkgsrc}-org.godotengine.Godot.xml" "${pkgdir}/usr/share/mime/packages/${_id}.xml"
  install -vDm644 "${_id}.desktop" "${pkgdir}/usr/share/applications/${_id}.desktop"

  install -vd "${pkgdir}/usr/bin"
  ln -vsf "/usr/lib/${_name}/${_bin}" "${pkgdir}/usr/bin/${_cmd}"
}

# $1: platform part of the .tpz name, e.g. linux-x86_64 or linux-x86_64-dotnet
_package_templates() {
  local _dir="${srcdir}/${_pkgsrc}-$1-export-templates/templates"
  # 4.8.stable, or 4.8.stable.mono for .NET: the folder name the editor looks for
  local _ver="$(<"${_dir}/version.txt")"
  local _dest="${pkgdir}/usr/share/${_pkgbase}/export_templates/${_ver}"

  # Godot only reads templates from ~/.local/share/godot/export_templates/<version>/
  # (see the .install message), so they live under /usr/share/godot-physx to be linked
  # from there. The per-platform packages share that folder, so version.txt (not needed
  # once installed) and the licenses stay out of it.
  install -vd "${_dest}"
  find "${_dir}" -maxdepth 1 -type f ! -name 'version.txt' ! -name '*LICENSE*' ! -name 'COPYRIGHT.txt' \
    -exec cp -v --preserve=mode --no-preserve=ownership -t "${_dest}" {} +

  install -vDm644 -t "${pkgdir}/usr/share/licenses/${pkgname}" \
    "${_dir}/"{LICENSE.txt,COPYRIGHT.txt,godot_physx-LICENSE.txt,PHYSX-LICENSE.md,ALEMBIC-LICENSE.md}
}

package_godot-physx-bin() {
  depends=(
    'gcc-libs'
    'glibc'
  )
  optdepends=(
    'nvidia-utils: GPU (CUDA) PhysX simulation'
    "${_pkgbase}-export-templates-linux-bin: export to Linux"
    "${_pkgbase}-export-templates-windows-bin: export to Windows"
    "${_pkgbase}-export-templates-android-bin: export to Android"
  )
  # Drop-in replacement for the official godot package: same command, desktop entry,
  # icon, man page and MIME file, so installing this one removes godot.
  provides=(
    "${pkgname%-bin}=${pkgver}"
    "godot=${_godotver}"
  )
  conflicts=(
    "${pkgname%-bin}"
    'godot'
  )

  _package_common 0 "godot.linuxbsd.editor.x86_64" "godot" "org.godotengine.Godot"
  ln -vsf "godot" "${pkgdir}/usr/bin/${pkgname%-bin}"
}

package_godot-mono-physx-bin() {
  pkgdesc="Godot Engine with the NVIDIA PhysX 5 module (GPU physics, Blast, Flow, water, hair) - C#/.NET edition"
  depends=(
    'gcc-libs'
    'glibc'
    'dotnet-sdk>=10'
  )
  optdepends=(
    'nvidia-utils: GPU (CUDA) PhysX simulation'
    "${_pkgbase/godot/godot-mono}-export-templates-linux-bin: export to Linux"
    "${_pkgbase/godot/godot-mono}-export-templates-windows-bin: export to Windows"
  )
  provides=(
    "${pkgname%-bin}=${pkgver}"
  )
  conflicts=(
    "${pkgname%-bin}"
  )

  _package_common 1 "godot.linuxbsd.editor.x86_64.mono" "godot-mono-physx" "org.godotengine.Godot-mono-physx"
}

package_godot-physx-export-templates-linux-bin() {
  pkgdesc="Export templates for Godot Engine with the NVIDIA PhysX 5 module - Linux x86_64"
  arch=('any')
  install="${_pkgbase}-export-templates.install"
  provides=(
    "${pkgname%-bin}=${pkgver}"
  )
  conflicts=(
    "${pkgname%-bin}"
  )

  _package_templates linux-x86_64
}

package_godot-physx-export-templates-windows-bin() {
  pkgdesc="Export templates for Godot Engine with the NVIDIA PhysX 5 module - Windows x86_64"
  arch=('any')
  install="${_pkgbase}-export-templates.install"
  provides=(
    "${pkgname%-bin}=${pkgver}"
  )
  conflicts=(
    "${pkgname%-bin}"
  )

  _package_templates windows-x86_64
}

package_godot-physx-export-templates-android-bin() {
  pkgdesc="Export templates for Godot Engine with the NVIDIA PhysX 5 module - Android arm64"
  arch=('any')
  install="${_pkgbase}-export-templates.install"
  provides=(
    "${pkgname%-bin}=${pkgver}"
  )
  conflicts=(
    "${pkgname%-bin}"
  )

  _package_templates android-arm64
}

package_godot-mono-physx-export-templates-linux-bin() {
  pkgdesc="C#/.NET export templates for Godot Engine with the NVIDIA PhysX 5 module - Linux x86_64"
  arch=('any')
  install="${_pkgbase}-export-templates.install"
  provides=(
    "${pkgname%-bin}=${pkgver}"
  )
  conflicts=(
    "${pkgname%-bin}"
  )

  _package_templates linux-x86_64-dotnet
}

package_godot-mono-physx-export-templates-windows-bin() {
  pkgdesc="C#/.NET export templates for Godot Engine with the NVIDIA PhysX 5 module - Windows x86_64"
  arch=('any')
  install="${_pkgbase}-export-templates.install"
  provides=(
    "${pkgname%-bin}=${pkgver}"
  )
  conflicts=(
    "${pkgname%-bin}"
  )

  _package_templates windows-x86_64-dotnet
}

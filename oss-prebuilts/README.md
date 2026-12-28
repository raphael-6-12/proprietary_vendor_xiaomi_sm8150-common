# Built open-source components

Files here are built from source by us and shipped ready-made, so a ROM tree
does not need the repositories they come from, and every tree ships the same
binaries. Each folder is its own Soong namespace, added by the common device
tree (msmnile.mk).

To build from source instead, put the source repo in the tree and export
`SM8150_OSS_FROM_SOURCE=true`; the device tree then leaves these namespaces
out.

| Folder | Installs | Built from | Source folder |
|---|---|---|---|
| `mesa/` | `libEGL_adreno`, `libGLESv1_CM_adreno`, `libGLESv2_adreno`, `libgallium_dri`, `vulkan.adreno`, `libgpudataproducer` (arm64) | Mesa with kondors1995's Adreno 5xx/6xx render fixes and our KGSL and YUV sampling fixes, commit fccbcec | `external/mesa` |
| `hvdcp_opti/` | `/vendor/bin/hvdcp_opti` (arm64) | our charger policy daemon, commit 3921021 | `vendor/qcom/opensource/hvdcp_opti` |

Mesa built on 2026-12-28 with the Mesa repository's `build.sh` (Android NDK r29; see `mesa/BUILD-INFO.txt`), hvdcp_opti on 2026-12-27 in the RisingOS 9.1 (Android 17 QPR2) tree.

Mesa is under the MIT licence and a few other permissive ones; see
`mesa/LICENSE.rst`.

## Updating

Run `./build.sh` in the source repository and unzip its `*-prebuilt.zip` over
the folder here, or build the ROM in a tree that has the source folder and
copy the files from `out/target/product/raphael/vendor/`, keeping the layout.
Then update the commit ids above.

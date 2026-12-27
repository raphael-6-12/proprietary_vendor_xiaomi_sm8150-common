# Built open-source components

Files here are built from source by us and shipped ready-made, so a ROM tree
does not need the repositories they come from. Each folder is its own Soong
namespace. The common device tree (msmnile.mk) adds a namespace only when the
matching source folder is missing from the tree, so a tree that does have the
source keeps building from it.

| Folder | Installs | Built from | Used when the tree lacks |
|---|---|---|---|
| `mesa/` | `libEGL_adreno`, `libGLESv1_CM_adreno`, `libGLESv2_adreno`, `libgallium_dri`, `vulkan.adreno`, `libgpudataproducer` (arm64) | Mesa with kondors1995's Adreno 5xx/6xx render fixes and our KGSL fixes, commit 3a0dd4c | `external/mesa` |
| `hvdcp_opti/` | `/vendor/bin/hvdcp_opti` (arm64) | our charger policy daemon, commit 3921021 | `vendor/qcom/opensource/hvdcp_opti` |

Built on 2026-12-27 in the RisingOS 9.1 (Android 17 QPR2) tree.

Mesa is under the MIT licence and a few other permissive ones; see
`mesa/LICENSE.rst`.

## Updating

Build the ROM in a tree that has the source folder, then copy the files from
`out/target/product/raphael/vendor/` over the ones here, keeping the layout,
and update the commit ids above.

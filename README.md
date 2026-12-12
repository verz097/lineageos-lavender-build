# LineageOS 22.2 for Xiaomi Redmi Note 7 (lavender) — GitHub Actions build

Unofficial LineageOS 22.2 (Android 15) build for the Redmi Note 7 / 7S
(codename `lavender`, SDM660), compiled entirely on GitHub Actions
free runners — no local PC required.

Device trees / vendor blobs / kernel: the maintained
[pix106](https://github.com/pix106) forks used by current lavender builds:

- `device/xiaomi/lavender` — `lineage-22.2-dynamic`
- `device/xiaomi/sdm660-common` — `15-dynamic`
- `vendor/xiaomi/lavender` + `vendor/xiaomi/sdm660-common` — `15`
- `kernel/xiaomi/sdm660` — `android_kernel_xiaomi_southwest-4.19` (`main`)

(see `.repo/local_manifests/lavender.xml`)

## Building

Actions → "Build LineageOS 22.2 for lavender" → Run workflow.
The resulting `lineage-22.2-*-lavender.zip` and `recovery.img` land in the
run artifacts and in a GitHub Release.

Notes on the free runner: after freeing preinstalled toolchains ~116 GB is
available; the source sync is shallow (`--depth=1`). A cold build may exceed
the 6 h job limit — in that case ccache is saved and a second run (with the
warm cache) usually finishes. Re-run the workflow as needed.

## Flashing

The phone already has an unlocked bootloader and a custom recovery, so no PC
is needed: put the zip on internal storage, boot to recovery, install it.
**Back up first** (internal storage is wiped when switching ROMs / formatting
`/data`). SHA256 sums are published next to the zip.

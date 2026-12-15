# LineageOS 22.2 (Android 15) for Xiaomi Redmi Note 7 (lavender) — GitHub Actions build

Unofficial LineageOS 22.2 (Android 15) build for the Redmi Note 7 / 7S
(codename `lavender`, SDM660), compiled entirely on GitHub Actions
free runners — no local PC required.

## Agreed specification (2026-12-13, switched to 22.2 on 2026-12-15)

Branch history: the first target was lineage-24.0 (Android 17); three
runs (49098708215, 49351545529, 49442756553) all died during `repo sync`
with "No space left on device" — even the deeply trimmed 24.0 tree does
not fit the ~117 GB free on a free runner. Per user decision we fell
back to the proven lineage-22.2 (Android 15) trees.

- **Goal:** first test build of LineageOS for lavender on the 22.2 branch.
- **Expected result:** a flashable `lineage-24.0-*-lavender.zip` plus
  `recovery.img` from the same build, published as workflow artifacts
  and a GitHub Release, with SHA256 sums.
- **Variant:** `userdebug` lunch target (`lineage_lavender-userdebug`)
  for easier diagnostics on the experimental 4.19 kernel.
- **Partitions:** dynamic partitions (`lineage-24.0-dynamic` trees).
- **Install method:** clean install (format `/data`) via the build's own
  recovery. A backup is mandatory before flashing.
- **Constraints:** free GitHub runners (4 cores / 16 GB / ~116 GB free
  disk after cleanup, 6 h per job). A cold build may exceed the job
  limit; reruns with warm ccache are expected and accepted.
- **Test criteria:** (1) workflow sync from `lineage-24.0` manifest plus
  local manifest succeeds; (2) `mka bacon recoveryimage` completes;
  (3) zip + recovery.img published with checksums; (4) on-device: flash
  recovery.img, format data, install zip, device boots to launcher —
  report what works/broken (Wi-Fi, calls, camera, sensors).

## Device trees (pix106 forks)

- `device/xiaomi/lavender` — `lineage-22.2-dynamic`
- `device/xiaomi/sdm660-common` — `15-dynamic`
- `vendor/xiaomi/lavender` + `vendor/xiaomi/sdm660-common` — `15`
- `kernel/xiaomi/sdm660` — `android_kernel_xiaomi_southwest-4.19` (`main`)

(see `.repo/local_manifests/lavender.xml`. For 22.2 the kernel config
is the full `lavender_defconfig` inside southwest-4.19 — verified
2026-12-15: `arch/arm64/configs/lavender_defconfig` exists there,
while southwest-ng uses the defconfig+config-fragment scheme and has
no such file. The 24.0-style kernel is intentionally not used here.)

Note: LineageOS 22.2 official support does not include lavender
(no sdm660/lavender projects in the default manifest, kernel stays
4.19) — this is an unofficial build on maintained pix106 trees.

## Building

Actions → "Build LineageOS 22.2 for lavender" → Run workflow.
The resulting zip and `recovery.img` land in the run artifacts and in a
GitHub Release.

## Flashing (no PC)

1. Back up everything important (clean install wipes `/data`).
2. Copy the zip and `recovery.img` to internal storage
   (the phone currently has ~4.8 GB free — enough for the zip).
3. Boot the existing custom recovery → Install → select `recovery.img`
   → flash to Recovery partition → reboot to recovery.
4. Format Data (type `yes`), then install the LineageOS zip.
5. Reboot. First boot diagnostics via adb/logcat (userdebug build).

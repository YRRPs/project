# Handover: OPlus integrations on OnePlus Open (`xueying`)

Date: 2026-12-15
Status: Merged, not built, not released
Audience: `yrrp-release-manager`

## Summary

Three integrations that only `salami` had now exist for `xueying`:

1. Indoor auto-brightness tuning.
2. OnePlus Camera integration (stock OPlus Camera).
3. OnePlus Gallery (stock Gallery).

All source PRs are merged to the default branches. Nothing has been built, flashed, or released. The builder (`192.168.4.243:4242`) was unreachable from the authoring machine, so no `check`, `prepare`, or `launch` ran.

## Merged source

Pass these SHAs as the exact release sources.

| Build path | Repository | Default-branch SHA |
|---|---|---|
| (manifest) | `YRRPs/android` | `344235413d33a0a3598a2688e7a96d7f41ac4293` |
| `device/oneplus/xueying` | `YRRPs/android_device_oneplus_xueying` | `587f3d9fce01e9beb57c20638c4b34cf1d2c7db9` |
| `vendor/extra` | `YRRPs/android_vendor_extra` | `399e3dee116c92b133def4c0ce43cbe330b947ae` |
| `vendor/oneplus/xueying` | `YRRPs/proprietary_vendor_oneplus_xueying` (new fork of TheMuppets) | `e89235604487b97975c2b9f6da8dcb1aa6bd4c56` |
| `vendor/oplus/camera-xueying` | `YRRPs/proprietary_vendor_oplus_camera-xueying` (new, private, Git LFS) | `004bb07005125a64b4126c9daa0a79a2f57447d9` |
| `packages/apps/Settings` | `YRRPs/android_packages_apps_Settings` | `d038498615f450d62a36469cbef1f85bc2fe7d6a` |
| (project) | `YRRPs/project` | `3ee729c6fe1f56e93e36d64c1e091b7fda9308a2` (before this handover PR) |

Merged PRs: `android_vendor_extra#11`, `proprietary_vendor_oneplus_xueying#1`, `android_device_oneplus_xueying#3`, `android#14`, `project#119`, `android_packages_apps_Settings#20`. The camera repo has no PR; its first commit went straight to `lineage-23.2`.

## What changed

### Indoor auto-brightness (`android_vendor_extra`)

- New overlay `YrrpXueyingAutoBrightness`, installed by `product.mk` only on `lineage_xueying`.
- `tools/autobrightness/gen_overlay.py` now takes `--device salami|xueying`.
- The xueying upstream curve equals salami's. A test fails if they diverge. The salami divisor `D=5` applies. The live `dumpsys display` on the Open showed the same curve on both panels.

### Camera and Gallery

- `vendor/oplus/camera-xueying` holds stock OplusCamera 6.020.980 and OppoGallery2 16.50.8. Both come from `CPH2551_11.H.23_3230_202609102312` (OxygenOS 16.0.5.1301, IN). That is the same OOS build as the Muppets xueying blobs.
- It is a port of `camera-salami`. `version_pin.py` pins the firmware.
- The SDK and camera apktool patches applied unchanged.
- Gallery patches needed edits because obfuscated names differ:
  - `0002`: `lu0` became `rx0`.
  - `0003`: `ywk` became `hfm` and `kmz` became `wd10`.
  - `0001` now maps 22 `oppo.permission.OPPO_COMPONENT_SAFE` gates instead of 20.
- The Open's Gallery has 23 components that Salami's lacks: Heytap cloud sync, account SDK, and tracking providers. The two exported gated ones (`CloudSyncAlbumActivity`, `AccountManager$LoginReceiver`) are mapped to `oplus.permission.OPLUS_COMPONENT_SAFE`. Review this. The fixture `tests/fixtures/oppo_gallery_16_50_8.json` was regenerated from the Open's stock manifest.
- `device/oneplus/xueying` now:
  - inherits `vendor/oplus/camera-xueying/opluscamera.mk` with `inherit-product-if-exists`;
  - sets `BUILD_BROKEN_VENDOR_PROPERTY_NAMESPACE := true`;
  - ships odm `libui` as `libui_oplus` and repoints `libEIS`, `libHIS`, `libsharebuffer_impl`, `camera.oemlayer`, and `com.oplus.node.sstabphoto` at it (mirrors `salami#1` and `#2`);
  - adds `libOplusSecurity.so`.
- `vendor/oneplus/xueying` was re-extracted from the same dump with the new device `extract-files.py`. A clean re-extraction reproduced every existing blob byte for byte. Only the five libui consumers changed, plus the two new libs.
- The manifest adds `vendor/oplus/camera-xueying` (remote `private`) and switches `vendor/oneplus/xueying` to the YRRPs fork.

### Settings and docs

- Settings: the `salamiDevice` gate became `oplusIntegrationDevice` (true for `salami` and `xueying`). Reason code `salami_only` became `oplus_device_only`. The dump line is now `gate=oplusIntegrationDevice`.
- README, `docs/design/rom-feature-inventory.md`, and `tests/test_source_policy.py` list the three features for both devices under "OPlus integrations (OnePlus 11 and OnePlus Open)".

## Verification done

- `android_vendor_extra`: unit tests and `tests/test-product-mk.sh` pass.
- `camera-xueying`: 53 tests pass with `APKTOOL_JAR` set to apktool 3.0.2 (sha256 `eee4669a704a14e0623407e6701b0b91887e61e1e4049cb7a82833e14ae8b5fd`).
- `project`: `tests.test_source_policy` passes.
- Not run: Settings robotests, `m Settings`, any Android build, any device test.

## What you must do

1. Confirm the builder can read the private repo `YRRPs/proprietary_vendor_oplus_camera-xueying` and fetch its Git LFS objects (about 350 MB of APKs and jars). The `repo sync` must pull LFS for the OplusCamera, OppoGallery2, SDK, and OplusAppPlatform files.
2. Fetch `origin` for `project` and create the clean release worktree at the project SHA under `.workdirs/`, per `docs/build/environment.md`. Use the SHA of this handover PR's merge if it is merged first.
3. List targets with `python3 scripts/yrrp-release.py targets`.
4. Run gating checks on the merged SHAs, at least `m:Settings` and `m:SettingsRoboTests`, for `--device xueying`:

   ```bash
   python3 scripts/yrrp-release.py check --workspace release --device xueying \
     --project-sha <project-sha> \
     --repo device/oneplus/xueying=587f3d9fce01e9beb57c20638c4b34cf1d2c7db9 \
     --repo vendor/extra=399e3dee116c92b133def4c0ce43cbe330b947ae \
     --repo vendor/oneplus/xueying=e89235604487b97975c2b9f6da8dcb1aa6bd4c56 \
     --repo vendor/oplus/camera-xueying=004bb07005125a64b4126c9daa0a79a2f57447d9 \
     --repo packages/apps/Settings=d038498615f450d62a36469cbef1f85bc2fe7d6a \
     --target m:Settings
   python3 scripts/yrrp-release.py wait --run-id <run-id>
   ```

   Repeat with `--target m:SettingsRoboTests`. If the Lineage AssetManager blocker still stops robotests, record the exact blocker. Do not claim they ran.
5. Make sure the manifest at `344235413d33a0a3598a2688e7a96d7f41ac4293` is the one synced on the builder, so `vendor/oplus/camera-xueying` exists and `vendor/oneplus/xueying` comes from the YRRPs fork.
6. Run `prepare` with the same `--repo` list, `--require-check <run-id>`, `--require-target <id>` for each gating target, and `--device xueying`. Present the returned evidence and `--manifest-sha256` to the user.
7. After the user gives the exact **Build and release** approval, run `launch --channel xueying/gapps` with the returned `--manifest-sha256`. Follow the build with `wait`.
8. Complete the release as `docs/build/environment.md` requires: checksums, signatures, healthy endpoints, serial device proof, and the private receipt `.claude/releases/gapps-<build-id>.md`.
9. Optional second channel: `salami` is unaffected in behaviour, but its build also picks up the Settings and `vendor/extra` changes. Run the `salami/gapps` or `salami/vanilla` checks if you ship it.

## Expected first-build risks

This is the first build of `lineage_xueying` with `TARGET_USES_OPLUS_CAMERA`. Watch for:

- Soong analysis errors about `libui_oplus` or mixed `android.hardware.graphics.common` AIDL versions. Salami hit this and fixed it by retargeting `common-V3` to `common-V7`. The same fixup is in place here.
- Sepolicy compile errors from `vendor/oplus/camera-xueying/sepolicy` on the xueying vendor policy.
- A boot loop from `ro.control_privapp_permissions=enforce` if a privapp allowlist is missing. The allowlists are `privapp-permissions-oplus-camera.xml` (system_ext) and `privapp-permissions-oplus-gallery.xml` (product).
- Boot-jar problems from `oplus-fwk-camera` in `PRODUCT_BOOT_JARS`.

## Device checks after install

Device: OnePlus Open, serial per the release. The phone currently runs `lineage-23.2-xueying-gapps-20261103-012347`.

1. `adb shell pm list packages | grep -E 'com.oplus.camera|com.oneplus.gallery'` lists both packages.
2. Open the camera. Take a photo and a video from the main, ultra-wide, and telephoto cameras. The shutter must produce a photo. Salami's first attempt did not.
3. Check the camera thumbnail opens in Gallery, and that editing, sharing, and Google Lens work.
4. Test the cover-screen and inner-screen front cameras. No fold-specific camera handling was ported.
5. `adb shell cmd overlay list android` lists `org.yrrp.overlay.xueying.autobrightness`. Check the indoor brightness feels dimmer than before.
6. Settings → YRRPs → Misc → Features shows Indoor auto-brightness, OnePlus Camera, and OnePlus Gallery as **Available**.
7. `adb logcat -b crash` shows no `camerahalserver` or `com.oplus.camera` crashes. Check `libHeifEncoderWrapper.so dlopen failed` does not appear.

## Known gaps

- No fold-specific camera work.
- Heytap cloud sync in Gallery is present but cannot work without a Heytap account. Consider stripping it in a later change.
- The camera and Gallery blobs are pinned to one firmware. Updating them needs a new dump, new patches, a new fixture, and a new pin in `version_pin.py`.

## Local artifacts

The authoring machine holds the firmware dump (`~/Documents/yrrp/firmware`, about 17 GB), the extraction tree (`~/Documents/yrrp/aosp-lite`), and tools. Delete them when no longer needed.

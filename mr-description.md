# Merge Request: Center preview and light table views on camera focus point when opening an image

## Overview

When enabled in **Setup → Views → Preview → "Center preview on focus point when opening"**, opening an image in the Main Window Preview or Light Table (both panels) automatically:

1. **Zooms** to a configurable percentage (default **100 %** = natural pixel size)
2. **Centers** on the bounding box of the image's **in-focus AF points**
3. Applies optional **horizontal/vertical offsets** (percent of viewport size) to shift the point away from dead centre if desired

The setting is off by default; no change to the existing focus-point overlay behaviour.

**Scope:** Only views backed by `ItemPreviewView` are covered. `SurveyStack` embeds an `ItemPreviewView`, so **Survey inherits the same behaviour automatically**. ShowFoto is **out of scope**: it uses `Canvas`/`EditorStackView`, not `ItemPreviewView`; covering it would be a separate change (and would need separate options on the ShowFoto setup page).

## What changed (vs. upstream 9.2.0)

| File | Change |
|---|---|
| `core/utilities/focuspointmanagement/focuspointgroup.{h,cpp}` | new `FocusPointGroup::focusRegion()` — loads AF points on demand (overlay‑independent) and returns the bounding rect of in‑focus points in **original image coordinates** (zoom‑independent, via `DImgChildItem::originalRect()`); falls back to all points when none are flagged in‑focus. Also logs the AF‑point extraction duration. |
| `core/app/views/preview/itempreviewview.cpp` | `slotItemLoaded()` applies the configured zoom first, then maps the image‑space region with `zoomSettings()->mapImageToZoom()` before scrolling. Light Table and Survey inherit this class, so one patch covers those views. |
| `core/libs/settings/applicationsettings.{h,cpp,_p.h}` + `applicationsettings_views.cpp` | four new config keys (off by default): enable, zoom %, offset X %, offset Y % |
| `core/utilities/setup/album/setupalbumview_{p.h,preview.cpp,settings.cpp}` | Setup UI: checkbox + zoom/offset spinboxes with What's‑This help |
| `core/tests/widgets/regionframeitem_utest.cpp` | regression test for the zoom‑independence contract used by `focusRegion()` |

## Zoom / coordinate handling (review fix)

`focusRegion()` is expressed in **original image coordinates**, so it is independent of the zoom level that happened to be active when the image was loaded.

`ItemPreviewView::slotItemLoaded()` now applies the configured zoom **before** mapping the region centre into the zoomed coordinate system, using `ImageZoomSettings::mapImageToZoom()` — the same pattern already used by `SinglePhotoPreviewLayout::setZoomFactor()`:

```cpp
QRectF focusRegion = d->focusPointGroup->focusRegion();   // image coordinates
int zoom = ApplicationSettings::instance()->getPreviewCenterOnFocusPointZoom();
layout()->setZoomFactor(qMax(zoom, 1) / 100.0);
QPointF sceneCenter = d->item->zoomSettings()->mapImageToZoom(focusRegion.center());
```

This fixes the stale‑coordinate problem when the configured zoom differs from the current/fit zoom (e.g. moving from 25 % fit‑to‑window to 100 %).

## Performance

`FocusPointGroup::load()` now measures the synchronous AF‑point extraction (ExifTool) on the GUI thread and logs it:

```
FocusPointGroup: AF point extraction took <N> ms for <file>
```

Measured on Windows 11, using the `exiftool.exe` shipped with the installed digiKam and a JPEG on local disk (5 runs, cold executable): **254–294 ms, mean ≈ 270 ms per lookup**. RAW files and network storage will be slower. The extraction remains synchronous in this MR; if that cost is significant in practice, caching the extracted points per image (or moving the lookup off the GUI thread) is a natural follow‑up.

## Building / testing

- The MR is based on **upstream master** (current development line).
- Run `clang-format` on the touched files (KDE coding style) — upstream CI will catch style issues; a local `clang-format-18` install is recommended for pre‑commit checks.
- Full digiKam build requires KDE Craft (msys2) on Windows or a Linux box with 6‑10 GB free disk and 4‑8 CPU cores; incremental rebuilds after the first are minutes.
- The CI pipeline on `invent.kde.org/graphics/digikam` runs Linux Qt6 builds; Windows artefacts are not produced by CI but the compile verdict is reliable.

### Unit test

`core/tests/widgets/regionframeitem_utest.cpp::originalRectIsZoomIndependent()` asserts that:

- `DImgChildItem::originalRect()` is invariant across zoom changes,
- `rect()` is expressed in the parent's zoomed coordinates and does scale,
- `mapImageToZoom()` maps the image‑space centre onto the zoomed item centre.

Run it from a `-DBUILD_TESTING=ON` build:

```bash
ctest -R RegionFrameItem
# or: ./bin/digikam-regionframeitem_utest
```

KDE CI runs the widgets test suite automatically.

### Manual test matrix

For an image with AF metadata, with the feature enabled:

- fit‑to‑window zoom ≠ configured zoom (e.g. 25 % fit, 100 % configured)
- overlay enabled **and** disabled
- non‑zero horizontal/vertical offsets
- multiple AF points: in‑focus subset and the fallback‑to‑all case
- EXIF orientation 1/3/6/8
- reduced RAW preview (embedded preview) and full RAW decode
- opening in Preview and in both Light Table panels; confirm Survey inherits the behaviour

## Local installation (Windows, Craft build)

The Craft build is a self‑contained tree; run `C:\CraftRoot\bin\digikam.exe` directly. Do **not** copy it over an installed digiKam 9.2.0 `digikam.exe`: the installer bundles its own Qt6/KF6 DLLs and the Craft master build links different versions.

To keep the test library separate from the real one, use the existing command‑line options:

```powershell
C:\CraftRoot\bin\digikam.exe --config digikam-testrc --database-directory D:\digikam-test-db
```

## Upstream contribution

Upstream accepts merge requests at <https://invent.kde.org/graphics/digikam> (KDE account required). The feature commit is deliberately self‑contained so it can be cherry‑picked onto a fresh clone of master if needed.

## Version

- Based on digiKam **9.2.0** release tarball + `2a02a14` (cherry‑picked onto current upstream master).
- Feature flag default **off**; no regression if left disabled.

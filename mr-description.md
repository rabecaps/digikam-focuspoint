# Merge Request: Center preview and light table views on camera focus point when opening an image

## Overview

When enabled in **Setup → Views → Preview → "Center preview on focus point when opening"**, every time an image is opened in the Main Window Preview, Light Table (both panels), or ShowFoto the view automatically:

1. **Zooms** to a configurable percentage (default **100 %** = natural pixel size)
2. **Centers** on the bounding box of the image's **in‑focus AF points**
3. Applies optional **horizontal/vertical offsets** (percent of viewport size) to shift the point away from dead centre if desired

The setting is off by default; no change to the existing focus-point overlay behaviour.

## What changed (vs. upstream 9.2.0)

| File | Change |
|---|---|
| `core/utilities/focuspointmanagement/focuspointgroup.{h,cpp}` | new `FocusPointGroup::focusRegion()` — loads AF points on demand (overlay‑independent) and returns the bounding rect of in‑focus points in image coordinates; falls back to all points when none are flagged in‑focus |
| `core/app/views/preview/itempreviewview.cpp` | `slotItemLoaded()` applies zoom + centered scroll using the new setting; LightTable and ShowFoto inherit this class, so one patch covers all three views |
| `core/libs/settings/applicationsettings.{h,cpp,_p.h}` + `applicationsettings_views.cpp` | four new config keys (off by default): enable, zoom %, offset X %, offset Y % |
| `core/utilities/setup/album/setupalbumview_{p.h,preview.cpp,settings.cpp}` | Setup UI: checkbox + zoom/offset spinboxes with What's‑This help |

## Building / testing

- The MR is based on **upstream master** (current development line). 
- Run `clang-format` on the touched files (KDE coding style) — upstream CI will catch style issues; a local `clang-format-18` install is recommended for pre‑commit checks.
- Full digiKam build requires KDE Craft (msys2) on Windows or a Linux box with 6‑10 GB free disk and 4‑8 CPU cores; incremental rebuilds after the first are minutes.
- The CI pipeline on `invent.kde.org/graphics/digikam` runs Linux Qt6 builds; Windows artefacts are not produced by CI but the compile verdict is reliable.

## How to test locally (without a full build)

1. Clone digiKam from invent: `git clone https://invent.kde.org/graphics/digikam.git`
2. Checkout the MR branch: `git checkout -b focuspoint-centering-on-open origin/mr-ready-focuspoint-centering` (after the MR is merged, or cherry‑pick the commit manually).
3. Run digiKam, open an image with AF‑point metadata, go to **Setup → Views → Preview** and enable **"Center preview on focus point when opening"**.
4. Adjust the **zoom %**, **horizontal offset %**, **vertical offset %** spinners; verify the viewport centres on the focus point with the chosen settings.
5. Toggle the overlay with **Show Focus Points** — the new behaviour works independently of the overlay.

## Upstream contribution

Upstream accepts merge requests at <https://invent.kde.org/graphics/digikam> (KDE account required). The MR description above can be copied verbatim; the feature commit is deliberately self‑contained so it can be cherry‑picked onto a fresh clone of master if needed.

## Version

- Based on digiKam **9.2.0** release tarball + `2a02a14` (cherry‑picked onto current upstream master).
- Feature flag default **off**; no regression if left disabled.

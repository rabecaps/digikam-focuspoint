# digiKam — focus-point preview centering (fork)

Personal fork of [digiKam](https://www.digikam.org) 9.2.0 (upstream source from the
official release tarball on download.kde.org), carrying one feature on top:

> **Center preview and light-table views on the camera focus point when opening an image.**

Works in the Main Window Preview, the Light Table (both panels) and ShowFoto —
they all share the same `ItemPreviewView` canvas.

## The feature

New setting: **Setup → Views → Preview → "Center preview on focus point when opening"**

When enabled, every time an image is opened:

1. the view zooms to a configurable **zoom percentage** (default 100% = natural pixel size),
2. the viewport centers on the bounding box of the image's **in-focus AF points**,
3. optional horizontal/vertical **offsets** (percent of viewport size) shift the
   focus point away from dead center — useful to keep the subject's position
   stable while quickly stepping through a shoot.

The focus-point overlay itself is untouched: it still only shows when you toggle
"Show Focus Points", and this feature works with the overlay hidden.

## What changed (vs. 9.2.0 tarball)

| File | Change |
|---|---|
| `core/utilities/focuspointmanagement/focuspointgroup.{h,cpp}` | new `FocusPointGroup::focusRegion()` — loads AF points on demand (overlay-independent) and returns the bounding rect of in-focus points in image coordinates; falls back to all points if none are flagged in-focus |
| `core/app/views/preview/itempreviewview.cpp` | `slotItemLoaded()` applies zoom + centered scroll using the new setting |
| `core/libs/settings/applicationsettings.{h,cpp,_p.h}` + `applicationsettings_views.cpp` | four new config keys: enable, zoom %, offset X %, offset Y % (off by default) |
| `core/utilities/setup/album/setupalbumview_{p.h,preview.cpp,settings.cpp}` | Setup UI: checkbox + zoom/offset spinboxes with What's-This help |

## Building

digiKam is a large Qt6/KDE app. On Windows the supported way is KDE Craft
(msys2-based); see the upstream compilation docs:
<https://www.digikam.org/documentation/features/compilation/> and
<https://community.kde.org/Craft>.

There is no CI in this fork; the quickest way to get a Windows test build is to
push this branch as a merge request on invent.kde.org (the digiKam project's
GitLab) and download the KDE CI artifacts — see below.

## Contributing upstream

Upstream accepts contributions through merge requests at
<https://invent.kde.org/digikam/digikam> (a KDE account is required — the GitHub
repo `KDE/digikam` is only a stale mirror and GitHub PRs are not accepted).

The feature commit is intentionally self-contained so it can be cherry-picked
onto a fresh clone of upstream master. Before opening the MR:

- rebase onto current master (code may have drifted from 9.2.0),
- run `clang-format` on the touched files (KDE coding style),
- attach a test image with AF-point metadata to the MR for reviewers.

## Version history

- feature commit on top of baseline = upstream 9.2.0 tarball

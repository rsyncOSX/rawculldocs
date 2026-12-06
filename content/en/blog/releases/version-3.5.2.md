+++
author = "Thomas Evensen"
title = "Version 3.5.2"
date = "2026-12-06"
tags = ["changelog", "version 3.5.2"]
categories = ["changelog"]
+++

{{% alert title="Not yet released" color="warning" %}}
RawCull 3.5.2 is in development and not yet released. More updates will be included before release, so these notes will change.
{{% /alert %}}

RawCull 3.5.2 follows [3.5.1]({{< relref "version-3.5.1.md" >}}). Its main additions so far are burst-relative sharpness and **XMP sidecar support**: RawCull can exchange star ratings and rejects with Lightroom Classic, Capture One, DxO PhotoLab, and other XMP-aware editors. See [XMP Sidecars](/docs/xmp/) for the full workflow.

## Exchange ratings through XMP sidecars

- **File > Export Ratings to XMP…** (`Shift-Command-E`) writes RawCull's ratings to `.xmp` sidecars next to the RAW files. A preview lists what will be created, updated, cleared, or left unchanged before anything is written.
- **File > Import Ratings from XMP…** (`Shift-Command-I`) reads ratings changed by another editor back into RawCull, again with a preview first.
- When a catalog opens, RawCull checks its sidecars in the background. A banner above the catalog shows how many photos have new ratings and offers to review the import. Nothing is imported until you confirm.
- When a rating was changed both in RawCull and in a sidecar since the last exchange, you choose for each photo whether to keep RawCull's rating, keep the sidecar's, or skip it.
- A keeper is written as 1 star, a reject as −1, and 2–5 stars as is. Only the rating is changed. Labels, keywords, and develop settings in existing sidecars are left as the editor wrote them.
- Export and import show progress and can be stopped. Files already done are kept.

## Copy tagged files with sidecars

- The **Copy** sheet has a new **XMP Sidecars** section. **Copy XMP sidecars with the RAW files** copies each file's sidecar along with it.
- **Write changed ratings to sidecars before copying** exports ratings for the selected files first, so the copies carry your latest decisions. Writing is skipped in a dry run.
- If a sidecar has a conflict or is newer than RawCull's rating, Copy stops before anything is written or copied and offers to open **Export Ratings to XMP…**.

## Sharpness compared within each burst

- Sharpness is now one value, a **focus ratio** from PhotoAnalysisKit, measured around the camera's AF point, or around the detected subject when there is no AF point. Exposure and contrast no longer raise the score, so a darker or flatter frame is not marked softer than it is.
- The badges, the recommended frame in each burst, and the info panel all use this value. Before, they used three different numbers that could disagree.
- The value is only compared between frames of the same burst. **Sharpness** in the info panel's Culling section shows a frame's score relative to the sharpest frame in its burst, for example `Good · 78 % of burst best`. Frames outside a burst show the measured value.
- The grid and the loupe view no longer sort by sharpness. They sort by name or by similarity. Burst views order each burst's frames by sharpness.

## Fixes

- RawCull no longer writes a `parse_rsync_error_<timestamp>.txt` debug file to your home folder when rsync output has no statistics summary.

## Under the hood

- Added the [XMPSidecarKit](https://github.com/rsyncOSX/XMPSidecarKit) 1.0.0 package for reading and writing sidecars. Its workflow was tested first in a separate test app before being moved into RawCull.
- Updated ParseRsyncOutput to 1.0.2, which makes its debug file opt-in.
- Updated PhotoAnalysisKit to 1.4.2 for the gain-invariant focus ratio.
- Removed unused code found by Periphery.
- The exchange state is stored in RawCull's app container, separate from the saved culling data. Imported ratings are recorded only after the culling data has been saved.
- Added unit tests for the rating mapping between RawCull and XMP.
- Moved the internal planning documents from the source repository to the technical documentation.

These notes cover the changes from the `v3.5.1` tag through commit `a970a053` (RawCull 3.5.2, build 474).

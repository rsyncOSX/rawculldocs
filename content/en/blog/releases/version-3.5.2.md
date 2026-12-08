+++
author = "Thomas Evensen"
title = "Version 3.5.2"
date = "2026-12-08"
tags = ["changelog", "version 3.5.2"]
categories = ["changelog"]
+++

Version 3.5.2 is submitted for update on the [Apple App Store](https://apps.apple.com/no/app/rawcull/id6759362764?mt=12).

RawCull 3.5.2 follows [3.5.1]({{< relref "version-3.5.1.md" >}}). It adds **XMP sidecar support**: RawCull can exchange star ratings and rejects with Lightroom Classic, Capture One, DxO PhotoLab, and other XMP-aware editors. See [XMP Sidecars](/docs/xmp/) for the full workflow. Sharpness is now compared within each burst, and the close-up cards in Burst Review show the measurements behind each recommendation.

## App Store changelog

The **What's New** text for App Store Connect:

```text
RawCull 3.5.2 adds XMP sidecar support and clearer, burst-relative sharpness.

XMP sidecars
- Export Ratings to XMP and Import Ratings from XMP in the File menu exchange ratings and rejects with Lightroom Classic, Capture One, DxO PhotoLab and other XMP-aware editors. A preview shows every change first.
- When a catalog opens, a banner shows if sidecars hold new ratings. Nothing is imported until you confirm.
- When a rating changed in both places, choose for each photo which one to keep.
- Copy can copy sidecars with the RAW files and write changed ratings to them first.

Sharpness
- Sharpness is one value, measured around the camera's AF point. Exposure and contrast no longer change it.
- Badges, the recommended burst frame and the info panel now agree.
- Each frame is compared with the sharpest frame in its burst, for example "78 % of burst best".
- The grid and loupe view sort by name or similarity. Burst views order frames by sharpness.

Burst Review
- Close-up cards show the measurements behind the recommendation: sharpness, place in the burst, Best Frame score and AF point.
- Badges mark the Recommended, Second best and Your pick frames, with a short explanation of why.
- Values that cannot be compared fairly say so, with the reason.

Fixes
- RawCull no longer writes an rsync debug file to your home folder.
```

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

## See why a burst frame was recommended

- In Burst Review, each close-up card now shows the measurements behind the burst recommendation: sharpness compared with the sharpest frame in the burst, the frame's place in the burst, its Best Frame score, and whether the camera recorded an AF point. A line below says which preview the scores came from, and whether the card shows a different render.
- A badge marks the **Recommended** frame with its confidence, the **Second best** frame, **Your pick** after you choose another winner, or **Other burst** for a pinned reference from another burst.
- The recommended and second-best cards add a short **Why**: how far ahead the frame is, one caution, and a reminder that sharpness is measured around the AF point (or on the main subject), not on the area you chose in the close-up.
- Values that cannot be compared fairly, such as a reference from another burst or scores made with different settings, show *Not comparable* with the reason. Values being measured or out of date say so.
- Nothing here changes ratings or the ranking.

## Fixes

- RawCull no longer writes a `parse_rsync_error_<timestamp>.txt` debug file to your home folder when rsync output has no statistics summary.

## Under the hood

- Added the [XMPSidecarKit](https://github.com/rsyncOSX/XMPSidecarKit) 1.0.0 package for reading and writing sidecars. Its workflow was tested first in a separate test app before being moved into RawCull.
- Updated ParseRsyncOutput to 1.0.2, which makes its debug file opt-in.
- Updated PhotoAnalysisKit to 1.4.2 for the gain-invariant focus ratio.
- Updated PhotoEvidenceKit to 1.1.6, which adds an optional evidence block to close-up cards.
- Removed unused code found by Periphery.
- The exchange state is stored in RawCull's app container, separate from the saved culling data. Imported ratings are recorded only after the culling data has been saved.
- Added unit tests for the rating mapping between RawCull and XMP.
- Moved the internal planning documents from the source repository to the technical documentation.

These notes cover the changes from the `v3.5.1` tag through the `v3.5.2` tag at commit `95fe52d9` (RawCull 3.5.2, build 474).

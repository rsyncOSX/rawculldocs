+++
author = "Thomas Evensen"
title = "Culling Photos"
date = "2026-07-15"
weight = 10
tags = ["culling"]
categories = ["user doc"]
lastmod = "2026-12-31"
+++

RawCull records decisions without changing source photos. Add a folder as a catalog, then open **Photos** (`Command-1`) and choose **Loupe** to review one photograph at a time or **Grid** to work with many photographs.

## Follow the Next Step

The bar above every main view names the next thing to do, with one main button. Press the button or `Command-Return`.

| Stage | What the bar offers |
|---|---|
| Prepare | Add a catalog, then find burst groups |
| Review | Open bursts first, then bursts saved for later, then single images |
| Finish | Copy your keepers, or export ratings to XMP |

You can skip the bursts saved for later and the single images. RawCull remembers what you skipped and copied after you quit.

Keepers are photos marked with `P` or rated 2 stars or more.

You don't have to follow the bar; every view works as before. Hide it with its close button, and bring it back with **View > Show Next Step**.

## Rate and Navigate

| Key | Action |
|---|---|
| `P` or `0` | Mark as keeper |
| `X` | Reject |
| `2`–`5` | Set star rating |
| `T` | Set the default 3-star rating |
| Arrow keys | Previous or next photo |
| `Z` | Show the embedded JPG at 100% zoom, centered on the autofocus point. It also works in the open zoom view |

These shortcuts apply to the catalog culling workflow. In an open burst, `P` means previous frame; see [Burst shortcuts](/docs/similarity/#burst-shortcuts).

A rating key saves your decision and moves to the next photo. Use the **Rating** menu in the toolbar to show all photos, rejected photos, keepers, or one star rating from 2 to 5. Your ratings stay the same.

In Grid view, use Command-click to select separate photographs or Shift-click to select a range. A rating key applies to the selection. Click beside the thumbnails to deselect the photographs. Leaving the grid deselects them too, except when you go to **AI Review**, which uses them as its input.

## Compare Photos

Select two or more photographs in Grid view and choose **Compare** in the toolbar to inspect up to four together. Press Escape to close the comparison and go back to the view you opened it from. Choosing **Photos** in the toolbar also closes it.

## Inspect a Photo

Double-click a thumbnail to open the full-window viewer. From there you can zoom, rate, show focus aids, and switch between the embedded JPG and a developed RAW preview when supported.

While a developed preview is being prepared, the RAW control shows progress. The overlay reports RAW detail level and render-request time.

Open the information panel to see the histogram, review scores, file and camera details, and quick actions for the selected photograph.

Useful viewer keys are `+`/`-` for zoom, `J` for embedded JPG, `R` for developed RAW, `F` for focus mask, `A` for focus point, and Escape to close.

## Copy Selected RAW Files

Choose **Copy Keepers** in the next-step bar, or **File > Copy Keepers**. Select a destination, and copy either all keepers, marked with `P` or rated 2 stars or more, or only files at or above a rating from 2 to 5. **Dry run** is enabled initially so you can check the result before copying.

RawCull uses the system’s rsync tool to copy files. It keeps the originals and leaves newer files in the destination folder alone.

If some of the files no longer exist in the catalog folder, RawCull copies the others and names the missing ones. The run then counts as failed. Choose **View rsync output** to see the details, where errors have their own section.

## Export JPGs

Select one or more photos and choose **Actions > Extract JPGs** (`Command-J`). Choose a destination folder and an export option.

- **Embedded JPG:** Saves the preview stored inside an ARW, NEF, or DNG file, if available. RawCull reads it directly from the file and may adjust its orientation for export.
- **Developed JPG:** Creates a JPG from the RAW data when macOS supports the file. The export can use a different decoder version from the viewer’s **RAW 9** mode.

Embedded exports use the original filename with a JPG extension. Developed exports add `_demosaic`. If the destination already has a file with that name, RawCull adds a number. See [Supported RAW Files](/docs/raw-support/) for compatibility.

For larger catalogs or difficult comparisons, use [Sharpness Scoring](/docs/sharpness/), [Similarity and Bursts](/docs/similarity/), or [AI Analysis](/docs/ai/).

## EV Analysis

In the full-window viewer, choose **EV analysis** to inspect highlights and shadows in a developed RAW preview. Adjust **Exposure** from −5 to +5 stops. The preview updates when you release the slider. **Reset** returns to 0 EV. **Close** restores the previous RAW settings.

**Clipping warning** marks near-white areas red and near-black areas blue. Both the warning and the histogram describe the preview. Use your RAW editor to check how much highlight or shadow detail you can recover. EV analysis leaves the original and exported JPGs untouched. Close EV analysis to use rating and navigation shortcuts again.

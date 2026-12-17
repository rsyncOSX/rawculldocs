+++
author = "Thomas Evensen"
title = "XMP Sidecars"
linkTitle = "XMP Sidecars"
description = "Exchange ratings with Lightroom Classic, Capture One, DxO PhotoLab, and other editors through XMP sidecar files."
date = "2026-12-06"
weight = 12
tags = ["XMP", "culling", "ratings"]
categories = ["user doc"]
lastmod = "2026-12-17"
+++

{{% alert title="Coming in the next version" color="info" %}}
XMP support will be released in the next version of RawCull. It is not available in RawCull 3.5.0 or earlier.
{{% /alert %}}

## What Is XMP?

XMP (Extensible Metadata Platform) is an open metadata standard created by Adobe and published as ISO 16684. It stores information about a photo, such as its rating, labels, keywords, and edit settings, as plain XML text.

Most RAW files are not changed by photo editors. Instead, an editor writes the photo's metadata to a small **sidecar** file next to the RAW file. A sidecar usually has the same name as the photo with an `.xmp` extension:

```text
DSC01234.ARW
DSC01234.xmp
```

Because XMP is a shared standard, many applications can read the same sidecar. A star rating set in one application can be picked up by another.

## How RawCull Uses XMP

RawCull still keeps its own culling data and never changes your RAW files. XMP support adds a way to **exchange ratings** between RawCull and other applications through sidecars in the catalog folder.

RawCull reads and writes only the rating (`xmp:Rating`) and its metadata date. Labels, keywords, develop settings, and other values in an existing sidecar are left as they were. Sidecars are written atomically, so an interrupted write does not leave a damaged file.

### Ratings

RawCull's ratings map to XMP ratings like this:

| RawCull | XMP rating | Shown in most editors as |
|---|---|---|
| Unrated | 0 or missing | No stars |
| Rejected | −1 | Rejected |
| Keeper | 1 | 1 star |
| 2–5 stars | 2–5 | 2–5 stars |

A keeper is written as 1 star, and a 1-star rating from another editor is imported as a keeper. If you clear a rating in RawCull after it was exported, the next export sets the sidecar rating back to 0. A photo that has never been rated gets no sidecar.

### Export Ratings

Choose **File > Export Ratings to XMP…** (`Shift-Command-E`). RawCull reads the existing sidecars and shows a preview before anything is written. Each file is listed with what will happen: create, update, clear, unchanged, conflict, or skipped. Turn on **Show unchanged** to see every file.

Choose **Export** to write the sidecars. You can stop an export at any time. Files that are done are kept, and the next export continues from there.

### Import Ratings

When you open a catalog, RawCull checks its sidecars in the background. If another application has changed a rating since the last exchange, a banner above the catalog tells you how many photos have new ratings and offers to review the import. Nothing is imported until you confirm.

You can also choose **File > Import Ratings from XMP…** (`Shift-Command-I`) at any time. The preview lists each rating to import. Choose **Import** to store the ratings in RawCull.

### Conflicts

RawCull remembers the ratings from the last exchange. If a photo's rating was changed both in RawCull and in its sidecar since then, the photo is marked as a conflict. For each conflict, choose to keep RawCull's rating, keep the sidecar's rating, or skip the file. Skipped files are left unchanged on both sides.

### Copy Keepers

The **Copy** sheet has an **XMP Sidecars** section:

- **Copy XMP sidecars with the RAW files** copies each file's sidecar along with it.
- **Write changed ratings to sidecars before copying** exports ratings for the selected files first, so the copies carry your latest decisions.

Writing is skipped during a dry run. If a sidecar has a conflict or is newer than RawCull's rating, Copy stops before anything is written or copied and offers to open **Export Ratings to XMP…** so you can decide. If a sidecar can't be written, Copy stops and names the files; choose **Copy Anyway** to copy the photos with their sidecars as they are.

## Why XMP Support Is Useful

- **No retyping of decisions.** Cull quickly in RawCull, then open the same folder in your editor with stars and rejects already set.
- **Works both ways.** Ratings changed in an editor can be brought back into RawCull, so the two applications stay in step.
- **Works with many editors.** XMP is a standard format. RawCull's sidecars have been tested with Lightroom Classic, Adobe Bridge and Camera Raw, Capture One, DxO PhotoLab, and ExifTool.
- **Decisions travel with the files.** When you copy keepers to another disk or archive, the sidecars go with them. Any XMP-aware application can read the ratings later.
- **Your files stay safe.** RAW files are never modified, other sidecar metadata is preserved, and every export and import is shown as a preview first.

## Using Ratings in Your Editor

- **Lightroom Classic:** select the photos and choose **Metadata > Read Metadata from Files**. To send changes back, choose **Metadata > Save Metadata to Files**.
- **Capture One:** turn on sidecar XMP sync in the preferences.
- **Adobe Bridge and Camera Raw:** read `.xmp` sidecars automatically.

Test the round trip on a copy of a shoot before using it on important work.

See also [Culling Photos](/docs/culling/) for rating shortcuts and copying.

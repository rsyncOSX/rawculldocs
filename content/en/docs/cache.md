+++
author = "Thomas Evensen"
title = "Cache"
date = "2026-07-15"
weight = 90
tags = ["memory", "cache", "performance"]
categories = ["user doc"]
lastmod = "2026-12-31"
+++

RawCull saves copies of previews in a cache so catalogs reopen and scroll faster.

RawCull keeps previews and thumbnails in memory while you work. It also saves thumbnails and full-size JPG previews on disk, including previews made from RAW data. If a cached image is missing, RawCull makes it again from the original file. Thumbnails and full-size previews not used for 30 days are removed from the disk when RawCull starts.

Open **RawCull > Settings > Cache** to see memory previews, grid thumbnails, disk thumbnails, full-size JPGs, saved similarity data, burst groups, results from soft-frame, face, and subject-mask checks, AI comments, and saved results from **AI Review**, which this tab calls Combined Reviews.

**Delete Cache** asks for confirmation, then removes these for every catalog:

- memory caches, and saved thumbnails and previews
- saved similarity data and burst groups
- soft-frame results, detected faces, eye states, and subject masks
- AI comments from [Burst checks](/docs/similarity/#burst-checks)
- saved Combined Reviews, including masks, saved images and crops used by the models, and review history

Previews are made again when needed. For the open catalog, choose **Find Burst Groups** again, and run the checks or reviews you still want. Until you check for soft frames again, bursts use the quick sharpness ranking. While RawCull is analyzing photos, **Delete Cache** is unavailable until the analysis finishes.

Original photos, ratings, sharpness scores, **Mark Reviewed** and **Save for Later** choices, settings, and downloaded AI models are kept.

**Delete Saved Files** is a separate action that deletes saved catalog records, ratings, and analysis results after confirmation. Original photos are kept. Do not use it merely to free preview-cache space.

When your Mac runs low on memory, RawCull automatically shrinks or clears its memory caches. See [Memory Pressure](/docs/memorypressure/).

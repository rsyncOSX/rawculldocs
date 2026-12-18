+++
author = "Thomas Evensen"
title = "Sharpness Scoring"
date = "2026-07-15"
weight = 20
tags = ["sharpness"]
categories = ["user doc"]
lastmod = "2026-12-18"
+++

Sharpness scoring measures detail to help you decide which frame in a burst to keep.

## Score Photos

1. Open **Grid** view.
2. Choose **Score Sharpness**.

RawCull scores the selected photos, the photos shown by the current star filter, or the whole catalog. It adjusts the focus threshold for those photos and saves their scores and detected subject labels.

Choose **Re-score** after changing scoring parameters. Bursts you have already analysed are then ranked again, and your ratings and review marks are kept. If you score only selected photos, a burst is ranked again only when all of its photos were scored. Canceling a run discards that run's results.

## How Sharpness Is Measured

The score is a **focus ratio** from 0 to 1: how much fine detail an extra blur removes from the area around the camera's autofocus point, or around the detected subject when there is no autofocus point. Exposure and contrast cancel out, so a darker or flatter frame is not marked softer than it is.

The score is only comparable between frames of the same scene, so RawCull compares it within a burst:

- **Burst views** order each burst's frames by sharpness. The grid and the loupe view sort by name or by similarity, never by sharpness.
- **Sharpness** in the info panel's Culling section shows the frame's score relative to the sharpest frame in its burst, for example `Good · 78 % of burst’s sharpest`. In a burst where every frame is soft, the best of them still reads as sharp. Frames outside a burst show the measured value.
- The **recommended frame** in each burst and the sharpness badges use the same score.

A featureless subject area, such as fog or plain sky, has no measurable focus, and its frames score 0.

## Scoring Parameters

For normal culling, use **Fast** quality with **Embedded Preview**. Use **Balanced** or **High Precision** when fine detail matters, and **RAW Demosaic** only for slower final checks when the installed macOS decoder supports the file.

The parameter sheet also controls thumbnail size, border exclusion, subject classification, and how strongly the detected subject affects the score. Larger images and developing RAW data take longer.

Sharpness is scored in a preview of 1024 px or more. Versions before 3.5.4 used 512 px by default, so catalogs scored earlier need scoring once more.

## Measure Only Inside the Bird or Animal

*From version 3.5.4. Off by default.*

The standard score measures an area around the camera's autofocus point. When the bird is small or far away, most of that area is background, so a sharp background can hide a soft bird. The **Subject Outline** option measures only the animal itself, in the full-size preview.

To look for soft frames in some bursts only, use [Check for Soft Frames](/docs/similarity/#check-for-soft-frames) instead. It works without this option and keeps your scores.

1. Install the **SAM 3** model in **Settings > AI**.
2. Open **Scoring Parameters** and turn on **Measure only inside the bird or animal**.
3. Choose **Re-score** in the grid with no photos selected, or run the burst analysis again.

What to expect:

- It takes about 2–3 seconds per photo on an M4 Mac, or around 45 minutes for 1,000 photos. **Scoring Parameters** and the next-step bar show an estimate for the open catalog, which follows the speed measured on your Mac.
- The new score orders each burst and decides the suggested frame. The other scoring settings do not affect it, so **Subject Weighting** and **Border** are dimmed.
- Quality, thumbnail size, and source still add time. Choose **Use the Fastest Settings** to set all three, or **Undo** to go back. The offer is hidden when the catalog already has scores made with the current settings.
- A frame below half of its burst's sharpest is marked **Possibly soft**. Take a closer look at it. RawCull rejects nothing, and the mark misses some soft frames and can appear on a sharp one.
- A photo where no animal is found is measured around the autofocus point, or over most of the frame when there is none.
- If SAM 3 is missing or cannot be used, the whole run uses the standard score. A **Standard scores** notice next to the scoring button says why.
- The two kinds of score are never mixed. After you change the option, older scores show as out of date until you score again.

## Good Practice

- Compare scores only between frames of the same burst and scoring setup.
- Inspect important candidates at high zoom.
- Use [Focus Mask](/docs/focuspeaking/) to see where RawCull detects detail.
- In a burst, combine sharpness with expression, pose, framing, and timing.

Files without supported autofocus metadata can still be reviewed visually and analyzed from available pixels, but cannot supply an AF-point measurement. Preview support and RAW development are separate; see [Supported RAW Files](/docs/raw-support/).

+++
author = "Thomas Evensen"
title = "Sharpness Scoring"
date = "2026-07-15"
weight = 20
tags = ["sharpness"]
categories = ["user doc"]
lastmod = "2026-12-31"
+++

Sharpness scoring measures detail to help you decide which frame in a burst to keep. It gives every burst a quick first ranking.

## Score Photos

1. Open **Photos** and choose **Grid**.
2. Choose **Score Sharpness**.

You can also choose **Actions > Score Sharpness**, which opens the grid for you.

RawCull scores the selected photos, the photos shown by the **Rating** filter, or the whole catalog. It adjusts the focus threshold for those photos and saves their scores and detected subject labels.

Choose **Re-score** after changing scoring parameters. Bursts you have already analysed are then ranked again, and your ratings and review marks are kept. If you score only selected photos, a burst is ranked again only when all of its photos were scored. Canceling a run discards that run's results.

## How Sharpness Is Measured

The score is a **focus ratio** from 0 to 1: how much fine detail an extra blur removes from the area around the camera's autofocus point, or around the detected subject when there is no autofocus point. Exposure and contrast cancel out, so a darker or flatter frame is not marked softer than it is.

The score is only comparable between frames of the same scene, so RawCull compares it within a burst:

- **Burst views** order each burst's frames by sharpness. The grid and the loupe view sort by name or by similarity, never by sharpness.
- **Sharpness** in the info panel's Culling section shows the frame's score relative to the sharpest frame in its burst, for example `Good · 78 % of burst’s sharpest`. In a burst where every frame is soft, the best of them still reads as sharp. Frames outside a burst show the measured value.
- The **suggested frame** in each burst and the sharpness badges use the same score, until the burst is [checked for soft frames](#check-a-burst-more-carefully).

A featureless subject area, such as fog or plain sky, has no measurable focus, and its frames score 0.

## Scoring Parameters

Open **More > Scoring Parameters** in the toolbar.

For normal culling, use **Fast** quality with **Embedded Preview**. Use **Balanced** or **High Precision** when fine detail matters, and **RAW Demosaic** only for slower final checks when the installed macOS decoder supports the file.

The parameter sheet also controls thumbnail size, border exclusion, subject classification, and how strongly the detected subject affects the score. Larger images and developing RAW data take longer.

Sharpness is scored in a preview of 1024 px or more. Catalogs scored at a lower resolution by an older version of RawCull need scoring once more.

## Check a Burst More Carefully

The sharpness score is a quick first measurement of the whole catalog. It measures an area around the camera's autofocus point. When the bird is small or far away, most of that area is background, so a sharp background can hide a soft bird.

[Check for Soft Frames](/docs/similarity/#check-for-soft-frames) measures only the animal itself, in the full-size preview. It also checks the fine detail in the animal's head, so it can tell when a whole burst is soft. Run it in one burst with `C`, or for many bursts from **Burst checks**. It takes about 4 seconds per photo on an M3 Pro Mac and needs the **SAM 3** model. A checked burst is ranked again with these measurements, so the suggested frame can change. Your catalog's sharpness scores stay as they are.

## Good Practice

- Compare scores only between frames of the same burst and scoring setup.
- Check for soft frames in bursts with a small subject or a detailed background.
- Inspect important candidates at high zoom.
- Use [Focus Mask](/docs/focuspeaking/) to see where RawCull detects detail.
- In a burst, combine sharpness with expression, pose, framing, and timing.

Files without supported autofocus metadata can still be reviewed visually and analyzed from available pixels, but cannot supply an AF-point measurement. Preview support and RAW development are separate; see [Supported RAW Files](/docs/raw-support/).

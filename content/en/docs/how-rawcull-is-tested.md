+++
author = "Thomas Evensen"
title = "How RawCull Is Tested"
description = "What the tests on real RAW photos check, what they don’t show, and where to find the results."
date = "2026-12-31"
lastmod = "2026-12-31"
weight = 95
tags = ["tests", "performance"]
categories = ["user doc"]
+++

RawCull's main functions are tested on real RAW photos, with the same AI models that the app uses. The tests show that the functions work from start to finish. They don't show how often RawCull's suggestions are right.

{{% alert title="Not a hit rate" color="info" %}}
The test photos were picked by Claude, an AI assistant, to represent the kinds of photos RawCull is used for. They are not a random sample. Counts from the tests, such as the number of soft frames found, apply only to these photos. Don't read them as how often RawCull is right on yours.
{{% /alert %}}

## The Photos

The set has 514 RAW photos from Sony, Canon and Fujifilm cameras. It includes:

- complete wildlife bursts, with sharp and soft frames mixed
- people with open and closed eyes, with sunglasses, and in profile
- single photos of different kinds, such as a large animal, a small distant bird, and a photo out of focus

There are no Nikon NEF or Adobe DNG files in the set.

## The Results

The latest full run was on 31 December 2026, with the RawCull 3.5.6 code from that day. It had 16 tests, and none of them failed. For one test, burst ranking, there is no right answer to compare with, so it can't pass or fail.

### Sharpness

RawCull gave 24 photos a sharpness score, with 11 different settings. It worked every time.

Changing the quality setting or the image size made little difference to which photos came out sharpest. The camera's focus point mattered much more: without it, the order changed noticeably.

**What we don't know:** whether a photographer would put the photos in the same order.

### Soft Frames

RawCull checked 31 photos where it was already known which were sharp. It marked all the soft or empty frames, and left the sharp ones alone.

Most of these photos were easy, because the bird was clearly blurred or missing. In an earlier test with more photos, RawCull missed a few soft frames. Most of those were only slightly soft.

**What we don't know:** how many soft frames it finds in other photos.

### Bursts

RawCull looked for bursts in the same 31 photos. It found three, and suggested a best frame in each. One photo didn't belong to any burst.

In one burst, the photographer's own choice was known. RawCull suggested a different frame, but also said that the top two were very close.

**What we don't know:** how often you would choose the same frame. One burst is too little to tell.

### Open and Closed Eyes

RawCull looked for faces in 136 photos of people. It found faces in all but one, and judged the eyes in every face it found.

For a few faces, the answer had been noted in advance by Claude. RawCull never said that open eyes were closed. But it missed several closed eyes and called them open.

**What we don't know:** how many closed eyes it misses in other photos.

### AI Descriptions

RawCull ran a **Full** review of six very different photos. All six got a report. RawCull also saw that the photos had nothing in common, so it didn't pick a winner. That was the right answer.

Not everything in the reports was right. One described a clear sky in a photo where no sky is visible. Another didn't mention that the photo was badly blurred.

An earlier run the same day found an error: RawCull lost the comparison of the six photos. This was corrected before the run described here.

**What we don't know:** how much of the text is true. Nobody has checked every sentence.

### Speed and Memory

RawCull opened a folder of 375 Sony RAW files (25.2 GB):

| | Result |
|---|---|
| Opening the folder for the first time | About 5 seconds |
| Opening it again | A little over 1 second |
| Going to the next photo | Ready at once, in less than a hundredth of a second |
| Most memory used | Less than 180 MB |

The AI functions are much slower. A **Full** review took about 3 minutes for each photo.

**What we don't know:** the times on other Macs. These are from one Mac, an Apple M4 with 16 GB of memory, with the photos on its internal drive.

## What This Means for You

RawCull does its job from start to finish, and it is fast. Its suggestions can still be wrong, so let them help you, but decide yourself:

- A photo without a warning can still be soft or have closed eyes.
- The suggested frame is a place to start, not the final answer.
- Compare what the AI writes with the photo.

The checks never change your ratings. See [Check for Soft Frames](/docs/similarity/#check-for-soft-frames) and [Compare close-ups](/docs/similarity/#compare-close-ups).

## Full Results

The tests and their results are in the [RawCull-test](https://github.com/rsyncOSX/RawCull-test) repository. Start with the [quality report](https://github.com/rsyncOSX/RawCull-test/blob/main/Docs/QualityReport.md), which the test run writes itself. The photos are not published.

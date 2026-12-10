+++
author = "Thomas Evensen"
title = "Version 3.5.3"
date = "2026-12-09"
tags = ["changelog", "version 3.5.3"]
categories = ["changelog"]
+++

{{% alert title="Not yet released" color="warning" %}}
RawCull 3.5.3 is in development and not yet released. More updates will be included before release, so these notes will change.
{{% /alert %}}

RawCull 3.5.3 follows [3.5.2]({{< relref "version-3.5.2.md" >}}). So far it brings **Burst Review** and **AI Assessment** closer together. Both views now share the same title, browse buttons, and Mark Reviewed behavior, so moving between them feels like one workflow. A new **burst map** shows where you are among all bursts and how far the review has come. The batch AI assessment keeps running while Settings is open, and a cancelled run can be continued. Panning in the zoom view and the review screens also respond faster.

## App Store changelog

The **What's New** text for App Store Connect:

```text
RawCull 3.5.3 is a follow-up to 3.5.2. It joins Burst Review and AI Assessment into one workflow, adds a burst map, and makes the AI assessment of bursts more dependable.

Burst Review and AI Assessment
- Previous Burst and Next Burst skip bursts that are reviewed or deferred, so you only visit bursts that still need a decision.
- Mark Reviewed opens the next open burst, in both Burst Review and AI Assessment.
- Both views show the same title and the same burst numbers.
- The review button reads Mark Reviewed or Undo Reviewed everywhere.

Burst map
- A map above the filmstrip shows every burst as open, reviewed or deferred, and where you are, for example "10 / 30".
- Click a tick, or open the grid overview, to jump to any burst.
- Turn it on or off with View > Show Burst Map (Shift-Command-B).

AI assessment
- Opening Settings no longer stops a running AI assessment.
- A cancelled AI assessment can be continued where it stopped, keeping the results you already have. You can still start a new assessment.

Faster and smoother
- Panning and zooming in the zoom view are smoother.
- The grid, Review results, AI Assessment and the burst map find photos faster, most of all in large catalogs.
- In narrow windows, People Ranking and the image source move into a More menu, so the main controls stay visible.

Changes
- The G shortcut for the next group is removed. It could mark a burst deferred without asking. Use Previous Burst and Next Burst instead.
```

## Browse bursts still open for review

- Burst Review has new **Previous Burst** and **Next Burst** buttons to the right of **Close-ups**. They skip bursts that are reviewed or deferred, as well as single images, so they only visit bursts still waiting for a decision.
- **Mark Reviewed** in Burst Review now opens the next open burst, the same as in AI Assessment. If no open burst follows, you stay on the current one.
- **Previous Assessment** and **Next Assessment** in AI Assessment skip assessments whose burst is reviewed or deferred. Assessments from a catalog that isn't open are never skipped.
- The `G` shortcut for the next group is removed. Leaving an unrated burst with `G` used to mark it deferred without asking. The new buttons leave a burst's review state unchanged.

## See where you are with the burst map

- The bar above the filmstrip shows a **burst map** with one tick per burst. Grey ticks are still open, green ticks are reviewed, and amber ticks are deferred. The current burst is taller and outlined in blue, with its position next to the map, for example "10 / 30".
- In Burst Review, a small violet dot under a tick marks a burst that has an AI assessment. Click a tick to open that burst.
- In AI Assessment the map shows the same bursts in the same order. Bursts without an AI assessment are greyed out and can't be picked. Click a tick to open that burst's assessment.
- The map shows up to 60 bursts around the current one. Counts at either end, such as "‹ 40", show how many more there are.
- Click the grid button next to the map to see every burst as a numbered tile over the image. Click a tile to jump to that burst. The overview floats over the image, so the image keeps its size.
- The map updates as you move between bursts and mark them reviewed or deferred.
- Turn it on or off with **View > Show Burst Map** (`Shift-Command-B`). It is on by default. While it is on, the bar above the filmstrip is always shown, even when the best-frame picks agree.

## A shared title for both views

- Burst Review and AI Assessment show the same title: the burst number above one line with the catalog folder and short facts about the burst.
- In Burst Review that line shows the number of frames, the recommendation's confidence, and the burst's place among the bursts still open, for example "3 of 12 open".
- Both views now use the same burst number. Before, AI Assessment could call a burst "Burst 1" while Burst Review called the same burst "Burst 02".

## Layout

- The Burst Review filmstrip starts at the left edge, as in AI Assessment. The burst label is removed from the filmstrip. The frame counter and the close-up hint moved to the right, next to the frame arrows.
- In narrow windows, **Apply People Ranking** and the JPG/RAW image source move into a **More** menu, so the main toolbar controls stay visible.
- The review button reads **Mark Reviewed** before a burst is reviewed and **Undo Reviewed** after, in Burst Review, AI Assessment, Combined Review, and on the burst cards in the burst list. Before, Burst Review and the burst cards always said Mark Reviewed and only the icon changed.

## Continue a cancelled AI assessment

- Opening Settings no longer stops the AI assessment of the bursts. Before, the Cache and AI tabs reloaded the AI models each time they opened, which cancelled the run and unloaded the Qwen model. AI Review and assessments started over MCP were stopped the same way. Downloading, removing or switching a model still stops a running task.
- After you cancel the AI assessment, or it stops because the Qwen model changed, the AI assessment card shows **Continue** with the number of bursts left. Continue assesses only the bursts the run had not finished and keeps the results you already have. The burst that was being assessed when the run stopped is assessed again.
- **Assess Closest Calls** and **Assess All Bursts** still start a new assessment. When results exist, they ask first, then clear the results and start over.
- If the bursts change after the run stopped, for example after a new burst analysis or when you open another catalog, Continue is no longer offered and you start a new assessment.

## Smoother zoom and review screens

- Panning and zooming in the zoom view redraws less of the window on each movement.
- The grid, Review results, AI Assessment and the burst map find photos in the catalog faster. The difference is largest in big catalogs and after a Review run.

## Under the hood

- Removed code that was only used by the old next-group shortcut.
- Added unit tests for browsing open bursts, for the reviewed and deferred checks, and for the burst map.
- Added unit tests for finding Review masks and catalog photos, and for zoom updates while panning.
- Added unit tests for continuing a cancelled AI assessment and for keeping a running AI task when the models have not changed.
- Fixed a build error in the narrow-window toolbar with Swift's main-actor isolation.

These notes cover the changes from the `v3.5.2` tag through commit `40a6dbf0` (RawCull 3.5.3, build 480).

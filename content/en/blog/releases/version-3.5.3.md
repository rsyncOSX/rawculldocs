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

RawCull 3.5.3 follows [3.5.2]({{< relref "version-3.5.2.md" >}}). So far it brings **Burst Review** and **AI Assessment** closer together. Both views now share the same title, browse buttons, and Mark Reviewed behavior, so moving between them feels like one workflow.

## Browse bursts still open for review

- Burst Review has new **Previous Burst** and **Next Burst** buttons to the right of **Close-ups**. They skip bursts that are reviewed or deferred, as well as single images, so they only visit bursts still waiting for a decision.
- **Mark Reviewed** in Burst Review now opens the next open burst, the same as in AI Assessment. If no open burst follows, you stay on the current one.
- **Previous Assessment** and **Next Assessment** in AI Assessment skip assessments whose burst is reviewed or deferred. Assessments from a catalog that isn't open are never skipped.
- The `G` shortcut for the next group is removed. Leaving an unrated burst with `G` used to mark it deferred without asking. The new buttons leave a burst's review state unchanged.

## A shared title for both views

- Burst Review and AI Assessment show the same title: the burst number above one line with the catalog folder and short facts about the burst.
- In Burst Review that line shows the number of frames, the recommendation's confidence, and the burst's place among the bursts still open, for example "3 of 12 open".
- Both views now use the same burst number. Before, AI Assessment could call a burst "Burst 1" while Burst Review called the same burst "Burst 02".

## Layout

- The Burst Review filmstrip starts at the left edge, as in AI Assessment. The burst label is removed from the filmstrip. The frame counter and the close-up hint moved to the right, next to the frame arrows.
- In narrow windows, **Apply People Ranking** and the JPG/RAW image source move into a **More** menu, so the main toolbar controls stay visible.
- The review button reads **Mark Reviewed** before a burst is reviewed and **Undo Reviewed** after, in Burst Review, AI Assessment, Combined Review, and on the burst cards in the burst list. Before, Burst Review and the burst cards always said Mark Reviewed and only the icon changed.

## Under the hood

- Removed code that was only used by the old next-group shortcut.
- Added unit tests for browsing open bursts and for the reviewed and deferred checks.

These notes cover the changes from the `v3.5.2` tag through commit `80e13acc` (RawCull 3.5.3, build 476).

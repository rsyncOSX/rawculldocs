+++
author = "Thomas Evensen"
title = "Similarity, Bursts, and Search"
date = "2026-07-15"
weight = 40
tags = ["similarity", "bursts"]
categories = ["user doc"]
lastmod = "2026-12-17"
+++

The **Burst Groups** view groups visually related frames into bursts and suggests strong candidates. It is the recommended way to cull a catalog. It shortens review while leaving the final choice to you.

RawCull can use DataComp CLIP or Apple Vision for visual grouping. Install and enable DataComp CLIP in **Settings > AI** to index a catalog for semantic search.

## Find Burst Groups

1. Open the **Burst Groups** view.
2. Select **Find Burst Groups**.
3. When the scan finishes, select **Review Next Burst** in the [next-step bar](/docs/culling/#follow-the-next-step), or **Needs review**.

RawCull scores sharpness, indexes the photos, and groups them as needed. The **Review data** panel on the overview shows the progress of each step: Sharpness, CLIP index, Subject evidence, and Burst groups. Choose **Re-index** after changing the catalog or updating the CLIP model.

To stop the scan, select **Cancel** in the next-step bar. Ratings and review marks are kept. **Find Burst Groups** reuses the photos already compared, so it continues close to where it stopped, but sharpness scoring starts over. **Re-index** compares every photo again; if you cancel it, your earlier burst groups come back.

Lower the similarity slider to group only very similar photos. Raise it to include more related frames.

## AI Assessment

The **AI assessment** panel on the Burst Groups overview checks the recommended and alternate frame of each burst with the local Qwen model. It is available when the burst lists are ready.

- **Assess Closest Calls** checks only the bursts where the analysis is unsure between the two frames.
- **Assess All Bursts** checks every burst.

The findings can be wrong, and the assessment never changes your ratings. Review them before you decide.

## Check for Soft Frames

*From version 3.5.4. Needs the **SAM 3** model from **Settings > AI**.*

The check points out frames that may be out of focus. It measures sharpness inside the bird or animal, so a sharp background cannot hide a soft subject. It takes about 2–3 seconds per photo on an M4 Mac.

**In an open burst,** choose **Check for Soft Frames** or press `C`. Possibly soft frames get a **Possibly soft** mark in the filmstrip. Press `V` to go to the next one. A line above the image shows how the frame compares with the burst's sharpest and where it was measured. Leaving the burst stops the check; frames already measured are kept.

**For many bursts,** use the **Soft-frame check** card on the Burst Groups overview:

- **Check Closest Calls** checks only the bursts where the analysis is unsure between two frames.
- **Check All Bursts** checks every burst.

Both skip bursts you have already checked or decided on. You can open and rate bursts while the check runs. After **Cancel**, choose **Continue** to check the rest.

The check never rates, rejects, or moves a photo, and the suggested frame stays the same. It misses some soft frames and can mark a sharp one, so look before you decide. Be extra careful with a frame measured over the whole frame: no animal was found in it.

## Review Bursts

Each burst can include a suggested pick and supporting sharpness or subject information. In the queue, select **Open burst** to inspect its filmstrip and rate frames, **Mark Reviewed** when you are done, or **Defer** to save it for later. In an open burst, **Mark Reviewed** and **Save for Later** are in the next-step bar, and both open the next open burst. From an open burst you can also open **Compare** for a closer view.

The suggested frame carries a badge that says how clear the lead is:

| Badge | Meaning |
|---|---|
| Sharpest | It is clearly the sharpest frame. The burst is called **Clearly sharpest** |
| Suggested | It leads, but not clearly, or another frame measured sharper |
| Check frame | The frames are close, or there is too little to go on |
| Possibly soft | Not the suggestion, but a frame that measured much softer than the sharpest. Shown after [Check for Soft Frames](#check-for-soft-frames), or with [measuring inside the bird or animal](/docs/sharpness/#measure-only-inside-the-bird-or-animal) |

The badges describe measured sharpness, not which photo is best. Pose, light, and timing are yours to judge.

Use **Set pick** to override the suggestion. In a **Clearly sharpest** burst, with the burst groups shown in the grid, press `B` to give the suggested frame 3 stars, or `2` to give the first two frames 3 and 2 stars. The other frames keep their ratings; nothing is rejected. Press `U` to undo the last burst action.

The main queues are:

| Queue | Purpose |
|---|---|
| All bursts | Every burst found in the catalog |
| Needs review | Bursts still awaiting a decision |
| Saved for later | Bursts you deferred |
| Completed | Bursts you marked reviewed |
| Single images | Photos outside multi-frame bursts |

Burst groups are cached for the catalog. Ratings and manual picks are saved with the rest of the culling data. So are your **Mark Reviewed** and **Defer** choices, which also survive **Delete Cache** and re-indexing. A burst that gains or loses a frame is open again.

For a closer look at a few candidates, select them in Grid View and open [AI Analysis](/docs/ai/).

### Compare close-ups

Open **Close-ups** in Burst Review to inspect the active frame. Command-click frames or Shift-click a range in the filmstrip to compare multiple frames. Use **Jump to image** to go directly to the detected crops for a selected frame. Opening Burst Review from a specific frame in the culling grid starts on that frame.

Choose an area to inspect or use the recorded autofocus point when available. The **JPG** and **RAW** source picker applies to both the main burst preview and the close-ups. The picker reads **RAW 9** when every relevant frame supports it. In a mixed selection, each crop identifies the decoder it used.

Each close-up card in a burst shows why the burst recommendation came out as it did. A badge marks the **Recommended** frame with its confidence, the **Ranked second** frame, or **Your pick** after you choose a different winner. Four short rows show the frame's sharpness compared with the sharpest frame in the burst, its place in the burst, its ranking score, and whether the camera recorded an AF point. A line below says which preview the scores came from. The recommended and second-ranked cards add a short **Why**: how far ahead the frame is, one caution, and a reminder that sharpness is measured around the AF point (or on the main subject, or inside the animal's outline), not on the area you chose in the close-up. Hover over a row for details.

When a value cannot be compared fairly, for example because a pinned reference comes from another burst, the card shows *Not comparable* and says why instead of a misleading number.

The panel can detect human faces and, where supported, show experimental animal head and eye crops. Automatic detection pauses during catalog indexing and resumes afterward.

### Try People Ranking

With **Ranking** order active, choose **Apply People Ranking** for a burst showing the same person or group. RawCull checks the entire burst for at least two frames, the same measurable faces in every frame, matching embedded-preview dimensions, and comparable face sizes. If a check fails, the existing order stays in place and RawCull explains why.

Face detail can move either of the first two ranked candidates to the top. In a group, each frame counts by its least detailed face. Frames where a face has closed eyes move last. **Most face detail** marks the highest face-detail measurement across the burst and can appear on another frame. People Ranking changes the displayed order. Choose **Restore Ranked Order** to return to the baseline.

## Semantic Search

After DataComp CLIP indexing finishes, enter a short English description such as `bird in flight` or `backlit portrait`. RawCull shows the closest matches first. Open the results to check how well they fit your search.

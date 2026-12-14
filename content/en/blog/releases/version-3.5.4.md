+++
author = "Thomas Evensen"
title = "Version 3.5.4"
date = "2026-12-14"
tags = ["changelog", "version 3.5.4"]
categories = ["changelog"]
+++

{{% alert title="In development" color="info" %}}
RawCull 3.5.4 is still in development. It is planned for release sometime after Christmas. These notes will be updated as the work continues.
{{% /alert %}}

RawCull 3.5.4 follows [3.5.3]({{< relref "version-3.5.3.md" >}}). Burst Review now checks whether the eyes of each detected face are **open or closed**. The Close-ups panel shows an eye badge under each face, and **People Ranking** moves frames with closed eyes last. People Ranking also works for **group photos**: it no longer needs exactly one face per frame. Combined Review handles a common Qwen mistake better, and many smaller fixes make caching, scanning and Combined Review more dependable.

## App Store changelog

The **What's New** text for App Store Connect:

```text
RawCull 3.5.4 is a follow-up to 3.5.3. Burst Review now checks for closed eyes, and People Ranking works for group photos.

Eye check
- The Close-ups panel shows whether the eyes of each face are open, closed or unclear.
- People Ranking moves frames with closed eyes last.
- With Qwen installed, Qwen checks each face's eyes. Turn this off in Settings > AI > Check eyes with Qwen.

People Ranking for groups
- People Ranking now works with several people in a frame. Each frame is ranked by its least detailed face.
- If the number of faces changes between frames, People Ranking stops and names the frame.

Fixes
- Combined Review retries a failed report selection more reliably.
- A Combined Review run that fails early no longer marks the previous finished run as cancelled.
- Hidden files, such as AppleDouble files, are skipped when scanning a catalog.
- Caching and thumbnail loading are more dependable under memory pressure and when you switch catalogs quickly.
```

## Check for closed eyes in Burst Review

- Each detected face in a burst gets an eye state: **open**, **closed** or **unclear**. RawCull measures how open each eye is from the eye contours that Vision finds. When Qwen is installed, Qwen also looks at a crop of the eyes, and its clear answer decides.
- In the **Close-ups** panel, a badge under each face crop shows **Eyes open**, **Eyes closed** or **Eyes unclear**. The badges appear after the crops, since Qwen takes about 0.8 seconds per face. Hover over a badge to see how the state was found, for example the eye contours, or that the face is turned or the eyes are too small to judge.
- Eye states are saved on disk next to the face evidence, so they are not checked again the next time you open the burst.
- A new setting, **Settings > AI > Check eyes with Qwen**, is on by default. With it off, or without Qwen, the eye state comes from the eye contours alone. Qwen is not asked while an AI Analysis review is running.

## People Ranking with closed eyes and group photos

- **People Ranking** moves frames where a face has closed eyes to the end. When it did, the button's help says how many frames moved. A frame whose eye state could not be found stays where its face detail puts it.
- People Ranking no longer needs exactly one face per frame. Faces are matched from frame to frame by where they are. Each frame is scored by its least detailed face, compared with that face's best frame, so the frame where everyone holds up best comes first.
- If the number of faces changes between frames, or a face can't be matched to the previous frame, People Ranking stops and names the frame.

## Combined Review

- Qwen sometimes copied the whole list of allowed IDs, such as "o2,o3", into a report field. The report rules and the retry now say clearly that each field takes one ID, so the retry no longer repeats the mistake. A report that fails now also lists its coverage limits.
- A run that fails before it has saved its own state no longer marks the previous, finished run as cancelled.
- A file that is changed while a run is in progress is now detected.
- A subject mask that can't be saved fails the stage, and a saved subject without its mask is no longer accepted when a run is resumed.
- A saved record that can't be read is replaced instead of blocking later saves. Saved runs that can't be read are logged instead of dropped silently.
- A stage that fails because its source is missing is now reported as such, not as incompatible.

## Caching and scanning

- Scanning a catalog skips hidden files, such as AppleDouble (`._`) files.
- A new scan clears the focus points from the previous catalog. A damaged `focuspoints.json` is logged.
- When you switch catalogs quickly, a thumbnail preload that is no longer needed stops, and the new one waits for it to finish first.
- Memory-pressure warnings lower the cache limits to a minimum instead of toward zero, which the cache treats as unlimited.
- Disk cache cleanup deletes only files that the cache itself created.
- Settings are read only after the saved settings have loaded.

## Under the hood

- The burst grouping and semantic search code moved out of the similarity model into their own parts. Views are unchanged.
- The performance benchmarks, real-photo tests and installed-model tests, including the Qwen real-model test, moved to a separate test project. The fast unit and Smoke tests stay with the app.
- Each release build is tagged with its version and build number, and App Store uploads use the project's build number.
- Added unit tests for the eye state and for People Ranking with several faces.

These notes cover the changes from the `v3.5.3` tag through the `v3.5.4-482` tag (RawCull 3.5.4, build 482).

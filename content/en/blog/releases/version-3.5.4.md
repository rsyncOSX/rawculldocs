+++
author = "Thomas Evensen"
title = "Version 3.5.4"
date = "2026-12-14"
lastmod = "2026-12-19"
tags = ["changelog", "version 3.5.4"]
categories = ["changelog"]
+++

{{% alert title="In development" color="info" %}}
RawCull 3.5.4 is still in development. It is planned for release sometime after Christmas. These notes will be updated as the work continues.
{{% /alert %}}

RawCull 3.5.4 follows [3.5.3]({{< relref "version-3.5.3.md" >}}). Burst Review now checks whether the eyes of each detected face are **open or closed**. The Close-ups panel shows an eye badge under each face, and **People Ranking** moves frames with closed eyes last. People Ranking also works for **group photos**: it no longer needs exactly one face per frame. Sharpness is scored at a higher resolution. A new **next-step bar** guides you from adding a catalog to copying your picks, and burst preparation can be cancelled. A new **soft-frame check** measures sharpness **only inside the bird or animal**. It points out possibly soft frames, also when the **whole burst is soft**, and ranks the burst again, for one burst or for many. The new **Burst checks** panel shows which checks your bursts have had and runs the rest, and **RawCull Help** explains which AI model each control uses. The one-click burst actions no longer reject frames, and review marks are saved with your ratings. Combined Review handles a common Qwen mistake better, and many smaller fixes make caching, scanning and Combined Review more dependable.

## App Store changelog

The **What's New** text for App Store Connect:

```text
RawCull 3.5.4 is a follow-up to 3.5.3. Burst Review now checks for closed eyes, and People Ranking works for group photos. A new bar shows what to do next.

Next step
- A bar at the top of the window names the next step, from adding a catalog to copying your picks. Press its button or Command-Return.
- After the last burst it takes you to bursts you skipped or saved for later, then to single images and copying.
- Finished copies and skipped steps are remembered after you quit. Hide the bar with View > Show Next Step.

Finding burst groups
- You can cancel while RawCull prepares your photos. The next try reuses the photos already compared.
- Cancelling a re-index brings back your earlier groups.

Eye check
- The Close-ups panel shows whether the eyes of each face are open, closed or unclear.
- People Ranking moves frames with closed eyes last.
- With Qwen installed, Qwen checks each face's eyes. Turn this off in Settings > AI > Check eyes with Qwen.

People Ranking for groups
- People Ranking now works with several people in a frame. Each frame is ranked by its least detailed face.
- If the number of faces changes between frames, People Ranking stops and names the frame.

Sharpness
- Sharpness is scored at 1024 px or more, so near-equal frames in a burst no longer change places so easily. Catalogs scored before need scoring once more.

Soft-frame check
- Check for Soft Frames in an open burst measures sharpness only inside the bird or animal, and marks frames that may be out of focus. Press C to check and V to go to the next one.
- It looks at the animal's head, so it also finds bursts where every frame is soft. Frames without an animal are marked No subject.
- The burst is then ranked again, so the suggested frame can change. Nothing is rated or rejected, and frames you picked yourself stay. Needs the SAM 3 model.

Burst checks
- One panel in Burst Groups shows which checks your bursts have had: sharpness ranking, soft frames and AI comments. One button runs the ones you choose, for all bursts or only close calls.
- AI comments are saved on your Mac for each catalog. A new run replaces them.

Help
- Help > RawCull Help (Command-?) opens at the topic for the current view and shows which AI model each control uses.

Burst Review
- The B and 2 shortcuts rate the best one or two frames of a burst and no longer reject the others.
- Reviewed and deferred marks are saved with the ratings and survive Delete Cache.
- The recommended frame is now called Sharpest or Suggested, because that is what RawCull measures.
- The two Review buttons in the toolbar are now called Burst Queue and AI Review.

Copying
- Copy Tagged Files is now Copy Keepers, and also copies photos marked with P.

Zoom
- Z now also works in the open zoom view: it shows the embedded JPG at 100%, centered on the autofocus point.

Fixes
- Rating one single image no longer marks all of them as reviewed.
- Copying stops if ratings can't be written to XMP sidecars, with Copy Anyway to go on.
- If the saved ratings are damaged, you can restore the backup.
- Combined Review retries a failed report selection more reliably.
- The thumbnails no longer disappear when you go from a long burst to a short one.
- Re-score in the grid now also updates the order and the suggested frame in your bursts.
- A Combined Review run that fails early no longer marks the previous finished run as cancelled.
- Hidden files, such as AppleDouble files, are skipped when scanning a catalog.
- Caching and thumbnail loading are more dependable under memory pressure and when you switch catalogs quickly.
```

## A bar that shows the next step

A bar above every main view names the next thing to do, with one main button. It follows three stages: **Prepare**, **Review** and **Finish**.

- It leads from **Add Catalog** and **Find Burst Groups** through the bursts, the bursts you saved for later and the single images, to **Copy Keepers**. Press the button or `Command-Return`.
- In an open burst, **Mark Reviewed** and the new **Save for Later** are in the bar. Both open the next open burst. After the last one, RawCull starts over from the first burst you skipped, so none are missed.
- You can skip the saved bursts and the single images. The bar asks again when there are more of them than when you skipped.
- Keepers are photos marked with `P` or rated **2 stars or more**. The bar counts the same photos that **Copy Keepers** copies.
- Finished copies and skipped steps are saved with the ratings, so a finished catalog is still finished when you open it again. A dry run doesn't count. If you rate more photos, or copied while bursts were left to review, the bar goes on from there.
- Hide the bar with its close button, and bring it back with **View > Show Next Step**. While it is hidden, Burst Groups shows the **Next up** card instead.

### Other changes to the workflow

- The two **Review** buttons in the toolbar are now called **Burst Queue** and **AI Review**. Disabled toolbar buttons say what is missing.
- An empty burst list says that it is empty, instead of showing a blank page.
- Before any catalog is added, the window has an **Add Catalog** button.
- Finding burst groups for the first time no longer asks about a full re-index.

## Cancel and continue burst preparation

- **Cancel** in the next-step bar stops **Find Burst Groups** or **Re-index Catalog** while it runs. Your ratings and review marks are kept.
- **Find Burst Groups** now reuses photos that are already compared. Photos are saved 64 at a time, so after a cancel it continues close to where it stopped. A photo whose file has changed is compared again.
- Sharpness scoring starts over after a cancel.
- Cancelling **Re-index Catalog** brings back the earlier burst groups. If you changed the scoring settings before the re-index, you may need to find the groups again. Re-index still compares every photo.

## Check for closed eyes in Burst Review

- Each detected face in a burst gets an eye state: **open**, **closed** or **unclear**. RawCull measures how open each eye is from the eye contours that Vision finds. When Qwen is installed, Qwen also looks at a crop of the eyes, and its clear answer decides.
- In the **Close-ups** panel, a badge under each face crop shows **Eyes open**, **Eyes closed** or **Eyes unclear**. The badges appear after the crops, since Qwen takes about 0.8 seconds per face. Hover over a badge to see how the state was found, for example the eye contours, or that the face is turned or the eyes are too small to judge.
- Eye states are saved on disk next to the face evidence, so they are not checked again the next time you open the burst.
- A new setting, **Settings > AI > Check eyes with Qwen**, is on by default. With it off, or without Qwen, the eye state comes from the eye contours alone. Qwen is not asked while an AI Analysis review is running.

## People Ranking with closed eyes and group photos

- **People Ranking** moves frames where a face has closed eyes to the end. When it did, the button's help says how many frames moved. A frame whose eye state could not be found stays where its face detail puts it.
- People Ranking no longer needs exactly one face per frame. Faces are matched from frame to frame by where they are. Each frame is scored by its least detailed face, compared with that face's best frame, so the frame where everyone holds up best comes first.
- If the number of faces changes between frames, or a face can't be matched to the previous frame, People Ranking stops and names the frame.

## Sharpness scoring

- Sharpness is scored in a preview of **1024 px or more**. Earlier versions used 512 px by default, where near-equal frames in a burst easily changed places. Catalogs scored before need scoring once more.

### Re-score updates the bursts

- **Re-score** in the grid now also ranks the bursts you have already analysed. Before, they kept their old order and suggested frame until you reindexed the catalog. Ratings, review marks and frames you picked yourself are kept.
- If you score only selected photos, a burst is ranked again only when all of its photos were scored. The other bursts keep their ranking.

## Check for soft frames

The sharpness score measures an area around the camera's autofocus point. When the bird is small or far away, most of that area is background, so a sharp background can hide a soft bird. The new check measures only the animal itself, in the full-size preview, and only in the bursts you choose. It needs the **SAM 3** model from **Settings > AI**, and takes about 4 seconds per photo on an M3 Pro Mac.

### How a frame is judged

- SAM 3 finds the animal and its **head**. The head has eyes, bill and fine feathers in nearly every pose, so its sharpness is measured on a fixed scale. A frame with little fine detail in the head is marked **Possibly soft**, also when every frame in the burst is soft.
- Without a clear head, a frame is compared with its burst. Below half of the burst's sharpest, it is marked **Possibly soft**.
- A frame where no bird or animal is found is marked **No subject**.

On 112 photos tagged by hand, the check points out 31 of the 35 rejected frames: 26 as **Possibly soft** and 5 as **No subject**. It marks none of the 77 photos in focus. The limit was chosen on these same photos, from two cameras, so expect other results on your own.

### In an open burst

- Choose **Check for Soft Frames** at the top of the burst, or press **C**. When it is done, the button says how many frames are possibly soft. Click it, or press **V**, to go to the next one.
- The marks appear in the filmstrip. A line above the image shows how the frame compares with the sharpest one, and whether it was measured on the subject, around the focus point or over the whole frame.
- A checked burst is ranked again with these measurements, so the suggested frame can change. **Sharpest** and the **Sharpness** order use them too.
- Leaving the burst stops the check. Frames already measured are kept, so the next check continues with the rest.

### Many bursts at once

- Turn on **Soft frames** in the new [Burst checks](#burst-checks) panel in **Burst Groups**. Bursts you have already checked or reviewed are skipped.
- If you cancel, **Continue** goes on with the bursts that are left.

### What it changes

- Each checked burst gets a new ranking, which compares the whole animal within the burst. In a burst that is soft throughout, the suggested frame can also be **Possibly soft**. Your ratings, review marks and frames you picked yourself stay as they are, and so do the catalog's sharpness scores.
- The check never rates, rejects or moves a photo. The marks are a hint to take a look: the check misses some soft frames, mostly those that are only slightly soft, and can mark a sharp one.
- A photo where no animal is found is measured around the autofocus point, or over most of the frame when there is none.
- Results are saved for about 30 days, so the marks and the ranking are there the next time you open the catalog. If they expire, a photo changes, or you use **Delete Cache**, the burst goes back to the quick sharpness ranking until you check it again.

If you checked bursts in an earlier test build, those results are no longer used, because they don't include the head. The bursts go back to the quick ranking until you check them again.

Earlier test builds of 3.5.4 had a **Subject Outline** setting in **Scoring Parameters**, which did this measurement for the whole catalog. It took around 45 minutes for 1,000 photos, and is replaced by this check. A catalog scored with that setting needs scoring once more.

## Burst checks

The **Burst checks** panel in **Burst Groups** replaces the **AI assessment** panel. It shows which checks your bursts have had, and one button runs the ones you choose. No check changes your ratings.

| Check | What it does | What it changes |
|---|---|---|
| **Sharpness ranking** | A quick first ranking of each burst. It comes from sharpness scoring | Sets the suggested frame until the burst is checked for soft frames |
| **Soft frames** | Measures sharpness inside the bird or animal and in its head, and marks soft frames. Needs the **SAM 3** model | Ranks the burst again, so the suggested frame can change |
| **AI comments** | The local Qwen model scores and describes the best two frames in each burst | Only adds comments |

- A tag on each row says whether the check will run, is running or is done.
- Choose **All bursts** or **Only close calls**, the bursts where the ranking is unsure between two frames. Reviewed bursts are skipped.
- The button names what it runs, for example **Run Soft Frames and AI Comments**. The line below it shows the number of photos and, when known, about how long it takes.
- When both are on, soft frames are checked first, and the AI comments cover the best two frames after the check. **View AI Assessment** shows the **Possibly soft** and **No subject** marks too.
- AI comments are now **saved on your Mac for each catalog** and come back when you open the catalog again. A new run first deletes all earlier comments for that catalog, also with **Only close calls**. RawCull shows how many it replaces, and asks first.

See [Burst Checks](/docs/similarity/#burst-checks) in the user guide.

## Actual pixels in the zoom view

- **Z** now works in the open zoom view as it does in Loupe and the grids: it shows the embedded JPG at 100%, centered on the autofocus point, with the focus point marker on. The photos you go to next open the same way.

## Help in the app

- **Help > RawCull Help**, or `Command-?`, opens at the topic for the current view. It follows the main window until you choose another topic; **Follow Current View** turns that back on.
- Each topic says which AI models a control uses, whether they are available on your Mac, and what happens without them. It also says whether similarity uses **DataComp CLIP** or **Apple Vision** now, and why.
- **?** buttons beside the sharpness controls, **Scoring Parameters**, **Burst checks**, **Semantic Search**, the burst toolbar, **AI Review** and **Settings > AI** open the topic for those controls.

## Burst Review labels, actions and review marks

- The recommended frame is marked **Sharpest** when it leads its burst clearly, and **Suggested** or **Check frame** when it doesn't. A burst with a clear winner is called **Clearly sharpest**. The old names, *Best* and *High confidence*, promised more than a sharpness measurement can.
- In a **Clearly sharpest** burst, **B** gives the recommended frame three stars, and **2** also gives the second frame two. Both now leave the other frames as they are; before, they rejected the rest of the burst. **U** still undoes the last action.
- **Reviewed** and **deferred** marks are saved with the ratings. They survive **Delete Cache** and reindexing, and they are no longer lost for catalogs with a very long folder path. A burst that gains or loses a frame is open again.
- Rating one photo in **Single images** no longer marks all single images as reviewed.
- Rating a frame in a burst keeps a decision you already made: an applied decision, your own pick or a deferral.
- The frame you picked yourself now takes first place when you keep the top two.
- The strip of thumbnails no longer stays blank when you scroll along a long burst and then open a short one.

## Ratings and copying

- **Copy Tagged Files** is now called **Copy Keepers**, and it also copies photos marked with `P`. Before, only photos with 2 stars or more were copied. To copy by stars only, choose **By minimum rating**.
- If the saved culling data is damaged, RawCull offers **Restore Backup**. If you reset instead, a copy of the backup is kept.
- Copy stops when ratings could not be written to the XMP sidecars, and says which files failed. Choose **Copy Anyway** to go on without them.
- File names with spaces are handled correctly in the copy result.

## Burst Groups

- **Saved for later** is now in the sidebar, and **Recent groups** is gone from the overview, because the sidebar already leads to the bursts.
- The sidebar in Burst Groups is disabled while AI work or catalog preparation runs, and comes back when it finishes or is cancelled.

## Combined Review

- Qwen sometimes copied the whole list of allowed IDs, such as "o2,o3", into a report field. The report rules and the retry now say clearly that each field takes one ID, so the retry no longer repeats the mistake. A report that fails now also lists its coverage limits.
- A run that fails before it has saved its own state no longer marks the previous, finished run as cancelled.
- A file that is changed while a run is in progress is now detected.
- A subject mask that can't be saved fails the stage, and a saved subject without its mask is no longer accepted when a run is resumed.
- A saved record that can't be read is replaced instead of blocking later saves. Saved runs that can't be read are logged instead of dropped silently.
- Comparison text is checked by whole words, so a word such as "gazelle" is no longer rejected.
- A stage that fails because its source is missing is now reported as such, not as incompatible.

## Caching and scanning

- Scanning a catalog skips hidden files, such as AppleDouble (`._`) files.
- A new scan clears the focus points from the previous catalog. A damaged `focuspoints.json` is logged.
- When you switch catalogs quickly, a thumbnail preload that is no longer needed stops, and the new one waits for it to finish first.
- **Delete Cache** now also removes AI comments, soft-frame results, detected faces, eye states and subject masks, for every catalog. Sharpness scores and ratings stay.
- Memory-pressure warnings lower the cache limits to a minimum instead of toward zero, which the cache treats as unlimited.
- Disk cache cleanup deletes only files that the cache itself created.
- Thumbnails and full-size JPGs that have not been used for 30 days are removed from the disk cache when RawCull starts.
- Extended-range images get a thumbnail in the grid.
- Cancelling a JPG export or **Cache JPGs** right after starting it now works.
- Downloaded AI model files are checked against known checksums, and files that don't match are removed. The Qwen model is unloaded when it is idle or memory is low.
- Damaged records from the MCP server no longer block new requests.
- Photo assessments requested through the MCP server also check the burst for soft frames first, when SAM 3 is installed.
- Burst rankings from the MCP server use saved soft-frame results, so they suggest the same frames as the app.
- Settings are read only after the saved settings have loaded.

## Under the hood

- The burst grouping and semantic search code moved out of the similarity model into their own parts. Views are unchanged.
- The performance benchmarks, real-photo tests and installed-model tests, including the Qwen real-model test, moved to a separate test project. The fast unit and Smoke tests stay with the app.
- Each release build is tagged with its version and build number, and App Store uploads use the project's build number.
- Added unit tests for the eye state, for People Ranking with several faces, and for sharpness inside the outline.
- Added unit tests for the soft-frame check, its head measurement and its ranking, the next-step bar, and cancelling and continuing burst preparation.
- Added unit tests for Burst checks, saved AI comments and the Help topics.
- Added tests that **Re-score** also ranks the analysed bursts again.
- A burst analysis saved after a review decision now records the scoring settings its scores were made with, not the current ones.

These notes cover the changes from the `v3.5.3` tag through RawCull 3.5.4, build 492.

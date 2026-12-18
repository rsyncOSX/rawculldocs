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

RawCull 3.5.4 follows [3.5.3]({{< relref "version-3.5.3.md" >}}). Burst Review now checks whether the eyes of each detected face are **open or closed**. The Close-ups panel shows an eye badge under each face, and **People Ranking** moves frames with closed eyes last. People Ranking also works for **group photos**: it no longer needs exactly one face per frame. Sharpness is scored at a higher resolution, and the optional **Subject Outline** setting measures sharpness **only inside the bird or animal**. A new **next-step bar** guides you from adding a catalog to copying your picks, and burst preparation can be cancelled. A new **soft-frame check** uses the same measurement to point out possibly soft frames in one burst or in many. The one-click burst actions no longer reject frames, and review marks are saved with your ratings. Combined Review handles a common Qwen mistake better, and many smaller fixes make caching, scanning and Combined Review more dependable.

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
- New and off by default: Subject Outline measures sharpness only inside the bird or animal. Needs the SAM 3 model. Frames that may be out of focus are marked Possibly soft; nothing is rejected.
- RawCull shows about how long Subject Outline takes for your catalog, and offers the fastest settings for it.
- The opening view shows your scoring settings and which AI models are installed.

Soft-frame check
- Check for Soft Frames in an open burst marks frames that may be out of focus. Press C to check and V to go to the next one.
- The new card in Burst Groups checks the closest calls or all bursts.
- Nothing is rated or rejected, and your sharpness scores stay as they are. Needs the SAM 3 model.

Burst Review
- The B and 2 shortcuts rate the best one or two frames of a burst and no longer reject the others.
- Reviewed and deferred marks are saved with the ratings and survive Delete Cache.
- The recommended frame is now called Sharpest or Suggested, because that is what RawCull measures.
- The two Review buttons in the toolbar are now called Burst Queue and AI Review.

Copying
- Copy Tagged Files is now Copy Keepers, and also copies photos marked with P.

Fixes
- Rating one single image no longer marks all of them as reviewed.
- Copying stops if ratings can't be written to XMP sidecars, with Copy Anyway to go on.
- If the saved ratings are damaged, you can restore the backup.
- Combined Review retries a failed report selection more reliably.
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
- Until you select a catalog, the opening view shows your focus scoring settings, with what each one gives and costs, and which AI models are installed. **Change…** opens **Scoring Parameters**, and **Settings…** opens the app's settings. The panel is left out when the window is too small.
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

### Subject Outline: measure only inside the bird or animal

The standard score measures an area around the camera's autofocus point. When the bird is small or far away, most of that area is background, so a sharp background can hide a soft bird. The new **Subject Outline** setting measures only the animal itself, in the full-size preview:

1. Install the **SAM 3** model in **Settings > AI**.
2. Open **Scoring Parameters** and turn on **Measure only inside the bird or animal**.
3. In the grid, choose **Re-score** with no photos selected. Bursts you have already analysed are ranked again with the new scores. Running the burst analysis again also works.

- The setting is **off by default**. It takes about 2–3 seconds per photo on an M4 Mac, or around 45 minutes for 1,000 photos.
- The new score orders each burst and decides the suggested frame. A frame below half of its burst's sharpest is marked **Possibly soft**. That is a hint to take a look: RawCull does not reject anything, and the hint misses some soft frames and can mark a sharp one.
- A photo where no animal is found is measured around the autofocus point, or over most of the frame when there is none.
- If SAM 3 is missing or can't be used, the whole run uses the standard score, and a **Standard scores** notice says why.
- The two kinds of score are never mixed. After you change the setting, older scores are shown as out of date until you score again.
- The next-step bar, the question before **Find Burst Groups** or a re-index, and **Scoring Parameters** show about how long it takes for the open catalog. The estimate starts at 2.5 seconds per photo and follows the speed measured on your Mac. The question also has a button that opens **Scoring Parameters**.
- Quality, thumbnail size and source add time but don't change the outline score. **Use the Fastest Settings** in **Scoring Parameters** sets all three, and **Undo** brings back your own. The offer is hidden when the catalog already has scores made with the current settings.
- **Subject Weighting** and **Border** are dimmed while the outline gives the score, because they don't change it.

### Re-score updates the bursts

- **Re-score** in the grid now also ranks the bursts you have already analysed. Before, they kept their old order and suggested frame until you reindexed the catalog. Ratings, review marks and frames you picked yourself are kept.
- If you score only selected photos, a burst is ranked again only when all of its photos were scored. The other bursts keep their ranking.

## Check for soft frames

You can now look for possibly soft frames without scoring the whole catalog again. The check measures sharpness inside the bird or animal, like **Subject Outline** above, but only in the bursts you choose. It needs the **SAM 3** model from **Settings > AI**, and takes about 2–3 seconds per photo on an M4 Mac.

### In an open burst

- Choose **Check for Soft Frames** at the top of the burst, or press **C**. When it is done, the button says how many frames are possibly soft. Click it, or press **V**, to go to the next one.
- Frames below half of the burst's sharpest are marked **Possibly soft** in the filmstrip. A line above the image shows how the frame compares with the sharpest one, and whether it was measured on the subject, around the focus point or over the whole frame.
- In a checked burst, **Sharpest** and the **Sharpness** order use the check.
- Leaving the burst stops the check. Frames already measured are kept, so the next check continues with the rest.

### Many bursts at once

- The **Soft-frame check** card in **Burst Groups** checks the **closest calls** or **all bursts**. It shows the number of photos and an estimated time first. Bursts you have already checked or decided on are skipped.
- You can open and rate bursts while it runs. If you cancel, **Continue** goes on with the bursts that are left.
- When it finishes, the card says how many frames may be soft. Open a burst to see them.

The check never rates, rejects or moves a photo, and it does not change your sharpness scores or the suggested frame. The mark is a hint to take a look: it misses some soft frames and can appear on a sharp one. Results are saved, so they are there the next time you open the catalog.

## Burst Review labels, actions and review marks

- The recommended frame is marked **Sharpest** when it leads its burst clearly, and **Suggested** or **Check frame** when it doesn't. A burst with a clear winner is called **Clearly sharpest**. The old names, *Best* and *High confidence*, promised more than a sharpness measurement can.
- In a **Clearly sharpest** burst, **B** gives the recommended frame three stars, and **2** also gives the second frame two. Both now leave the other frames as they are; before, they rejected the rest of the burst. **U** still undoes the last action.
- **Reviewed** and **deferred** marks are saved with the ratings. They survive **Delete Cache** and reindexing, and they are no longer lost for catalogs with a very long folder path. A burst that gains or loses a frame is open again.
- Rating one photo in **Single images** no longer marks all single images as reviewed.
- Rating a frame in a burst keeps a decision you already made: an applied decision, your own pick or a deferral.
- The frame you picked yourself now takes first place when you keep the top two.

## Ratings and copying

- **Copy Tagged Files** is now called **Copy Keepers**, and it also copies photos marked with `P`. Before, only photos with 2 stars or more were copied. To copy by stars only, choose **By minimum rating**.
- If the saved culling data is damaged, RawCull offers **Restore Backup**. If you reset instead, a copy of the backup is kept.
- Copy stops when ratings could not be written to the XMP sidecars, and says which files failed. Choose **Copy Anyway** to go on without them.
- File names with spaces are handled correctly in the copy result.

## Burst Groups

- When an AI assessment finishes, the card says what was completed and where to find the results, instead of showing a **Dismiss** link.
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
- Memory-pressure warnings lower the cache limits to a minimum instead of toward zero, which the cache treats as unlimited.
- Disk cache cleanup deletes only files that the cache itself created.
- Thumbnails and full-size JPGs that have not been used for 30 days are removed from the disk cache when RawCull starts.
- Extended-range images get a thumbnail in the grid.
- Cancelling a JPG export or **Cache JPGs** right after starting it now works.
- Downloaded AI model files are checked against known checksums, and files that don't match are removed. The Qwen model is unloaded when it is idle or memory is low.
- Damaged records from the MCP server no longer block new requests.
- Settings are read only after the saved settings have loaded.

## Under the hood

- The burst grouping and semantic search code moved out of the similarity model into their own parts. Views are unchanged.
- The performance benchmarks, real-photo tests and installed-model tests, including the Qwen real-model test, moved to a separate test project. The fast unit and Smoke tests stay with the app.
- Each release build is tagged with its version and build number, and App Store uploads use the project's build number.
- Added unit tests for the eye state, for People Ranking with several faces, and for sharpness inside the outline.
- Added unit tests for the soft-frame check, the next-step bar, and cancelling and continuing burst preparation.
- Added unit tests for the opening view's summary and the Subject Outline time estimate.
- Added tests that **Re-score** also ranks the analysed bursts again.
- A burst analysis saved after a review decision now records the scoring settings its scores were made with, not the current ones.

These notes cover the changes from the `v3.5.3` tag through RawCull 3.5.4, build 488.

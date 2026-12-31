+++
author = "Thomas Evensen"
title = "Version 3.5.6"
date = "2026-12-29"
lastmod = "2026-12-31"
tags = ["changelog", "version 3.5.6"]
categories = ["changelog"]
+++

{{% alert title="Submitted to the Apple App Store" color="info" %}}
RawCull 3.5.6 (build 500) has been submitted to Apple as an update on the App Store. It becomes available there when Apple has approved it. Until then, the [App Store](https://apps.apple.com/no/app/rawcull/id6759362764?mt=12) has an earlier version.
{{% /alert %}}

RawCull 3.5.6 follows [3.5.4]({{< relref "version-3.5.4.md" >}}). The **main toolbar** is reorganized into four places, **Photos**, **Bursts**, **Rated** and **AI Review**, and the tools in an open burst are grouped into a **Checks** menu and a **Display** menu. The soft-frame check gets **Focus Landing**, which says whether the camera focused on the animal or beside it, and the burst list shows which bursts are checked. The **Close-ups** panel puts the photo first and no longer moves the main photo. Each **Burst Review shortcut** now does one thing, and **L** saves a burst for later. **Copying** continues past files that are missing and shows rsync errors, and two smaller image faults are fixed.

## App Store changelog

A draft of the **What's New** text for App Store Connect:

```text
RawCull has a clearer toolbar, tells you where the camera focused, and copying is safer when files are missing.

Toolbar and menus
- Four places in the toolbar: Photos, Bursts, Rated and AI Review. Also in the View menu, Command-1 to Command-4.
- The rating filter is now a menu. Statistics and Scoring Parameters are under More.
- Score Sharpness and Find Burst Groups are in the Actions menu.
- Burst Queue is gone. After a search, Show Bursts groups the results.
- An open burst has a Checks menu and a Display menu.
- Defer is now called Save for Later.
- View AI Assessment is now called View AI Comments.

Focus Landing
- Check for Soft Frames now also says where the autofocus point landed: on the subject, off it, at its edge, or not recorded. Needs the SAM 3 model.
- Frames where the focus point missed the subject are marked Off subject.
- Soft frames you checked before need checking once more.

Burst list
- Checked bursts are marked, with the number of possibly soft frames.
- In an open burst you can highlight one kind of soft-frame mark.

Burst Review
- L saves the burst for later.
- B rates the top frame three stars in an open burst too.
- 2 now always rates two stars. Keep Top Two in the burst list is K.

Fixes
- Copying goes on when some files are missing, and names them.
- The copy details show rsync errors.
- A small grid thumbnail is no longer shown where the preview was asked for.
- A focus mask still being made no longer replaces the images of the next comparison group.
```

## Four places in the toolbar

The middle of the main toolbar now has four buttons for where you are. The one you are in stays pressed, and the buttons are there in an open burst too.

| Place | What it shows | Shortcut |
|---|---|---|
| **Photos** | All photos, as a grid or one at a time | `Command-1` |
| **Bursts** | Similar shots grouped into bursts, and search | `Command-2` |
| **Rated** | Rated photos | `Command-3` |
| **AI Review** | AI review of selected or tagged photos | `Command-4` |

- **Loupe** and **Grid** are a switch inside **Photos**, which opens with the one you used last. **Bursts** takes the place of the **Similarity** button.
- The colored rating buttons are replaced by a **Rating** menu in **Photos** and **Rated**: all photos, rejected, keepers, or 2 to 5 stars.
- **Statistics** and **Scoring Parameters** are in the **More** menu.
- **Compare** is shown in **Photos**, and elsewhere when two or more photos are selected.
- The **Burst Queue** button is gone. After a semantic search, **Show Bursts** in **Bursts** groups the results.

### Selecting and comparing photos

- A click beside the thumbnails deselects the photos picked in the grid. Leaving the grid deselects them too, except for **AI Review**, which uses them as its input.
- **Escape** closes a comparison and goes back to the view it was opened from. Choosing the current place in the toolbar also closes it.

### Menu commands

- The **View** menu lists the four places.
- The **Actions** menu has **Score Sharpness** and **Find Burst Groups**. RawCull goes to the place that shows the progress, then starts the work.

## Checks and Display menus in an open burst

The buttons at the top of an open burst are gathered into two menus.

| Menu | Contains |
|---|---|
| **Checks** | **Check for Soft Frames** (**C**), the next possibly soft frame (**V**), **People Ranking** and **View AI Comments** |
| **Display** | Order by ranking or sharpness, **Highlight Marks** and **Close-up Source** |

- With the menus closed, **Checks** still shows how many frames are possibly soft, and **Display** names the sharpness order or the highlighted mark when one is on.
- Progress for the soft-frame check and People Ranking is shown beside the menus. You can cancel the soft-frame check there.
- The button back to the burst list is now called **Bursts**.

## Close-ups

- The panel floats over the right side of an open burst, so the photo no longer moves when you open it.
- Each card starts with the photo. **Scoring** and **Region** are folded into rows below it and stay as you left them. The folded scoring row still shows sharpness and rank, for example `100% · #1 of 2`.
- The section for detected faces appears only when a face or animal is found, or when the detection fails.

## New names

- **Defer** and **Deferred** now read **Save for Later** and **Saved for later**, the same as in the next-step bar.
- **View AI Assessment** is now **View AI Comments**.

## Focus Landing

After **Check for Soft Frames**, each frame also says where the camera's autofocus point landed, compared with every clear animal that SAM 3 found. RawCull reads the point from Sony and Nikon files.

| Line beside the image | When |
|---|---|
| **Focus on subject** | The point is on an animal |
| **On subject, but soft** | The point is on an animal, and the frame is marked **Possibly soft** |
| **Focus landed off the subject** | The point is beside every animal. The filmstrip shows **Off subject** |
| **Focus at the subject’s edge, unclear** | The point is too close to the outline to call |
| **No focus point recorded** | The camera recorded no point, or only Sony's placeholder in the middle |

- The line says where the camera focused, not that focus succeeded, so read it together with the sharpness. It never rates, rejects or moves a photo.
- When the check is done, the **Burst checks** panel says how many focus points landed off the subject, and how many on the subject but off the head.
- Soft-frame results saved by 3.5.4 are not used, so check those bursts again.

Focus Landing has not yet been tried on a large set of real bursts, so the limit between on and off the subject may change in a later version.

## Checked bursts in the burst list

A burst that has been checked for soft frames now says so in the burst list, so you don't have to open it to find out.

- **Soft frames checked** means that nothing was marked.
- Otherwise the line counts the marks, for example **2 possibly soft · 1 with no subject · 1 off subject**.
- A burst that isn't fully checked shows nothing.

The counts cover the whole burst, also when a filter hides some of its frames.

## Highlighting soft-frame marks

In a checked burst, **Display > Highlight Marks** colors one kind of mark on the thumbnails: **Possibly soft**, **No subject** or **Off subject**. The menu shows how many frames have each mark, and **Reset Highlight** turns it off.

## Burst Review shortcuts

- **L** saves the open burst for later.
- **B** gives the top frame three stars in an open burst, as it already did in the burst list.
- **2** now rates two stars everywhere. **Keep Top Two** in the burst list moved to **K**.
- **B** and **L** are in the shortcut guide, and holding a key down acts only once.

## Copying with missing files

- When a file to copy no longer exists, RawCull copies the others and reports the missing ones. The run counts as failed. Before, files listed after a missing one could be left out without being copied.
- The copy details have a separate section for errors. Before, the errors from a short failed run could be hidden.

## Other fixes

- A request for the preview could be answered by the small grid thumbnail when that was already in memory.
- The top of the photos in a comparison was covered when the next-step bar was shown.
- In the comparison view, a focus mask still being made for one group could replace the images of the next group.

## Under the hood

- Added unit tests for the four places and their menu commands.
- Added unit tests for Focus Landing, the burst list mark, the burst shortcuts, copying with missing files, preview requests, late focus results and the space beside the Close-ups panel.

These notes cover the changes since the `v3.5.4-494` tag, up to build 500 (tag `v3.5.6-500`), as of 31 December 2026.

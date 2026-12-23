+++
author = "Thomas Evensen"
title = "Version 3.5.5"
date = "2026-12-23"
lastmod = "2026-12-23"
tags = ["changelog", "version 3.5.5"]
categories = ["changelog"]
+++

{{% alert title="In development" color="info" %}}
RawCull 3.5.5 is not released yet. What is described here can still change.
{{% /alert %}}

RawCull 3.5.5 follows [3.5.4]({{< relref "version-3.5.4.md" >}}). The soft-frame check gets **Focus Landing**, which says whether the camera focused on the animal or beside it, and the burst list shows which bursts are checked. Each **Burst Review shortcut** now does one thing, and **L** saves a burst for later. **Copying** continues past files that are missing and shows rsync errors, and two smaller image faults are fixed.

## App Store changelog

A draft of the **What's New** text for App Store Connect:

```text
RawCull now tells you where the camera focused, and copying is safer when files are missing.

Focus Landing
- Check for Soft Frames now also says where the autofocus point landed: on the subject, off it, at its edge, or not recorded. Needs the SAM 3 model.
- Frames where the focus point missed the subject are marked Off subject.
- Soft frames you checked before need checking once more.

Burst list
- Checked bursts are marked, with the number of possibly soft frames.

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

Focus Landing has not yet been tried on a large set of real bursts, so the limit between on and off the subject may change before the release.

## Checked bursts in the burst list

A burst that has been checked for soft frames now says so in the burst list, so you don't have to open it to find out.

- **Soft frames checked** means that nothing was marked.
- Otherwise the line counts the marks, for example **2 possibly soft · 1 with no subject · 1 off subject**.
- A burst that isn't fully checked shows nothing.

The counts cover the whole burst, also when a filter hides some of its frames.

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
- In the comparison view, a focus mask still being made for one group could replace the images of the next group.

## Under the hood

- Added unit tests for Focus Landing, the burst list mark, the burst shortcuts, copying with missing files, preview requests and late focus results.

These notes cover the changes since the `v3.5.4-494` tag, as of 23 December 2026. Focus Landing and the burst list mark are on the `focus-landing` branch and not yet merged.

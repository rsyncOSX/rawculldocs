---
title: RawCull
linkTitle: Documentation
menu: { main: { weight: 20 } }
lastmod: 2027-01-02
---

Use RawCull to decide which RAW photos to keep before editing. You can preview and rate photos, compare similar frames, and copy your picks to an editing folder. RawCull leaves the originals untouched.

{{% alert title="" color="warning" %}}
RawCull requires **macOS 27 (Golden Gate)** and an **Apple Silicon Mac**.  Download from  [Apple App Store](https://apps.apple.com/no/app/rawcull/id6759362764?mt=12).
{{% /alert %}}

<!--more-->

## Developed and Tested Since January 2026

- **988 automated tests** in the app check things like reading RAW files, sharpness, saved ratings and copying. The packages it is built on have more than 450 of their own.
- **514 real RAW photos** from Sony, Canon and Fujifilm cameras are used to test the main functions, with the same AI models as the app. None of the 16 tests failed in the latest full run.
- **54 versions** have been made in the first year, and the source code is open.

Read [how RawCull was developed]({{< relref "/blog/releases/development-history.md" >}}) and [how it is tested](/docs/how-rawcull-is-tested/), including what the tests don't show. The figures are for version 3.5.6, as of 31 December 2026.

{{% alert title="Install these two AI models first: CLIP and SAM 3" color="info" %}}
All AI models in RawCull are optional and run on your Mac. These two help the most when you review bursts, and both are fast enough to use on many bursts:

| Model | Download | On disk | What it does for your bursts |
|---|---|---|---|
| **DataComp CLIP** | 283 MB | 308 MB | Finds the bursts. It compares how photos look and groups similar frames. Each photo is indexed once and the result is saved, so regrouping and searching are quick. It also lets you search with words. |
| **SAM 3** | 1.54 GB | 1.67 GB | Helps you choose within a burst. It outlines the bird or animal, so sharpness is measured on the subject and not the background. It marks possibly soft frames and ranks the burst again. The check takes about 4 seconds per photo on an M3 Pro Mac, and you can limit it to close calls. |

Install them with **Settings > AI > Download AI Models**, and turn on **Use selected CLIP model for similarity**. The third model, Qwen, is a larger download (3.75 GB). It describes photos in words, and you can add it later. See [AI Analysis](/docs/ai/).
{{% /alert %}}

## Quick Start

The recommended way to cull is to work in **Bursts**. Scan the catalog once, then work through the bursts yourself or run burst checks first.

### 1. Add a catalog

Select **Add Catalog** and choose a folder of RAW files. The photos open in **Photos**, one at a time in the loupe.

The **next-step bar** at the top of the window names each of the steps below. Press its button or `Command-Return` to go on. See [Follow the Next Step](/docs/culling/#follow-the-next-step).

![A catalog of RAW files open in Loupe view, with the next-step bar and the Find Burst Groups button at the top](/images/quickstart/1-catalog-loupe.jpg)

### 2. Scan the catalog for bursts

Select **Bursts** in the toolbar (`Command-2`), then **Find Burst Groups**. You can also choose **Actions > Find Burst Groups**. RawCull scores sharpness, indexes the photos, and groups visually similar frames into bursts. The **Review data** panel shows the progress of each step. Select **Cancel** to stop; the next try reuses the photos already compared.

### 3. Review the bursts

When the scan finishes, the overview shows how many bursts need review. Choose one of two ways forward:

- **Walk through the bursts yourself.** Select **Review Next Burst** in the next-step bar, or **Needs review**. Each burst suggests a best frame. Select **Open burst** to compare the frames and rate them, or select **Mark Reviewed** or **Save for Later**.
- **Run burst checks first.** In the **Burst checks** panel, turn on **Soft frames** to mark frames that may be out of focus or have no animal in them, show where the camera focused, and rank each burst more carefully, **AI comments** to have the local Qwen model describe the best two frames in each burst, or both. Choose **All bursts** or **Only close calls**, then select the run button. The checks can be wrong and never change your ratings, so review the results before you decide. See [Burst Checks](/docs/similarity/#burst-checks).

![Burst Groups after the scan, with the Burst checks panel and the number of bursts that need review](/images/quickstart/2-burst-groups-ready.jpg)

![An open burst, with the suggested frame shown large and the burst's frames in the filmstrip](/images/quickstart/3-burst-open.jpg)

Press `0` to keep, `X` to reject, or `2`–`5` to rate a photo. Photos that are not part of a burst are listed under **Single images**.

The screenshots show an earlier version, so the toolbar and the buttons at the top of an open burst look different now.

### 4. Copy your picks

Select **Copy Keepers** in the next-step bar, or **File > Copy Keepers**. Choose all keepers (marked with `P` or rated 2 stars or more) or a minimum rating from 2 to 5, and choose your editing folder. Check the **Dry run** result before copying.

Ratings, sharpness results, burst groups, and catalog state are saved automatically on your Mac. Use **Photos** to go through photos one at a time or as a grid, and **AI Review** for a closer look at a few of them. See [Similarity, Bursts, and Search](/docs/similarity/) and [AI Analysis](/docs/ai/) for details.

## Main Views

The four places in the middle of the toolbar are also in the **View** menu.

| Place | Shortcut | Purpose |
|---|---|---|
| Photos | `Command-1` | All photos. Switch between **Loupe**, for one photo at a time, and **Grid**, to rate, filter, and select many |
| Bursts | `Command-2` | Recommended starting point. Find burst groups, review the suggested frames, run burst checks, and search with words |
| Rated | `Command-3` | Rated photos |
| AI Review | `Command-4` | Take a closer look at 1–8 selected or tagged photos with **Focus check**, **Describe**, or **Full** |

- **Compare** shows up to four selected photos side by side. See [Compare Photos](/docs/culling/#compare-photos).
- The **Rating** menu in **Photos** and **Rated** filters by rating.
- **Statistics** and **Scoring Parameters** are in the toolbar's **More** menu.

## Get Help in the App

Choose **Help > RawCull Help** or press `Command-?`. Help opens at the topic for the current view, and follows the main window until you choose another topic. Turn on **Follow Current View** to go back to following it.

The **?** buttons beside the controls open Help at the topic for those controls. Each topic says which AI models a control uses, whether they are available on your Mac, and what happens without them. Choose **Read more in the online guide** to come back here.

## Supported Files

Catalogs accept Sony ARW, Nikon NEF, Adobe DNG, Canon CR2/CR3/CRW, Fujifilm RAF, Olympus/OM System ORF, Panasonic RW2, and other RAW formats.

RawCull can read embedded previews directly from ARW, DNG, and NEF files. For other recognized formats, it uses macOS to load previews. Preview and RAW development support can vary by camera and macOS version. See [Supported RAW Files](/docs/raw-support/) to check your files.

## Find the Right Guide

| Task | Guide |
|---|---|
| Check camera formats and preview compatibility | [Supported RAW Files](/docs/raw-support/) |
| Rate, compare, copy RAW files, or export JPGs | [Culling Photos](/docs/culling/) |
| Understand sharpness rankings | [Sharpness Scoring](/docs/sharpness/) |
| Check detected detail and camera autofocus locations | [Focus Mask](/docs/focuspeaking/) and [Focus Points](/docs/focuspoints/) |
| Review bursts or search with a description | [Similarity, Bursts, and Search](/docs/similarity/) |
| Analyze bursts and assess photos from Codex | [Model Context Protocol (MCP)](/docs/mcp/) |
| Set up local AI and review selected photos | [AI Analysis](/docs/ai/) |
| Adjust preferences or manage previews and memory | [Settings](/docs/settings/), [Cache](/docs/cache/), and [Memory Pressure](/docs/memorypressure/) |
| Understand folder permissions and local storage | [Security & Privacy](/docs/security/) |
| See what is tested, and what the tests don’t show | [How RawCull Is Tested](/docs/how-rawcull-is-tested/) |

## If Something Is Missing

- **No focus marker:** check [Focus Points](/docs/focuspoints/). Not every file contains a supported autofocus location.
- **No developed RAW preview:** use the embedded JPG preview. RAW development depends on whether your version of macOS can read the camera’s RAW data.
- **Similarity or search unavailable:** check the CLIP model in [AI settings](/docs/settings/), then index the catalog as described in [Similarity, Bursts, and Search](/docs/similarity/).
- **Slow browsing or memory warnings:** check [Cache](/docs/cache/) and [Memory Pressure](/docs/memorypressure/).

For a bug report, include the app version, macOS version, camera model, file format, and steps that reproduce the problem. Contact details are on the [About](/about/) page.

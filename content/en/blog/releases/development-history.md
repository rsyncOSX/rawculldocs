+++
author = "Thomas Evensen"
title = "How RawCull Was Developed"
linkTitle = "How RawCull Was Developed"
description = "RawCull from the first files in January 2026 to version 3.5.6, with figures from its source code history."
date = "2027-01-02"
lastmod = "2027-01-02"
tags = ["development", "history"]
categories = ["development"]
+++

I started RawCull in January 2026, and it grew out of my own photography. It came to the App Store on 5 March 2026 and has been updated regularly since then. This page sums up the first year.

## RawCull in Numbers

The figures are from the public [source code](https://github.com/rsyncOSX/RawCull), from the first commit on 19 February 2026 to version 3.5.6 (build 500) on 31 December 2026.

| | |
|---|---|
| Commits (saved changes to the code) | 2,639 |
| Days with at least one commit | 260 of 316 |
| Versions tagged | 54 |
| Automated tests in the app | 988, up from 53 in the first commit |
| Lines of Swift code | About 63,000, plus 29,000 lines of tests |
| Developers | One |

The code that reads RAW files, measures sharpness, runs the AI models and handles XMP sidecars is in separate packages. They have their own tests, more than 450 in all, which are not counted in the table.

## Milestones

| 2026 | What happened |
|---|---|
| **January** | The first files are written |
| **March** | First version on the App Store. Work on sharpness scoring begins |
| **April** | Similar photos are grouped into bursts, and Nikon NEF files are supported |
| **August** | [Version 3.0.0]({{< relref "version-3.0.0.md" >}}), the last one for macOS 26 |
| **September** | [Version 3.2.1]({{< relref "version-3.2.1.md" >}}) adds search by meaning and SAM 3, and [3.2.4]({{< relref "version-3.2.4.md" >}}) adds descriptions from Qwen. All of it runs on your Mac |
| **November** | [Version 3.4.9]({{< relref "version-3.4.9.md" >}}) adds an AI assessment of every burst and an MCP server |
| **December** | [Version 3.5.2]({{< relref "version-3.5.2.md" >}}) adds XMP sidecars, [3.5.4]({{< relref "version-3.5.4.md" >}}) adds eye and soft-frame checks, and [3.5.6]({{< relref "version-3.5.6.md" >}}) is submitted to the App Store |

## How Quality Is Looked After

Many commits show that RawCull is actively developed, but not that it works well. These say more about that:

- **Automated tests.** They cover things like reading RAW files, sharpness, saved ratings and copying.
- **Tests on real photos.** The main functions are also tested on a set of 514 RAW photos, with the same AI models as the app uses. [How RawCull Is Tested](/docs/how-rawcull-is-tested/) has the results, including what RawCull gets wrong.
- **Open source.** Anyone can read the code, the tests and the full history on GitHub.
- **Written release notes.** The [release history](/blog/releases/) says what changed, including the faults that were fixed.

RawCull is made by one person, and feedback from users helps to shape it. You can read more about me, and how to get in touch, on the [About](/about/) page.

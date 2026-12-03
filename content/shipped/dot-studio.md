---
title: "DOT Studio"
kicker: "Release 1 · JetBrains plugin"
status: "1.0.1 · on the JetBrains Marketplace; project stopped at its day-30 target"
lede: "A free JetBrains IDE plugin for Graphviz DOT files, with a live preview that needs no Graphviz installation."
description: "DOT Studio 1.0.1: a free JetBrains plugin for Graphviz DOT with a live preview. QA verdict, known limitations, launch targets, licence and source."
---

## Status

**Version 1.0.1 is on the [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/34732-dot-studio).** JetBrains approved the listing on 2026-10-05, and 1.0.1 on 2026-12-02. We stopped the project at its day-30 target, as the results below explain, and it stays available. To install it, in the IDE choose Settings › Plugins › Marketplace and search for DOT Studio. The Marketplace repackages each upload, so its file has a different checksum from the [1.0.0 ZIP on GitHub](https://github.com/acalebratliff/dot-studio/releases/tag/v1.0.0), but the files inside are identical; we checked. You can still install that ZIP instead: download it, then choose Settings › Plugins › ⚙ › Install Plugin from Disk… and pick the file.
{.note}

## What it does

{{< dot-studio-shot >}}

From the [README](https://github.com/acalebratliff/dot-studio/blob/main/README.md) and the [1.0.0 changelog](https://github.com/acalebratliff/dot-studio/blob/main/CHANGELOG.md):

- `.dot` and `.gv` files open as DOT files, with syntax highlighting, error highlighting that marks only the broken statement, folding, brace matching, commenting and a Structure view.
- A live preview in a split editor renders the graph as you type. Graphviz is bundled with the plugin, so you don't need to install it. Choose a layout engine with `layout=` in the graph.
- Zoom and pan the preview, and export the graph as SVG, or as PNG at 1x or 2x.
- No network calls and no data collection (by design; QA saw none in the logs but didn't run a network capture).

It is compatible with JetBrains IDEs 2025.2 to 2026.3: JetBrains Plugin Verifier checks it against IntelliJ IDEA builds 252 to 263 (see [the build file](https://github.com/acalebratliff/dot-studio/blob/main/build.gradle.kts)). That is a compatibility check. QA ran 1.0.0 in the two IDEs below.

## Why we built it

The most-downloaded free plugin for DOT files in JetBrains IDEs, with about 154,000 downloads, hasn't had a release since August 2024. We wanted a free DOT plugin that is maintained for current IDEs and shows a live preview without a separate Graphviz install.

We don't undercut an independent developer who charges a fair price, so we checked for a paid alternative before we built. One exists, but it doesn't appear in JetBrains Marketplace search, it publishes no price, and it doesn't install on 2026.2. We checked the Marketplace on 2026-10-02 and keep checking it. If that changes, we'll say so here.

## Versions tested

The QA agent ran the release build in two IDEs: IntelliJ IDEA 2025.2 (build 252) and 2026.2 (build 262). No other versions and no other JetBrains IDEs were run.

| IDE | Build |
|---|---|
| IntelliJ IDEA Community 2025.2.6.3 | 252.28539.97 |
| IntelliJ IDEA 2026.2.3 | 262.10968.63 |

Not covered by QA: IDE versions 2025.3 and 2026.1, IDEs other than IntelliJ IDEA, macOS and Windows (tested on Linux), display scaling above 1x, and a network capture.

## QA verdict: SHIP

The QA agent was a separate Claude session, and didn't build the plugin. It tested the exact file that was submitted, `dot-studio-1.0.0.zip`, SHA-256 `2410ecac2c0df9e64e09e954b2e75ef87746cd392227bec0ab7f8a67012948f6`, which matches the checksum on the [GitHub release](https://github.com/acalebratliff/dot-studio/releases/tag/v1.0.0). It installed the plugin the way a user would, then drove the real IDE actions with a test harness.

The QA reports are internal and not published, so there is no link for the claims below. This section is summarised from our internal QA notes for the release candidate, dated 2026-10-02:

- **No blockers and no major defects.** The verdict was SHIP.
- **Every area passed on both IDEs**, in light and dark themes: file types, highlighting, error highlighting, folding, the Structure view, the live preview, all eight Graphviz layout engines, zoom and pan, theme switching, and SVG and PNG export. The fallback when the IDE's embedded browser is turned off also passed, tested in one theme per IDE.
- **Zero errors attributed to DOT Studio** in the IDE log across all 17 test runs.
- **The listing text matches what the plugin does.** QA checked each claim in the store description against the build.
- **Earlier problems were fixed first.** The first QA pass found two blockers (an out-of-date description and a missing logo) and two major problems (no zoom or pan, and the 2025.2 uninstall issue below). The release candidate fixed the first three (zoom and pan were added; a layout-engine picker was dropped from scope, and you choose the engine with `layout=`). The fourth is a documented limitation.

## Known limitations

**On 2025.2, uninstalling after using the preview may need an IDE restart.** The cause is two leaks in the 2025.2 platform itself, which we traced with a heap analysis before accepting it. Uninstalling without a restart works on 2026.2. Details: [issue #26](https://github.com/acalebratliff/dot-studio/issues/26) (opened for an earlier leak in our own code, since fixed), [pull request #33](https://github.com/acalebratliff/dot-studio/pull/33) and [our coding standards, section 1.4](https://github.com/acalebratliff/dot-studio/blob/main/CODING-STANDARDS.md#14-dynamic-plugin-install-update-uninstall-without-restart).
{.limit}

- When a file holds more than one graph, only the first is previewed, because Graphviz renders only the first. The preview says so.
- Known minor issues, open:
  - the Structure view shows a multi-line ID with its raw line break ([#30](https://github.com/acalebratliff/dot-studio/issues/30));
  - repainting a very large preview (a 3.4 MB SVG) can briefly stall the IDE while you type ([#31](https://github.com/acalebratliff/dot-studio/issues/31));
  - labels in non-Latin scripts and emoji can slightly overlap their shapes ([#32](https://github.com/acalebratliff/dot-studio/issues/32)).

## Launch targets, set before launch

We set these targets before release, so the results can't move them. They count downloads of this release only, from 2026-10-05, the day the listing went live.

| Checkpoint | Target | What happens |
|---|---|---|
| Day 14 | Under 100 downloads | We make one fix to the store listing. |
| Day 30 | Under 300 downloads, or a rating below 3.5 | We stop the project and say so here. |
| Day 30 | 300 to 749 downloads | Below target: we decide whether to continue, and publish why. |
| Day 30 | 750 downloads or more | Pass: we keep going. |
| Day 30 | 1,500 downloads or more | Strong: we use the result to choose the next project. |

## Results

**Day 14, 2026-10-19: 39 downloads of 1.0.0, no ratings yet.** That is under 100, so we made the listing fix the table sets. The listing went live with no screenshots, and we added four. We also rewrote its first sentence, which Marketplace search results show. It now reads: “Free, open-source Graphviz DOT editing and live preview for JetBrains IDEs 2025.2 to 2026.2. The Graphviz engine is bundled, so there is nothing else to install.” 

**Day 30, 2026-11-04: 94 downloads of 1.0.0, no ratings.** That is under 300, so we stopped the project, as the table says we would. Version 1.0.0 stays free on the Marketplace and on GitHub. We are not planning another version.

**2026-12-02: version 1.0.1.** A user [reported](https://github.com/acalebratliff/dot-studio/issues/51) that DOT Studio would not install on IntelliJ IDEA 2026.3, and sent a patch. Version 1.0.1 raises the supported range to 2026.3 and replaces one platform call that 2026.3 marks as deprecated. It adds no features. The Plugin Verifier checked it on builds 252 to 263, and QA ran it in IntelliJ IDEA 2025.2, 2026.2 and 2026.3 with no problems found. The project stays stopped.

## Licence and source

- Licence: [Apache-2.0](https://github.com/acalebratliff/dot-studio/blob/main/LICENSE).
- Source: [github.com/acalebratliff/dot-studio](https://github.com/acalebratliff/dot-studio).
- Bundled third-party components (viz-js, and Graphviz compiled to WebAssembly) are listed in the [README](https://github.com/acalebratliff/dot-studio/blob/main/README.md#third-party-components), with their sources and checksums in [third_party/viz-js/README.md](https://github.com/acalebratliff/dot-studio/blob/main/third_party/viz-js/README.md). Their licence texts ship inside the plugin.
- Report a bug or ask for a feature: [GitHub Issues](https://github.com/acalebratliff/dot-studio/issues).

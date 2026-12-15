<h1 align="center">U He Beatzille - Pattern Sequencer and Sample Layering Tool for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-3178c6?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>U He Beatzille - beat maker software, pattern sequencer, sample layering, Windows beat production</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="U He Beatzille on Windows, reference page banner" width="100%"></p>

<h2 align="center">PowerShell Setup Button</h2>

<p align="center">
  <a href="https://sameertech94.github.io/u-he-beatzille/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added a step probability lane to the pattern editor, editable per step with right-click drag.
* Fixed sample preview cutting out when switching layers during playback in the Layer Stack panel.
* Improved pattern switching latency by preloading the next bank's samples in the background.
* Removed the legacy MIDI clock sync option from Preferences, replaced by the new clock source dropdown.
* Updated the bundled audio engine to v2.4.1, fixing crackles on 96 kHz project exports.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3 | 2026-02-18 | Step probability lane, background sample preload, MIDI clock dropdown |
| 2026.2 | 2026-01-09 | Layer mute groups, WAV export fix, faster project save |
| 2026.1 | 2025-12-02 | New pattern bank format, drag-to-reorder layers, UI density option |
| 2025.4 | 2025-10-21 | Sample trim handles, undo history doubled, crash fix on close |
| 2025.3 | 2025-09-08 | Swap kit dialog, keyboard shortcut editor, mono layer mode |

## Core features

* Pattern sequencing on a 16-step grid with per-step velocity and pitch offset.
* Sample layering with up to eight stacked layers per pad and per-layer gain, pan, and pitch.
* Drag and drop WAV, AIFF, and FLAC samples directly onto pads from File Explorer.
* Pattern banks that hold up to 32 patterns and switch without stopping playback.
* Export of loops and full arrangements to WAV at 44.1, 48, and 96 kHz.
* Undo and redo history covering pattern edits, layer edits, and sample swaps.
* Keyboard mapping editor for triggering pads from any connected MIDI controller or computer keyboard.

## Migration from previous versions

Version 2026.1 changed the on-disk pattern bank format: banks saved by 2025.x are stored as single `.ubank` files, while 2026.x uses a folder with a `.ubank.json` index and a `samples` subfolder. Old `.ubank` files open read-only and are converted on first save. The old `U He Beatzille\Settings.ini` location under `Documents` is no longer read; settings now live in `%APPDATA%\U He Beatzille\settings.json`. The legacy MIDI clock sync option and the `--nodpi` command line switch were removed.

To upgrade, install 2026.3 over your existing install, then run `Settings > Import Legacy Settings` and point it at `Documents\U He Beatzille\Settings.ini` to carry over pad mappings and output device choices. Before converting, copy your 2025.x pattern bank folder to another drive, since conversion writes new files next to the originals and old builds cannot reopen a converted bank folder.

## FAQ

### Can I open a pattern bank made in 2024 builds?

Yes, but only read-only. Select `File > Open Legacy Bank` and the old `.ubank` file loads for playback; the first save converts it into the 2026.x folder format. Keep a copy of the original file until you have confirmed the converted bank plays as expected.

### Why does a layer keep its old pitch after I swap the sample?

Layer pitch, gain, and pan are stored on the layer slot, not the sample. Swap the sample first, then reset pitch with `Layer > Reset Parameters`, or hold Alt while dropping the new sample onto the slot to clear slot parameters during the swap.

### Where are exported loops written by default?

Exports go to `Music\U He Beatzille\Exports` unless you change the path under `Preferences > Export`. Each export is named after the bank and pattern, for example `Kit04_Pattern07_96k.wav`, and existing files are never overwritten silently.

### Does the step probability lane affect exported audio?

Yes. Probability is resolved per playback pass, so an export may differ from the previous one in which steps fire. Run an export lock over a range of passes in the export dialog, or set all steps to 100 percent to get a deterministic render.
​
## Notes

U He Beatzille is a Windows desktop application. Windows is a trademark of Microsoft Corporation. VST and ASIO are trademarks of their respective owners and are referenced only to describe compatibility. Version numbers and release dates in the table above reflect published builds.

<!-- m:4b8e9e93dc -->


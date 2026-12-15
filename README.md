<h1 align="center">Filmora Scrn - Screen and Webcam Recording Software on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0969da?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>Filmora Scrn - screen recorder, webcam overlay, region capture, annotation tools</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Filmora Scrn on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Setup and Launch</h2>

<p align="center">
  <a href="https://phong-arslan55.github.io/filmora-scrn/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a 120 fps capture mode for region recordings on GPUs with hardware H.264 encoding.
* Fixed black frames that appeared in webcam overlays when the camera was reconnected mid-recording.
* Improved annotation tool latency so pen strokes and arrows render within one frame of cursor input.
* Removed the legacy WMV export preset and moved existing projects to the MP4 H.264 preset on open.
* Updated the bundled FFmpeg runtime to 7.1 and reduced editor launch time by roughly one second.

## Recent releases

| Version | Date | Highlights |
|---------|------|------------|
| 2026.2 | 2026-02-10 | 120 fps region capture, webcam reconnect fix, faster annotation |
| 2026.1 | 2026-01-14 | Multi-monitor region presets, hotkey remapping, MP4 default export |
| 2025.4.2 | 2025-11-19 | Cursor highlight smoothing, audio sync correction for 60 fps |
| 2025.4.1 | 2025-10-28 | Fixed overlay flicker on high DPI displays, installer cleanup |
| 2025.4 | 2025-10-07 | Webcam shape masks, annotation color palette, project autosave |

## Core features

* Record the full desktop, a selected window, or a custom region at up to 120 fps.
* Composite a live webcam feed as a picture-in-picture overlay with adjustable size and corner placement.
* Draw pen strokes, arrows, rectangles, and text labels over the capture in real time.
* Capture system audio and microphone input as separate tracks for later balancing.
* Trim, cut, and reorder clips in the built-in editor before exporting to MP4, MOV, or GIF.
* Apply cursor highlight effects and click ripples for tutorial and demo recordings.
* Save and reuse recording presets for resolution, frame rate, region bounds, and overlay position.

## Migration from previous versions

Version 2026.2 drops the WMV export preset, so projects that referenced WMV now open with the MP4 H.264 preset selected instead. Recording presets and hotkey bindings moved from the per-user AppData folder into `Documents\Filmora Scrn\Presets` on Windows, which means presets from 2025.x will not appear automatically after the update. Annotation templates created in 2025.3 or earlier are read-only in the new editor and need to be re-saved before editing.

Before upgrading, copy the old `%APPDATA%\Filmora Scrn\presets` folder to a backup location. After installing 2026.2, open Preferences, choose Presets, and use Import Presets to point at that backup folder; the importer converts WMV-based presets to MP4 and warns about any that cannot be mapped. Hotkey mappings can be restored the same way from the Shortcuts tab.

## FAQ

### Does 2026.2 still record at 30 fps and 60 fps if I do not need 120 fps?
​
Yes. The frame rate selector keeps 30, 60, and 120 fps options, and existing presets that specify 30 or 60 fps continue to record at those rates without changes.

### Can I record a webcam overlay without capturing the screen at the same time?

The webcam-only mode records just the camera feed and microphone track. It is available from the New Recording menu as a separate source type and exports to the same MP4 format.

### Where are my recorded files stored after the AppData change?

Recordings still default to `Videos\Filmora Scrn`, and the output path is editable per preset. Only presets and hotkey files moved to Documents, not the captured media.

### Do projects saved in 2025.x open in 2026.2?

They open, but any clip referencing a WMV export preset is flagged in the export dialog and must be switched to MP4 or MOV before rendering.

## Notes

Filmora Scrn is a product of Wondershare Technology. Windows is a trademark of Microsoft Corporation. Feature availability and export formats may differ between license editions and regional builds.

<!-- m:9abe3e97b9 -->

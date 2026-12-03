<h1 align="center">Edius 11 - Nonlinear Video Editing Suite for Windows 10/11</h1>

<p align="center"><i>Edius 11 is a nonlinear video editing application from Grass Valley, built for multicam projects, 10-bit HDR footage, and fast turnaround work. It is used mostly by broadcast editors, event videographers, and small production teams who need to cut and deliver without leaving the timeline.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2b8a3e?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Edius 11 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://synclong19.github.io/edius-11/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Edius 11

Edius 11 is a nonlinear video editing program from Grass Valley that lets you cut, layer, and finish video projects on a Windows machine, with a timeline that supports mixed resolutions and frame rates without converting everything first. What sets it apart from general-purpose editors is its focus on multicam editing and real-time performance: filters, color correction, and audio sync stay responsive during playback instead of forcing renders at every step.

The program was built for people who work with camera footage from more than one source, often in formats like Sony XAVC, Panasonic P2, Canon XF, and ProRes, and who need those clips to play together on one timeline. It fits alongside a capture tool or card reader for ingesting media, an audio tool for cleanup if needed, and an encoder or disc authoring tool for delivery, with Edius handling the edit and export in between.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (version 20H2 or later) | Windows 11 64-bit (current release) |
| CPU | Intel Core i5 or AMD Ryzen 5, 4 cores | Intel Core i7/i9 or AMD Ryzen 7/9, 8 cores or more |
| RAM | 16 GB | 32 GB or more |
| GPU | DirectX 12 compatible, 4 GB VRAM | DirectX 12 compatible, 8 GB VRAM or more |
| Storage | 20 GB free for install, SSD preferred | Dedicated NVMe SSD for media and cache |
| Camcorder formats | XAVC, P2, XF, and ProRes import support | Native 10-bit HDR timeline with HDR preview |

## What It Does

* Edits video on a timeline with multiple tracks for video, audio, titles, and effects.
* Synchronizes audio from separate recorders to camera clips by matching waveforms.
* Switches between multiple camera angles in real time using a multicam grid.
* Applies color correction, filters, and speed changes during playback without rendering first.
* Imports and edits 10-bit HDR footage and previews HDR on a compatible display.
* Exports finished projects to common codecs, including H.264, H.265, and broadcast formats.
* Manages media with bins, markers, and proxy generation for slower source files.

## Why It's Useful

If you shoot an event with three cameras and a separate audio recorder, the hardest part is lining everything up before you can start cutting. Edius syncs the audio from each source automatically and puts all angles in a grid, so you can pick shots live instead of hunting through clips on the timeline. That takes a multi-hour wedding or conference job and turns it into a single pass.

Broadcast and corporate work often arrives in formats that are annoying to open elsewhere, like P2 cards or XAVC files with specific folder structures. Edius reads those natively, so you can drop the card contents in and start editing without a converter step that eats time and disk space. Mixed frame rates from different cameras also stay on one timeline, which avoids the usual conversion dance before you can even compare shots.

The other practical benefit is that the program does not make you wait. Color and effects previews run in real time on a reasonably modern GPU, so assessing a grade or checking a filter is quick. For anyone on a deadline, that difference between previewing and rendering first adds up over a full project.

## Getting Started

1. Run the installer from your Grass Valley account download, accept the license, and restart Windows when prompted.
2. Launch Edius 11 and create a new project from the startup screen, naming it and choosing a frame rate and resolution that match your main camera.
3. Open the project settings and point the media and render folders to a fast SSD rather than the system drive.
4. Import clips with File > Add File or drag them from Explorer into a bin, then drag them to the timeline.
5. Scrub the timeline and press play to confirm audio and video preview correctly, then save the project with Ctrl+S.

## Common Tasks

**Sync a two-camera interview.** Drop both camera clips and the separate audio track onto the timeline, select all three, and use the audio sync command to align them by waveform. Edius shifts the clips so the audio matches, and you can fine-tune from there.

**Edit a multicam concert recording.** Create a multicam clip from the selected angles, open the multicam viewer, and click between cameras while the timeline plays. Each click becomes a cut, which you can adjust afterward.

**Apply a LUT to HDR footage.** Select the clip in the timeline, open the effects panel, and drag the LUT filter onto it. Pick the cube file in the filter settings and check the preview on an HDR-capable monitor.

**Export a broadcast master.** Open File > Export, choose the codec your station or client requires, set the bitrate and audio channels, and confirm the destination folder. The export queue writes the file while you keep editing.

## FAQ

### Does Edius 11 support editing 10-bit HDR footage natively?
Yes. Edius 11 handles 10-bit HDR clips on the timeline and can preview HDR on a compatible display, with export options for HDR deliverables alongside standard SDR output.

### Can Edius 11 open P2, XAVC, or XF card structures directly?
It reads those camcorder formats natively, so you can point it at the card's folder structure and edit without a separate conversion step. Proxy generation is available if the source files are heavy.

### What is the difference between Edius 11 and earlier versions for multicam work?
Edius 11 keeps the multicam grid and sync tools from earlier releases but improves real-time playback and HDR handling. The core multicam workflow of syncing angles and cutting live remains the same.

### Does Edius 11 require a separate license for each machine?
A single license is tied to one workstation, and activation is handled through your Grass Valley account. Moving to a new machine requires deactivating the old one first.

## Notes

Edius is a trademark of Grass Valley USA, LLC. Windows is a trademark of Microsoft Corporation. Product names and formats mentioned here belong to their respective owners.
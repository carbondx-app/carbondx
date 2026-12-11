# carbondx

A fast, GPU-accelerated DICOM viewer for teaching and research, for Windows, Linux and macOS.

> **Not for diagnostic use.** carbondx is not a medical device. Do not use it for diagnosis, treatment decisions or any other clinical decision about a patient.

Website: [carbondx.app](https://carbondx.app/)

## Download

Builds are on the [Releases](https://github.com/carbondx-app/carbondx/releases) page. This repository holds the builds and release notes only, not the source code.

| System | File |
|---|---|
| Windows 10 or 11, 64-bit | `carbondx-windows-x86_64.zip` |
| Linux, 64-bit (glibc 2.35 or newer, for example Ubuntu 22.04) | `carbondx-linux-x86_64.tar.gz` |
| macOS, Apple silicon | `carbondx-macos-arm64.tar.gz` |

These are early test builds. The Windows build is the one in daily use; the Linux and macOS builds have not been tested yet.

**Each build stops working 30 days after it was made.** carbondx shows a notice in the last 2 days. Download a newer build to go on.

## Install

There is no installer: unpack the file and start `carbondx`. The builds are not signed yet, so your system may warn you the first time.

- **Windows:** if SmartScreen appears, choose *More info*, then *Run anyway*. On some Windows 11 computers Smart App Control blocks carbondx instead ("could not verify its publisher"). It has no exception for a single program, so carbondx will not start there until there is a signed build.
- **Linux:** run `./carbondx` in the unpacked folder. It needs a graphics driver with Vulkan support.
- **macOS:** run `xattr -d com.apple.quarantine carbondx` in the unpacked folder once, then `./carbondx`.

Only do this for files from this page. To check a download, compare its SHA-256 value with `SHA256SUMS.txt` in the same release.

## What it does

- Opens DICOM files, folders and ZIP archives.
- MPR (axial, coronal and sagittal) with a crosshair, plane rotation and thick slabs (average, maximum and minimum intensity).
- Grid layouts with synchronised scrolling and reference lines.
- Length and ellipse measurements, named annotations and bookmarks.
- Teaching mode, which hides patient details in the viewer.
- Key and mouse bindings you can change.

## Feature requests and suggestions

Feature requests, suggestions and bug reports are welcome at [feedback.carbondx.app](https://feedback.carbondx.app/). You can also vote there for the ideas you would use most.

## Privacy

carbondx sends no data anywhere and has no telemetry. Images stay on your computer. Links in the Help menu open in your browser.

**Leave patient information out of feedback and screenshots.** They are public.

## Licence

Free for research and teaching, no warranty, no redistribution: please send others to this page instead of passing files on. The full terms are in `LICENSE.txt` in each download.

carbondx contains open-source components. Their licences are in `THIRD-PARTY.txt` in each download. This software is based in part on the work of the Independent JPEG Group.

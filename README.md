<p align="center">
  <a href="https://carbondx.app/"><img src="assets/splash.jpg" alt="carbondx: built for speed and clarity" width="820"></a>
</p>

<p align="center">
  A fast, GPU-accelerated DICOM viewer for teaching and research, for Windows, Linux and macOS.
</p>

<p align="center">
  <a href="https://github.com/carbondx-app/carbondx/releases"><b>Download</b></a> ·
  <a href="https://carbondx.app/">Website and live demo</a> ·
  <a href="https://feedback.carbondx.app/">Feedback and ideas</a>
</p>

> [!WARNING]
> **Not for diagnostic use.** carbondx is not a medical device. Do not use it for diagnosis, treatment decisions or any other clinical decision about a patient.

<p align="center">
  <a href="assets/vr.webp"><img src="assets/vr.webp" alt="CT angiography of the head: axial, coronal and sagittal planes above a 3D volume rendering of a large aneurysm, cut with a sphere around the crosshair" width="820"></a>
  <br>
  3D volume rendering beside the three planes, cut with a sphere around the crosshair (coming in the next build)
  <br>
  <sub>Image data: Blagosklonova E. et al., Data 2026, 11(4), 74, <a href="https://doi.org/10.3390/data11040074">doi:10.3390/data11040074</a>; dataset <a href="https://doi.org/10.5281/zenodo.15697196">doi:10.5281/zenodo.15697196</a>, <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>. Rendered in carbondx.</sub>
</p>

<table>
  <tr>
    <td width="50%"><a href="assets/mpr.webp"><img src="assets/mpr.webp" alt="MPR of a head CT angiography with a 25 mm MIP slab"></a></td>
    <td width="50%"><a href="assets/spine-labels.webp"><img src="assets/spine-labels.webp" alt="CT of the neck in three planes with spine labels C2 to C6, and the label C4/5 on the axial image"></a></td>
  </tr>
  <tr>
    <td>MPR with plane rotation and a 25 mm MIP slab</td>
    <td>Spine labels in every plane, with the disc level on axial images (coming in the next build)<br><sub>Image data: Blagosklonova E. et al., Data 2026, 11(4), 74, <a href="https://doi.org/10.3390/data11040074">doi:10.3390/data11040074</a>; dataset <a href="https://doi.org/10.5281/zenodo.15697196">doi:10.5281/zenodo.15697196</a>, <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>. Rendered in carbondx.</sub></td>
  </tr>
</table>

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

There is no installer: unpack the file and start carbondx. The builds are not signed yet, so your system may warn you the first time.

- **Windows:** if SmartScreen appears, choose *More info*, then *Run anyway*. On some Windows 11 computers Smart App Control blocks carbondx instead ("could not verify its publisher"). It has no exception for a single program, so carbondx will not start there until there is a signed build.
- **Linux:** run `./carbondx` in the unpacked folder. It needs a graphics driver with Vulkan support. For the taskbar icon and an entry in the applications menu, run `./add-to-menu.sh` once; `./add-to-menu.sh --remove` takes the entry away.
- **macOS:** move `carbondx.app` to Applications and open it. macOS blocks it the first time. Choose *Done*, not *Move to Trash*, then open *System Settings > Privacy & Security*, scroll to *Security* and choose *Open Anyway*. The button is there for about an hour after the try.

Only do this for files from this page. To check a download, compare its SHA-256 value with `SHA256SUMS.txt` in the same release.

## What it does

- Opens DICOM files, folders and ZIP archives, including large series with bounded memory.
- MPR (axial, coronal and sagittal) with a crosshair, plane rotation and thick slabs (average, maximum and minimum intensity), including tilted and unevenly spaced scans.
- 3D volume rendering and 3D MIP next to the planes, with presets, lighting, clipping and freehand sculpting (*next build*).
- Grid layouts up to 8 × 4 (`Ctrl+click` to add series) with synchronised scrolling and reference lines; several viewing stages per session.
- Hanging protocols: layouts that open a study the way you set them up, with a visual editor and reusable Series Types.
- Local Library: import or link studies, search and tag them, group them in collections, and export anonymized copies.
- Window presets, custom window and box windowing (`Alt` + middle drag).
- Editable measurements with undo/redo: length, angle, Cobb angle (up to 180°, across parallel slices), ellipse, rectangle and freehand regions, pixel value probe, named annotations and bookmarks saved per study.
- Spine labels that show in every series of the study with the same frame of reference (*next build*).
- Teaching mode, which hides patient details in the viewer.
- Portable mode (`carbondx.portable` beside the program) and key/mouse bindings you can change.

## Feature requests and suggestions

Feature requests, suggestions and bug reports are welcome at [feedback.carbondx.app](https://feedback.carbondx.app/). You can also vote there for the ideas you would use most.

## Privacy

carbondx sends no data anywhere and has no telemetry. Images stay on your computer. Links in the Help menu open in your browser.

**Leave patient information out of feedback and screenshots.** They are public.

## Licence

Free for research and teaching, no warranty, no redistribution: please send others to this page instead of passing files on. The full terms are in `LICENSE.txt` in each download.

carbondx contains open-source components. Their licences are in `THIRD-PARTY.txt` in each download. This software is based in part on the work of the Independent JPEG Group.

Screenshot images:

- 3D view and spine labels: case 105 of [Open dataset of annotated DICOM images of head CTA for intracranial aneurysm detection](https://doi.org/10.5281/zenodo.15697196), Blagosklonova E. et al., Zenodo, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), rendered in carbondx. Article: [Data 2026, 11(4), 74](https://doi.org/10.3390/data11040074).
- MPR: [Anonymized CT and CT Angiography Imaging Dataset](https://doi.org/10.17632/9wv3fkxstx.1), Xuming Wang, Mendeley Data, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), shown in carbondx.

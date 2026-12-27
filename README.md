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
  <a href="assets/vr.webp"><img src="assets/vr.webp" alt="CT angiography of the head: a 20 mm MIP slab with a named length measurement of an aneurysm on the left, three planes and a 3D volume rendering of the same aneurysm on the right, and a list of saved bookmarks" width="820"></a>
  <br>
  A 20 mm MIP slab beside three planes and a 3D volume rendering, with bookmarks of each view
</p>

<table>
  <tr>
    <td width="50%"><a href="assets/hanging-protocol.webp"><img src="assets/hanging-protocol.webp" alt="Eight series of one liver MR study in a grid of four by two, opened by a hanging protocol named Liver Review, with a named length measurement listed on the right"></a></td>
    <td width="50%"><a href="assets/spine-labels.webp"><img src="assets/spine-labels.webp" alt="CT of the neck in three planes with spine labels C2 to C6, the label C3/4 on the axial image and a line showing its level in the other planes"></a></td>
  </tr>
  <tr>
    <td>A hanging protocol that lays out the phases of a liver MR, with a named measurement</td>
    <td>Spine labels in every plane, with the disc level on axial images</td>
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
- 3D volume rendering and 3D MIP next to the planes, with presets, lighting, clipping and freehand sculpting.
- Grid layouts up to 8 × 4 (`Ctrl+click` to add series) with synchronised scrolling and reference lines; several viewing stages per session.
- Hanging protocols: layouts that open a study the way you set them up, with a visual editor, reusable Series Types and separate matching rules per scanner or hospital.
- Registration: lines up two or more studies of the same patient, so that they scroll through the same anatomy. Heads are matched automatically (CT with CT, CT with MR), other regions round the place you point at, or by points you set. A doubtful match is marked and never linked without asking.
- Image fusion: one series in colour over another, for example PET on CT or DWI on T2, in single stacks and in MPR.
- Time-intensity curves: the signal of a region through the phases of a dynamic series, as a chart and a table, saved as CSV, PNG or DICOM.
- The b values or phases of one series listed separately, and split into their own viewports with one command.
- Local Library: import or link studies, search and tag them, group them in collections, and export anonymized copies. Watch folders bring new studies in by themselves.
- PACS: search, download, receive and send studies over DICOMweb and the classic DICOM protocol. Tested with Orthanc and dcm4chee only, not yet with a commercial PACS.
- Window presets, custom window and box windowing (`Alt` + middle drag).
- Editable measurements with undo/redo: length, angle, Cobb angle (up to 180°, across parallel slices), ellipse, rectangle and freehand regions, pixel value probe, arrows and text notes. Annotations can be named, and are saved per study.
- Spine labels from C1 to S1 that show in every series of the study with the same frame of reference.
- Bookmarks that save a whole layout with its MPR and 3D views.
- Export of a view, a region or the whole layout as PNG or JPEG, and of a series as an animated GIF or numbered PNG files. Patient details stay out unless you tick them.
- Cine playback and a loupe.
- **Hide CT Table** in slabs and 3D views.
- Teaching mode, which hides patient details in the viewer, and a hide-area tool that covers text burnt into the images.
- Portable mode (`carbondx.portable` beside the program) and key/mouse bindings you can change.

### In development

No dates yet. [Vote](https://feedback.carbondx.app/) for what you need first.

- **Key images,** overlays stored in DICOM files, structured reports and PDF documents.
- **Several monitors,** and settings that move with you to another computer.
- **Ready-made key and mouse bindings** for people who come from another viewer.

## Feature requests and suggestions

Feature requests, suggestions and bug reports are welcome at [feedback.carbondx.app](https://feedback.carbondx.app/). You can also vote there for the ideas you would use most.

## Privacy

carbondx has no telemetry, and images stay on your computer unless you send them. It uses the network only for what you set up or ask for:

- **PACS:** searches go to the PACS you have added and selected. A study is sent only after you press **Send**. The listener that receives studies is off unless you turn it on or a download needs it.
- **`carbondx://` links** are off until you turn them on, and carbondx asks before it downloads a file from the web.
- **Load Demo Study** downloads a public example study from GitHub, only when you ask for it.
- Links in the Help menu open in your browser.

Studies downloaded from a PACS stay in a cache on your computer, with the patient data they contain, until they are removed for space or you clear the cache.

**Leave patient information out of feedback and screenshots.** They are public.

## Licence

Free for research and teaching, no warranty, no redistribution: please send others to this page instead of passing files on. The full terms are in `LICENSE.txt` in each download.

carbondx contains open-source components. Their licences are in `THIRD-PARTY.txt` in each download. This software is based in part on the work of the Independent JPEG Group.

## Image credits

- 3D view, MIP slab and spine labels: case 105 of [Open dataset of annotated DICOM images of head CTA for intracranial aneurysm detection](https://doi.org/10.5281/zenodo.15697196), Blagosklonova E. et al., Zenodo, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), rendered in carbondx. Article: [Data 2026, 11(4), 74](https://doi.org/10.3390/data11040074).
- Liver MR: [The MATCH Screening Trial (EAY131)](https://doi.org/10.7937/c5ke-yx42), The ECOG-ACRIN Cancer Research Group, version 1, 2026, The Cancer Imaging Archive, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), shown in carbondx.

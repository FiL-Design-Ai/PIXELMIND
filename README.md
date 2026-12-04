<div align="center">
  <img src="media/pixelmind-cover.png" alt="PIXELMIND by FiL Design">
  <p><strong>English</strong> · <a href="README.ru.md">Русский</a></p>
  <img src="media/pixelmind.png" width="104" alt="PIXELMIND PM monogram">
  <p>Browse photos and videos, compare images, edit photos, and turn image references into prompts on Windows.</p>
  <p><strong><a href="#installation">Download for Windows x64</a></strong> · <a href="https://github.com/FiL-Design-Ai/PIXELMIND/releases/tag/v1.0.0">Release notes 1.0.0</a></p>
  <p><a href="#installation">Installation</a> · <a href="#features">Features</a> · <a href="#local-video">Local video</a> · <a href="#ai-studio">AI Studio</a></p>
</div>

![PIXELMIND gallery showing a landscape collection and format filters](media/gallery.png)

## Installation

1. Install the [Microsoft Visual C++ Redistributable x64](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) if it is missing.
2. Download [`SHA256SUMS.txt`](https://github.com/FiL-Design-Ai/PIXELMIND/releases/download/v1.0.0/SHA256SUMS.txt) and one EXE. Choose **portable** to run PIXELMIND directly or the **installer** to install it for your Windows account.
3. Check the EXE's SHA-256 against `SHA256SUMS.txt` before running it. Both EXEs are unsigned.

| Format | File |
| --- | --- |
| Portable | [`PIXELMIND-Portable-1.0.0.exe`](https://github.com/FiL-Design-Ai/PIXELMIND/releases/download/v1.0.0/PIXELMIND-Portable-1.0.0.exe) |
| Installer | [`PIXELMIND-Setup-1.0.0.exe`](https://github.com/FiL-Design-Ai/PIXELMIND/releases/download/v1.0.0/PIXELMIND-Setup-1.0.0.exe) |

<details>
<summary>Check SHA-256 in PowerShell</summary>

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\PIXELMIND-Setup-1.0.0.exe"
```

</details>

Both EXEs include the local engine. On first launch, you can skip AI provider setup and open a folder with `Ctrl+O`.

## Features

- **Gallery and Viewer.** Search by filename, browse folder history, filter formats, and organize images with collections and ratings. Press `Space` for Quick Look or `Enter` for the fullscreen Viewer.
- **Compare Studio.** Compare images with a slider, side-by-side view, blink, difference, or a 2×2 grid. Sync zoom and pan across images.
- **Metadata.** Press `Ctrl+I` to see EXIF data, colors, prompts, and generation settings where the image contains them.
- **Photo Editor.** Crop, adjust colors, retouch, annotate, and export. Batch Studio applies the same edits to a set of copies.

![Compare Studio using the slider to compare two landscapes](media/compare.png)

<details>
<summary>Photo Editor</summary>

![PIXELMIND Photo Editor showing an image and adjustment controls](media/editor.png)

</details>

## Local video

Open MP4, WebM, MOV, and M4V files in Quick Look or Viewer. You can play, pause, seek, and adjust the volume. H.264/AAC was tested in MP4, MOV, and M4V, and VP9/Opus in WebM. Other codecs depend on Electron's decoders. Video thumbnails show the file format.

![A local video in the PIXELMIND player](media/video.png)

## AI Studio

Press `Ctrl+M` to open AI Studio. To write a prompt from a photo, open **Vision Prompt**, choose a model that accepts images, and check the selected photo before generating.

### Avoiding cloud charges

- **On your computer.** Install Ollama or LM Studio, download a model and start the server on your computer. Choose **Local** in the model picker. A model running on your computer needs no cloud API key.
- **In the cloud.** Choose **Free only** and leave **Allow possible charges** unchecked. PIXELMIND recognizes `openrouter/free` and model IDs ending in `:free` on the official OpenRouter service. You need your own API key. Check the provider’s current terms and limits.
- **Google and other models marked “Price unknown”.** PIXELMIND cannot verify your billing plan. These models are hidden under **Free only**. Requests are blocked unless you explicitly allow possible charges.

### What leaves your computer

Browsing and editing files are local. With a cloud provider, **General chat** sends text only. Sending a message in **About image** mode or generating a **Vision Prompt** sends the selected image along with the request. To keep images on your computer, use a model running locally.

Chat and prompt generation were tested with a local Qwen 3.5 9B model through an LM Studio-compatible server. Cloud generation was not tested. Check the output against the image for invented details.

<details>
<summary>Image Chat example</summary>

![A local Qwen model explains how mountain layers and a boat create depth in the selected image](media/ai-studio.png)

</details>

## Updates and known limitations

- In the installed version, Settings checks for updates. PIXELMIND verifies the installer's SHA-256 and runs it when you choose to update. Update the portable version manually. The update flow was tested on a local server.
- Thumbnails may take a moment to load when you scroll quickly through a large folder.
- Preservation of embedded Display P3 and Adobe RGB-compatible A98C profiles was tested. On-screen color accuracy has yet to be verified with a calibrated display.

## Terms of use

No separate license for the PIXELMIND application has been published. The application source code is private.

The [third-party licenses](notices/README.md) apply to the listed components. Under section 6 of GNU LGPL 2.1, you may modify the Windows launch and installation wrappers for your own use and reverse engineer them to debug those modifications. See the [wrapper notices and rebuild instructions](notices/packaging/README.md). The release package includes [`THIRD-PARTY-NOTICES.zip`](https://github.com/FiL-Design-Ai/PIXELMIND/releases/download/v1.0.0/THIRD-PARTY-NOTICES.zip).

## Support

[Report a bug on GitHub](https://github.com/FiL-Design-Ai/PIXELMIND/issues). Include your Windows and PIXELMIND versions, whether you used portable or the installer, and steps to reproduce the problem. Remove API keys, personal file paths and private images before posting.

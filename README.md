<div align="center">
  <p><strong>English</strong> · <a href="README.ru.md">Русский</a></p>
  <img src="media/pixelmind.png" width="104" alt="PIXELMIND PM monogram">
  <h1>PIXELMIND</h1>
  <p>Browse photos and videos, compare images, edit photos, and turn image references into prompts on Windows.</p>
  <p><a href="https://github.com/FiL-Design-Ai/PIXELMIND/releases"><strong>Windows x64 releases</strong></a></p>
  <p><a href="#installation">Installation</a> · <a href="#features">Features</a> · <a href="#local-video">Local video</a> · <a href="#ai-studio">AI Studio</a></p>
</div>

![PIXELMIND gallery showing a landscape collection and format filters](media/gallery.png)

## Installation

1. Install the [Microsoft Visual C++ Redistributable x64](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) if it is missing.
2. Choose the **portable** EXE to run PIXELMIND directly or the **installer** to install it for your Windows account.
3. Check the EXE's SHA-256 against `SHA256SUMS.txt` before running it. Both EXEs are unsigned.

| Format | File |
| --- | --- |
| Portable | `PIXELMIND-Portable-1.0.0.exe` |
| Installer | `PIXELMIND-Setup-1.0.0.exe` |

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

Press `Ctrl+M` to open AI Studio for General Chat, Image Chat, and Vision Prompt. Connect local models through Ollama or LM Studio and install the model server and weights separately. Cloud models require your own API key. When a model's pricing is unknown, requests are blocked unless you explicitly allow possible charges.

Generation was tested with a local Qwen 3.5 9B model through an LM Studio-compatible server. Cloud access depends on your API key and provider plan.

General Chat sends text only. Image Chat shows the attached file. The gallery, viewer, and editor run locally.

<details>
<summary>Image Chat example</summary>

![A local Qwen model explains how mountain layers and a boat create depth in the selected image](media/ai-studio.png)

</details>

## Updates and known limitations

- In the installed version, Settings checks for updates. PIXELMIND verifies the installer's SHA-256 and runs it when you choose to update. Update the portable version manually. The update flow was tested on a local server.
- Thumbnails may take a moment to load when you scroll quickly through a large folder.
- Preservation of embedded Display P3 and Adobe RGB-compatible A98C profiles was tested. On-screen color accuracy has yet to be verified with a calibrated display.

[Third-party notices](notices/README.md) are included in `THIRD-PARTY-NOTICES.zip` on the [releases page](https://github.com/FiL-Design-Ai/PIXELMIND/releases).

## Author

<a href="https://github.com/FiL-Design-Ai"><img src="media/fil-design.png" width="136" height="136" alt="FiL Design"></a>

<p align="center"><a href="README.md">Русский</a> &nbsp; / &nbsp; <strong>English</strong></p>

<p align="center">
  <img src="docs/brand/MeshShelf-logo.png" width="116" alt="MeshShelf">
</p>
<h1 align="center">MeshShelf</h1>
<p align="center">
  <strong>Your 3D printing library</strong><br>
  Find a part across your drives, inspect it in 3D, and open it in your slicer.
</p>
<p align="center">
  <kbd> STL </kbd> &nbsp; <kbd> OBJ </kbd> &nbsp; <kbd> 3MF </kbd> &nbsp; · &nbsp; Windows 10 / 11 x64 &nbsp; · &nbsp; Free &amp; offline
</p>
<p align="center">
  <a href="https://github.com/Aramka77/MeshShelf/releases/download/v2.3.4/MeshShelf-WinUI-2.3.4-Setup-win-x64.exe"><strong>⬇ Download MeshShelf 2.3.4 for Windows (.exe)</strong></a><br>
  <a href="https://github.com/Aramka77/MeshShelf/releases/download/v2.3.4/MeshShelf-WinUI-2.3.4-InnoSetup-win-x64.exe">Smaller installer</a> &nbsp; · &nbsp;
  <a href="https://github.com/Aramka77/MeshShelf/releases/latest">Release notes &amp; SHA-256</a> &nbsp; · &nbsp; <a href="#support">♥ Support MeshShelf</a>
</p>

---

## One collection across multiple drives

You printed a spool holder a few months ago. You remember what it looks like, but there’s a `holder_v2.stl` in Downloads and three more files with similar names on an external drive.

Compare the thumbnails in MeshShelf, rotate each model, and star the version that worked. Add it to both *Workshop* and *Tested prints*. **Both libraries point to the same file** on your drive.

| What you want to do | How MeshShelf helps |
| --- | --- |
| Bring scattered files together | Add individual files, import a folder, or scan multiple drives. When importing into a library, keep the folder hierarchy or use a flat list. |
| Find the right revision | Sort by name, file size, date modified, or date added. Filter the results to show only favorites or files you can open now. |
| Plan your next print | Tag several models at once. Select **All selected tags** to find parts marked both `PETG` and `Print next`. |
| Check repeated downloads | **Find duplicates** groups byte-identical files. Similar parts with different dimensions stay separate. |
| Share an inventory | Export a CSV for a spreadsheet or JSON for another tool. The export includes file paths, tags, and libraries. |

## Installation

Download **one** installer. Both packages contain MeshShelf 2.3.4 and offer the same two modes.

| Mode | Best for | Default catalog location |
| --- | --- | --- |
| **Install** | Everyday use on this PC | `%LOCALAPPDATA%\MeshShelf` |
| **Portable** | Running the app from a folder of your choice | The `Data` folder next to `MeshShelf.exe` |

The 3D viewer requires **Microsoft Edge WebView2 Runtime**. Windows may display a warning because the installers are unsigned. [Check the SHA-256 hashes for this release](https://github.com/Aramka77/MeshShelf/releases/tag/v2.3.4).

## From your first folder to your slicer

1. **Choose your language.** Switch between English and Russian under **Settings → Language**.
2. **Add a folder.** Select **Add folder** to import your models. If you always download models to the same folder, enter its full path under **Settings → Watch folders**. New models will appear automatically.
3. **Inspect the part.** Open the 3D view and rotate the part to check the mounting points and the position of the screw holes.
4. **Open it in your slicer.** Set **Slicer executable path** to your slicer’s `.exe` file. If you use several slicers, leave it blank to choose one each time.

> **3D controls** &nbsp; · &nbsp; <kbd>Left drag</kbd> Orbit &nbsp; · &nbsp; <kbd>Right drag</kbd> Pan &nbsp; · &nbsp; <kbd>Scroll</kbd> Zoom

## Frequently asked questions

<details>
<summary><strong>Do I need an account or an internet connection?</strong></summary>

No. MeshShelf stores your catalog, thumbnails, and settings on your computer. Your models stay local. You only need a connection to follow external links such as GitHub or the donation pages.

</details>

<details>
<summary><strong>What happens when I unplug an external drive?</strong></summary>

The catalog keeps the entries. Choose **Drive offline** in the availability filter to find models on disconnected drives. Reconnect the drive to open the original files.

</details>

<details>
<summary><strong>Can I delete a virtual folder without losing my models?</strong></summary>

Yes. Deleting a virtual folder removes its links to the models. The files stay on disk. Clearing the entire catalog also resets favorites and removes model assignments to libraries and tags.

</details>

<details>
<summary><strong>Can I move my models to another PC with CSV or Portable mode?</strong></summary>

A CSV export lists model details. Portable mode keeps the catalog alongside the app. In both cases the original STL, OBJ, and 3MF files stay where they are. Copy those files separately when moving to another computer.

</details>

## Feedback

[**Report a bug**](https://github.com/Aramka77/MeshShelf/issues/new?template=bug-en.yml) · [Suggest a feature](https://github.com/Aramka77/MeshShelf/issues/new?template=idea-en.yml) · [Ask a question](https://github.com/Aramka77/MeshShelf/issues/new) · [Browse issues](https://github.com/Aramka77/MeshShelf/issues)

When reporting a problem, include your Windows version, the model format, and the steps to reproduce it. Hide private paths and file names in screenshots.

---

<a name="support"></a>
<h3 align="center">♥ Support MeshShelf</h3>
<p align="center">
  Every feature is free. If MeshShelf saves you time, you can help fund its development.
</p>
<p align="center">
  <a href="https://pay.cloudtips.ru/p/5fb9ff55"><strong>Donate via CloudTips</strong></a>
  &nbsp; · &nbsp;
  <a href="https://t.me/send?start=IVAqCpG0FqdB"><strong>CryptoBot · 2 USDT minimum</strong></a>
</p>

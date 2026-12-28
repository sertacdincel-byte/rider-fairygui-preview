<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="src/main/resources/META-INF/pluginIcon_dark.svg">
  <img src="src/main/resources/META-INF/pluginIcon.svg" width="96" height="96" alt="FairyGUI Preview icon">
</picture>

# FairyGUI Preview

**A live picture of your FairyGUI screens, right next to the XML.**

[![Latest release](https://img.shields.io/github/v/release/sertacdincel-byte/rider-fairygui-preview?label=release&color=3574F0)](https://github.com/sertacdincel-byte/rider-fairygui-preview/releases/latest) ![Rider 2026.2+](https://img.shields.io/badge/Rider-2026.2%2B-6C707E)

<b>English</b> · <a href="README.tr.md">Türkçe</a>

[Install](#install) · [Usage](#usage) · [Troubleshooting](#troubleshooting) · [Changelog](CHANGELOG.md)

</div>

<div align="center">
  <img src="docs/images/diff.png" width="860" alt="Visual diff of a sample screen: changed, added and removed elements are outlined">
  <br>
  <sub>Visual diff of a sample screen: changed, added and removed elements are outlined</sub>
</div>

## What it does

The FairyGUI editor saves every screen as a component `.xml` file. In Rider that is only text. This plugin draws the screen next to it while you type, and shows visually what changed between two revisions.

Everything runs locally in the IDE's embedded browser and reads only the files of the FairyGUI project.

## Features

| Feature | What you get |
|---|---|
| **Live preview** | Follows unsaved edits as you type, and refreshes when another component or image is saved |
| **Visual diff** | Both revisions side by side; added (green), removed (red) and changed (orange) elements are outlined and listed |
| **Broad rendering** | Nested components, images (9-slice, tile, tint, flip, fill), text and rich text, graphs, loaders, lists, groups, masks; placeholders for movie clips and Spine |
| **Component logic** | Label, Button, ProgressBar and Slider overrides, `<property>` overrides, controllers, gears and relations |
| **Controllers and screens** | Switch controller pages, and preview full-screen components at the project's device resolutions |
| **Two-way navigation** | Click an element to jump to its XML tag; move the caret to highlight the element |

## Requirements

| What | Version or detail |
|---|---|
| **Rider** | 2026.2 (build 262) or later |
| **FairyGUI** | Editor project format 5.x |
| **OS** | Developed on Windows 11. It has no OS-specific code; macOS and Linux are untested. |

## Install

### Recommended: from the plugin repository

Set it up once, and updates arrive through Rider by themselves.

1. In Rider, open **Settings → Plugins**, click the **⚙** icon at the top and choose **Manage Plugin Repositories…**
2. Press **+**, paste this address and press **OK**:

   ```
   https://github.com/sertacdincel-byte/rider-fairygui-preview/releases/latest/download/updatePlugins.xml
   ```

3. In the **Marketplace** tab, search for **FairyGUI Preview** and press **Install**.
4. Restart Rider.

**Have a version older than 1.3.0?** Rider does not update it by itself, because 1.3.0 has a new plugin id. Follow the steps above once; the new version takes the place of the old one.

**Does it work?** Open a component `.xml` in a FairyGUI project and click **Split** in the editor's top-right corner. The drawn component should appear next to the XML.

<details>
<summary><b>Install from a zip file</b></summary>

<br>

1. Download `FguiPreview-<version>.zip` from the [latest release](https://github.com/sertacdincel-byte/rider-fairygui-preview/releases/latest). Do not unzip it.
2. Choose **Settings → Plugins → ⚙ → Install Plugin from Disk…** and pick the zip.
3. Restart Rider.

Updates do not arrive by themselves this way.

</details>

<details>
<summary><b>Uninstall</b></summary>

<br>

**Settings → Plugins → Installed → FairyGUI Preview → Uninstall**, then restart Rider.

</details>

## Usage

<div align="center"><img src="docs/images/preview.png" width="640" alt="Preview of a sample screen"></div>

- **Preview a screen:** open a component `.xml` and choose **Preview** or **Split** in the top-right corner. The choice is remembered per file.
- **Go to an element:** click it. Double-click a nested component to open its file.
- **Compare revisions:** open any diff of a component and pick **FairyGUI preview** in the viewer selector of the diff window. A working-copy side follows your edits.
- **Look closer:** the toolbar has zoom, hidden elements, outlines, empty loaders and plain graphs.

A file gets the preview when it lies in an `assets` folder whose parent has a `*.fairy` file, its root element is `<component>`, and it is not `package.xml`.

## Good to know

Read these before you trust the preview for layout decisions.

- **Safe area and notches are not modeled.** *Screen* only applies the design-resolution scaling and re-runs relations.
- **Transitions are not played**, and advanced group layouts and group bounds are not recalculated.
- **Text can be a few pixels off,** because the browser measures it, not TextMeshPro.
- **In a diff only the compared file comes from the revision.** Nested components and images are read from the working copy. New ones in a pull request appear as pink boxes until you check out the branch.
- **Controllers start on the page saved in the file,** so an overlay page can be on top. Switch pages in the toolbar.
- **Graphs without a fill color are dashed outlines.** FairyGUI paints them white; **Plain graphs** does the same.
- **Colors are approximate:** the preview shows gamma colors like the FairyGUI editor, while a game may render in linear space.
- **Runtime content is missing:** lists show their `<item>` entries and empty loaders a dashed box.
- Each preview is a separate Chromium process. It is released after the preview has been hidden for a minute and comes back with the same settings.

## Troubleshooting

| Symptom | What to do |
|---|---|
| No Preview / Split buttons on an XML file | The file does not meet the rules under *Usage*. Check that the FairyGUI project folder has its `.fairy` file. |
| "…needs the embedded browser (JCEF)…" | The IDE runs on a Java runtime without JCEF. Switch back to the bundled one: **Help → Find Action → Choose Boot Java Runtime for the IDE**. |
| Red bar "XML error in …" | The XML does not parse, often in the middle of an edit. The last valid version stays visible until it does. |
| Red bar "Missing resources (…)" | Something the XML uses is not in `package.xml` or not on disk. It is drawn as a pink dashed box. |
| A change to another file does not show up | Save that file, or press **Reload** in the preview toolbar. |
| No **FairyGUI preview** in the diff window | It is only offered for components inside a FairyGUI project. If it is still missing, add `#com.byteplugins.fguipreview` under **Help → Diagnostic Tools → Debug Log Settings…** and search `idea.log` for "FairyGUI preview not offered". |
| *FairyGUI Preview* is not in the Marketplace tab | Check the address under **Manage Plugin Repositories…**, and that your computer can reach github.com. |

Still stuck? Open **Help → Show Log in Explorer**, search `idea.log` for `fguipreview` and [open an issue](https://github.com/sertacdincel-byte/rider-fairygui-preview/issues).

## Development

Building, releasing and how the code works: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md). What changed in each version: [CHANGELOG.md](CHANGELOG.md).

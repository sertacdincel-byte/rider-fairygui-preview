# FairyGUI Preview: development

[← Back to the README](../README.md)

## Build

Requirements: a local Rider (its bundled JBR provides `javac`) and Node.js 18+. No Gradle.

```powershell
./build.ps1                                   # page bundle + Java + zip
./build.ps1 -SkipWeb                          # reuse the committed preview.html
./build.ps1 -RiderHome "D:\Apps\Rider"        # non-default Rider location
./build.ps1 -RepositoryUrl https://host/path  # also write updatePlugins.xml
```

Output: `build/distributions/FguiPreview-<version>.zip`, plus `updatePlugins.xml` with `-RepositoryUrl`. The Java code compiles against the Rider installation's `lib/*` and `plugins/jcef-plugin/lib/modules/*` jars.

## Release

1. Bump `<version>` in `src/main/resources/META-INF/plugin.xml` and add a `<change-notes>` entry.
2. Add a `## <version> — <date>` section to `CHANGELOG.md`.
3. If the page changed, run `./build.ps1` so `preview.html` is regenerated.
4. Install the zip from disk once and check a few real screens.
5. Commit, then run `./release.ps1` (add `-Draft` to review the GitHub release first). It stops on a dirty tree, an existing tag or a missing CHANGELOG section, pushes `HEAD`, and creates release `v<version>` with the zip and an `updatePlugins.xml` pointing at it.

## Layout

| Path | Contents |
|---|---|
| `src/main/java/com/byteplugins/fguipreview/FguiEditorProvider.java` | Split editor (text editor + preview) for component XML files |
| `src/main/java/com/byteplugins/fguipreview/FguiPreviewEditor.java` | Preview half of the split editor: live source, caret ↔ element sync |
| `src/main/java/com/byteplugins/fguipreview/FguiDiffTool.java` | "FairyGUI preview" viewer in the diff window |
| `src/main/java/com/byteplugins/fguipreview/FguiPage.java` | JCEF page shared by both: lazy browser, page bridge, file reads, change tracking |
| `src/main/java/com/byteplugins/fguipreview/FguiProject.java` | Finds the FairyGUI project and decides which files are components |
| `src/main/resources/fguipreview/preview.html` | Generated single-file page. Do not edit; run the web build |
| `web/src/` | Page source: `preview.js` (renderer) and the `preview.html` template, bundled by `web/build.mjs` |
| `web/test/serve.mjs` | Serves the page against a FairyGUI project without the IDE |

## Page API

The plugin loads `preview.html` and talks to it through a `JBCefJSQuery` exposed to the page as `FguiHost.request(json)`:

| Request | Response |
|---|---|
| `{op:"index"}` | `{packages:[{folder, xml}], common, adaptation}` — every `package.xml` plus `settings/Common.json` and `settings/Adaptation.json` |
| `{op:"read", path, enc:"text"}` | File text, from the open editor's document if it has unsaved changes |
| `{op:"read", path, enc:"base64", offset, length}` | `"<total size>:<base64 slice>"`; the page reads binary files in 512 KB slices |
| `{op:"nav", id}` | Moves the caret to the element's tag |
| `{op:"open", file}` | Opens another component in the editor |

Paths are relative to the project's `assets` folder. The plugin calls `FguiPreview.init / initDiff / setSource / invalidate / highlight` on the page; in a diff, `setSource(text, side)` replaces side 0 (left) or 1 (right).

## Testing the page without the IDE

```powershell
node web/test/serve.mjs <path to the FairyGUI project folder>
```

Open `http://127.0.0.1:47912/?file=<Package>/<path>.xml` (`&dark=0` for the light theme, `&rev=<git revision>` for the diff view against that revision). The script serves the same host API from disk and logs `nav` / `open` requests.

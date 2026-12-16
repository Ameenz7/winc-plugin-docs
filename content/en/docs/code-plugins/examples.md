---
title: "Official Example Plugins"
weight: 260
---

The official plugin repository DEEIX-AI/winc-plugins contains six code plugins that serve, from smallest to largest, as references for different kinds of plugins. Their `plugin.json` files all write `"winc": ">=0.3.602"`,
and their programs are all written in Rust and share the library `winc-plugin`. For the layout and the way they are published, see [Localization, Icons and Packaging](/docs/code-plugins/packaging.md).
The table below lists the type of each plugin and the manifest features it uses, and the sections after it describe what is worth learning from each one.

| Plugin           | Page placement and how it opens           | Permissions                   | What to learn from it                                                |
| ---------------- | ----------------------------------------- | ----------------------------- | -------------------------------------------------------------------- |
| `sqlite-viewer`  | File page, `opens` is `*.db`, `*.sqlite`, `*.sqlite3` | Own program, `file` | The smallest file page, using only page nodes and events             |
| `ipynb`          | File page, `opens` is `*.ipynb`           | Own program, `file`           | An editable file page, the save flow, status bar items, images, prompts |
| `pdfium`         | File page, `opens` is `*.pdf`, with an icon | Own program, `file`         | Document views, annotations, staged saves                            |
| `image-annotator`| File page, `opens` is `*.png`, with an icon | Own program only            | Editable annotations in a document view, no `file` permission needed |
| `typst`          | Preview page, `where` is `preview`        | Own program, `file`           | Preview placement, following document changes, `winc/viewMap` source mapping |
| `agent`          | Panel page, `where` is `panel`            | `process`, `file`, `edit`     | The panel, the `edit` permission and reviewing changes, `main:` actions in menus, `requires` |

## sqlite-viewer

A read-only viewer for SQLite databases and the smallest file page. Its manifest has only `main`, one page with `opens`, and the permissions.

```json
{
  "id": "winc.sqlite-viewer",
  "winc": ">=0.3.602",
  "permissions": [
    { "kind": "process", "command": "${plugin:dir}/.winc-bin/winc-sqlite-viewer" },
    { "kind": "process", "command": "${plugin:dir}/.winc-bin/winc-sqlite-viewer.exe" },
    "file"
  ],
  "main": {
    "command": {
      "macos": "${plugin:dir}/.winc-bin/winc-sqlite-viewer",
      "linux": "${plugin:dir}/.winc-bin/winc-sqlite-viewer",
      "windows": "${plugin:dir}/.winc-bin/winc-sqlite-viewer.exe"
    },
    "platforms": ["macos", "linux", "windows"]
  },
  "contributes": {
    "pages": [{ "id": "database", "title": "%page.database%", "opens": ["*.db", "*.sqlite", "*.sqlite3"] }]
  }
}
```

The process responds to the page with `winc/pageOpened`, `winc/click`, `winc/change`, `winc/input` and `winc/submit`, draws with `winc/render`, and reads the database file with `winc/readFile`.
The page is made of `heading`, `text`, `table`, `select`, `input`, `button`, `tabs`, `box` and `code` nodes. It uses no editing, saving or document views, which makes it a good starting point for a read-only viewer.
For nodes, see [Page Nodes](/docs/code-plugins/nodes.md). For file pages, see [Pages](/docs/code-plugins/pages.md) and [File Pages](/docs/code-plugins/file-pages.md).

## ipynb

Reading, editing and running Jupyter notebooks. It is an editable file page. The process reports the modified state with `winc/setDirty` when the user edits a cell, responds to `winc/save` on save and writes in chunks
through `winc/writeFile` with its `saveToken`, and responds to `winc/revert` when changes are discarded. It also uses the following messages.

- **`winc/setStatus` and `winc/statusClicked`.** Show the kernel state in the status bar. See [Other Capabilities](/docs/code-plugins/capabilities.md).
- **`winc/showInput` and `winc/showPick`.** Ask the user for input and for a choice.
- **`winc/putImage`.** Puts the images in the output into image slots, and nodes refer to them by key.
- **`winc/focus`, `winc/reveal`, `winc/scrolled` and `winc/focused`.** Control focus and scrolling between cells.
- The page nodes include `markdown`, `code`, `image`, `svg`, `animation`, `progress`, `tabs`, `box` and `input`.

The permissions it declares are its own program and `file`. For the messages of the save flow, see [File Pages](/docs/code-plugins/file-pages.md). For page events, see [Page Events and Focus](/docs/code-plugins/events.md).

## pdfium

Reading, searching and annotating PDFs. The page renders only a single `documentView` node, and Winc draws everything else. The process answers `winc/viewLayout`, `winc/viewTile`, `winc/viewLayer` and `winc/viewEdit`,
answers the staged `winc/save` on save and sends `winc/saveFinished`, and Winc sends `winc/releaseView` when it no longer needs a view. The `pdfium/PROTOCOL.md` file in the repository lists an example of each of these messages.
The page in the manifest has an icon file.

```json
{ "id": "pdf", "title": "%page.pdf%", "opens": ["*.pdf"], "icon": "icons/pdf.svg" }
```

For the messages, annotation tools and staged saves of document views, see [Document Views and Previews](/docs/code-plugins/document-views.md) and the messages page it links to.

## image-annotator

An annotation editor for PNG images. Like pdfium, it uses `documentView` and provides an editable annotation layer. Its only permission is its own program and it has no `file`, because neither a file page reading its own file nor writing its own file with a `saveToken`
needs the `file` permission. See [Code Plugin Permissions](/docs/code-plugins/permissions.md). The page declaration is as follows.

```json
{ "id": "annotate", "title": "%plugin.name%", "icon": "icons/annotate.svg", "opens": ["*.png"] }
```

The user selects it under "Open With" to switch between the built-in image preview and the annotation editor. On save the annotations are merged into the PNG. See the staged saves in [Document Views and Previews](/docs/code-plugins/document-views.md).

## typst

A live preview of Typst documents, using preview placement.

```json
{
  "id": "typeset",
  "title": "%page.title%",
  "icon": "icons/preview.svg",
  "where": "preview",
  "preview": { "languages": ["typst"], "patterns": ["*.typ"] }
}
```

A preview page does not replace the text editor. It appears in the editor's "Preview" and "Split" modes. The process receives `winc/documentOpened` and `winc/documentChanged` and follows changes that are not yet saved,
reads included files with `winc/readFile`, and answers `winc/viewMap` to map positions in both directions between the source and the preview. For placement and its limits, see [Document Views and Previews](/docs/code-plugins/document-views.md).
For document events, see [Text Documents](/docs/code-plugins/documents.md).

## agent

Chat with a coding agent in a panel on the right side of the editor. It has the most permissions of any official plugin.

```json
{
  "id": "winc.agent",
  "winc": ">=0.3.602",
  "permissions": ["process", "file", "edit"],
  "requires": [
    { "program": "node", "message": "%requires.node%", "url": "https://nodejs.org/en/download" },
    { "program": "npm", "message": "%requires.npm%", "url": "https://nodejs.org/en/download" }
  ]
}
```

The page is placed in a panel, and the menu item uses a `main:` target to trigger an action in the process.

```json
{ "id": "agent", "title": "%page.title%", "where": "panel", "icon": "winc:generate" }
```

```json
{
  "command": "main:winc.agent.attach",
  "where": ["file", "tab"],
  "title": "%menu.attach%",
  "when": { "extensions": ["png", "jpg", "jpeg", "gif", "webp"] }
}
```

The process uses `winc/getBaseline`, `winc/listChanges`, `winc/keepChanges`, `winc/rejectChanges` and `winc/showDiff` to let the user review the agent's changes to files. See
[Edit Permission and Diffs](/docs/code-plugins/edit-permission.md). It also uses `winc/getEditor`, `winc/focus`, `winc/showInput`, `winc/putImage`, `winc/setInput`, `winc/workspaceChanged`,
`winc/connectionChanged`, `winc/settingsChanged` and others, and it has three settings of type `file` that store the key file path of each agent. `requires` shows a prompt when `node` or `npm` is missing. See [Required Programs](/docs/manifest/requires.md).
For the behavior of panel pages, see [Pages](/docs/code-plugins/pages.md).

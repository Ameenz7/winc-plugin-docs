---
title: "14.15 官方示例插件"
weight: 150
---

官方插件仓库 DEEIX-AI/winc-plugins 中有六个代码插件，从最小到最大依次可以作为不同类型插件的参考。它们的 `plugin.json` 都写 `"winc": ">=0.3.602"`，
程序都用 Rust 写成并共用库 `winc-plugin`，布局和发布方式见 [14.12 本地化、图标与打包](/docs/code-plugins/packaging.md)。
下表列出各插件的类型和用到的清单特性，之后逐个说明值得学习的地方。

| 插件             | 页面位置与打开方式                        | 权限                          | 值得参考的内容                                                       |
| ---------------- | ----------------------------------------- | ----------------------------- | -------------------------------------------------------------------- |
| `sqlite-viewer`  | 文件页面，`opens` 为 `*.db`、`*.sqlite`、`*.sqlite3` | 自己的程序，`file`            | 最小的文件页面，只用页面节点和事件                                   |
| `ipynb`          | 文件页面，`opens` 为 `*.ipynb`            | 自己的程序，`file`            | 可编辑的文件页面、保存流程、状态栏项、图片、提示                     |
| `pdfium`         | 文件页面，`opens` 为 `*.pdf`，带图标      | 自己的程序，`file`            | 文档视图、批注、暂存保存                                             |
| `image-annotator`| 文件页面，`opens` 为 `*.png`，带图标      | 只有自己的程序                | 文档视图的可编辑批注，不需要 `file` 权限                             |
| `typst`          | 预览页面，`where` 为 `preview`            | 自己的程序，`file`            | 预览放置、跟随文档的修改、`winc/viewMap` 源码对应                    |
| `agent`          | 面板页面，`where` 为 `panel`              | `process`、`file`、`edit`     | 面板、`edit` 权限与审阅修改、菜单中的 `main:` 动作、`requires`       |

## sqlite-viewer

SQLite 数据库的只读查看器，是最小的文件页面。清单只有 `main`、一个带 `opens` 的页面和权限：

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

进程用 `winc/pageOpened`、`winc/click`、`winc/change`、`winc/input`、`winc/submit` 响应页面，用 `winc/render` 绘制，用 `winc/readFile` 读取数据库文件，
页面由 `heading`、`text`、`table`、`select`、`input`、`button`、`tabs`、`box` 和 `code` 节点组成。它不使用编辑、保存和文档视图，适合作为只读查看器的起点。
节点见 [14.7 页面节点](/docs/code-plugins/nodes.md)，文件页面见 [14.6 页面](/docs/code-plugins/pages.md) 与 [14.8 文档与文件](/docs/code-plugins/files.md)。

## ipynb

Jupyter 笔记本的读取、编辑和运行。它是可编辑的文件页面：进程在用户修改单元格时用 `winc/setDirty` 报告修改状态，保存时响应 `winc/save` 并用其 `saveToken`
通过 `winc/writeFile` 分块写入，放弃修改时响应 `winc/revert`。另外它用到：

- `winc/setStatus` 与 `winc/statusClicked`：在状态栏显示内核状态，见 [14.11 其他能力](/docs/code-plugins/capabilities.md)。
- `winc/showInput` 与 `winc/showPick`：向用户询问和选择。
- `winc/putImage`：把输出中的图片放入图片槽，节点按键引用。
- `winc/focus`、`winc/reveal`、`winc/scrolled`、`winc/focused`：控制单元格间的焦点和滚动。
- 页面节点包括 `markdown`、`code`、`image`、`svg`、`animation`、`progress`、`tabs`、`box` 和 `input`。

它声明的权限是自己的程序和 `file`。保存流程的消息见 [14.8 文档与文件](/docs/code-plugins/files.md) 的「文件页面」，页面事件见 [14.6 页面](/docs/code-plugins/pages.md)。

## pdfium

PDF 的阅读、搜索和批注。页面只渲染一个 `documentView` 节点，其余全部由 Winc 绘制：进程回答 `winc/viewLayout`、`winc/viewTile`、`winc/viewLayer`、`winc/viewEdit`，
保存时回答暂存的 `winc/save` 并发出 `winc/saveFinished`，Winc 不再需要某个视图时发来 `winc/releaseView`。仓库中的 `pdfium/PROTOCOL.md` 逐条列出了这些消息的示例。
清单中的页面带有图标文件：

```json
{ "id": "pdf", "title": "%page.pdf%", "opens": ["*.pdf"], "icon": "icons/pdf.svg" }
```

文档视图的消息、批注工具和暂存保存见 [14.10 文档视图与预览](/docs/code-plugins/document-views.md) 与其中的消息一页。

## image-annotator

PNG 图片的批注编辑器，和 pdfium 一样使用 `documentView`，并提供可编辑的批注层。它的权限只有自己的程序，没有 `file`：文件页面读取自己的文件、凭 `saveToken`
写自己的文件都不需要 `file` 权限，见 [14.3 权限与批准](/docs/code-plugins/permissions.md)。页面声明：

```json
{ "id": "annotate", "title": "%plugin.name%", "icon": "icons/annotate.svg", "opens": ["*.png"] }
```

用户在「打开方式」中选择它，在内置的图片预览与批注编辑器之间切换。保存时批注合并进 PNG，见 [14.10 文档视图与预览](/docs/code-plugins/document-views.md) 的暂存保存。

## typst

Typst 文档的实时预览，用预览放置：

```json
{
  "id": "typeset",
  "title": "%page.title%",
  "icon": "icons/preview.svg",
  "where": "preview",
  "preview": { "languages": ["typst"], "patterns": ["*.typ"] }
}
```

预览页面不替换文本编辑器，而是出现在编辑器的「预览」「分栏」模式中。进程收到 `winc/documentOpened` 与 `winc/documentChanged`，跟随尚未保存的修改，
用 `winc/readFile` 读取被包含的文件，并回答 `winc/viewMap` 在源码与预览之间双向定位。放置方式与限制见 [14.10 文档视图与预览](/docs/code-plugins/document-views.md)，
文档事件见 [14.8 文档与文件](/docs/code-plugins/files.md)。

## agent

在编辑器右侧的面板中与编码代理对话。它是官方插件中权限最多的一个：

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

页面放在面板中，菜单项用 `main:` 目标触发进程中的动作：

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

进程用 `winc/getBaseline`、`winc/listChanges`、`winc/keepChanges`、`winc/rejectChanges` 和 `winc/showDiff` 让用户审阅代理对文件的修改，见
[14.9 编辑权限与差异](/docs/code-plugins/edit-permission.md)。它还用 `winc/getEditor`、`winc/focus`、`winc/showInput`、`winc/putImage`、`winc/setInput`、`winc/workspaceChanged`、
`winc/connectionChanged` 和 `winc/settingsChanged` 等，并有三个 `file` 类型的设置保存各代理的密钥文件路径。`requires` 在缺少 `node` 或 `npm` 时给出提示，见 [3.12 节](/docs/manifest.md#312-requires)。
面板页面的行为见 [14.6 页面](/docs/code-plugins/pages.md)。

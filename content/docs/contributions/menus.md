---
title: "菜单"
weight: 110
---

`menus` 的每个条目把一个命令目标加入右键菜单、项目菜单或 Git 视图的菜单。

| 字段 | 类型 | 必需 | 说明 |
| ---- | ---- | ---- | ---- |
| `command` | 字符串 | 是 | 命令目标，写法见[命令目标](/docs/manifest/targets.md) |
| `where` | 字符串数组 | 是 | 出现的位置，至少一项，不能重复 |
| `title` | 字符串 | 否 | 菜单中显示的文字 |
| `icon` | 字符串 | 否 | 文字左边的图标，须为内置图标 `winc:<名称>` |
| `position` | 字符串 | 否 | 条目相对于内置菜单项的位置，`"start"` 或 `"end"`，默认为 `"end"`，见[排列](#排列) |
| `when` | 对象 | 否 | 显示条件，字段见[条件](/docs/manifest/when.md) |

- 未写 `title` 时，插件命令显示其标题，内置命令显示命令面板中的名称，代码片段显示片段名称，对话框显示
  对话框标题。
- `icon` 只接受内置图标，名称与按钮相同，见[按钮](/docs/contributions/buttons.md#图标)。写成文件路径或未知
  名称时条目被丢弃并报告。图标画在文字左边，大小和颜色与内置菜单项的图标一致。

## 文件与编辑区的位置

| `where` | 菜单 |
| ------- | ---- |
| `"file"` | 文件树中文件的右键菜单 |
| `"folder"` | 文件树中目录的右键菜单，以及文件树空白处（项目目录） |
| `"tab"` | 标签栏中文档标签的右键菜单 |
| `"editor"` | 编辑区的右键菜单 |
| `"selection"` | 有非空选区时编辑区的右键菜单 |
| `"project"` | 侧栏顶部项目名称处的项目菜单 |

- 代码片段只能用于 `"editor"` 和 `"selection"`。片段在有选区时把选中文本作为 `TM_SELECTED_TEXT`，可用于
  包裹选中内容。
- `"project"` 的条目在项目菜单中单独成组，位于「关闭目录」或「关闭项目」之上，适合发布仓库、打开拉取请求等作用于整个项目
  的命令。命令的目标是项目目录，变量与在文件树中对项目目录使用 `"folder"` 菜单时相同。未打开目录时不显示。
- 编辑区的菜单合并 `"editor"` 与 `"selection"` 的条目，同时声明两者的条目只出现一次。

## Git 菜单

`where` 还可以是 Git 视图中的对象。从这些菜单运行的命令可以使用 `${git:...}` 变量，见
[变量](/docs/manifest/variables.md#git-变量)。

| `where` | 菜单 | 可用的 Git 变量 |
| ------- | ---- | --------------- |
| `"commit"` | Git 日志、文件历史和提交视图中提交的右键菜单 | `${git:repository}`、`${git:commit}` |
| `"change"` | 提交视图中改动的文件，以及提交的文件列表中的文件 | `${git:repository}`，文件属于某个提交时另有 `${git:commit}` |
| `"branch"` | 分支的菜单 | `${git:repository}`、`${git:branch}` |
| `"tag"` | 标签的菜单 | `${git:repository}`、`${git:tag}` |
| `"stash"` | 储藏的菜单 | `${git:repository}`、`${git:stash}` |
| `"repository"` | 提交视图中仓库的菜单 | `${git:repository}` |

- `"change"` 的对象是一个文件，`${file:...}` 描述这个文件。提交视图中选中多个文件时，菜单作用于整个选区，
  插件菜单项不列出。比较两个版本时，文件不属于某一个提交，`${git:commit}` 没有值。
- 其他 Git 对象不是文件，引用 `${file:...}` 的命令在这些菜单中不可用。
- 命令引用的每个 Git 变量在该菜单中都有值时，菜单项才显示。例如引用 `${git:branch}` 的命令只出现在
  `"branch"` 菜单中。
- 代码片段不能用于 Git 菜单。目标是代码插件的 `main:` 动作时，对象的信息随 `winc/action` 交给插件进程，见
  [代码插件的其他能力](/docs/code-plugins/capabilities.md#git-菜单)。

下面的插件在提交的右键菜单中加入「在浏览器中查看」，用 GitHub CLI 打开所点击的提交。

```jsonc
{
  "id": "acme.gh-browse",
  "name": "GitHub browse",
  "version": "1.0.0",
  "winc": ">=0.3.602",
  "permissions": [{ "kind": "process", "command": "gh" }],
  "contributes": {
    "commands": [
      {
        "id": "browse-commit",
        "title": "在浏览器中查看提交",
        "shell": false,
        "command": "gh",
        "args": ["browse", "${git:commit}"],
        "in": "background"
      }
    ],
    "menus": [
      {
        "command": "browse-commit",
        "where": ["commit"],
        "title": "在浏览器中查看",
        "when": { "gitHosts": ["github.com"] }
      }
    ]
  }
}
```

`browse-commit` 引用了 `${git:commit}`，因此不出现在命令面板中，只能从提交的菜单运行。

## 所点击的对象

从右键菜单运行的插件命令以所点击的对象作为当前文件。

| 位置 | `${file:path}` 与 `${file:dir}` | `${file:name}` 与 `${file:stem}` | 光标与选区的行列号 |
| ---- | ------------------------------- | -------------------------------- | ------------------ |
| `"file"`、`"tab"` | 该文件及其所在目录 | 该文件的文件名 | 该文件在当前编辑器中打开时为该文档的光标和选区 |
| `"folder"`、`"project"` | 均为该目录 | 该目录的名称 | 不可用 |
| `"editor"`、`"selection"` | 当前文档，与命令面板相同 | 当前文档，与命令面板相同 | 当前文档的光标和选区 |
| `"change"` | 改动的文件及其所在目录 | 该文件的文件名 | 不可用 |

所需的值不可用时，条目不出现在该菜单中，与命令面板中的规则相同。`${selection:text}` 取该文档的选区，对目录
或多个文件运行时没有选区。

## 多选

文件树中选中多项时，只显示命令引用了 `${files:paths}` 或 `${files:names}`、且没有引用 `${file:...}` 的条目。

- 选中的每一项都须属于 `where` 中列出的种类（`"file"` 或 `"folder"`），并满足条目的 `when`。
- 选中超过 1000 项时不显示。
- 代码片段、对话框和内置命令不会在多选时出现。

## 显示条件

条目只在所运行的命令可用时显示，插件命令自己写的 `when` 因此同样作用于菜单项。条件与命令相同时不必在菜单中
重复，菜单的 `when` 只需写出比命令更窄的条件。未写 `when` 时，条目在命令可用时显示。

`when` 按所点击的对象判断。目录没有扩展名，也没有语言，对目录使用 `languages` 或 `extensions` 时条件不满足。
字段的完整说明见[条件](/docs/manifest/when.md)。

## 排列

- `position` 为 `"end"` 或省略的条目排在内置菜单项之后，为 `"start"` 的条目排在内置菜单项之前。`"project"`
  菜单中 `"end"` 的条目仍位于「关闭目录」或「关闭项目」之上。`position` 不是 `"start"` 或 `"end"` 时条目无效并报告。
- 两组条目各自与相邻的内置菜单项以分隔线隔开，各组内按插件名称排序，同一插件内按清单中的顺序。
- 同一组匹配的条目不超过 3 个时直接列出，超过 3 个时收入子菜单。`"start"` 与 `"end"` 两组分别计数，各自
  收入子菜单。条目都来自同一个插件时子菜单以插件名称命名，来自多个插件时名为「插件」。
- 打开菜单时只比较预先整理好的条件，不读取文件，不启动程序。

## 最小示例

下面的插件在 Markdown 文件和编辑区的右键菜单中加入「Export to PDF」。

```jsonc
{
  "id": "acme.mdpdf",
  "name": "Markdown to PDF",
  "version": "1.0.0",
  "winc": ">=0.3.601",
  "permissions": [{ "kind": "process", "command": "pandoc" }],
  "contributes": {
    "commands": [
      {
        "id": "export",
        "title": "Export to PDF",
        "command": "pandoc",
        "args": ["${file:path}", "-o", "${file:dir}/${file:stem}.pdf"],
        "cwd": "${file:dir}",
        "in": "background"
      }
    ],
    "menus": [
      {
        "command": "export",
        "where": ["file", "tab", "editor"],
        "icon": "winc:export",
        "when": { "extensions": ["md", "markdown"] }
      }
    ]
  }
}
```

在文件树中右键点击一个未打开的 `.md` 文件并选择 Export to PDF，导出的是该文件，而不是当前文档。

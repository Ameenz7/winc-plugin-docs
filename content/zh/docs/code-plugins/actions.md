---
title: "动作"
weight: 220
---

声明式的按钮、菜单和快捷键可以触发代码插件，不需要插件页面。清单中它们的 `command` 写成 `main:<插件标识>.<动作标识>`，Winc 在触发时向插件进程发出通知 `winc/action`。

清单一侧的写法另见[代码插件的清单](/docs/code-plugins/manifest.md#动作目标)，`winc/action` 在协议中的位置见
[协议](/docs/code-plugins/protocol.md)。

## 目标写法

| 写法 | 含义 |
| ---- | ---- |
| `main:<插件标识>.<动作标识>` | 触发本插件主进程的一个动作 |
| `page:<插件标识>.<页面标识>` | 打开本插件声明的页面，页面见[页面](/docs/code-plugins/pages.md) |

- `<插件标识>` 必须是本插件自己的标识。指向其他插件、没有有效的 `main`，或 `page:` 指向未声明的页面时，该条目无效并被丢弃，
  报告为「…的值 … 不是此插件的动作」或「…不是此插件的页面」。
- `<动作标识>` 由插件自己约定，规则同命令标识，只能使用小写字母、数字、`-` 和 `_`。清单不列出动作，也不检查插件是否处理它。
- 可以写这两种目标的位置是 `contributes.keybindings`、`contributes.menus` 和 `contributes.buttons` 的 `command`。它们的字段、显示位置和 `when` 条件与声明式用法相同，
  见[快捷键](/docs/contributions/keybindings.md)、[菜单](/docs/contributions/menus.md)和[按钮](/docs/contributions/buttons.md)。
  动作不会单独列入命令面板，需要时给它配一个按钮、菜单项或快捷键。

## 触发过程

1. 用户点击按钮、选择菜单项或按下快捷键。
2. 进程没有运行时 Winc 先启动它。启动期间的动作排入启动队列，初始化完成后依次交付，上限和顺序见[进程的生命周期](/docs/code-plugins/lifecycle.md)。
3. Winc 向进程发出 `winc/action`，参数为 `{action, context}`。`action` 是动作标识，`context` 说明触发的来源和对象，字段见[协议](/docs/code-plugins/protocol.md)。
4. 触发动作算作用户使用了插件，此后 5 秒内插件可以使用一次需要用户操作的能力，例如 `winc/showPick`、`winc/showInput`、`winc/openUrl` 和 `winc/openFile`，30 秒内可以修改一次文档，见[用户操作](/docs/code-plugins/capabilities.md#用户操作)。

`context.source` 为 `button`、`menu`、`key` 或 `palette`，`context.target` 为 `editor`、`file`、`folder`、`tab`、`files`（文件树中多选）或 Git 菜单的位置名称。
对象有文件时带 `path` 与 `remote`，多选时为两个等长的列表 `paths` 与 `remote`。项目菜单的对象是项目目录，`target` 为 `folder`。
动作作用于插件自己的页面标签时，`context` 还带 `plugin`、`page` 和 `tab`。这样的动作可以经 `winc/setDirty` 的 `edits` 声明为会修改文档的动作，
Winc 随动作带上 `version`，见[页面事件与焦点](/docs/code-plugins/events.md)和[文件页面](/docs/code-plugins/file-pages.md)。

## Git 菜单

菜单的 `where` 除文件、目录、标签、编辑区和项目外，还可以是 Git 视图中的对象，包括 `commit`（提交）、`change`（提交视图中改动的文件）、`branch`（分支）、`tag`（标签）、`stash`（储藏）和 `repository`（仓库）。
目标是 `main:` 动作时，`context.target` 就是这个位置名称，并带着仓库根目录 `repository`（`{path, remote}`）和对象自己的字段，例如提交的完整提交号 `commit` 与说明 `subject`，
分支的短名 `branch` 和是否为远程分支的 `remoteBranch`，标签名 `tag`，储藏的名称 `stash`（例如 `stash@{0}`）与 `subject`，改动的文件还可能带 `commit` 和 `staged`。
各字段的完整定义见[协议](/docs/code-plugins/protocol.md)。

## 处理动作的模式

动作是通知，没有应答。插件收到后通常做以下几件事，各自的消息见[读写文件](/docs/code-plugins/files.md)、[文本文档](/docs/code-plugins/documents.md)、[其他能力](/docs/code-plugins/capabilities.md)、[颜色与改动标记](/docs/code-plugins/decorations.md)和[协议](/docs/code-plugins/protocol.md)。

- 用 `context` 里的路径决定对象，用 `winc/readFile` 或 `winc/getEditor` 取得内容。
- 用 `winc/run` 运行外部程序，用 `winc/showPick` 或 `winc/showInput` 向用户询问参数。
- 用 `winc/notify` 报告结果，用 `winc/setStatus` 显示进度，用 `winc/setFileMarks` 或 `winc/setLineMarks` 标出受影响的文件和行。

下面的插件在项目的右键菜单中加一项，运行 `cargo test` 并在状态栏显示结果。

```jsonc
{
  "id": "acme.tests",
  "name": "Test runner",
  "version": "1.0.0",
  "winc": ">=0.3.602",
  "permissions": [
    { "kind": "process", "command": "${plugin:dir}/.winc-bin/acme-tests" },
    { "kind": "process", "command": "cargo" }
  ],
  "main": {
    "command": "${plugin:dir}/.winc-bin/acme-tests",
    "platforms": ["macos", "linux"]
  },
  "contributes": {
    "menus": [
      { "command": "main:acme.tests.run", "where": ["project"], "title": "运行测试" }
    ]
  }
}
```

```text
Winc → 插件  {"jsonrpc":"2.0","method":"winc/action","params":{"action":"run","context":{"source":"menu","target":"folder","path":"/work/demo","remote":null}}}
插件 → Winc  {"jsonrpc":"2.0","method":"winc/setStatus","params":{"id":"tests","text":"测试运行中"}}
插件 → Winc  {"jsonrpc":"2.0","id":1,"method":"winc/run","params":{"argv":["cargo","test"],"cwd":{"path":"/work/demo"},"timeout":300}}
Winc → 插件  {"jsonrpc":"2.0","id":1,"result":{"code":0,"stdout":"...","stderr":"...","stdoutTruncated":false,"stderrTruncated":false,"timedOut":false}}
插件 → Winc  {"jsonrpc":"2.0","method":"winc/setStatus","params":{"id":"tests","text":"测试通过","tooltip":"cargo test 退出码 0"}}
```

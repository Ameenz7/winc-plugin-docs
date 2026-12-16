---
title: "标识一览"
weight: 20
aliases:
  - "/docs/appendix/"
---

本页列出清单中会用到的各类内置标识，以及 Winc 中与插件有关的配置项。清单自身的字段见
[清单字段一览](/docs/reference/manifest-fields.md)。

## 内置语言标识

```text
ada antlr apache arkts asciidoc asl assembly astro awk batch c caddy cangjie clojure
cmake codeowners common-lisp cpp csharp css csv cue d dart device-tree diff dockerfile
dotenv elixir elm erlang fish fortran fsharp gdscript gitattributes gleam glsl go
graphql groovy handlebars haskell hcl hlsl html http ignore ini jai java javascript
jinja jq json julia justfile kdl kotlin latex lean less liquid llvm log lua makefile
markdown matlab mdx mermaid meson moonbit nginx nim nix nunjucks nushell objective-c
objective-cpp ocaml odin pascal perl php powershell prisma prolog properties protobuf
python r restructuredtext ruby rust sass scala scheme scss shell solidity sparql sql
svelte svg swift tcl thrift toml tsv tsx typescript typst vala vb verilog vhdl vim vue
wat wgsl wxml wxs wxss xml yaml zig
```

完整列表以所用 Winc 版本状态栏中的语言列表为准。语言标识区分大小写。

## 常用内置命令标识

| 类别       | 标识                                                                                                                |
| ---------- | ------------------------------------------------------------------------------------------------------------------- |
| 导航       | `showCommands` `quickOpen` `goToSymbol` `goToLine` `goToDefinition` `findReferences` `goBack` `goForward`           |
| 文件       | `newFile` `openFile` `openFolder` `save` `saveAs` `saveAll` `closeTab` `reopenClosed`                               |
| 标签与分栏 | `nextTab` `previousTab` `splitRight` `splitDown` `unsplit` `nextPane`                                               |
| 编辑       | `toggleComment` `deleteLine` `moveLinesUp` `moveLinesDown` `copyLinesDown` `joinLines` `indentLines` `outdentLines` |
| 多光标     | `addCursorAbove` `addCursorBelow` `addNextOccurrence` `selectAllOccurrences`                                        |
| 文本变换   | `transformToUppercase` `transformToLowercase` `sortLinesAscending` `trimTrailingWhitespace` `prettyPrintJson`       |
| 格式化     | `format` `formatSelection` `fix`                                                                                    |
| 查找       | `find` `replace` `findInFiles` `replaceInFiles`                                                                     |
| 折叠       | `fold` `unfold` `toggleFold` `foldAll` `unfoldAll`                                                                  |
| 书签       | `toggleBookmark` `nextBookmark` `previousBookmark` `listBookmarks`                                                  |
| 界面       | `toggleSidebar` `showFiles` `showOutline` `zoomIn` `zoomOut` `settings` `keyboardShortcuts`                         |

完整列表见「设置 → 快捷键」。

## 主题颜色键

| 位置            | 键                                                                                                                                                                            |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `colors`        | `frame` `card` `popup` `text` `textMuted` `textDim` `accent` `accentFill` `selection` `error` `warning`                                                                       |
| `colors.gutter` | `normal` `current`                                                                                                                                                            |
| `colors.git`    | `modified` `added` `deleted` `conflict`                                                                                                                                       |
| `colors.syntax` | `text` `keyword` `type` `string` `number` `comment` `function` `decorator` `property` `interpolation`                                                                         |
| `colors.ansi`   | `black` `red` `green` `yellow` `blue` `magenta` `cyan` `white` `brightBlack` `brightRed` `brightGreen` `brightYellow` `brightBlue` `brightMagenta` `brightCyan` `brightWhite` |

内置主题标识包括 `winc-day`、`winc-paper`、`sky`、`paper`、`vermilion`、`mist`、`veil-snow`、
`veil-linen`、`winc-night` 等，完整列表以「设置 → 外观」为准。

## 相关配置项

| 文件                     | 配置项             | 说明                         |
| ------------------------ | ------------------ | ---------------------------- |
| 用户 `config.json`       | `plugins.enabled`  | 插件模块开关，默认为 `false` |
| 用户 `config.json`       | `plugins.active`   | 插件标识到启用状态的映射     |
| 用户 `config.json`       | `plugins.settings` | 插件标识到设置值的映射       |
| 用户 `config.json`       | `plugins.dev`      | 开发插件目录的路径列表       |
| 用户 `config.json`       | `plugins.checkUpdates` | 是否检查从 Git 安装的插件的更新，默认为 `true` |
| `state.json`             | `approvedPlugins`  | 批准记录，由 Winc 维护       |
| `state.json`             | `pluginSources`    | 从 Git 安装的插件的仓库地址与提交号，由 Winc 维护 |
| `state.json`             | `pluginInputs`     | 按项目记住的运行时输入值     |
| `state.json`             | `pluginUpdates`    | 更新检查的时刻与结果，由 Winc 维护 |
| 项目 `.winc/config.json` | `plugins.active`   | 按项目启用或关闭插件         |
| 系统凭据存储             | `Winc GitHub`      | 「GitHub 令牌」，见[安装、更新与移除](/docs/usage/install.md#github-请求限额) |

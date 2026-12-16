---
title: "Identifier Reference"
weight: 20
aliases:
  - "/docs/appendix/"
---

This page lists the kinds of built-in identifiers used in manifests, and the configuration items in Winc that
relate to plugins. The fields of the manifest itself are in
[Manifest Field Reference](/docs/reference/manifest-fields.md).

## Built-in language identifiers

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

The complete list is the one in the status bar language list of the Winc version you use. Language
identifiers are case-sensitive.

## Common built-in command identifiers

| Category | Identifiers |
| ---------- | ------------------------------------------------------------------------------------------------------------------- |
| Navigation | `showCommands` `quickOpen` `goToSymbol` `goToLine` `goToDefinition` `findReferences` `goBack` `goForward`           |
| Files      | `newFile` `openFile` `openFolder` `save` `saveAs` `saveAll` `closeTab` `reopenClosed`                               |
| Tabs and splits | `nextTab` `previousTab` `splitRight` `splitDown` `unsplit` `nextPane`                                          |
| Editing    | `toggleComment` `deleteLine` `moveLinesUp` `moveLinesDown` `copyLinesDown` `joinLines` `indentLines` `outdentLines` |
| Multiple cursors | `addCursorAbove` `addCursorBelow` `addNextOccurrence` `selectAllOccurrences`                                  |
| Text transforms | `transformToUppercase` `transformToLowercase` `sortLinesAscending` `trimTrailingWhitespace` `prettyPrintJson`  |
| Formatting | `format` `formatSelection` `fix`                                                                                    |
| Find       | `find` `replace` `findInFiles` `replaceInFiles`                                                                     |
| Folding    | `fold` `unfold` `toggleFold` `foldAll` `unfoldAll`                                                                  |
| Bookmarks  | `toggleBookmark` `nextBookmark` `previousBookmark` `listBookmarks`                                                  |
| Interface  | `toggleSidebar` `showFiles` `showOutline` `zoomIn` `zoomOut` `settings` `keyboardShortcuts`                         |

The complete list is in "Settings → Shortcuts".

## Theme color keys

| Location | Keys |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `colors`        | `frame` `card` `popup` `text` `textMuted` `textDim` `accent` `accentFill` `selection` `error` `warning`                                                                       |
| `colors.gutter` | `normal` `current`                                                                                                                                                            |
| `colors.git`    | `modified` `added` `deleted` `conflict`                                                                                                                                       |
| `colors.syntax` | `text` `keyword` `type` `string` `number` `comment` `function` `decorator` `property` `interpolation`                                                                         |
| `colors.ansi`   | `black` `red` `green` `yellow` `blue` `magenta` `cyan` `white` `brightBlack` `brightRed` `brightGreen` `brightYellow` `brightBlue` `brightMagenta` `brightCyan` `brightWhite` |

The built-in theme identifiers include `winc-day`, `winc-paper`, `sky`, `paper`, `vermilion`, `mist`,
`veil-snow`, `veil-linen`, `winc-night` and others. The complete list is the one in "Settings → Appearance".

## Related configuration items

| File | Item | Description |
| ------------------------ | ------------------ | ---------------------------- |
| User `config.json`       | `plugins.enabled`  | The switch for the plugin module, `false` by default |
| User `config.json`       | `plugins.active`   | A map from plugin identifier to enabled state |
| User `config.json`       | `plugins.settings` | A map from plugin identifier to setting values |
| User `config.json`       | `plugins.dev`      | The list of paths of development plugin folders |
| User `config.json`       | `plugins.checkUpdates` | Whether to check for updates of plugins installed from Git, `true` by default |
| `state.json`             | `approvedPlugins`  | Approval records, maintained by Winc |
| `state.json`             | `pluginSources`    | The repository address and commit of plugins installed from Git, maintained by Winc |
| `state.json`             | `pluginInputs`     | Runtime input values remembered per project |
| `state.json`             | `pluginUpdates`    | The time and result of update checks, maintained by Winc |
| Project `.winc/config.json` | `plugins.active` | Turns plugins on or off per project |
| System credential store  | `Winc GitHub`      | "GitHub Token", see [Installing, Updating and Removing](/docs/usage/install.md#github-rate-limit) |

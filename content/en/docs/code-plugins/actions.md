---
title: "Actions"
weight: 220
---

Declarative buttons, menus and keybindings can trigger a code plugin without any plugin page. In the manifest, their `command` is written as `main:<plugin id>.<action id>`, and when triggered Winc sends the notification `winc/action` to the plugin process.

For the manifest side, see also [Code Plugin Manifest](/docs/code-plugins/manifest.md#action-targets). For where `winc/action` fits in the protocol, see
[Protocol](/docs/code-plugins/protocol.md).

## Target syntax

| Syntax | Meaning |
| ---- | ---- |
| `main:<plugin id>.<action id>` | Triggers an action of this plugin's main process |
| `page:<plugin id>.<page id>` | Opens a page declared by this plugin, see [Pages](/docs/code-plugins/pages.md) |

- `<plugin id>` must be this plugin's own id. If it points to another plugin, the plugin has no valid `main`, or `page:` points to an undeclared page, the entry is invalid and is discarded,
  and it is reported as "… is …, which isn’t an action of this plugin" or "… is not a page of this plugin".
- `<action id>` is chosen by the plugin. It follows the same rules as command ids and can use only lowercase letters, digits, `-` and `_`. The manifest does not list actions and does not check whether the plugin handles them.
- The places that accept these two kinds of targets are the `command` of `contributes.keybindings`, `contributes.menus` and `contributes.buttons`. Their fields, display locations and `when` conditions are the same as for declarative contributions,
  see [Keybindings](/docs/contributions/keybindings.md), [Menus](/docs/contributions/menus.md) and [Buttons](/docs/contributions/buttons.md).
  An action is not listed in the command palette on its own. When you need that, give it a button, a menu item or a keybinding.

## What happens on trigger

1. The user clicks a button, selects a menu item or presses a keybinding.
2. If the process is not running, Winc starts it first. Actions that arrive during startup are queued and delivered in order after initialization completes. For the limit and the order, see [Process Lifecycle](/docs/code-plugins/lifecycle.md).
3. Winc sends `winc/action` to the process with the parameters `{action, context}`. `action` is the action id, and `context` describes the source and the target of the trigger. For the fields, see [Protocol](/docs/code-plugins/protocol.md).
4. Triggering an action counts as the user using the plugin. For the next 5 seconds the plugin can use one capability that requires a user action, such as `winc/showPick`, `winc/showInput`, `winc/openUrl` and `winc/openFile`, and for 30 seconds it can modify a document once. See [User actions](/docs/code-plugins/capabilities.md#user-actions).

`context.source` is `button`, `menu`, `key` or `palette`, and `context.target` is `editor`, `file`, `folder`, `tab`, `files` (multiple selection in the file tree) or the name of a Git menu location.
When the target has a file, `path` and `remote` are included. For a multiple selection they are two lists of equal length, `paths` and `remote`. The target of a project menu is the project folder, and `target` is `folder`.
When an action applies to a tab of the plugin's own page, `context` also carries `plugin`, `page` and `tab`. Such an action can be declared as one that modifies the document through the `edits` of `winc/setDirty`,
and Winc then sends `version` with the action. See [Page Events and Focus](/docs/code-plugins/events.md) and [File Pages](/docs/code-plugins/file-pages.md).

## Git menu

Besides files, folders, tabs, the editor area and projects, the `where` of a menu can also be an object in the Git view, including `commit`, `change` (a changed file in the commit view), `branch`, `tag`, `stash` and `repository`.
When the target is a `main:` action, `context.target` is that location name, and the context carries the repository root `repository` (`{path, remote}`) and the object's own fields. For example, a commit has its full commit hash `commit` and its message `subject`,
a branch has its short name `branch` and `remoteBranch` for whether it is a remote branch, a tag has the tag name `tag`, a stash has its name `stash` (for example `stash@{0}`) and `subject`, and a changed file may also carry `commit` and `staged`.
For the full definition of each field, see [Protocol](/docs/code-plugins/protocol.md).

## Patterns for handling actions

An action is a notification and has no response. After receiving one, a plugin usually does some of the following. For the messages involved, see [Reading and Writing Files](/docs/code-plugins/files.md), [Text Documents](/docs/code-plugins/documents.md), [Other Capabilities](/docs/code-plugins/capabilities.md), [Colors and Change Markers](/docs/code-plugins/decorations.md) and [Protocol](/docs/code-plugins/protocol.md).

- Use the path in `context` to decide the target, and use `winc/readFile` or `winc/getEditor` to get the content.
- Use `winc/run` to run an external program, and use `winc/showPick` or `winc/showInput` to ask the user for parameters.
- Use `winc/notify` to report the result, use `winc/setStatus` to show progress, and use `winc/setFileMarks` or `winc/setLineMarks` to mark the affected files and lines.

The plugin below adds an item to the project's context menu, runs `cargo test` and shows the result in the status bar.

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
      { "command": "main:acme.tests.run", "where": ["project"], "title": "Run Tests" }
    ]
  }
}
```

```text
Winc → plugin  {"jsonrpc":"2.0","method":"winc/action","params":{"action":"run","context":{"source":"menu","target":"folder","path":"/work/demo","remote":null}}}
plugin → Winc  {"jsonrpc":"2.0","method":"winc/setStatus","params":{"id":"tests","text":"Tests running"}}
plugin → Winc  {"jsonrpc":"2.0","id":1,"method":"winc/run","params":{"argv":["cargo","test"],"cwd":{"path":"/work/demo"},"timeout":300}}
Winc → plugin  {"jsonrpc":"2.0","id":1,"result":{"code":0,"stdout":"...","stderr":"...","stdoutTruncated":false,"stderrTruncated":false,"timedOut":false}}
plugin → Winc  {"jsonrpc":"2.0","method":"winc/setStatus","params":{"id":"tests","text":"Tests passed","tooltip":"cargo test exit code 0"}}
```

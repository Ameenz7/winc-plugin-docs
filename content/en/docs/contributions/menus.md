---
title: "Menus"
weight: 110
---

Each entry in `menus` adds a command target to a context menu, the project menu or a menu in the Git view.

| Field | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| `command` | string | Yes | The command target, see [Command Targets](/docs/manifest/targets.md) |
| `where` | string array | Yes | Where it appears, at least one item, without duplicates |
| `title` | string | No | The text shown in the menu |
| `icon` | string | No | The icon to the left of the text, which must be a built-in icon `winc:<name>` |
| `position` | string | No | The position of the entry relative to built-in menu items, `"start"` or `"end"`, `"end"` by default, see [Ordering](#ordering) |
| `when` | object | No | The display condition, see [Conditions](/docs/manifest/when.md) for the fields |

- When `title` is not written, a plugin command shows its title, a built-in command shows its name in the command
  palette, a snippet shows the snippet name, and a dialog shows the dialog title.
- `icon` accepts only built-in icons, with the same names as for buttons, see [Buttons](/docs/contributions/buttons.md#icons).
  When it is written as a file path or an unknown name, the entry is discarded and reported. The icon is drawn to the
  left of the text, with the same size and color as the icons of built-in menu items.

## Locations in files and the editor area

| `where` | Menu |
| ------- | ---- |
| `"file"` | The context menu of a file in the file tree |
| `"folder"` | The context menu of a folder in the file tree, and the blank area of the file tree (the project folder) |
| `"tab"` | The context menu of a document tab in the tab bar |
| `"editor"` | The context menu of the editor area |
| `"selection"` | The context menu of the editor area when there is a non-empty selection |
| `"project"` | The project menu at the project name at the top of the sidebar |

- A snippet can only be used with `"editor"` and `"selection"`. When there is a selection, the snippet receives the
  selected text as `TM_SELECTED_TEXT`, which can be used to wrap the selected content.
- Entries for `"project"` form their own group in the project menu, above "Close Folder" or "Close Project", which
  suits commands that act on the whole project, such as publishing a repository or opening a pull request. The target
  of the command is the project folder, and variables are the same as when a `"folder"` menu is used on the project
  folder in the file tree. They are not shown when no folder is open.
- The menu of the editor area merges the entries of `"editor"` and `"selection"`, and an entry that declares both
  appears only once.

## Git menus

`where` can also be an object in the Git view. Commands run from these menus can use `${git:...}` variables, see
[Variables](/docs/manifest/variables.md#git-variables).

| `where` | Menu | Available Git variables |
| ------- | ---- | --------------- |
| `"commit"` | The context menu of a commit in the Git log, file history and commit views | `${git:repository}`, `${git:commit}` |
| `"change"` | A changed file in the commit view, and a file in the file list of a commit | `${git:repository}`, and also `${git:commit}` when the file belongs to a commit |
| `"branch"` | The menu of a branch | `${git:repository}`, `${git:branch}` |
| `"tag"` | The menu of a tag | `${git:repository}`, `${git:tag}` |
| `"stash"` | The menu of a stash | `${git:repository}`, `${git:stash}` |
| `"repository"` | The menu of a repository in the commit view | `${git:repository}` |

- The object of `"change"` is a file, and `${file:...}` describes this file. When several files are selected in the
  commit view, the menu acts on the whole selection and plugin menu items are not listed. When comparing two versions,
  the file does not belong to a single commit, and `${git:commit}` has no value.
- Other Git objects are not files, so commands that reference `${file:...}` are unavailable in these menus.
- A menu item is shown only when every Git variable that its command references has a value in that menu. For
  example, a command that references `${git:branch}` appears only in the `"branch"` menu.
- A snippet cannot be used in Git menus. When the target is a `main:` action of a code plugin, the information about
  the object is passed to the plugin process with `winc/action`, see
  [Actions of code plugins](/docs/code-plugins/actions.md#git-menu).

The following plugin adds "View in Browser" to the context menu of a commit and uses the GitHub CLI to open the
commit that was clicked.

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
        "title": "View Commit in Browser",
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
        "title": "View in Browser",
        "when": { "gitHosts": ["github.com"] }
      }
    ]
  }
}
```

`browse-commit` references `${git:commit}`, so it does not appear in the command palette and can only be run from a
commit menu.

## The clicked object

A plugin command run from a context menu takes the clicked object as the current file.

| Location | `${file:path}` and `${file:dir}` | `${file:name}` and `${file:stem}` | Line and column of the cursor and selection |
| ---- | ------------------------------- | -------------------------------- | ------------------ |
| `"file"`, `"tab"` | The file and the folder that contains it | The file name of the file | The cursor and selection of that document when the file is open in the current editor |
| `"folder"`, `"project"` | Both are the folder | The name of the folder | Unavailable |
| `"editor"`, `"selection"` | The current document, the same as in the command palette | The current document, the same as in the command palette | The cursor and selection of the current document |
| `"change"` | The changed file and the folder that contains it | The file name of the file | Unavailable |

When a required value is unavailable, the entry does not appear in that menu, the same rule as in the command palette.
`${selection:text}` takes the selection of that document, and there is no selection when running on a folder or on
several files.

## Multiple selection

When several items are selected in the file tree, only entries whose command references `${files:paths}` or
`${files:names}` and does not reference `${file:...}` are shown.

- Each selected item must be of a kind listed in `where` (`"file"` or `"folder"`) and satisfy the `when` of the entry.
- The entries are not shown when more than 1000 items are selected.
- Snippets, dialogs and built-in commands do not appear with multiple selection.

## Display conditions

An entry is shown only when the command it runs is available, so the `when` that a plugin command writes for itself
also applies to the menu item. When the condition is the same as the command's, there is no need to repeat it in the
menu, and the `when` of the menu only needs to state conditions narrower than the command's. When `when` is not
written, the entry is shown whenever the command is available.

`when` is evaluated against the clicked object. A folder has no extension and no language, so a condition that uses
`languages` or `extensions` on a folder is not met. For a full description of the fields, see
[Conditions](/docs/manifest/when.md).

## Ordering

- Entries whose `position` is `"end"` or omitted are placed after the built-in menu items, and entries whose
  `position` is `"start"` are placed before them. In the `"project"` menu, `"end"` entries are still placed above
  "Close Folder" or "Close Project". When `position` is neither `"start"` nor `"end"`, the entry is invalid and
  reported.
- Each of the two groups is separated from the adjacent built-in menu items by a separator. Within a group, entries
  are sorted by plugin name, and within one plugin by their order in the manifest.
- When a group has no more than 3 matching entries, they are listed directly, and when it has more than 3, they are
  collected into a submenu. The `"start"` and `"end"` groups are counted separately and each is collected into its own
  submenu. When the entries all come from one plugin, the submenu is named after the plugin, and when they come from
  several plugins, it is named "Plugins".
- When a menu opens, it only compares conditions that were prepared in advance. It reads no files and starts no
  programs.

## Minimal example

The following plugin adds "Export to PDF" to the context menus of Markdown files and the editor area.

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

Right-click an unopened `.md` file in the file tree and choose Export to PDF. The file that was clicked is exported, not
the current document.

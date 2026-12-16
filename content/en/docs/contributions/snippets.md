---
title: "Snippets"
weight: 70
---

Each entry in `snippets` provides one snippet file for one language.

| Field      | Type   | Required | Description                                                                         |
| ---------- | ------ | -------- | ----------------------------------------------------------------------------------- |
| `language` | string | Yes      | A built-in or plugin-defined language identifier. `"*"` means all languages         |
| `path`     | string | Yes      | Relative path of the snippet file                                                   |

## Snippet files

Snippet files use the VS Code snippet file format, so existing snippet files work as they are. Files are read as
JSONC, which allows comments and trailing commas. The top level is an object. Each key is a snippet name and each
value contains the following fields.

| Field         | Type                | Required | Description                                                                          |
| ------------- | ------------------- | -------- | ------------------------------------------------------------------------------------ |
| `prefix`      | string or string array | Yes   | The prefix that triggers the snippet                                                 |
| `body`        | string or string array | Yes   | The snippet body. An array is joined line by line                                    |
| `description` | string or string array | No    | The description shown in the description card                                        |
| `scope`       | string              | No       | Comma-separated language identifiers that further limit the languages the snippet applies to |

`isFileTemplate` and other fields are ignored.

```jsonc
{
  // Function
  "Function": {
    "prefix": ["fn", "func"],
    "body": [
      "fn ${1:name}(${2}) {",
      "\t$0",
      "}"
    ],
    "description": "Function definition"
  }
}
```

## Body syntax

The body uses the snippet syntax of LSP and VS Code.

| Syntax                         | Meaning                                                                                  |
| ------------------------------ | ---------------------------------------------------------------------------------------- |
| `$1`, `${1}`                   | A tab stop, visited in numeric order                                                     |
| `$0`                           | The final cursor position, the end of the snippet if absent                              |
| `${1:text}`                    | A placeholder with default text. It can be nested, for example `${1:a ${2:b}}`           |
| `${1\|a,b,c\|}`                | A choice, selected from the completion list when the tab stop is reached                 |
| `$NAME`, `${NAME:default}`     | A variable, see the table below                                                          |
| `${1/regex/format/flags}`      | Transforms the text of the tab stop with a regular expression when you leave it          |
| `${NAME/regex/format/flags}`   | Transforms the value of a variable with a regular expression                             |
| `\$`, `\}`, `\\`               | A literal `$`, `}` and `\`. Choices also accept `\,` and `\|`                            |

When the same number appears more than once, the occurrences mirror each other, and editing one updates the rest.
The format of a transform supports `$1`, `${1}`, `${1:/upcase}`, `/downcase`, `/capitalize`, `/camelcase`,
`/pascalcase`, `${1:+if-set}`, `${1:-if-unset}` and `${1:?if-set:if-unset}`. The flags support `g`, `i`, `m` and `s`.

The available variables are as follows.

| Variable | Value |
| -------- | ----- |
| `TM_SELECTED_TEXT` | The selected text |
| `TM_CURRENT_LINE`, `TM_CURRENT_WORD` | The current line, the word at the cursor |
| `TM_LINE_INDEX`, `TM_LINE_NUMBER` | The 0-based and 1-based line number |
| `TM_FILENAME`, `TM_FILENAME_BASE` | The file name, the file name without its extension |
| `TM_DIRECTORY`, `TM_FILEPATH`, `RELATIVE_FILEPATH` | The directory of the file, the full path, the path relative to the project |
| `WORKSPACE_NAME`, `WORKSPACE_FOLDER` | The project name, the project path |
| `CLIPBOARD` | The clipboard text |
| `CURRENT_YEAR`, `CURRENT_YEAR_SHORT`, `CURRENT_MONTH`, `CURRENT_MONTH_NAME`, `CURRENT_MONTH_NAME_SHORT`, `CURRENT_DATE`, `CURRENT_DAY_NAME`, `CURRENT_DAY_NAME_SHORT`, `CURRENT_HOUR`, `CURRENT_MINUTE`, `CURRENT_SECOND`, `CURRENT_SECONDS_UNIX`, `CURRENT_TIMEZONE_OFFSET` | The local date and time, with month and day names in English |
| `RANDOM`, `RANDOM_HEX`, `UUID` | A 6-digit random number, a 6-digit random hexadecimal number, a version 4 UUID |
| `LINE_COMMENT`, `BLOCK_COMMENT_START`, `BLOCK_COMMENT_END` | The comment symbols of the current language |

An unknown variable is inserted as a placeholder with its name. A known variable with no value uses its default text,
or is empty if there is no default text.

## Insertion and navigation

- Lines after the first keep the indentation of the line where the snippet is inserted, and a leading `\t` becomes
  the indentation unit of the document.
- Insertion is one undo step. With multiple cursors, each cursor gets its own copy.
- After insertion, the first tab stop is selected. Tab moves to the next one and Shift+Tab to the previous one.
  The session ends when `$0` is reached.
- The session also ends when you press Esc, click or move the cursor outside the snippet, or undo the insertion.
  While the completion list is open, the first Esc only closes the list.
- When a snippet is inserted inside a snippet, the tab stops of the inner one are visited first, then those of the
  outer one.
- With Vim enabled, the editor is in insert mode after insertion.

## Ways to use snippets

- **Completion list.** When the word before the cursor is the beginning of a snippet prefix, the snippet appears in
  the completion list, labeled "Snippets". With a language server, snippets are merged with its candidates.
  Without one, they are shown on their own. The description card shows the description and the expanded body.
  Accepting a snippet replaces the prefix you have typed. A prefix can contain `-` and `.`, for example
  `compose-service`, and the snippet stays in the list after you type either character.
- **Command palette.** "Insert Snippet…" lists all snippets of the current language. You can search by name, prefix,
  description and plugin name.
- **Keybindings, menus and buttons.** Refer to a snippet as `snippet:<plugin id>.<snippet name>`, see
  [Command targets](/docs/manifest/targets.md#snippets). A keybinding can also write the body directly, see
  [Keybindings](/docs/contributions/keybindings.md).

## Behavior

- Snippet files are read in the background together with the plugin. Each file is parsed once, and a prefix index is
  built per language. Completion only searches that index.
- The path rules for snippet files are the same as for other plugin files. The size limit is 64 KiB.
- When a file cannot be read or is not valid JSONC, the plugin page names the file and the line. When a single
  snippet is invalid, only that snippet is dropped, and the other snippets in the same file keep working.
- Snippet files of a development plugin take effect as soon as they are saved. When a plugin is turned off, its
  snippets are removed.
- Snippet files for different languages can use the same snippet name, and their bodies do not affect each other.
  `snippet:<plugin id>.<snippet name>` inserts the body that matches the language of the current document, falls back
  to the body in the `"*"` file, and inserts nothing if neither exists. When a snippet with the same name is defined
  more than once in one language, only the first is used, and the plugin page notes it.
- A snippet name can contain `.`, so the identifier and snippet name of different plugins can form the same
  `snippet:` identifier, for example snippet `b.c` of plugin `a` and snippet `c` of plugin `a.b`. In that case the
  plugin whose identifier comes later in lexicographic order reports "Another plugin already provides … in snippets".
  Its snippet still appears in completion but cannot be referenced by that identifier.

## Minimal example

```jsonc
{
  "id": "acme.rust-snippets",
  "name": "Rust snippets",
  "version": "1.0.0",
  "winc": ">=0.3.601",
  "contributes": {
    "snippets": [
      { "language": "rust", "path": "snippets/rust.json" },
      { "language": "*", "path": "snippets/common.json" }
    ]
  }
}
```

`snippets/rust.json` is the example in [Snippet files](#snippet-files). Type `fn` in a Rust document, and the completion
list shows the snippet while the description card shows the description and a preview of the body.

![Snippet in the completion list](/images/g59-snippet-completion.png)

Accepting the completion inserts the snippet and selects the first placeholder, `name`. Press Tab to move to the
next position.

![Snippet after insertion](/images/g59-snippet-inserted.png)

## User and project snippets

You can put your own snippet files in two places. They replace or hide plugin snippets by snippet name. Installing,
updating and removing plugins never changes these two places.

| Location                                  | Description                                          |
| ----------------------------------------- | ---------------------------------------------------- |
| `<config folder>/snippets/<language id>.json` | User snippets, used for all projects             |
| `<project>/.winc/snippets/<language id>.json` | Project snippets, which can be shared with the repository |

- The config folder is the folder that contains `config.json`. The file name is the language identifier, for example
  `rust.json` or `cpp.json`, and `all.json` is used for all languages.
- The file format is the same as for plugin [snippet files](#snippet-files). In addition, a key whose value is `null`
  hides snippets with the same name in plugins and in lower-priority files.
- Within one language, snippets are compared by name. From highest to lowest priority they are project snippets,
  user snippets and plugin snippets, and within one location the language file takes priority over `all.json`.
  A snippet with the same name replaces the prefix, body and description of the existing one. The completion list and
  the snippet panel show a single entry, and its source is shown as "Project snippet" or "User snippet". Snippets
  with different names are listed after plugin snippets.
- A keybinding that refers to `snippet:<plugin id>.<snippet name>` inserts the body of a user or project snippet with
  the same name in the current language. A snippet hidden with `null` does not appear in the completion list or the
  snippet panel, and the keybinding still inserts the plugin's body.
- They are read only when the plugins module is on. They are read when a project is opened. Project snippets update
  with the file watcher, and user snippets update after you save in the editor or when the window regains focus.
  Files that have not changed are not parsed again. Remote and WSL projects are read in the same way. A folder that
  does not exist is not read.
- Project snippets come from the repository, so they are not read when `.winc`, `snippets` or a snippet file in it is
  a symbolic link. Each file is at most 1 MiB, and at most 256 files are read per location. After you save in the
  editor, invalid files and snippets are shown as a notice, and the remaining snippets keep working. A file whose name
  is neither a language identifier of this window nor `all`, for example `pyhton.json`, is also shown as a problem,
  and its snippets are not used.

"Edit Snippets" in the command palette opens the user snippet file for the language of the current document, and
"Edit Project Snippets" opens the project snippet file. It is available only when a project is open. If the file does
not exist, it is created with `{}` and the cursor is placed between the braces.

When the cursor is at the end of the input box of the snippet panel, press the right arrow key, or right-click a row
in the snippet panel or a snippet in the completion list. The menu that opens contains "Customize Snippet" and
"Customize in Project".

- "Customize Snippet" appends the name, prefix, body and description of the snippet to the end of the user snippet
  file for the current language, with the body written as an array of lines. The file is then saved and opened, and the
  cursor is placed on that entry. When the file has unsaved changes in the editor, the entry is only added and the
  file is not saved.
- Snippets that apply to all languages, that is, plugin snippets whose `language` is `"*"` and that have no `scope`
  and snippets in `all.json` that have no `scope`, are written to `all.json`.
- When the file already has an entry with the same name, the file is not changed. It is only opened with the cursor
  on that entry. Existing entries, comments and formatting stay unchanged.
- "Customize in Project" writes to the project snippet file. It appears only when a project is open.

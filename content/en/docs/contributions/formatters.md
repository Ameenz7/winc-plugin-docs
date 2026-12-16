---
title: "Formatters and Fixers"
weight: 60
aliases:
  - "/docs/contributions/fixers/"
---

Each entry in `formatters` specifies a formatting command for a language, and each entry in `fixers` specifies an
automatic fix command for a language. The two have the same fields and the same command conventions, and every entry
must be covered by a process permission.

## Formatters

| Field          | Type         | Required | Description                                                    |
| -------------- | ------------ | -------- | -------------------------------------------------------------- |
| `language`     | string       | Yes      | The identifier of a built-in language or a plugin-defined language |
| `command`      | string       | Yes      | The formatting command line, see [Command conventions](#command-conventions) |
| `platforms`    | string array | No       | The platforms the command can run on, the same as for language servers |
| `formatOnSave` | boolean      | No       | When `true`, "Format on Save" is on by default for that language |
| `localBin`     | string array | No       | Project folders searched for the program before `PATH`, see [Programs in the project](#programs-in-the-project) |
| `when`         | object       | No       | Decides whether to use the entry based on plugin settings, with the same rules as for [language servers](/docs/contributions/language-servers.md#enabling-by-setting) |

## Command conventions

A formatting command follows the same conventions as the `format.commands` setting.

- Winc writes the content of the document in the editor to the standard input of the command and replaces the
  document content with the standard output of the command. When the command exits with a nonzero status, the
  document is not modified and Winc shows an error.
- The command line does not go through a shell and is split on whitespace. A leading `~/` in an argument is replaced
  with the user's home folder.
- The following placeholders can be used in the command line.

| Placeholder                      | Replaced with                                                 |
| -------------------------------- | ------------------------------------------------------------- |
| `{file}`, `${file:path}`         | The full path of the file being formatted                     |
| `{rust-edition}`                 | The Rust edition of the crate that the file belongs to        |
| `{start-line}`, `{end-line}`     | The numbers of the first and last lines when formatting a selection, starting at 1 |
| `{end-column}`                   | The end column of the last line of the selection, starting at 1 |
| `{start-offset}`, `{end-offset}` | The start and end offsets of the selection in the content, counted in UTF-16 code units |

- `${file:path}` is written the same way as in plugin commands and is equivalent to `{file}` here. Other variables of
  plugin commands cannot be used in formatting commands.
- When `{file}` is passed as the value of an option (for example `--stdin-filepath {file}`), the command uses it to
  infer the syntax and find the configuration, and the content still comes from standard input. When `{file}` is
  passed as a standalone argument (for example `gofmt {file}`), the command reads the file on disk rather than the
  content in the editor, so the former form should be preferred.
- "Format on Save" also uses the plugin's formatting command.

## Programs in the project

When the program in a command is written as a bare name, Winc searches the project first and then `PATH`. By default
it starts from the folder of the file being formatted and goes up level by level, checking `node_modules/.bin`,
`.venv/bin` and `venv/bin` at each level, or `node_modules/.bin`, `.venv/Scripts` and `venv/Scripts` on Windows. When
an entry has `localBin`, the listed folders are checked instead.

```jsonc
"formatters": [
  { "language": "javascript", "command": "prettier --stdin-filepath {file}", "localBin": ["node_modules/.bin"] },
  { "language": "python", "command": "ruff format --stdin-filename {file} -", "localBin": [".venv/bin"] }
]
```

- `localBin` has at most 8 items. Each item is a relative path separated by `/` that must follow the
  [path rules](/docs/start/layout.md#path-rules) and cannot contain variables. Each item is relative to each level the
  search passes through, so programs installed at an upper level of a monorepo can also be found.
- The search happens on the host where the file lives. A WSL project is searched inside the distribution and a remote
  project on the remote host, and all levels are queried in one round.
- When `localBin` is written, on Windows `<program>.exe`, `<program>.cmd` and `<program>.bat` are tried in turn, and a
  folder whose last segment is `bin` is also searched as `Scripts`. So `prettier` finds
  `node_modules/.bin/prettier.cmd`, and `.venv/bin` also finds programs in a Windows virtual environment. A search in
  `PATH` still recognizes only `.exe`, following [Permissions](/docs/manifest/permissions.md#override-rules).
- A program found in the project comes from the project itself. Before the first run, the user is asked to confirm it,
  as with formatting commands in settings, and the choice is remembered for the level where the program was found.
  When the user does not allow it, a program with the same name is searched for in `PATH` instead.
- Process permissions are judged by program name, whether the program is found in the project or in `PATH`.

## Format on save by default

When an entry has `"formatOnSave": true`, documents of that language are formatted before saving by default.

```jsonc
"formatters": [{ "language": "zig", "command": "zig fmt --stdin", "formatOnSave": true }]
```

- It takes effect only when this entry is the formatting command that the language actually uses. When an entry does not
  take effect because it lost a conflict, its permissions do not cover it, or a setting it references is unavailable,
  its `formatOnSave` does not take effect either. It also does not take effect when the user or the project has set
  its own formatting command for the language (`format.commands`), because a plugin does not turn on format on save
  for a user's own command.
- When an entry has `platforms`, it is judged by the platform of the file, and for files in WSL and SSH projects by
  the platform of the remote side.
- When the user's `config.json` or the project configuration sets `format.onSave`, the setting wins, and languages in
  `format.onSaveExclude` are not formatted. When `"editor": { "formatOnSave": ... }` is written for the language in
  `languages`, the value there wins, see [Language Definitions](/docs/contributions/language-definitions.md#editor-defaults).
- When the user has not set `format.onSave`, the "Formatting" toggle under the on-save section of
  "Settings → Formatting" is shown as on, and its description lists the languages for which plugins turned it on.
  Turning the toggle off writes `false`, which turns it off for all languages, and the description notes which plugin
  defaults no longer apply. "Reset" returns to the per-plugin behavior.
- `formatOnSave` can only be written in formatter entries. When written in a language server or fixer entry, it is
  reported as an unknown field.
- The "Format on Save" row in the "Provides" group of the plugin settings page lists the languages that have
  `"formatOnSave": true`, see [Enabling and Approving](/docs/usage/enable-approve.md#plugin-states).

## Fixers

An entry in `fixers` usually calls the automatic fix feature of a lint tool, and corresponds to the
`format.fixCommands` setting.

- Apart from `formatOnSave`, the fields are the same as for formatters, including `localBin` and `when`, and the
  command conventions are the same.
- A fix may change the behavior of the program.
- When "Fix Problems" under on-save in "Settings → Formatting" is on, fixing runs before formatting.

```jsonc
{
  "id": "acme.ruff",
  "name": "Ruff fixer",
  "version": "1.0.0",
  "winc": ">=0.3.601",
  "permissions": [{ "kind": "process", "command": "ruff" }],
  "contributes": {
    "fixers": [
      { "language": "python", "command": "ruff check --fix --stdin-filename {file} -" }
    ]
  }
}
```

Before and after "Fix Problems" is run on the following file, Ruff removes the unused import, and the status bar reports
the result of the fix.

![Before the fix](/images/g56-ruff-before.png)

![After the fix](/images/g56-ruff-after.png)

## Minimal example

```jsonc
{
  "id": "acme.zigfmt",
  "name": "Zig formatter",
  "version": "1.0.0",
  "winc": ">=0.3.601",
  "permissions": [{ "kind": "process", "command": "zig" }],
  "contributes": {
    "formatters": [{ "language": "zig", "command": "zig fmt --stdin" }]
  }
}
```

In "Settings → Formatting", the Zig row notes that it comes from this plugin.

![Plugin entry in the formatting settings](/images/g55-formatters.png)

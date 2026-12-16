---
title: "Command-Line Tool"
weight: 50
---

The `winc` executable has a `plugin` subcommand for creating, checking and packaging plugins. It opens no window
when it runs.

```text
winc plugin new [--code] <plugin id> [-o folder]
winc plugin check [folder]
winc plugin pack [folder] [-o file.zip]
winc plugin import-vscode <extension folder> [-o output folder]
```

- When no folder is given, the current folder is used.
- When the current folder contains a file or folder named `plugin` and what follows is not one of the four commands
  above, `winc plugin` is still handled as opening that file or folder.
- When run in the Windows Command Prompt or PowerShell, the output is written to that console.

## Output language

The output language is taken from the first non-empty value of the environment variables `LC_ALL`, `LC_MESSAGES` and
`LANG`. For example, with `LANG=zh_CN.UTF-8` the output is in Chinese, and with the value `C` or `POSIX` the output
is in English. When none of these variables is set, or they name a language Winc does not have, the system language
is used. On macOS this is the preferred language in system settings, and on Windows it is the display language. Set
`LC_ALL` when CI needs a fixed output language.

## new

`new` generates the same plugin folder as "New Plugin". See
[Your First Plugin](/docs/start/first-plugin.md#create-a-plugin).

- When `-o` is not given, it writes to a folder named after the plugin id in the current folder.
- The plugin name is derived from the part of the id after the last `.`, split at `-` and `_`, with each word
  capitalized. For example, `acme.zig-tools` gives `Zig Tools`, which can be changed in the language files. When this
  part has no usable words (for example `acme._`), the name is the full id.
- After generating, it runs `check` on the folder and prints the result.
- With `--code`, a code plugin is generated. The folder contains the manifest, `locales/en-US.json`,
  `locales/zh-CN.json`, the main process script `main.py` that depends only on the Python 3 standard library,
  `OVERVIEW.md` and `CHANGELOG.md`. The manifest has one page, one tab bar button, one string setting and one
  keyboard action, and `winc` is set to the version of the Winc that runs the command. For packaging code plugins,
  see also [Localization, Icons and Packaging](/docs/code-plugins/packaging.md).

No folder is generated in the following cases.

- When the id is invalid, the usage is printed. An id may use only lowercase letters, digits, `.`, `-` and `_`, cannot
  end with `.`, and cannot start with a Windows device name such as `con`, `aux` or `com1`, for example `aux.tools`.
- `new` accepts only one plugin id, and extra arguments are an error.
- When the folder already exists and is not empty, no files are written and the exit code is 2.

`new` does not register a development plugin. In Winc, choose "Settings → Plugins → Add Plugin → Load Development
Plugin" to load it. See [Development Plugins](/docs/usage/dev-plugins.md#registering).

## check

`check` reads all files in the plugin folder in the same way as loading a development plugin, that is, the manifest,
language files, theme files, grammar rule files, snippet files and button icons, and compiles the grammar rules of
each language. Each problem is printed on one line, and the last line is a summary.

```text
plugin.json:6:3: warning: Ignored unknown key "color". The available keys are ...
themes/night.json: warning: ...
snippets/rust.json:3:1: error: ...
1 error, 2 warnings
```

When the position is known, the format is `<file>:<line>:<column>: <level>: <message>`, and otherwise
`<file>: <level>: <message>`. Paths are relative to the plugin folder. When only the line is known, the column is 1.

| Exit code | Meaning |
| ------ | ------------------------ |
| 0 | No errors, with possible warnings |
| 1 | There are errors |
| 2 | The plugin folder does not exist or cannot be read |

`check` reports the following kinds of problems.

- Manifest problems are the same as the live checks while editing `plugin.json`. See
  [Validation and Editor Support](/docs/manifest/validation.md#schema). They include menus, buttons, keybindings
  and dialog buttons that point to a command or dialog that does not exist, and a `requires` `install` that points to
  a command that does not exist.
- A `plugin.json` larger than 1 MiB is not read, and the error "plugin.json is larger than 1 MiB and can't be read."
  is reported.
- When a theme file, grammar rule file, grammar fragment, snippet file or button icon referenced by the manifest does
  not exist, the problem is reported on the field in `plugin.json` that writes the path.
- When a file in the plugin that a command, a command that lists candidate values or a process permission references
  with `${plugin:dir}/` does not exist, it is reported as an error at the string that references it. When the same
  file is referenced in several places, it is reported once for each. It is not reported when the reference is a
  folder or the path has a segment that starts with a dot (for example `.winc-bin/server`).
- A `%key%` that cannot be found in the language files is reported as a warning at each place in the manifest that
  uses it.
- When the top level of the plugin folder has `OVERVIEW.md` or `OVERVIEW.<language tag>.md`, any of them that is not a
  regular file, is larger than 64 KiB or is not valid UTF-8 text is reported as an error.

When the folder itself has no `plugin.json` but subfolders contain plugins, `check` checks each plugin by the rules in
[Multiple plugins in one source](/docs/usage/install.md#multiple-plugins-in-one-source). For each plugin it first prints one line
"Checking \<folder>", then its problems, and finally the summary of all plugins. When any subfolder cannot be read, the
exit code is 2.

`check` checks each plugin on its own. When the `extends` directive in a grammar rule file inherits a language from
another plugin, `check` reports that the inherited language cannot be found, while it works normally in Winc once both
plugins are turned on.

## pack

`pack` first runs `check` and prints its result. When there are errors, it does not package and the exit code is 1.

An archive holds only one plugin. When the folder itself has no `plugin.json` but subfolders contain plugins, `pack`
does not package and tells you to package each plugin folder separately, with exit code 1.

When there are no errors, the following files are written into the archive at its root.

- `plugin.json`.
- The language files in `locales/`.
- Files referenced by the manifest, that is, theme files, grammar rule files, grammar fragments, snippet files and
  button icons.
- Files inside the plugin that commands, commands that list candidate values and process permissions reference with
  `${plugin:dir}/`, for example scripts started by a command. See
  [Files referenced by commands](#files-referenced-by-commands).
- Top-level files whose names start with `README`, `CHANGELOG` or `LICENSE`, and the top-level `OVERVIEW.md` and
  `OVERVIEW.<language tag>.md`, matched case-insensitively.

The other rules are as follows.

- A file with the executable bit is recorded as executable in the archive and stays executable after installation on
  macOS and Linux. See [Installing, Updating and Removing](/docs/usage/install.md#archive-format).
- Files that start with a dot, symbolic links and other files are not packaged.
- When a file referenced by the manifest starts with a dot, goes through a symbolic link or is not a regular file,
  `pack` reports an error and stops. It also stops when two paths differ only in case, because such an archive
  cannot be installed.
- When `-o` is not given, the archive is written to `<id>-<version>.zip` in the current folder.
- Entries are sorted by path and modification times are fixed, so the same plugin folder always produces the same
  archive.

### Files referenced by commands

- `pack` looks at the `command` and `args` of `commands`, the `command` and `args` of the `discover` commands of
  settings and inputs, and the `command` and `args` of process permissions that have arguments or are written as a
  file inside the plugin, and takes the relative path after `${plugin:dir}/`.
- In a command line handed to a shell, the path ends at whitespace, quotes, backticks and shell operators
  (semicolon, pipe, `&`, `<`, `>`, parentheses) outside quotes, and inside quotes it ends at the matching quote. For
  a command with `"shell": false`, and for each item of `args`, the item is a single unit and the path extends to
  the end of the item.
- When a path contains other variables, contains `..`, is not a valid relative path or any segment starts with a dot,
  it is not treated as a reference and is not packaged. A file that starts with a dot (for example
  `.winc-bin/server`) only appears after the plugin is installed, so it is not packaged.
- When the reference is a folder, the folder is not packaged and no error is reported.
- When a referenced file does not exist, `check` reports an error and `pack` therefore does not package.

## import-vscode

`import-vscode` converts the parts of `contributes` in the `package.json` of a VS Code extension folder that can be
declared into a new Winc plugin folder. When `-o` is not given, it outputs to `<id>-winc` in the current folder. When
the output folder already exists and is not empty, it does not convert and the exit code is 2.

| VS Code contribution | Conversion result |
| ------------ | -------- |
| `snippets` | [Snippets](/docs/contributions/snippets.md). Snippets that use body syntax Winc does not support are skipped and noted |
| `languages` and language configuration files | A [file type](/docs/contributions/file-types.md) entry when the VS Code language id corresponds to a built-in Winc language, otherwise a [language definition](/docs/contributions/language-definitions.md) |
| `themes` | [Themes](/docs/contributions/themes.md) |

- The plugin id is a lowercase `<publisher>.<name>`, with invalid characters replaced by `-`. The name is taken from
  `displayName`, or from `name` when there is none. `%key%` text from `package.nls.json` is replaced with the English
  original.
- A language definition takes the extensions, file names, comments, quotes and bracket pairs, and indentation rules
  are converted only to `indentAfter`. Only single-segment extensions are supported, so for example `.acme.d` is
  skipped.
- A theme derives Winc's base colors and syntax colors from VS Code's color keys and scopes, and colors with
  transparency are blended with the background. `base` is the built-in theme with the same appearance whose
  background is closest. "Import VS Code Color Theme…" in "Settings → Appearance" uses the same rules.
- Other contributions such as `grammars`, `keybindings`, `commands` and `menus` are not converted and are listed at
  the end of the output.
- Only files inside the extension folder are read. Symbolic links that point outside the folder are skipped and noted.

After the conversion, `import-vscode` runs `check` on the output folder and prints the result. The exit code is the
same as for `check`, and is 2 when the extension folder cannot be read. Confirm the result one item at a time after
turning it on in Winc.

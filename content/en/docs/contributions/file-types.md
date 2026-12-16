---
title: "File Types"
weight: 20
---

An entry in `languages` whose `language` field is the identifier of an existing language adds file types to that
language.

| Field        | Type            | Required | Description                                                        |
| ------------ | --------------- | -------- | ------------------------------------------------------------------ |
| `language`   | string          | Yes      | Identifier of a built-in language or a language defined by a plugin |
| `extensions` | array of string | No       | Extensions without the leading dot, which can have multiple segments |
| `fileNames`  | array of string | No       | Full file names                                                    |
| `editor`     | object          | No       | Editor defaults for the language, see [Language Definitions](/docs/contributions/language-definitions.md#editor-defaults) |

- An extension contains no `/`, neither starts nor ends with `.`, and is compared case-insensitively. It can have
  multiple segments, for example `blade.php` and `d.ts`. The segments are separated by `.` and cannot be empty.
  An empty segment or a leading or trailing `.` makes the entry invalid.
- A file name matches when it ends with `.<extension>` and the part before the dot is not empty. `blade.php`
  matches `home.blade.php` but does not match `blade.php` or `.blade.php`.
- A file name contains no `/` and is compared case-sensitively.
- When the referenced language is neither a built-in language nor a language defined by an enabled plugin, the
  entry is discarded and reported when the plugin is enabled.

## Detection order

When a file is opened, Winc determines the language in the following order and takes the first result.

1. An extension in the user setting `editor.extensionLanguages`.
2. A full file name declared by a plugin.
3. A multi-segment extension declared by a plugin. If several match, the longest one wins.
4. A single-segment extension declared by a plugin.
5. The built-in file name and extension rules.
6. The interpreter in a first line starting with `#!`.
7. Plain text.

Multi-segment extensions are compared before single-segment ones, so one plugin can have `blade.php` detected as
Blade while `php` is still detected as PHP. Extensions in the user setting `editor.extensionLanguages` are
compared only against the last segment of the file name, and the multi-segment form is not supported there. When
the file types of a plugin change, open documents detect their language again.

## Minimal example

```jsonc
{
  "id": "acme.zon",
  "name": "ZON files",
  "version": "1.0.0",
  "winc": ">=0.3.601",
  "contributes": {
    "languages": [
      { "language": "zig", "extensions": ["zon"], "fileNames": ["build.zig.zon"] }
    ]
  }
}
```

`build.zig.zon` is detected as Zig and highlighted, and the status bar shows Zig.

![build.zig.zon detected as Zig](/images/g52-zon-as-zig.png)

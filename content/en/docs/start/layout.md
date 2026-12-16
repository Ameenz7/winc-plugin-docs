---
title: "Directory Layout and Paths"
weight: 30
aliases:
  - "/docs/organization/"
---

## Plugin folder

Installed plugins are in the `plugins` folder under the folder that contains the configuration file `config.json`.

| Platform | Path |
| ---- | ---- |
| macOS | `~/Library/Application Support/winc/plugins` |
| Windows | `%APPDATA%\winc\plugins` |
| Linux | `$XDG_CONFIG_HOME/winc/plugins`, or `~/.config/winc/plugins` when it is not set |
| Windows portable | `data\plugins` next to the executable |

When the plugin folder does not exist, Winc reports no error and creates it when the first plugin is installed.
"Open Plugins Folder" in the "Add Plugin" menu opens it in the system file manager.

Besides the plugin folder, users can also register development plugin folders at any location. See
[Development Plugins](/docs/usage/dev-plugins.md).

## File structure of a plugin

```text
plugins/
└── acme.zig/
    ├── plugin.json
    ├── OVERVIEW.md
    ├── CHANGELOG.md
    ├── locales/
    │   ├── en-US.json
    │   └── zh-CN.json
    └── themes/
        └── night.json
```

- Each subfolder of the plugin folder is a plugin. Regular files in the plugin folder and symbolic links that point
  to folders are ignored.
- Each plugin folder must directly contain the regular file `plugin.json`. The file cannot be a symbolic link and
  must be no larger than 1 MiB.
- The name of the plugin folder does not have to match the plugin id. Winc identifies a plugin by the `id` in its
  manifest. A plugin installed through the settings page is stored in a folder named after its id.
- The optional `locales/` folder holds translations of interface text. See
  [Localization](/docs/manifest/localization.md).
- The optional `OVERVIEW.md`, `README.md` and `CHANGELOG.md` are the introduction, the description and the release
  notes, and can be viewed in the plugin details. See [Publishing](/docs/usage/publish.md#checks-before-publishing).
- The locations of the other files are determined by the manifest, for example theme files, grammar files, snippet
  files and icons.

The following names are used by Winc, and plugins must not use them.

- A folder whose name starts with `~winc-plugin-` is a temporary folder used during installation and is ignored.
- The file `.winc-plugin-lock` is the lock file used during installation and removal. Do not delete or modify it.
- `.winc-bin` in the plugin folder holds the precompiled programs that Winc downloads for code plugins. See
  [Localization, Icons and Packaging](/docs/code-plugins/packaging.md#prebuilt-programs).

## Path rules

Every path in the manifest that points to a file inside the plugin must follow these rules.

- It is relative to the plugin folder and uses `/` as the separator, never `\`.
- It does not start with `/`, does not contain `..` and does not contain empty segments.
- No segment ends with `.` or a space, or contains control characters or any of `\ : < > " | ? *`.
- No segment uses a reserved Windows name, that is, `con`, `prn`, `aux`, `nul`, `com1` through `com9`, and `lpt1`
  through `lpt9`. The part of a segment before its first dot is subject to the same restriction, so `con.json` is
  invalid.
- After symbolic links are resolved, it still lies inside the plugin folder.

These rules ensure that the same plugin behaves the same way on macOS, Windows and Linux.

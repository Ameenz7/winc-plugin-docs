---
title: "Your First Plugin"
weight: 20
---

This page builds a working declarative plugin from scratch. Winc can generate a complete example plugin, and you
modify it from there. For a code plugin with pages, see the [Code plugin tutorial](/docs/code-plugins/tutorial.md).

## Turn on the plugin module

The plugin feature is an optional module and is off by default. Turn on "Plugins" in "Settings → Module", and the
"Plugins" page then appears in settings.

## Create a plugin

The following three methods generate the same plugin folder.

- In "Settings → Plugins", open the "Add Plugin" menu and choose "New Plugin".
- In the command palette, run "Plugins: New Plugin…".
- In a terminal, run `winc plugin new <plugin id>`. See [Command-Line Tool](/docs/usage/cli.md#new).

The first two methods open a dialog. Fill in the following three rows and click "Create".

| Row | Description |
| -- | ---- |
| Plugin ID | The `id` of the new plugin, for example `acme.tools`. For the rules see [Basic Fields](/docs/manifest/fields.md#id) |
| Name | The display name of the new plugin |
| Location | The folder that will contain the plugin folder. Defaults to the user's home folder. The plugin folder is `<location>/<id>` |

If the plugin folder already exists and is not empty, Winc refuses to create it and explains in the dialog. If
writing fails partway, the files already written are deleted, and you can retry directly after fixing the problem.

After creation, Winc registers the folder as a [development plugin](/docs/usage/dev-plugins.md) and opens
`plugin.json` in the editor. A folder created with the command line is not registered automatically. Choose
"Load Development Plugin" in the "Add Plugin" menu and then select that folder.

## Generated content

```text
acme.tools/
├── plugin.json
├── OVERVIEW.md
├── CHANGELOG.md
├── icons/
│   └── git-status.svg
└── locales/
    ├── en-US.json
    └── zh-CN.json
```

The generated manifest is shown below. The lower bound of `winc` is the Winc version used at creation.

```jsonc
{
  "$schema": "https://winc.si/schema/plugin.schema.json",
  "id": "acme.tools",
  "name": "%plugin.name%",
  "description": "%plugin.description%",
  "version": "0.1.0",
  "winc": ">=0.3.601",
  "permissions": [{ "kind": "process", "command": "git" }],
  "contributes": {
    "commands": [
      {
        "id": "git-status",
        "title": "%command.git-status%",
        "command": "git",
        "args": ["status", "--short", "--branch"],
        "in": "terminal",
        "when": { "projectFiles": [".git"] }
      }
    ],
    "buttons": [
      {
        "command": "git-status",
        "where": "toolbar",
        "title": "%command.git-status%",
        "icon": "icons/git-status.svg"
      }
    ]
  }
}
```

This manifest uses a few of the most common items.

- `permissions` requests permission to run `git`. Every contribution that starts a program must be covered by a
  permission. See [Permissions](/docs/manifest/permissions.md).
- `commands` declares a command that runs `git status --short --branch` in the terminal. See
  [Commands](/docs/contributions/commands.md).
- The command's `when` restricts it to projects that contain `.git`. See [Conditions](/docs/manifest/when.md).
- `buttons` adds a button that runs this command to the plugin bar. The button is shown according to the command's
  condition, so it appears only in Git projects. See [Buttons](/docs/contributions/buttons.md).
- The name, description and command title are written in `locales/en-US.json` and `locales/zh-CN.json`, and the
  manifest refers to them with `%key%`. See [Localization](/docs/manifest/localization.md).
- `OVERVIEW.md` is the introduction of the plugin and `CHANGELOG.md` is its release notes. See
  [Publishing](/docs/usage/publish.md#checks-before-publishing).

`git` is provided under the same name on macOS, Linux and Windows, so the example runs on all three platforms.

## Enable and approve

The new plugin appears under "Installed" in "Settings → Plugins" with a "Development" badge, and it is off by
default. When you turn on its switch, Winc lists the permissions the plugin requests and asks you to confirm. The
plugin's contributions take effect only after you confirm. See [Enabling and Approving](/docs/usage/enable-approve.md).

After it is on, in a Git project you can see the button on the plugin bar, and the command is also in the command
palette.

## Edit and debug

1. Add contributions one by one in `plugin.json`. After you save, Winc rereads the plugin within about 0.2 seconds
   and applies it in all windows. No restart is needed.
2. While you edit the manifest, Winc checks the content and completes fields as you type. See
   [Validation and Editor Support](/docs/manifest/validation.md).
3. After saving, check the problems listed in the plugin details. An entry with a problem is discarded on its own
   and does not affect the rest.
4. After a background command runs, check the output and exit status of each run in "Runs" in the plugin details.
   See [Commands](/docs/contributions/commands.md#run-status-and-output-log).
5. When you need a new permission, write it directly into `permissions`, and click "Allow" in the prompt after
   saving.
6. When a button or command does not appear, follow the methods in [Diagnosing Problems](/docs/usage/diagnostics.md).

## Next steps

- Browse the pages for each kind of contribution under [Contributions](/docs/contributions/_index.md) and add what
  you need.
- Before publishing, run `winc plugin check`, then package it or push it to a Git repository as described in
  [Publishing](/docs/usage/publish.md).

---
title: "Validation and Editor Support"
weight: 90
---

Winc validates the manifest item by item when it loads. Validation has two levels, and an error in a single
item does not affect the rest of the plugin.

## Manifest-level errors

In the following cases the plugin status is "Error" and none of its contributions are loaded.

- The file is not valid JSONC, or the top level is not an object. For the former, the report gives the line,
  column and reason where parsing stopped.
- `id`, `name`, `version` or `winc` is missing, has the wrong type or has an invalid format.
- `description` is not a string.
- `permissions` is not an array, or contains a permission that is not recognized.
- `platforms` is written incorrectly.
- Another installed plugin uses the same identifier. The plugin that sorts later by folder reports this error.
- `plugin.json` is larger than 1 MiB. In this case it is not read, and the notice reads "plugin.json is larger
  than 1 MiB and can’t be read."

## Entry-level problems

In the following cases only the entry with the problem is discarded, and the other entries load as usual.

- A kind of contribution is not an array.
- An entry is missing a required field, has the wrong type or has a path that does not comply with the rules.
- The `platforms` of an entry is written incorrectly or contains a platform that the top level does not list.
- An item of the top-level `requires` of the manifest is written incorrectly. Only that item is ignored, see
  [Required Programs](/docs/manifest/requires.md).
- An entry that starts a program is not covered by a permission. The description names the permission that
  could cover it, for example that a program taken from a setting must be covered by `"process"`.
- An entry references a setting that is not declared.
- An entry conflicts with a contribution of another plugin.
- The form or target of a keybinding is invalid.
- A theme file cannot be read, or contains a key or color that is not recognized.

## Ignored content

The following content does not affect loading. It is also listed as a problem and shown as a warning in the
manifest editor.

- An unknown field in an entry or at the top level of the manifest is ignored. When the name is close to an
  available field, the description names that field.
- When a key appears more than once in the same object, only the last one takes effect.

## How problems are written

Problems are listed in the "Problems" group of the plugin's "Overview" in "Settings → Plugins → Installed", and
the plugin settings page has the same group. Each problem states the entry, the field, the reason and the
forms that can be used. The entry is written as `<contribution>[<index>]`, where the index starts at 1, and the
identifier, key or language follows it when there is one.

```text
commands[2] (build): Missing required field "in". Possible values are "terminal" or "background"
```

Items of the top-level `requires` of the manifest are likewise written as `requires[<index>]` with the
`program` appended. A problem that does not belong to any entry, such as an unknown top-level field, begins
with `plugin.json`.

When an entry is invalid, the entries that reference it are discarded along with it. The problem states that
the referenced entry has an error and points to its location, instead of saying it is not declared. For
example, when the setting `interpreter` is invalid, a command that references it reports the following.

```text
commands[1] (test): The setting "interpreter" referenced by "env.PYTHON" has an error, see settings[1]
```

This holds for settings, inputs, commands and dialogs. The keybindings, menus, buttons and dialog buttons that
run an invalid command or open an invalid dialog are likewise discarded and point to that command or dialog.
Once the referenced entry is fixed, these problems disappear together.

## Schema

The structure of the manifest is described by a JSON Schema (draft 2020-12) at the following address.

```text
https://winc.si/schema/plugin.schema.json
```

After you write `"$schema"` at the top level of the manifest and point it to this address, editors that
support JSON Schema can validate the manifest and complete fields. Winc ignores `$schema` when it reads the
manifest.

## Checking and completion in Winc

Winc itself also provides checking and completion for manifests. A document named `plugin.json` is treated as
a plugin manifest when any of the following holds.

- It is in the folder of an installed plugin.
- It is in the folder of a registered development plugin, see [Development Plugins](/docs/usage/dev-plugins.md).
- The value of the top-level `$schema` ends with `plugin.schema.json`.

This is decided once when the document is opened, renamed or saved as another file, and other documents are
not affected. A document treated as a plugin manifest behaves as follows.

- **Live checking.** About 0.3 seconds after you stop editing, Winc checks the content being edited by the same
  rules it uses when loading plugins, and shows the problems as diagnostics in the editor, with the source
  "Winc". A problem is marked on the key or value it refers to. When part of a path is missing, it is marked at
  the start of the deepest level that was found. A JSONC syntax error is marked where parsing stopped.
  Manifest-level errors and invalid entries at the entry level are errors, and the rest are warnings. These
  diagnostics are stored separately from those of language servers and do not overwrite each other.
- **Command targets.** Live checking also verifies the `command` of menus, buttons, keybindings and dialog
  buttons, and the rules are in [Command Targets](/docs/manifest/targets.md#manifest-check).
- **Completion.** In an object, completion offers the field names available at the current position and shows
  field descriptions. The inserted form is `"field name": `, with the cursor placed at the value. When the
  cursor is in a string that has fixed values, completion offers the available values. When a JSON language
  server is also running, the candidates of both are shown together, and only one candidate is kept for each
  name.

The check covers only the manifest itself. Problems in other files such as theme files and locale files are
still shown on the plugin page, see [Diagnosing Problems](/docs/usage/diagnostics.md).

Before publishing, you can run the same check on the whole plugin folder from the command line, see
[Command-Line Tool](/docs/usage/cli.md#check).

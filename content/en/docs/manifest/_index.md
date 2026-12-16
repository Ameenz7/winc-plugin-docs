---
title: "Manifest"
weight: 20
---

The manifest `plugin.json` describes everything in a plugin. This group of pages covers the common parts of the
manifest, meaning the fields and rules that do not depend on a specific contribution and that every kind of
contribution uses. The fields of each kind of contribution are in [Contributions](/docs/contributions/_index.md).

| Page | Contents |
| ---- | ---- |
| [Basic Fields](/docs/manifest/fields.md) | The manifest format and structure, `id`, `name`, `version`, `winc`, `contributes` |
| [Platforms and Per-Platform Values](/docs/manifest/platforms.md) | The `platforms` field, objects keyed by platform, how the host is determined |
| [Permissions](/docs/manifest/permissions.md) | The three kinds of `permissions`, the override rules for process permissions |
| [Required Programs](/docs/manifest/requires.md) | The `requires` field, when and where programs are looked up, install commands |
| [Localization](/docs/manifest/localization.md) | Locale files, `%key%` references, lookup order |
| [Variables](/docs/manifest/variables.md) | Variables such as `${file:path}` and `${setting:key}`, substitution rules, expansion into arguments |
| [Conditions](/docs/manifest/when.md) | The fields of the `when` object and how it is evaluated |
| [Command Targets](/docs/manifest/targets.md) | How to write `command` in keybindings, menus, buttons and dialog buttons |
| [Validation and Editor Support](/docs/manifest/validation.md) | Manifest-level errors and entry-level problems, the schema, live checking and completion |

---
title: "Development Plugins"
weight: 40
aliases:
  - "/docs/develop/"
---

A development plugin is a plugin folder outside the plugin folder, registered by the user by path, used to write and
debug plugins in the developer's own working folder.

## Registering

In the "Add Plugin" menu of "Settings → Plugins", choose "Load Development Plugin", and then select the plugin
folder. You can also create a new plugin folder with "New Plugin" or "New Code Plugin", and Winc registers it
automatically after creating it. See [Your First Plugin](/docs/start/first-plugin.md#create-a-plugin). Winc records the path
in `plugins.dev` in the user's `config.json`.

```jsonc
{
  "plugins": {
    "dev": ["/Users/me/src/acme-zig"]
  }
}
```

- The path is recorded as the real path of the folder, and a folder selected through a symbolic link is recorded as
  the folder it points to.
- A registered folder is not registered twice.
- A folder inside the plugin folder is already loaded as an installed plugin and cannot be registered as a
  development plugin. Winc shows a message about this.

## Behavior

- Winc uses the folder directly and does not copy files.
- The folder is watched recursively like the plugin folder. After `plugin.json`, a theme file or any other file is
  saved, Winc rereads the plugin within about 0.2 seconds and applies it in all windows.
- A development plugin overrides an installed plugin with the same id. The overridden installed plugin shows
  "Overridden by development plugin", and its contributions do not take effect.
- A development plugin goes through the same approval flow as an installed plugin. Its "Overview" shows the folder
  path, and its name carries a "Development" badge.
- Removing a development plugin only cancels the registered path and deletes no files in the folder.

The plugins page when a development plugin overrides an installed plugin looks like this.

![A development plugin overriding an installed plugin](/images/g10-development.png)

### Approval and permissions

- The approval of a development plugin is recorded per plugin folder and does not inherit the approval or granted
  permissions of an installed plugin with the same id. Turning on, confirming and removing a development plugin do
  not change the approval record of an installed plugin. See [Enabling and Approving](/docs/usage/enable-approve.md#approval).
- After a development plugin is approved, changing `version` does not require turning it on or approving it again.
- A development plugin stays on after its permission declaration changes. Permissions that were granted and are still
  declared stay granted, and permissions that were deleted are removed.
- Newly declared permissions are not granted. Winc shows a prompt "\<name> declares new permissions: …. They
  stay off until you allow them." and grants them after "Allow" is clicked. Until allowed, new
  permissions are recorded as pending and are not shown as revoked.
- If you miss the prompt, turning the plugin on again prompts again, and the permissions can also be granted from
  the plugin's "⋯" menu.
- Until the new permissions are granted, contributions that need them do not take effect, and this is reported in the
  plugin's problems.

## Development workflow

1. Create the plugin folder with "New Plugin", or create a manifest with only `id`, `name`, `version` and `winc` in
   a working folder and register it as a development plugin. Confirm that it appears in the "Installed" list, and
   then turn it on.
2. Add contributions one by one, and check "Problems" in the plugin's "Overview" after each save.
3. After a background command starts, check the output and exit status of each run in the plugin's "Runs" tab.
   Output produced while it runs is written immediately. When a command runs too long, end it with "Stop" in the
   same place. See [Commands](/docs/contributions/commands.md#run-status-and-output-log).
4. When you need a new permission, write it directly into `permissions` and allow it in the prompt after saving.
5. Run `winc plugin check` in the plugin folder. See [Command-Line Tool](/docs/usage/cli.md#check).
6. When finished, change the version number and publish by the steps in [Publishing](/docs/usage/publish.md).

For debugging code plugins, see also [Development and Troubleshooting](/docs/code-plugins/troubleshooting.md).

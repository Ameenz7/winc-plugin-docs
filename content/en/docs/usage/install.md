---
title: "Installing, Updating and Removing"
weight: 10
aliases:
  - "/docs/install/"
---

Users install plugins from a folder, a ZIP archive or a Git repository. They can also browse community-published
plugins in "Marketplace".

## Installing

Users can install a plugin in three ways.

1. In the "Add Plugin" menu of "Settings → Plugins", choose "Choose Plugin Folder" or "Choose ZIP Archive".
2. In the same menu, choose "Install from Git URL" and enter the `https://` address of the plugin repository. See
   [Installing from a Git repository](#installing-from-a-git-repository).
3. Copy the plugin folder directly into the plugin folder. Winc finds the new plugin by watching the folder.

When a plugin is installed through the settings page, Winc performs the following steps.

1. It reads and validates the manifest in the background. If the manifest is invalid, Winc reports an error and
   copies no files. A `plugin.json` larger than 1 MiB is not read, and the message "plugin.json is larger than 1 MiB
   and can't be read." is shown. Plugin scanning and `winc plugin check` behave the same way.
2. If a plugin with the same id is already installed, a confirmation dialog lists the installed version and the
   selected version. When installing from a folder or an archive, the dialog also says "If the contents differ,
   the plugin has to be turned on again." These sources have no origin that can be checked. If the replacement
   differs from the installed content, the approval record is deleted and the plugin returns to the off state, so it
   must be turned on again. If the content is the same, the approval record is kept. Updates installed from Git are
   not affected. See [Updating](#updating).
3. It copies or extracts the files in full to a temporary folder, confirms again that the id and version in the
   manifest have not changed, and then replaces the plugin as a whole. If any step fails, the installed version
   stays unchanged. If Winc exits abnormally in the middle of the replacement, the installed version is put back
   the next time temporary folders are cleaned up. A new plugin is placed in a folder named after its id. If that
   name is already taken by another plugin's folder, the suffixes `-2`, `-3` and so on are added in turn.

A newly installed plugin is off.

### Multiple plugins in one source

A folder, an archive or a Git repository can contain several plugins.

- If the root has a `plugin.json`, there is only that one plugin.
- Otherwise every subfolder in the first level that contains a `plugin.json` is a plugin. Folders that start with
  a dot and symbolic links are not searched.
- If an archive has only one top-level folder and it contains no plugin, the same rule is applied one level below
  it.
- A source can hold at most 64 plugins. If two plugins use the same id, the whole source cannot be installed.

```text
acme-plugins/
├── README.md
├── zig/
│   ├── OVERVIEW.md
│   └── plugin.json
└── odin/
    ├── OVERVIEW.md
    └── plugin.json
```

When only one plugin is found, it is installed with the steps above. When several are found, Winc shows a
selection dialog.

- The description line states the number of plugins found. Each plugin has one row, with a checkbox to the left of
  the name and the id and version below it. An installed plugin shows its installed version, and a plugin with an
  invalid manifest shows the reason and cannot be selected.
- When installing from the official plugin repository, no plugin is selected by default, so pressing Return does
  not install all of them. In other sources, all installable plugins are selected by default. "Select All" at the
  bottom selects or clears all selectable plugins at once, and shows a mixed state when only some are selected.
- Use the up and down arrow keys to move between rows and the space bar to select or clear the current row. The rows
  take a single stop in the Tab order. From a row, Tab moves in turn to "Select All", "Cancel" and the primary
  button, and Shift+Tab returns to the row.
- The primary button states the number selected, for example "Install 12", and is unavailable when nothing is
  selected.
- The selected plugins are installed in turn. A replacement confirmation is still shown for each installed plugin,
  and canceling one continues with the next.

The "Add Plugin" menu looks like this.

![The install plugin menu](/images/settings-plugins-install-menu.png)

## Archive format

`plugin.json` must be at the root of the archive or inside a single top-level folder. For archives that contain
several plugins, see [Multiple plugins in one source](#multiple-plugins-in-one-source). For a single plugin, the structure is
as follows.

```text
acme-zig-1.2.0.zip          acme-zig-1.2.0.zip
├── plugin.json             └── acme-zig/
└── themes/                     ├── plugin.json
    └── night.json              └── themes/
                                    └── night.json
```

- Every path in the archive must follow the path rules in [Directory Layout and Paths](/docs/start/layout.md#path-rules).
  A top-level `__MACOSX` folder and files that start with `._`, added by tools such as Finder when compressing, are
  not part of the plugin and are ignored when searching for plugins and extracting.
- The archive must not contain two entries whose names differ only in case.
- Files recorded with the executable bit in the archive remain executable after installation on macOS and Linux.
  If the archive was written on Unix or macOS and the permission bits include an executable bit, installation adds
  execute permission for every class of user that can read the file. Windows has no executable bit.
  `winc plugin pack` records files with the executable bit in the plugin folder in this way, so scripts that ship
  with a plugin can still run directly after packaging and installation.
- When installing from a folder, the folder must not contain symbolic links or special files. The top-level `.git`
  and the hidden `Icon` file that Finder generates for custom icons are not copied.

An archive or folder that does not meet these requirements cannot be installed. When an entry has an invalid name
or is a symbolic link or special file, the message names the entry by its path inside the plugin and gives the
reason, for example "assets/link is a symbolic link, and plugins cannot contain links." Other violations show
"The plugin package contains an invalid path or entry." When reading or writing a file fails, the message starts
with the path that failed.

## Installing from a Git repository

A plugin can be published directly as a Git repository. Any hosting service that supports HTTPS cloning can be
used, not only GitHub.

- The address must start with `https://` and contain a host name. `http://`, `ssh://`, `git@host:path`, `file://`
  and local paths are not accepted. The address must not contain a user name or token.
- Winc uses the local `git` to make a shallow clone of the default branch. It does not fetch tags or submodules and
  does not download Git LFS files, and the clone fails if it is redirected to another protocol. The clone never
  shows a terminal password prompt, so a private repository must get its credentials from the user's Git credential
  helper.
- `plugin.json` must be at the repository root or in a first-level subfolder. When several subfolders contain a
  `plugin.json`, every plugin in the repository can be installed. See
  [Multiple plugins in one source](#multiple-plugins-in-one-source). The `.git` folder is not searched.
- The top-level `.git` folder of the repository is not copied into the plugin folder. The remaining files must meet
  the requirements for folder installs in [Archive format](#archive-format).
- The clone uses a temporary folder in the plugin folder whose name starts with `~winc-plugin-`. It is deleted
  after the installation finishes, fails, is canceled or the replacement is declined.

```text
Repo root is the plugin       Plugin is in a subfolder
winc-plugin-zig/              winc-plugin-zig/
├── plugin.json               ├── README.md
└── syntax/                   └── zig/
    └── zig.syntax                ├── plugin.json
                                  └── syntax/
                                      └── zig.syntax
```

Progress is shown while cloning, and the clone can be canceled.

![Installing from a Git URL](/images/settings-plugins-git-cloning.png)

After a successful installation, Winc records in `pluginSources` in `state.json` the repository address, the commit
at the time of installation and, when the plugin is in a subfolder, the folder name and the Git tree object id of
that folder. If a plugin with the same id is later installed from a folder or an archive, or the plugin is removed,
this record is deleted with it. Records of other plugins from the same repository are not affected.

## Marketplace

The "Marketplace" tab of "Settings → Plugins" lists plugin repositories published by the community. They can be
installed directly through Git, and the search box at the top of the page filters them. The first time you use it,
click "Load Plugin List". Winc accesses GitHub only after you confirm.

### Requirements for listing in the marketplace

To list a plugin in the marketplace, an author only needs to meet the following requirements.

- Publish the plugin as a public, non-archived, non-fork GitHub repository, and place a valid `plugin.json` in the
  repository as described in [Installing from a Git repository](#installing-from-a-git-repository).
- Add the `winc-plugin` topic to the GitHub repository's Topics.

The marketplace shows public repositories with this topic, sorted by star count. Winc does not review their
contents. A repository whose file tree was read successfully but contains no plugin is not shown, while a
repository whose file tree cannot be read is still shown. Repositories under `DEEIX-AI` carry an "Official" badge
after the name. Before a user turns on a plugin installed from the marketplace, the plugin must still pass the
community plugin confirmation. The confirmation dialog lists what the plugin provides and the programs it can
start, so the user can see what the plugin will add before turning it on. See
[Enabling and Approving](/docs/usage/enable-approve.md#approval).

### List and details

The marketplace shows the repository list on the left and the details of the selected repository on the right.

- Each row of the list shows the name, star count, a one-line description and the author. An installed repository is
  marked "Installed" at the lower right, and one with an available update is marked "Updates".
- The top of the details shows the name and the repository address. Click the address to open the repository home
  page in the browser. Below it, the "Details" tab shows the repository's README and the "Plugins" tab shows the
  overview of each plugin in the repository. The primary button and the "⋯" menu are on the right.
- The "⋯" menu offers "Install", "Open in Browser", "README" and "Overview". The last two open in read-only
  reading tabs titled "\<repository> README" and "\<repository> Overview".

The primary button changes with the installation state.

| Button | Situation |
| ---- | ---- |
| Install | Not installed |
| Update | Installed, with an available update. See [Update prompts](#update-prompts) |
| Open | Installed, with no available update. Opens the plugin's settings page |

A repository that contains several plugins always shows "Install". Choose the plugins to install first. Installed
plugins show their installed versions. See [Multiple plugins in one source](#multiple-plugins-in-one-source).

![Community plugins in the marketplace](/images/settings-plugins-community-list.png)

When the connection fails, requests are too frequent or the returned content is invalid, the list shows the reason
and a retry button.

![The community plugin list failed to load](/images/settings-plugins-community-error.png)

### Names and descriptions

The name and description default to the repository name and the repository description. In the following cases the
plugin's name is shown instead.

- When the repository contains only one plugin, the name and description come from that plugin's `plugin.json`. A
  name or description written as `%key%` is taken from the language files in `locales/` according to the interface
  language. For the lookup order, see [Localization](/docs/manifest/localization.md#lookup-order). An item that cannot
  be resolved, for example because the value is empty or the required translation does not exist, still shows the
  repository name or the repository description. A repository that contains several plugins shows the repository
  name and the repository description.
- When the repository root is the plugin and the plugin folder has that plugin installed from the same address, the
  name is the name of the installed plugin.

Names and descriptions are fetched when the list loads. For each repository, the file tree of the default branch is
read once. This is one API request, and the manifest and language files are read from `raw.githubusercontent.com`,
which does not count toward the API rate limit. The results are cached per repository for the current run, and are
not requested again while the repository's last push time is unchanged. After the interface language changes, the
list only uses the cache to resolve names in the new language and sends no API requests. When requests are limited or
the connection fails, the file trees of the remaining repositories are not read, and they stay in the list with
the repository name and the repository description.

### README and overview

- The README is read through GitHub and is at most 1 MiB. Relative links and images with relative paths in it are
  neither resolved nor loaded. When reading fails, the reason and a retry button are shown, and the message for
  too-frequent requests or a failed connection is the same as in the list.
- The overview comes from the folder of each plugin in the repository. The plugin folders are determined by the
  rules in [Multiple plugins in one source](#multiple-plugins-in-one-source). The overview is a regular file in the top level
  of the plugin folder named `OVERVIEW.md` or `OVERVIEW.<language tag>.md`, matched case-insensitively and at most
  64 KiB. One file is chosen per plugin according to the interface language, using the rules in
  [Documentation files](/docs/usage/publish.md#documentation-files). When no file matches the interface language,
  `OVERVIEW.md` is used.
- The overview is read only when it is viewed and not when the list loads. One API request reads the file tree of the
  default branch, and the overview files are read from `raw.githubusercontent.com`, which does not count toward the
  API rate limit.
- With one plugin, its overview is shown as is. With several plugins, the overviews are shown in turn with the
  folder name as the title. A plugin that has no overview, whose overview exceeds 64 KiB or is not UTF-8 text shows
  "No overview". When no plugin has an overview, "This repository has no overview." is shown.

### GitHub rate limit

Without signing in, the GitHub API allows only a small number of requests per IP address per hour, so refreshing the
list often (one file tree request per repository) or viewing READMEs may hit the limit. Winc looks for a GitHub
token in the following order and uses the first one it finds.

1. "GitHub Token" in the "Sources and Updates" group of the "Settings" tab in "Settings → Plugins".
2. The environment variable `GH_TOKEN`.
3. The environment variable `GITHUB_TOKEN`.
4. A signed-in GitHub CLI (`gh auth token`). Winc does not prompt in a terminal, and skips it if there is no result
   within 3 seconds.

- The token is used only to view public repositories and needs no permissions. Create a token in GitHub with no
  permissions selected.
- "GitHub Token" is stored in the system credential store and is not written to the configuration file. The input
  box masks the content and shows dots when a token is saved. "Clear" deletes the saved token. It cannot be edited
  when the system credential store is unavailable.
- The token is sent only with API requests to `https://api.github.com/`, passed to `curl` through standard input, so
  it does not appear on the command line or in the process list. When the API asks for a redirect, the request is
  repeated without the token. The token is not used when reading `raw.githubusercontent.com` or cloning
  repositories. When `curl` is not available on the machine, requests are made without the token.
- The token is looked up on the first request of each run and looked up again after "GitHub Token" is changed.
- When requests are limited and no token was found, the message includes how to sign in to the GitHub CLI or add a
  token.
- Plugins cannot read this token, and it is not in the environment of plugin commands. A plugin that needs to access
  GitHub should declare its own secret setting. See [Settings](/docs/contributions/settings.md#secret-settings).

## Updating

When publishing a new version, you must change `version`, and also change `winc` when the new version needs a
newer Winc. After the user installs the new version, the plugin returns to the off state and must be turned on
again. List any new permissions in the release notes. When a community plugin that previously declared no
permissions adds permissions, the user must check the risk confirmation when turning it on again.

When the `winc` of the new version does not match the running Winc, Winc does not replace the installed version and
says which Winc version the new version requires. A plugin that is not yet installed is not subject to this
restriction, and shows "Incompatible" after installation.

A plugin installed from Git has "Update from Git" in its "⋯" menu. Winc clones the recorded address again, takes
the plugin from the recorded subfolder and checks the id. If the subfolder does not exist or has a different id,
Winc looks for the id in the repository root and the first-level subfolders. If it is found, the recorded subfolder
is updated. If not, Winc reports that the plugin is no longer in the repository. The update has the following
outcomes.

- When the latest commit of the default branch is the same as the record, the message "Plugin is already up to
  date." is shown and nothing changes.
- When the commit differs, the replacement confirmation is shown with the installed and new versions, following the
  steps in [Installing](#installing).
- When the commit differs but the plugin folder content and `version` are both the same as the installed ones (for
  example because the commit only changed other plugins in the repository), no replacement confirmation is shown.
  Winc only records the new commit and shows "Plugin is already up to date."

An update is also possible when the commit changed but `version` did not, but the user sees the same version
number in the confirmation dialog. Publishers should change `version` with every release.

### Update prompts

Winc checks in the background whether plugins installed from Git have new commits. It first reads only the commit
of the remote default branch and does not clone the repository. If the commit differs from the record, and the
plugin is in a subfolder of the repository and a tree object id was recorded, Winc then makes a shallow clone
without downloading file contents and compares the tree object id of the plugin's subfolder. When the subfolder is
unchanged, no update is shown, and Winc only changes the recorded commit to the new one. A commit that only changes
other plugins in the same repository therefore does not make this plugin show an update. The check follows the same
restrictions as cloning: only the `https` protocol, only the Git credential helper, and no terminal prompts.
Reading the commit waits at most 20 seconds, and reading the file tree waits at most 60 seconds.

- The first check happens about 60 seconds after the plugin module is turned on, and after that at most once every
  24 hours. When the plugins page is opened, a check also runs if the last one was more than 1 hour ago. Multiple
  windows and restarts share the same check time, so checks are not repeated.
- Each repository address is read only once, and the result is used for every plugin from that repository.
  Development plugins are not checked.
- "Check for Plugin Updates" in the "Sources and Updates" group of the "Settings" tab in "Settings → Plugins" is on
  by default. When it is off, no checks are made and existing prompts are no longer shown. A check in progress
  stops and its result is not recorded. Turning off the plugin module has the same effect.
- When a new commit is found, Winc reads the object id of each plugin's `plugin.json` from the remote file tree. If
  the object id is the same as last time, the version read last time is reused and nothing is downloaded. The
  remaining manifests are downloaded in one request, and only their `version` is taken. No other files are
  downloaded. A manifest larger than 1 MiB is not read, and a manifest that failed to read is not retried until its
  content changes.

The following prompts appear when an update is found.

- The details of the plugin in "Installed" show an "Update" button at the top, which behaves like "Update from
  Git". When the remote `version` is higher than the installed version, the version is written as "1.0.0 → 1.1.0".
  When the remote version is lower or equal, no arrow is shown, and the "Update" button is still shown. "Update from
  Git" in the "⋯" menu is marked "Update Available".
- The top of the plugins page shows "N plugins can be updated." and an "Update All" button. "Update All" updates each
  plugin in turn, and clones each repository only once. Plugins whose content changed still show a replacement
  confirmation one by one, and canceling one continues with the next. Canceling in the clone progress dialog stops
  the whole update, and the remaining repositories are not cloned.
- A notification is shown once when a previously unknown new commit is found. The same commit is not announced
  again.

When a check fails, no notification is shown, and the plugin's "Overview" shows "Couldn’t check for updates:
\<reason>" until the next successful check. After a plugin is updated, reinstalled or removed, its prompt is cleared.

### Release notes

When a plugin is updated from Git or a folder and the new version contains `CHANGELOG.md`, the replacement
confirmation has an extra "Release Notes" button. Choosing it shows the new version's release notes in a reading
tab and cancels this update, and you can update again after reading. When it is chosen during "Update All", the
remaining plugins are not updated either. For how to write a plugin's overview, README and release notes, see
[Publishing](/docs/usage/publish.md#documentation-files).

## Removing

"Remove" in the "⋯" menu deletes the plugin folder after confirmation, and deletes the plugin's approval record and
Git source record. Plugin setting values stay in the user configuration and are restored after reinstalling. The
plugin's secret settings are deleted from the system credential store. When another plugin with the same id remains
in the plugin folder (for example a duplicate folder, or an installed plugin overridden by a development plugin),
these records belong to the remaining plugin and are not deleted. For how removal behaves for development plugins,
see [Development Plugins](/docs/usage/dev-plugins.md).

## Multiple windows

Multiple Winc windows share the plugin folder and configuration. After a plugin is installed, removed, turned on or
turned off in one window, the other windows update in sync. Installation and removal use a file lock, so multiple
windows operating at the same time do not interfere with each other. When the plugin folder is read again, Winc
waits for any installation, update or removal in progress to finish, so it never reads a plugin that is half
replaced.

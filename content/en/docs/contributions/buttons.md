---
title: "Buttons"
weight: 120
---

Each entry in `buttons` adds a button to the plugin bar, the tab bar or the status bar. Clicking it runs a command
target.

The most common operations, such as run, build, test and check, work well as plugin bar (`"toolbar"`) buttons.
Use `when` to limit them to the files and projects they apply to, so the plugin bar shows only the buttons that are
useful right now.

| Field     | Type   | Required | Description                                                                 |
| --------- | ------ | -------- | --------------------------------------------------------------------------- |
| `command` | string | Yes      | The command target, see [Command Targets](/docs/manifest/targets.md). A snippet is inserted into the current editor, and a dialog reference opens the dialog |
| `where`   | string | Yes      | `"toolbar"` (the plugin bar), `"tabBar"` (the right end of the tab bar) or `"statusBar"` (the status bar) |
| `title`   | string | Yes      | The hover hint. When there is no icon, it is the text on the button         |
| `icon`    | string | No       | A built-in icon `winc:<name>`, or the relative path of an icon file whose extension must be `.svg`, case-insensitive |
| `when`    | object | No       | The display condition, see [Conditions](/docs/manifest/when.md) for the fields. It applies to the current document and the current project |

## Behavior

- A button acts on the current document, and variables such as `${file:...}` are the same as in the command palette.
- The plugin bar sits between the tab bar and the editor area, with buttons aligned to the right. When the current
  document has no plugin bar button to show, the plugin bar does not appear and takes no height from the editor area.
- When `when` is not met or the command is unavailable, the button is not shown. So the `when` that a plugin command
  writes for itself also applies to the button, and the `when` of the button only needs to state conditions narrower
  than the command's. The set of buttons is recomputed when the document, the language, the project or the plugins
  change, and drawing only reads the cache.
- Each plugin can provide at most 4 buttons on the same bar. Extra buttons are ignored, and the plugin's problems
  report "A plugin can add at most 4 buttons to each bar. … was skipped."
- Each bar orders the buttons whose `when` holds for the current document by plugin identifier and then by their
  order in the manifest. So when several language plugins each provide buttons for their own language, opening a
  document of any of those languages shows the matching buttons.
- The tab bar and the status bar show at most 4 plugin buttons at a time. The first 4 in order are taken and the rest
  are not shown for now.
- The plugin bar places buttons from right to left and shows at most 4 directly. When more than 4 buttons have their
  conditions met, or when the width of the plugin bar cannot fit them, the remaining buttons are collected into "More
  Buttons" at the left end of the plugin bar. Clicking it opens a menu that lists the icons and titles of the
  collapsed buttons in order, and choosing an item is the same as clicking that button. When the width changes,
  buttons are only collapsed or released at the left end, and the positions of the buttons already shown on the right
  do not change.
- The hover, pressed and hint behavior of a button is the same as that of the built-in buttons on the same bar.
- The "Buttons and Commands" group on the plugin settings page states, for the current tab, whether each button is
  shown, and gives the reason when it is not, see
  [Diagnosing Problems](/docs/usage/diagnostics.md#when-buttons-and-commands-are-shown).

## Running commands

When the command of a button runs in the background (`"in": "background"`), the button in this window shows the
running state.

- The icon or text on the button is replaced by a spinning arc, which changes to a stop icon on hover, and the hint
  changes to "Stop “\<title>”". A button collected in "More Buttons" is written as "Stop “\<title>”" in the menu as
  well.
- Clicking the button again stops the runs of this command that were started from the button, the command palette,
  a keybinding or a menu, and the run started when the current document was saved, and shows the hint
  "Stopped “\<title>”." Runs started when saving other documents are not affected, and the button shows no running
  state when only such runs exist. A pending re-run that was waiting because of a save during a stopped run is
  canceled with it.
- When the command's [required programs](/docs/manifest/requires.md) must be looked up first, the button shows the
  running state from the click. Clicking again during the lookup does not run the command again.
- A command that runs in the terminal shows no running state, and clicking again reuses the original terminal tab.
- The output of each run is written to the plugin's output log, see
  [Commands](/docs/contributions/commands.md#run-status-and-output-log).

## Icons

When `icon` starts with `winc:`, it uses a built-in Winc icon, and the plugin does not need to ship an icon file.
Built-in icons come from the same set as Winc's own buttons, with the same weight and style, and they follow the
theme.

| Purpose           | Names |
| ----------------- | ----- |
| Run and debug     | `winc:run` (triangle), `winc:launch` (triangle in a box), `winc:stop`, `winc:pause`, `winc:restart` (counterclockwise arrow), `winc:refresh`, `winc:sync`, `winc:debug` (bug) |
| Build and test    | `winc:test` (check in a circle), `winc:check` (check), `winc:task` (check in a box), `winc:checklist` (list), `winc:build` (wrench), `winc:hammer` (hammer), `winc:settings`, `winc:configure` (gear), `winc:package` (box), `winc:deploy` (rocket) |
| Terminal and script | `winc:terminal`, `winc:script` (command prompt) |
| Transfer          | `winc:export` (external link), `winc:upload`, `winc:download`, `winc:send`, `winc:share` |
| Edit              | `winc:format`, `winc:lint` (shield with a check), `winc:diff`, `winc:search`, `winc:filter`, `winc:clean` (eraser), `winc:delete` (trash can), `winc:copy`, `winc:save`, `winc:list`, `winc:add` (plus sign), `winc:generate` (sparkles), `winc:print` |
| Status            | `winc:history`, `winc:clock`, `winc:info`, `winc:warning`, `winc:error`, `winc:help` |
| Files             | `winc:code`, `winc:file`, `winc:file-code`, `winc:document`, `winc:folder`, `winc:open` (open folder), `winc:preview` (eye), `winc:markdown`, `winc:archive` |
| Services          | `winc:server`, `winc:cloud`, `winc:globe` (globe), `winc:database`, `winc:container`, `winc:cpu`, `winc:layers` |
| Version control   | `winc:git-branch`, `winc:git-commit`, `winc:tag`, `winc:link` |
| Security          | `winc:key`, `winc:lock` |

- When a name is not in the table above, the entry is discarded and reported, and the report lists all built-in icons.
- Menu items can also use these icons, see [Menus](/docs/contributions/menus.md).

When `icon` is a file path, the rules are as follows.

- The icon is read in the background together with the manifest. For the path rules, see
  [Path rules](/docs/start/layout.md#path-rules). The path cannot go through a symbolic link, and the size limit is
  16 KiB.
- The icon is rasterized at an edge length of 16 pixels and the screen scale, and each size is rasterized only once.
- Only the opacity of the shapes is used. The icon is drawn in the color of the built-in icons on the same bar and
  follows the theme. Colors in the icon have no effect.
- Text in the icon is not drawn and must first be converted to paths. External images are not loaded.
- When the icon is missing, too large or cannot be parsed, the plugin page notes "Couldn’t load plugin icon …:
  \<reason>." and the button shows `title` instead.

Here is a triangular run icon.

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16">
  <path d="M4 2.5v11l9-5.5z"/>
</svg>
```

## Example 1: Run the current Python file

The following plugin adds a run button to the plugin bar for Python documents and runs the current file in the
terminal. On Windows, Python is usually started with `py`, so a command is provided for each platform, and both use
the same command identifier.

```jsonc
{
  "id": "acme.python-run",
  "name": "Python run",
  "version": "1.0.0",
  "winc": ">=0.3.601",
  "permissions": [
    { "kind": "process", "command": "python3" },
    { "kind": "process", "command": "py" }
  ],
  "contributes": {
    "commands": [
      {
        "id": "run",
        "title": "Run Python File",
        "command": "python3",
        "args": ["${file:path}"],
        "cwd": "${file:dir}",
        "in": "terminal",
        "save": "file",
        "platforms": ["macos", "linux"]
      },
      {
        "id": "run",
        "title": "Run Python File",
        "command": "py",
        "args": ["${file:path}"],
        "cwd": "${file:dir}",
        "in": "terminal",
        "save": "file",
        "platforms": ["windows"]
      }
    ],
    "buttons": [
      {
        "command": "run",
        "where": "toolbar",
        "title": "Run Python File",
        "icon": "winc:run",
        "when": { "languages": ["python"] }
      }
    ],
    "menus": [
      { "command": "run", "where": ["file"], "when": { "extensions": ["py"] } }
    ]
  }
}
```

- The command runs the file on disk, and `"save": "file"` saves the current document before the run.
- Clicking the button again reuses the original terminal tab.
- In a remote project the command runs on the remote host, and `platforms` is determined by the platform of the
  remote host.

## Example 2: A Maven project

The following plugin adds a "Package" button to the status bar in projects that contain `pom.xml`, and adds "Run
Tests" to the context menu of `pom.xml`. Maven on Windows is provided as `mvn.cmd`, so the extension must be written
out and the permission declared separately, see [Permissions](/docs/manifest/permissions.md#override-rules).

```jsonc
{
  "id": "acme.maven",
  "name": "Maven",
  "version": "1.0.0",
  "winc": ">=0.3.601",
  "permissions": [
    { "kind": "process", "command": "mvn" },
    { "kind": "process", "command": "mvn.cmd" }
  ],
  "contributes": {
    "commands": [
      { "id": "package", "title": "Maven: Package", "command": "mvn", "args": ["package"], "in": "terminal", "platforms": ["macos", "linux"] },
      { "id": "package", "title": "Maven: Package", "command": "mvn.cmd", "args": ["package"], "in": "terminal", "platforms": ["windows"] },
      { "id": "test", "title": "Maven: Test", "command": "mvn", "args": ["-f", "${file:path}", "test"], "in": "terminal", "platforms": ["macos", "linux"] },
      { "id": "test", "title": "Maven: Test", "command": "mvn.cmd", "args": ["-f", "${file:path}", "test"], "in": "terminal", "platforms": ["windows"] }
    ],
    "buttons": [
      {
        "command": "package",
        "where": "statusBar",
        "title": "Maven: Package",
        "when": { "projectFiles": ["pom.xml"] }
      }
    ],
    "menus": [
      { "command": "test", "where": ["file"], "title": "Maven: Test", "when": { "fileNames": ["pom.xml"] } }
    ]
  }
}
```

- `package` does not reference the current file and runs in the project folder, so the button is available when any
  document is open.
- `test` passes the clicked `pom.xml` with `-f`, so in a multi-module project you can test just one submodule.
- Gradle projects are written the same way, with `projectFiles` set to `build.gradle` and `build.gradle.kts`, and the
  program `gradle`, or `gradle.bat` on Windows.
- Declarative buttons and menus only provide fixed tasks. Listing all tasks based on the contents of a project
  requires generating the interface at run time, which needs a [code plugin](/docs/code-plugins/_index.md).

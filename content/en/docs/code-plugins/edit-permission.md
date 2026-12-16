---
title: "Edit Permission and Diffs"
weight: 170
---

The `edit` permission lets a plugin modify text files in the workspace through the editor's buffer. Unlike
`winc/writeFile`, which replaces the file on disk directly, such a write goes through the same steps as an ordinary
edit in the editor: the file is opened in a tab, the write is one undo step, and the file is then saved. For every
file it writes, Winc also records the content from before the write. This record is called the baseline. With it, a
plugin can list, view, keep or reject all the changes it has made, and use diff tabs to let the user review them.
The official plugin agent works this way, letting the user keep or reject the agent's changes file by file.

The messages on this page are all sent by the plugin.

| Message                | Kind         | Needs `edit` permission | Purpose                                                  |
| ---------------------- | ------------ | ----------------------- | -------------------------------------------------------- |
| `winc/writeFile`       | request      | With `text`             | Writes the file through the buffer and saves it, recording a baseline. For the fields see [Reading and Writing Files](/docs/code-plugins/files.md) |
| `winc/getBaseline`     | request      | Yes                     | Reads the content of the file from before it was written |
| `winc/listChanges`     | request      | Yes                     | Lists files that were written and not yet kept or rejected |
| `winc/keepChanges`     | request      | Yes                     | Keeps the changes and forgets the baseline               |
| `winc/rejectChanges`   | request      | Yes                     | Rejects the changes and restores the file to the baseline |
| `winc/showDiff`        | request      | No                      | Compares two sides in a diff tab. A file side also needs the `file` permission |
| `winc/diffClosed`      | notification | No                      | Winc sends it to the plugin when a diff tab the plugin opened is closed |

## The edit permission

Declare this permission by writing the string `"edit"` in the manifest's `permissions`. It has no scope and no
parameters.

```json
"permissions": ["file", "edit"]
```

At approval, the user sees the name "Change files in this workspace". It appears together with the `file` permission
in the "Provides" group on the plugin's settings page and in the "File access" row of the community plugin
confirmation dialog. The confirmation dialog for a development plugin lists the permissions one by one.
The user can revoke this permission from the plugin menu (shown as "Revoke Permission: Change files in this
workspace") and restore it later (this needs confirmation and is shown as "Restore Permission: Change files in this
workspace"). See [Enabling and Approving](/docs/usage/enable-approve.md#revoking-a-single-permission).
For the overall rules on approving, binding and revoking permissions, see
[Code Plugin Permissions](/docs/code-plugins/permissions.md).

Winc checks the currently approved permissions when it handles each request, so after a revocation the behavior is
as follows.

- `winc/getBaseline`, `winc/listChanges`, `winc/keepChanges` and `winc/rejectChanges` on this page return error code
  -32010 with the message "The plugin does not have permission for this request." Baselines already recorded stay in
  the window, but the plugin cannot read them.
- A `winc/writeFile` with only `text` no longer goes through the editor. It is handled as an ordinary file write and
  needs the `file` permission. See [Reading and Writing Files](/docs/code-plugins/files.md).

The `edit` permission allows the following.

- Modifying editable text files inside the current workspace folder, including creating new files. Missing folders
  are created as well.
- Recording its own writes as baselines, and viewing, keeping and rejecting those changes.

The `edit` permission does not include the following.

- Reading files. Reading needs the `file` permission, including reading unsaved text in a buffer. A plugin that needs
  both reading and writing declares both. For example, the official plugin agent declares `"process"`, `"file"` and
  `"edit"`.
- Files outside the workspace folder, files on an SSH host, files inside a `.git` folder, binary files and files
  larger than 16 MiB. See the sections below.
- `winc/applyEdit`, which needs the `file` permission according to the document's path and has its own user action
  limit.

## Unsaved buffers

A file open in the editor may have changes that are not yet saved. There are three ways to read them. None needs the
`edit` permission, but all still need the `file` permission, because this text belongs to a file on disk.

- `winc/readFile` with `"unsaved": true`. When the file is open as a text tab, the response is the buffer's text
  `{ "text": ... }`, including unsaved changes. When the file is not open, it reads the disk. For the fields and limits
  see [Reading and Writing Files](/docs/code-plugins/files.md).
- `winc/getEditor` reads the current text document, with its text and selection. See also
  [Text Documents](/docs/code-plugins/documents.md).
- A plugin that declares `main.documents` receives `winc/documentOpened` and `winc/documentChanged` for the tracked
  documents. See [Text Documents](/docs/code-plugins/documents.md).

When writing through the buffer, both the baseline and the change are based on the buffer. When the buffer has unsaved
changes, the behavior is as follows.

1. The baseline is the buffer's current text, including changes the user has not saved.
2. The write replaces the whole buffer with the new text as one undo step. The user can still undo this step to get
   the previous state back.
3. The whole buffer is then saved to disk, so the user's unsaved changes are written to disk as well.

So for a file the user is editing, a plugin should first read the `unsaved` text and generate the new content from
it, instead of reading the version on disk.

## Writing through the editor

A request goes through the editor only when a plugin with the `edit` permission sends a `winc/writeFile` with only
`text`, that is, the parameters contain only the location and `text`, with no `base64`, `offset`, `length` or
`saveToken`. Otherwise, even with the `edit` permission, the request is handled as an ordinary file write.

| Field    | Type   | Required | Description                                                                          |
| -------- | ------ | -------- | ------------------------------------------------------------------------------------ |
| `path`   | string | Yes      | An absolute path on this machine, which must be inside the workspace folder. Writes do not accept `remote`, see [SSH and remote folders](#ssh-and-remote-folders) |
| `text`   | string | Yes      | The new content of the file, the whole file. The whole message must not exceed 1 MiB |

The response is an empty object `{}`, which means the file has been written to the buffer and saved to disk.

For each request, Winc performs the following steps in order.

1. Path check. If the path contains a `..` part, is outside the workspace folder after symbolic links are resolved,
   is the workspace folder itself, or passes through a directory named `.git` (case-insensitive on macOS and
   Windows), the error code is -32010 with the message "\<path> is outside the workspace folder" or "\<path> is inside
   a .git folder, which plugins can’t change". The error code is also -32010 when no folder is open. Symbolic links
   are resolved first, and a dangling symbolic link is not accepted.
2. Read the file. The file must be a regular file no larger than 16 MiB, and its content must be editable text, that
   is, UTF-8, UTF-8 with BOM, UTF-16 or another encoding Winc can recognize losslessly. Binary files, files that
   cannot be decoded losslessly and directories get error code -32012 with the message "\<path> isn’t a text file that
   can be edited". Files larger than 16 MiB get error code -32001. When the file does not exist, the missing folders
   are created and the file is treated as a new file.
3. If the file is already open in this window, that buffer is used. Otherwise a tab is opened in the background
   without switching to it, and it stays open after the write. A file already open in another window gets error code
   -32002 with the message "\<path> is open in another window". When the buffer is read-only, the error code is -32003
   with the reason it is read-only. When all files are set to read-only, the error code is -32003 with the message
   "All files are set to read-only". When the buffer is in a temporary state, the error code is -32002 with the message
   "the document was closed or changed since the plugin read it". When the buffer is not a text document, the error
   code is -32012. When the buffer is larger than 16 MiB, the error code is -32001.
4. Record the baseline, see the next section.
5. Compare the new text with the buffer and apply only the changed lines as one undo step. The selection moves with
   the original text. Line breaks in the new text are all converted to the document's existing line break, so `\n`,
   `\r\n` and `\r` can all be written and the file's original line break style is unchanged. When the text has not
   changed, no edit is made.
6. If the buffer has unsaved changes or the file is new, it is saved to disk, keeping the document's existing
   encoding and BOM. When saving fails, the error code is -32007 with the message "\<path> could not be saved". The
   buffer has already been modified and the baseline has already been recorded.

Writes and rejections run one at a time in order of arrival, and each plugin can have at most 8 queued. Beyond that,
the error code is -32005. `winc/getBaseline`, `winc/listChanges` and `winc/keepChanges` do not enter the queue and
are handled immediately, so call them only after the response to the write has arrived. The baseline is recorded
before the response.

## Baselines

The baseline is the content of the file from before this plugin first modified it. With a baseline, you can tell what
the plugin changed and can restore the file to its original state.

- **When it is recorded.** A baseline for a file is recorded only when a plugin's first write in this window changes
  the file's content or creates the file. A write whose content equals the buffer does not change the file and
  records no baseline. Later writes to the same file leave the baseline unchanged, and it stays the earliest one.
- **Content.** When the file existed, it is the text from before the write, decoded the way the document is decoded,
  keeping the original line breaks and without the BOM. When the file was created by this write, there is no text. It
  appears as `null` in `winc/getBaseline`, and `created` is `true` in `winc/listChanges`.
- **Key.** Baselines are recorded by the file's document path in the editor, with symbolic links resolved. A workspace
  folder opened through a symbolic link still uses the spelling it was opened with. So the path returned by
  `winc/listChanges` may be spelled differently from the path given at the write, and either spelling can be passed
  to `winc/getBaseline`, `winc/keepChanges` and `winc/rejectChanges`.
- **Ownership.** A baseline belongs to this plugin in this window and is not cleared when the plugin process
  restarts. After the workspace folder changes, the old records are discarded at the next write or rejection. They
  are lost when the window closes.
- **Capacity.** Each plugin can record at most 1024 files, and the baseline text totals at most 128 MiB. Beyond that,
  writing a new file that has no baseline yet gets error code -32005 with the message "there are too many unreviewed
  changes, keep or reject some first". Files that already have a baseline are not affected.

A plugin should call `winc/keepChanges` or `winc/rejectChanges` promptly after review, so the baselines are released.

## winc/getBaseline

Reads the baseline of a file.

| Field    | Type   | Required   | Description                          |
| -------- | ------ | ---------- | ------------------------------------ |
| `path`   | string | One of two | A path on this machine               |
| `remote` | object | One of two | A location on an SSH host, see below |

The response is `{ "text": string or null }`. When the file did not exist originally, `text` is `null`.

| Error code | Situation                                                                                          |
| ---------- | -------------------------------------------------------------------------------------------------- |
| -32010     | No `edit` permission                                                                               |
| -32013     | This plugin has not written this file, or has already kept or rejected it. The message is "there is no recorded change for \<path>" |
| -32006     | The location is not on this machine and not on this window's host                                  |

Reading a baseline shares the 32 MiB per second rate with other editor reads, and requests beyond the rate are
deferred.

```json
{"jsonrpc":"2.0","id":4,"method":"winc/getBaseline","params":{"path":"/work/src/lib.rs"}}
```

```json
{"jsonrpc":"2.0","id":4,"result":{"text":"pub fn add(a: i32, b: i32) -> i32 {\n    a - b\n}\n"}}
```

## winc/listChanges

Lists the files this plugin has written and not yet kept or rejected. There are no parameters, and `params` can be
omitted or `{}`.

The response is `{ "changes": [ { "path": ..., "created": ... } ] }`, ordered by the time of each file's first write.

| Field     | Type    | Description                                                                              |
| --------- | ------- | ---------------------------------------------------------------------------------------- |
| `path`    | string  | The file's absolute path on this machine, for the spelling see "Key" in [Baselines](#baselines) |
| `created` | boolean | The file was created by the plugin's write. When `true`, the baseline is `null` and rejecting deletes the file |

Without the `edit` permission the error code is -32010. The response lists only files on this machine.

## winc/keepChanges

Keeps the changes and forgets the baselines, without changing any file. A later write to the file records a new
baseline.

| Field   | Type                 | Required | Description                                                                                                  |
| ------- | -------------------- | -------- | ------------------------------------------------------------------------------------------------------------ |
| `paths` | string array or null | No       | The absolute paths on this machine of the files to keep, at most 1024 items, each non-empty and without NUL. When missing or `null`, all are kept. It cannot be written as a `remote` object |

The response is `{}`. Paths in `paths` that have no baseline are ignored without an error. Paths that are not absolute
paths on this machine are also ignored. A parameter of the wrong type (not an array, an item that is not a string,
more than 1024 items) gets error code -32602. Without the `edit` permission the error code is -32010.

## winc/rejectChanges

Rejects the changes, restores the file to the baseline and forgets the baseline.

| Field   | Type                 | Required | Description                                                                |
| ------- | -------------------- | -------- | -------------------------------------------------------------------------- |
| `paths` | string array or null | No       | Same as `winc/keepChanges`. When missing or `null`, all of this plugin's changes are rejected |

The response is `{}`. Each file is handled in order of first write.

- **Files whose baseline is text.** The text is written back through the buffer as one undo step, then saved, and the
  baseline is forgotten. Whatever the file's current content is, it is overwritten, including the plugin's later
  writes and the user's later edits. Winc does not check whether the file has been changed since. Rejection works only
  per whole file, with no per-section or per-line rejection.
- **Files created by the plugin (`created`).** Its tab is closed, unsaved changes in the tab are discarded, and the
  file is moved to the system trash, or deleted directly when the system has no trash. A file that no longer exists is
  not a failure. Then the baseline is forgotten.
- When a file fails, that file's baseline is kept and the remaining files continue to be handled. The response is the
  first failure's error. The path check is also performed during restoring, but restoring allows paths that pass
  through `.git`.
- Paths in `paths` that have no baseline are ignored. When there are no files to reject, the response is `{}`
  directly.

The errors are the same as for writing through the buffer: -32010 (no permission, or the path is outside the
workspace), -32012, -32001, -32002, -32003, -32005 and -32007, with the message naming the file that failed.
Rejections share one queue with writes, and no more than 8 requests can be queued at the same time. Rejections run in
the queue in order of arrival.

Because Winc does not judge for the plugin whether the file has been changed since, a plugin that wants to avoid
overwriting someone else's changes must check on its own before rejecting. See
[How the official plugin agent does it](#how-the-official-plugin-agent-does-it).

## winc/showDiff

Compares two sides in a diff tab. This is Winc's built-in diff view. It uses the same interface and limits as
"Compare with Other Tab", and is used to let the user review changes.

| Field   | Type   | Required | Description                                                                                                |
| ------- | ------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| `title` | string | No       | The tab title, at most 80 characters. The default is the two column titles joined as "left ↔ right"       |
| `left`  | object | Yes      | The left side, usually before the change                                                                   |
| `right` | object | Yes      | The right side, usually after the change                                                                   |
| `id`    | string | No       | 1 to 256 characters. When the same process calls again with the same `id`, the tab that is still open is updated in place |

Each side is one of the three forms in the following table.

| Form     | Fields                                                | Description                                                                                                                                    |
| -------- | ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Text     | `text` is a string, optional `title`                  | Read-only text supplied by the plugin. The column title defaults to "Before" (left) and "After" (right)                                        |
| Snapshot | `text` is `{ path or remote }`, optional `title`      | A read-only snapshot of a file, always read from disk even when the file is already open in the editor. It has no editable file association    |
| File     | `path` or `remote`, optional `title`, no `text`       | A file. When the file is open, the buffer's text is shown, including unsaved changes. Otherwise the file is read. When the right side is a file, you can edit it directly in the diff view. When both sides are files, they follow their own documents, as in "Compare". The column title defaults to the file's path relative to the workspace folder |

Every `title` is single-line text of at most 80 characters, with control characters replaced by spaces. On the same
side, a `text` string cannot be given together with `path` or `remote`, otherwise the error code is -32602.
The language is taken from the file name of a file side. When both sides are text, it is taken from the right column
title treated as a file name, then from the left, so giving a text side a title with an extension (for example
`lib.rs`) gives syntax coloring.

The response is `{ "tab": integer }`, and the tab is already open. `tab` is the number of the diff tab.

The rules are as follows.

- **Permission.** When both sides are text, no permission is needed. When there is a file side or a snapshot side,
  every request needs the `file` permission, with a workspace or all scope, and `edit` is not enough. Without it the
  error code is -32010.
- **User action.** Opening a new tab, and changing an existing tab's file association (changing the file, swapping the
  two sides, switching among text, snapshot and file), requires that the user used the plugin within 5 seconds, and
  this can be used only once. Otherwise the error code is -32009 with the message "winc/showDiff is only allowed once
  within 5 seconds after a click on the plugin, an action or a page you opened". Updating an already open tab with an
  `id` needs no user action when the file association is unchanged, does not change focus, and keeps the scroll
  position.
- **Replacement.** A diff tab with the same title is replaced, as in "Compare". When the same `id` has several
  unfinished requests at the same time, only the latest can update the original tab. Earlier ones get error code
  -32007 with the message "The comparison was closed or replaced." and no tab is opened.
- **Concurrency.** Each plugin can have at most 8 diffs in preparation at the same time (`diffJobs`). Beyond that, the
  error code is -32005.
- **Size.** When a side is a file, the maximum is 16 MiB. Beyond that, as in "Compare", it shows ""\<name>" is too
  large to show a diff". A binary file shows ""\<name>" is a binary file, so no diff is shown". Both cases have error
  code -32007 with exactly these messages, and other comparison failures such as a read failure also have error code
  -32007. The text side is limited by the 1 MiB for the whole message, so use a file side for larger content. Reading
  a file has a 60 second time limit.
- **Alias check.** For a file side, Winc checks the requested path against the identity of the actual file to find the
  same file if it is already open. When Winc cannot confirm the source, or cannot rule out an alias within 1024
  documents, the error code is -32010 and the comparison is refused.
- **Errors.** When the location is not on this machine and not on this window's host, the error code is -32006. When
  the workspace or SSH connection changes, the request is cancelled with error code -32006. A comparison failure (a
  read failure, a file that cannot be compared) has error code -32007. A cancelled request has error code -32800. An
  unfinished `winc/showDiff` can be cancelled with `$/cancelRequest`.

The tab looks the same as "Compare with Other Tab": two columns side by side, column titles at the top, switchable to
a single-column view, and "No Differences" shown when the two sides are identical.

**Who can accept changes.** The diff view itself has no protocol action for "accept" or "reject". When both sides are
text, the view is read-only and the user can only look. When the right side is a file, the user can edit that file in
the diff view. The edit acts on the file's buffer and is saved with the ordinary save command. Winc does not report
the user's actions in the view to the plugin, and the plugin can learn only through `winc/diffClosed` that the tab was
closed. A plugin must provide its own buttons for keeping and rejecting, and then call `winc/keepChanges` and
`winc/rejectChanges`.

### winc/diffClosed

When a diff tab opened by the plugin is closed, Winc sends a notification.

| Field | Type           | Description                                                                  |
| ----- | -------------- | ---------------------------------------------------------------------------- |
| `tab` | integer        | The number of the closed tab, the value in the `winc/showDiff` response      |
| `id`  | string or null | The `id` in the request, or `null` when the request had no `id`              |

After the process stops, the tab stays open but no longer belongs to the next process. When the process stops while a
request is still in progress, no tab is opened.

## Relationship to the editor state

Writes are made on the editor's buffer, so they deal with the state already in the editor.

- **The user is editing.** When the buffer has unsaved changes, the write overwrites them and saves, see
  [Unsaved buffers](#unsaved-buffers). The user can undo.
- **The file is modified by another program.** The baseline is the content of the buffer (or of the disk when the file
  is not open) at write time, and does not change because of later external changes. When rejecting, Winc does not
  compare the file's current content with what the plugin last wrote, so external changes are overwritten. A plugin
  that needs to protect those changes must read on its own before rejecting (the buffer when `unsaved` is true, the
  disk when false), confirm that both still equal what it last wrote, and not reject if they are not equal.
- **The file is open in another window.** Both writes and rejections are refused with error code -32002, because two
  windows cannot edit the same buffer at the same time.

## SSH and remote folders

When the workspace folder is on an SSH host, support for each item is as follows.

| Item                                                         | Supported  | Description                                                                                                                 |
| ------------------------------------------------------------ | ---------- | --------------------------------------------------------------------------------------------------------------------------- |
| Writing through the editor (`winc/writeFile` with only `text`) | No         | The path can only be an absolute path on this machine. A `remote` or a remote path gets error code -32006 with the message "{host}:\<path> isn't an absolute path on this machine", and nothing is written and no baseline is recorded |
| `winc/listChanges`                                           | Local only | The response contains only files on this machine                                                                            |
| `paths` of `winc/keepChanges` and `winc/rejectChanges`       | Local only | Only strings of paths on this machine are accepted, not `remote` objects                                                    |
| `remote` of `winc/getBaseline`                               | No baseline | A remote file never has a baseline, and the response is -32013. When the host is unavailable it is -32006                  |
| `unsaved` of `winc/readFile`                                 | Yes        | Reads an already open text tab on this window's host. It needs the `file` permission, must be within the granted scope and must use the original connection |
| `winc/showDiff`                                              | Yes        | A file side and a snapshot side can be on the host of this window with a usable connection. Reads go through the connection, and the result is discarded when the connection changes, with error code -32006 |

So for an SSH workspace, Winc provides no baselines and no rejection, and a plugin that needs review must record the
content to be reviewed itself, for example the text from before the write. The official plugin agent maintains its own
list of changes for folders on SSH hosts, see the next section.

## How the official plugin agent does it

The official plugin agent declares the three permissions `"process"`, `"file"` and `"edit"`. It writes the files the
agent wants to modify with `winc/writeFile` and organizes review with the methods on this page.
The requests for each operation are as follows.

| User operation          | Requests the plugin sends                                                                                                                                  |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The agent writes a file | `winc/writeFile` with only `path` and `text`. After the write and when the page opens, it calls `winc/listChanges` to refresh the list                     |
| Reading a file          | `winc/readFile` with `unsaved: true`, so the agent sees the unsaved text                                                                                   |
| Viewing a diff          | `winc/getBaseline` for the text from before the write, `winc/readFile` with `unsaved: true` for the current text, then `winc/showDiff` with text on both sides and an `id` of `agent-review:` plus a sequence number |
| Keep                    | `winc/keepChanges` with the file's path                                                                                                                    |
| Reject                  | It first reads the buffer and the disk and confirms both still equal the text the plugin remembers as the agent's last write, and only then calls `winc/rejectChanges`. When the text no longer matches, it leaves the file unchanged and tells the user |
| Keep all, reject all    | It handles files one by one, with each call carrying that file's path. Reject all first asks the user to confirm in the list                               |

After a file is kept or rejected, if that file's diff tab is still open, the plugin sends another `winc/showDiff` with
the same `id` and the file's current text on both sides, so the tab turns into "No Differences" in place and the
scroll position is unchanged. When it receives `winc/diffClosed`, it forgets that `id`. Some agents write files
themselves and only report the changes in tool calls. The plugin puts such reports in the same list as the baselines
Winc records, and for those reports it reconstructs the text from before the change itself and writes it back with
`winc/writeFile`. For folders on SSH hosts, Winc lists only changes to local files, and the plugin maintains the list
from its own records instead, see its bundled documentation.

The leased files used by staged saves in [Document Views and Previews](/docs/code-plugins/document-views.md) are
implemented by `stage.rs` and `lease.rs` in the shared Rust library `winc-plugin`. The agent's review flow does not
use them.

## Complete example

The following are the messages of one review. `Plugin -> Winc` means the plugin sends it, and `Winc -> Plugin` means
Winc sends it.

```text
Plugin -> Winc  Modify an existing file
{"jsonrpc":"2.0","id":1,"method":"winc/writeFile","params":{"path":"/work/src/lib.rs","text":"pub fn add(a: i32, b: i32) -> i32 {\n    a + b\n}\n"}}
Winc -> Plugin
{"jsonrpc":"2.0","id":1,"result":{}}

Plugin -> Winc  Create a new file, creating missing folders too
{"jsonrpc":"2.0","id":2,"method":"winc/writeFile","params":{"path":"/work/src/util/id.rs","text":"pub fn id<T>(x: T) -> T {\n    x\n}\n"}}
Winc -> Plugin
{"jsonrpc":"2.0","id":2,"result":{}}

Plugin -> Winc  List files not yet reviewed
{"jsonrpc":"2.0","id":3,"method":"winc/listChanges","params":{}}
Winc -> Plugin
{"jsonrpc":"2.0","id":3,"result":{"changes":[{"path":"/work/src/lib.rs","created":false},{"path":"/work/src/util/id.rs","created":true}]}}

Plugin -> Winc  Get the baseline, then read the current text in the buffer
{"jsonrpc":"2.0","id":4,"method":"winc/getBaseline","params":{"path":"/work/src/lib.rs"}}
Winc -> Plugin
{"jsonrpc":"2.0","id":4,"result":{"text":"pub fn add(a: i32, b: i32) -> i32 {\n    a - b\n}\n"}}
Plugin -> Winc
{"jsonrpc":"2.0","id":5,"method":"winc/readFile","params":{"path":"/work/src/lib.rs","unsaved":true}}
Winc -> Plugin
{"jsonrpc":"2.0","id":5,"result":{"text":"pub fn add(a: i32, b: i32) -> i32 {\n    a + b\n}\n"}}

Plugin -> Winc  Open a diff tab, the user just clicked the plugin's button
{"jsonrpc":"2.0","id":6,"method":"winc/showDiff","params":{"id":"review:/work/src/lib.rs","title":"src/lib.rs","left":{"title":"lib.rs","text":"pub fn add(a: i32, b: i32) -> i32 {\n    a - b\n}\n"},"right":{"title":"lib.rs","text":"pub fn add(a: i32, b: i32) -> i32 {\n    a + b\n}\n"}}}
Winc -> Plugin
{"jsonrpc":"2.0","id":6,"result":{"tab":21}}

Plugin -> Winc  The user kept lib.rs
{"jsonrpc":"2.0","id":7,"method":"winc/keepChanges","params":{"paths":["/work/src/lib.rs"]}}
Winc -> Plugin
{"jsonrpc":"2.0","id":7,"result":{}}

Plugin -> Winc  The user rejected the remaining changes, and the new file is moved to the trash
{"jsonrpc":"2.0","id":8,"method":"winc/rejectChanges","params":{}}
Winc -> Plugin
{"jsonrpc":"2.0","id":8,"result":{}}

Winc -> Plugin  The user closed the diff tab
{"jsonrpc":"2.0","method":"winc/diffClosed","params":{"tab":21,"id":"review:/work/src/lib.rs"}}
```

Reading the baseline of a file that has not been written.

```json
{"jsonrpc":"2.0","id":9,"method":"winc/getBaseline","params":{"path":"/work/README.md"}}
```

```json
{"jsonrpc":"2.0","id":9,"error":{"code":-32013,"message":"there is no recorded change for /work/README.md"}}
```

Writing a file outside the workspace.

```json
{"jsonrpc":"2.0","id":10,"error":{"code":-32010,"message":"/etc/hosts is outside the workspace folder"}}
```

## Error codes

| Error code | Meaning                                                                                      | Appears in                                                                    |
| ---------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| -32001     | The file or buffer is larger than 16 MiB                                                     | Writes, rejections                                                            |
| -32002     | The file is open in another window, or the buffer is in a temporary state                    | Writes, rejections                                                            |
| -32003     | The buffer is read-only, or all files are set to read-only                                   | Writes, rejections                                                            |
| -32005     | Too many requests of the same kind, or the baselines are full                                | Writes, rejections, `winc/showDiff`                                           |
| -32006     | The location is not on this machine and not on this window's host, or the workspace or connection changed | Writes, `winc/getBaseline`, `winc/showDiff`                      |
| -32007     | Saving failed, the comparison failed, or the diff request was replaced                       | Writes, rejections, `winc/showDiff`                                           |
| -32009     | No user action is available, so a new diff tab cannot be opened                              | `winc/showDiff`                                                               |
| -32010     | No `edit` or `file` permission, the path is outside the workspace or inside `.git`, or the source cannot be verified | All requests on this page                                       |
| -32012     | The file is not a text file that can be edited                                               | Writes, rejections                                                            |
| -32013     | This plugin has no baseline for this file                                                    | `winc/getBaseline`                                                            |
| -32602     | Invalid parameters                                                                           | All requests on this page                                                     |
| -32800     | The request was cancelled                                                                    | `winc/showDiff`                                                               |

## Limits on this page

| Name                | Value                 | Purpose                                                          |
| ------------------- | --------------------- | ---------------------------------------------------------------- |
| Baseline files      | 1024                  | The number of files with a baseline recorded at once per plugin  |
| Baseline text total | 134217728 (128 MiB)   | The total text of all of a plugin's baselines                    |
| `paths`             | 1024                  | The maximum items in `winc/keepChanges` and `winc/rejectChanges` |
| Write queue         | 8                     | Writes and rejections queued at the same time                    |
| `documentBytes`     | 16777216 (16 MiB)     | The size of files and buffers that can be written through the buffer |
| `messageOther`      | 1048576 (1 MiB)       | The body of a single message, limiting `text` writes and the size of a text side |
| `diffJobs`          | 8                     | Diffs prepared at the same time                                  |
| `diffId`            | 256                   | The maximum characters of a diff `id`                            |
| `title`             | 80                    | The maximum characters of a diff title and column title          |
| `interactionSeconds`| 5                     | How long after using the plugin a new diff tab may be opened     |
| `fileSeconds`       | 60                    | The time limit for reading a file side                           |
| `readBytesPerSecond`| 33554432 (32 MiB)     | The rate of buffer and baseline reads                            |

The write queue value and the baseline values are not in `capabilities.limits`. All the other names are in it.

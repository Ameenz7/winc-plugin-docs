---
title: "Tutorial"
weight: 20
---

This page builds a small plugin from scratch, "Mood Note". It has one page with a select box and a "Save" button. The
values of the select box come from `mood.txt` in the project folder, and clicking "Save" writes the current choice back
to that file. The plugin uses the manifest, the `file` permission, a page, nodes, `winc/readFile`, `winc/writeFile` and
page events, which covers the basic flow of writing a code plugin.

The plugin is written in Rust with the shared library `winc-plugin`. A Python version that does not depend on this
library follows, along with the raw JSON messages that the two actually send and receive, which helps if you implement
it in another language. Both versions on this page were run and verified under a script that simulates Winc, and the
message exchange matches what is described below.

## Preparation

- Your Winc version must include code plugins, see [Code Plugin Overview](/docs/code-plugins/overview.md).
- The Rust version needs the Rust toolchain (edition 2024). The shared library `winc-plugin` is in `crates/winc-plugin`
  of the official plugin repository DEEIX-AI/winc-plugins, see
  [Localization, Icons and Packaging](/docs/code-plugins/packaging.md). The steps below reference it through a path
  dependency, so clone the repository to your machine if needed.
- The Python version needs only Python 3.

The plugin folder looks like this. Each file in it is written out below.

```text
acme.mood-note/
├── plugin.json
├── Cargo.toml
├── locales/
│   ├── en-US.json
│   └── zh-CN.json
└── src/
    └── main.rs
```

## Step 1: locale files

The text on the page and the name of the plugin all go into locale files. The manifest references them with `%key%`, and
the process uses the same files to get interface text, see
[Localization, Icons and Packaging](/docs/code-plugins/packaging.md). `locales/zh-CN.json` is as follows.

```json
{
  "plugin.name": "心情记录",
  "plugin.description": "把今天的心情记录到项目中的一个文件。",
  "page.mood": "心情",
  "button.mood": "打开心情页面",
  "mood.title": "今天的心情",
  "mood.options.0": "开心",
  "mood.options.1": "一般",
  "mood.options.2": "低落",
  "save": "保存",
  "saved": "已保存到 mood.txt",
  "failed": "无法写入 mood.txt",
  "no.folder": "请先打开一个文件夹。",
  "error": "请求失败。"
}
```

`locales/en-US.json` has the same keys, with English values.

```json
{
  "plugin.name": "Mood note",
  "plugin.description": "Records today's mood in a file of the project.",
  "page.mood": "Mood",
  "button.mood": "Open the mood page",
  "mood.title": "How do you feel today",
  "mood.options.0": "Happy",
  "mood.options.1": "Fine",
  "mood.options.2": "Low",
  "save": "Save",
  "saved": "Saved to mood.txt",
  "failed": "Could not write mood.txt",
  "no.folder": "Open a folder first.",
  "error": "The request failed."
}
```

The `error` entry is the explanation attached when the process answers a failed Winc request. The other keys are used
below.

## Step 2: the manifest

`plugin.json` is as follows.

```jsonc
{
  "$schema": "https://winc.si/schema/plugin.schema.json",
  "id": "acme.mood-note",
  "name": "%plugin.name%",
  "description": "%plugin.description%",
  "version": "0.1.0",
  "winc": ">=0.3.602",
  "permissions": [
    { "kind": "process", "command": "${plugin:dir}/target/release/winc-mood" },
    { "kind": "process", "command": "${plugin:dir}/target/release/winc-mood.exe" },
    "file"
  ],
  "main": {
    "command": {
      "macos": "${plugin:dir}/target/release/winc-mood",
      "linux": "${plugin:dir}/target/release/winc-mood",
      "windows": "${plugin:dir}/target/release/winc-mood.exe"
    },
    "platforms": ["macos", "linux", "windows"]
  },
  "contributes": {
    "pages": [{ "id": "mood", "title": "%page.mood%" }],
    "buttons": [
      {
        "command": "page:acme.mood-note.mood",
        "where": "tabBar",
        "title": "%button.mood%",
        "icon": "winc:layers"
      }
    ]
  }
}
```

Item by item:

- The two `process` permissions in `permissions` cover the program that `main.command` starts, one for macOS and Linux
  and one for Windows. A program that is not covered cannot be started, see
  [Code Plugin Permissions](/docs/code-plugins/permissions.md). `"file"` lets the plugin read and write files in the
  current folder, and the `winc/readFile` and `winc/writeFile` below need it.
- `main.command` gives the path of the program for each platform, and `${plugin:dir}` is the plugin folder. It points
  directly at the output of `cargo build --release`, so you do not need to copy files during development. For
  publishing, switch to precompiled programs, see the end of this page.
- `contributes.pages` declares the page `mood`, which is placed in an editor tab by default, see
  [Code Plugin Manifest](/docs/code-plugins/manifest.md).
- The `command` of the button is `page:<plugin id>.<page id>`, and clicking it opens this page. `where: "tabBar"`
  places the button in the tab bar.

## Step 3: the process

`Cargo.toml` is as follows.

```toml
[package]
name = "winc-mood"
version = "0.1.0"
edition = "2024"
publish = false

[dependencies]
serde_json = "1"
winc-plugin = { path = "../winc-plugins/crates/winc-plugin" }
```

Adjust the path to where you cloned the repository. `src/main.rs` is as follows.

```rust
use std::path::PathBuf;
use std::sync::Mutex;
use std::time::Duration;

use serde_json::{Value, json};
use winc_plugin::{Call, Cancel, Fault, Handler, Host, Messages, Reply, serve};

const FILE: &str = "mood.txt";
const OPTIONS: [&str; 3] = ["mood.options.0", "mood.options.1", "mood.options.2"];
const TIMEOUT: Duration = Duration::from_secs(10);

#[derive(Default)]
struct State {
    workspace: Option<PathBuf>,
    pages: Vec<u64>,
    mood: usize,
}

struct Mood(Mutex<State>);

impl Mood {
    fn path(state: &State) -> Option<PathBuf> {
        state.workspace.as_ref().map(|dir| dir.join(FILE))
    }

    fn workspace(value: &Value) -> Option<PathBuf> {
        match (value["path"].as_str(), value["remote"].is_null()) {
            (Some(path), true) => Some(PathBuf::from(path)),
            _ => None,
        }
    }

    fn load(&self, host: &Host) {
        let path = Self::path(&self.0.lock().unwrap());
        let Some(path) = path else { return };
        let reply = host.request(
            "winc/readFile",
            json!({"path": path}),
            TIMEOUT,
            &Cancel::default(),
        );
        if let Ok(result) = reply {
            let text = result["text"].as_str().unwrap_or("").trim();
            let index = OPTIONS.iter().position(|key| host.tr(key) == text);
            self.0.lock().unwrap().mood = index.unwrap_or(0);
        }
    }

    fn render(&self, host: &Host, tab: u64, status: &str) {
        let state = self.0.lock().unwrap();
        let options: Vec<&str> = OPTIONS.iter().map(|key| host.tr(key)).collect();
        let nodes = if state.workspace.is_some() {
            json!([
                {"type": "heading", "text": host.tr("mood.title")},
                {"type": "select", "id": "mood", "options": options, "value": state.mood},
                {"type": "button", "id": "save", "text": host.tr("save"), "primary": true},
                {"type": "text", "id": "status", "text": status}
            ])
        } else {
            json!([{"type": "text", "text": host.tr("no.folder")}])
        };
        host.notify("winc/render", json!({"page": "mood", "tab": tab, "nodes": nodes}));
    }

    fn save(&self, host: &Host, tab: u64) {
        let (path, mood) = {
            let state = self.0.lock().unwrap();
            (Self::path(&state), state.mood)
        };
        let Some(path) = path else { return };
        let text = format!("{}\n", host.tr(OPTIONS[mood.min(2)]));
        let reply = host.request(
            "winc/writeFile",
            json!({"path": path, "text": text}),
            TIMEOUT,
            &Cancel::default(),
        );
        let status = host.tr(if reply.is_ok() { "saved" } else { "failed" });
        host.notify(
            "winc/update",
            json!({
                "page": "mood",
                "tab": tab,
                "id": "status",
                "node": {"type": "text", "id": "status", "text": status}
            }),
        );
    }
}

impl Handler for Mood {
    fn notify(&self, host: &Host, method: &str, params: Value) {
        match method {
            "winc/initialize" => {
                self.0.lock().unwrap().workspace = Self::workspace(&params["workspace"]);
            }
            "winc/workspaceChanged" => {
                let tabs = {
                    let mut state = self.0.lock().unwrap();
                    state.workspace = Self::workspace(&params);
                    state.pages.clone()
                };
                self.load(host);
                for tab in tabs {
                    self.render(host, tab, "");
                }
            }
            "winc/pageOpened" => {
                let Some(tab) = params["tab"].as_u64() else { return };
                self.0.lock().unwrap().pages.push(tab);
                self.load(host);
                self.render(host, tab, "");
            }
            "winc/pageClosed" => {
                let tab = params["tab"].as_u64();
                self.0.lock().unwrap().pages.retain(|t| Some(*t) != tab);
            }
            "winc/change" if params["id"] == "mood" && params["property"] == "value" => {
                if let Some(index) = params["value"].as_u64() {
                    self.0.lock().unwrap().mood = index as usize;
                }
            }
            "winc/click" if params["id"] == "save" => {
                if let Some(tab) = params["tab"].as_u64() {
                    self.save(host, tab);
                }
            }
            _ => {}
        }
    }

    fn request(&self, _host: &Host, _call: &mut Call) -> Reply {
        Err(Fault::Method.into())
    }
}

fn fault_key(_: Fault) -> &'static str {
    "error"
}

fn main() {
    let messages = Messages::new(
        &[
            ("en-US", include_str!("../locales/en-US.json")),
            ("zh-CN", include_str!("../locales/zh-CN.json")),
        ],
        fault_key,
    );
    serve(messages, Mood(Mutex::new(State::default())));
}
```

Key points:

- `serve(messages, handler)` sends and receives messages on standard input and output using `Content-Length` frames,
  until it receives `winc/exit` or the input ends. The `notify` method of `Handler` receives notifications from Winc, and
  `request` receives requests from Winc. This plugin has no requests that Winc will send, so it answers every one with
  "method not found" (`-32601`).
- The `workspace` in `winc/initialize` is the folder open in the window, `{path, remote}`, and it is `null` when no
  folder is open. When the folder changes, Winc sends `winc/workspaceChanged`, whose parameters are the new workspace,
  which can also be `null`. For a remote project `remote` is not empty, and this plugin handles only local folders, see
  [Reading and Writing Files](/docs/code-plugins/files.md).
- `winc/pageOpened` carries the tab number `tab`. One page can have several tabs, so every `winc/render` and
  `winc/update` carries `tab`, see [Rendering and Partial Updates](/docs/code-plugins/rendering.md).
- `host.request` sends a request and waits for the response. The reader thread receives responses on another thread, so
  waiting inside a notification handler is safe, and notifications that arrive during the wait are queued.
  `winc/readFile` returns an error when the file does not exist. Here the error is treated as "not recorded yet", and
  the select box stays on the first item.
- When the select box changes, Winc sends `winc/change` with `property` set to `value`, and `value` is the index of the
  option. Re-rendering the whole page resets the select box to the `value` given in the render, so the process keeps the
  current index in its own state and includes it in every render, see
  [Rendering and Partial Updates](/docs/code-plugins/rendering.md).
- Clicking "Save" updates only the `status` node, replaced by `id` with `winc/update` without resending the whole page.
  A `winc/writeFile` that carries only `text` and no `edit` permission writes directly to disk and responds with
  `{"written": true}`, see [Edit Permission and Diffs](/docs/code-plugins/edit-permission.md) for the other behavior.

## Step 4: build and load

1. Run `cargo build --release` in the plugin folder.
2. In "Settings → Plugins" in Winc, choose "Load Development Plugin" and select the `acme.mood-note` folder, see
   [Development Plugins](/docs/usage/dev-plugins.md#registering). You can also run `winc plugin check` first to check the
   manifest. It points out programs not covered by permissions, misspelled page ids and so on, see
   [Validation and errors](/docs/code-plugins/manifest.md#validation-and-errors).
3. Turn the plugin on, check the program to be started and "Read and write files in the workspace folder" in the approval
   dialog, and confirm. For the approval flow see [Enabling and Approving](/docs/usage/enable-approve.md#approval).
4. Open a folder and click the button on the tab bar, or run the page's open command in the command palette. The page
   shows a select box and a button. Choose "Low" and click "Save". `mood.txt` appears in the folder, and the page shows
   "Saved to mood.txt". Close and reopen the page, and the select box returns to "Low".

After you change `src/main.rs`, rebuild and then restart the process, because Winc compares only the launch command and
the permissions and does not watch the program file. For the three ways to restart, see
[Process Lifecycle](/docs/code-plugins/lifecycle.md). When you change only `plugin.json` or the locale files, Winc
rereads them automatically.

## The actual message exchange

Below are the messages common to both versions. Each message begins with `Content-Length: <number of bytes>` and a blank
line, and the body is UTF-8 JSON. Only the body is written here. `->` means the plugin process sends to Winc, and `<-`
means Winc sends to the plugin process.

```text
<- {"jsonrpc":"2.0","method":"winc/initialize","params":{"protocol":1,"locale":"en-US","plugin":"acme.mood-note","settings":{},"workspace":{"path":"/work/demo","remote":null},"capabilities":{...}}}
<- {"jsonrpc":"2.0","method":"winc/pageOpened","params":{"page":"mood","tab":7}}
-> {"jsonrpc":"2.0","id":1,"method":"winc/readFile","params":{"path":"/work/demo/mood.txt"}}
<- {"jsonrpc":"2.0","id":1,"error":{"code":-32007,"message":"..."}}
-> {"jsonrpc":"2.0","method":"winc/render","params":{"page":"mood","tab":7,"nodes":[
     {"type":"heading","text":"How do you feel today"},
     {"type":"select","id":"mood","options":["Happy","Fine","Low"],"value":0},
     {"type":"button","id":"save","text":"Save","primary":true},
     {"type":"text","id":"status","text":""}]}}
<- {"jsonrpc":"2.0","method":"winc/change","params":{"page":"mood","tab":7,"id":"mood","property":"value","value":2}}
<- {"jsonrpc":"2.0","method":"winc/click","params":{"page":"mood","tab":7,"id":"save"}}
-> {"jsonrpc":"2.0","id":2,"method":"winc/writeFile","params":{"path":"/work/demo/mood.txt","text":"Low\n"}}
<- {"jsonrpc":"2.0","id":2,"result":{"written":true}}
-> {"jsonrpc":"2.0","method":"winc/update","params":{"page":"mood","tab":7,"id":"status","node":{"type":"text","id":"status","text":"Saved to mood.txt"}}}
```

For layout, the `winc/render` above is split across several lines, and the real frame is one line of JSON. The
`capabilities` of `winc/initialize` is omitted. The error response to `winc/readFile` is returned by Winc when the file
does not exist. The `-32007` here is the error code for a failed read, and the message text follows Winc's language.
For error codes and limits see [Protocol](/docs/code-plugins/protocol.md).

## The same plugin in Python

The protocol requires only JSON-RPC on standard input and output, so any language can implement it. Below is a Python
version that uses no libraries. Its `request` function sends a request and keeps reading until it receives the response
with the same `id`, and other messages that arrive in the meantime are put in a queue and handled in order later.

In the manifest, replace `permissions` and `main` with the following.

```jsonc
"permissions": [{ "kind": "process", "command": "python3" }, "file"],
"main": { "command": "python3 ${plugin:dir}/main.py" }
```

`main.py` (the page text is written directly in the script and does not use locale files) is as follows.

```python
import json
import os
import sys
from collections import deque

MOODS = ["Happy", "Fine", "Low"]
FILE = "mood.txt"

state = {"workspace": None, "mood": 0, "tabs": set()}
backlog = deque()
last_id = 0


def read_message():
    length = None
    while True:
        line = sys.stdin.buffer.readline()
        if not line:
            return None
        line = line.strip()
        if not line:
            break
        name, _, value = line.partition(b":")
        if name.lower() == b"content-length":
            length = int(value)
    if length is None:
        return None
    return json.loads(sys.stdin.buffer.read(length))


def send(message):
    message["jsonrpc"] = "2.0"
    body = json.dumps(message, ensure_ascii=False).encode("utf-8")
    sys.stdout.buffer.write(b"Content-Length: %d\r\n\r\n" % len(body) + body)
    sys.stdout.buffer.flush()


def request(method, params):
    """Send a request and return (result, error). Other messages that arrive meanwhile are kept."""
    global last_id
    last_id += 1
    send({"id": last_id, "method": method, "params": params})
    while True:
        message = read_message()
        if message is None:
            sys.exit(0)
        if "method" not in message and message.get("id") == last_id:
            return message.get("result"), message.get("error")
        backlog.append(message)


def note_path():
    workspace = state["workspace"]
    if workspace and workspace.get("remote") is None and workspace.get("path"):
        return os.path.join(workspace["path"], FILE)
    return None


def load():
    path = note_path()
    if path is None:
        return
    result, error = request("winc/readFile", {"path": path})
    if error is None and result.get("text", "").strip() in MOODS:
        state["mood"] = MOODS.index(result["text"].strip())


def render(tab, status=""):
    if note_path() is None:
        nodes = [{"type": "text", "text": "Open a folder first."}]
    else:
        nodes = [
            {"type": "heading", "text": "How do you feel today"},
            {"type": "select", "id": "mood", "options": MOODS, "value": state["mood"]},
            {"type": "button", "id": "save", "text": "Save", "primary": True},
            {"type": "text", "id": "status", "text": status},
        ]
    send({"method": "winc/render", "params": {"page": "mood", "tab": tab, "nodes": nodes}})


def save(tab):
    path = note_path()
    if path is None:
        return
    _, error = request("winc/writeFile", {"path": path, "text": MOODS[state["mood"]] + "\n"})
    status = "Could not write mood.txt" if error else "Saved to mood.txt"
    node = {"type": "text", "id": "status", "text": status}
    send({"method": "winc/update", "params": {"page": "mood", "tab": tab, "id": "status", "node": node}})


def handle(message):
    method, params = message.get("method"), message.get("params") or {}
    if method == "winc/initialize":
        state["workspace"] = params.get("workspace")
    elif method == "winc/workspaceChanged":
        state["workspace"] = message.get("params")
        load()
        for tab in state["tabs"]:
            render(tab)
    elif method == "winc/pageOpened":
        state["tabs"].add(params["tab"])
        load()
        render(params["tab"])
    elif method == "winc/pageClosed":
        state["tabs"].discard(params.get("tab"))
    elif method == "winc/change" and params.get("id") == "mood" and params.get("property") == "value":
        state["mood"] = int(params["value"])
    elif method == "winc/click" and params.get("id") == "save":
        save(params["tab"])
    elif method == "winc/exit":
        sys.exit(0)


while True:
    message = backlog.popleft() if backlog else read_message()
    if message is None:
        break
    handle(message)
```

Points to note when implementing in another language:

- The frame header needs only `Content-Length`, whose value is the number of bytes of the body, not characters. Every
  message you output must carry `"jsonrpc": "2.0"`.
- Notifications have no `id` and need no response. Requests from Winc carry an `id` and must be answered, with `result`
  on success and `error` on failure, see [Protocol](/docs/code-plugins/protocol.md).
- Use an integer `id` when sending requests to Winc. The `id` in the response is the same, and a response has no
  `method` field.
- The loop that reads standard input must not stop handling other messages because it is waiting for a certain response.
  Otherwise Winc's write queue fills up and Winc stops the process, see
  [Process Lifecycle](/docs/code-plugins/lifecycle.md).
- Standard output may carry only protocol frames. Write debugging information to standard error, where it appears in the
  plugin's output log.

## Next steps

- To make the page the way to open some kind of file, add `opens` to the page declaration, see
  [Pages](/docs/code-plugins/pages.md). Each file then has its own tab, and the process reads that file with `tab`, see
  [File Pages](/docs/code-plugins/file-pages.md#reading-its-own-file).
- To read and write the text in the editor, or let the user review changes, see
  [Text Documents](/docs/code-plugins/documents.md) and [Edit Permission and Diffs](/docs/code-plugins/edit-permission.md).
- To use more nodes, see [Page Nodes](/docs/code-plugins/nodes.md).
- For publishing, compile the program for each platform, write the download URL, SHA-256 and size in `main.binaries` in
  the manifest, and point `main.command` at the program in `${plugin:dir}/.winc-bin/`, see
  [Localization, Icons and Packaging](/docs/code-plugins/packaging.md).
- For problems met during development see [Development and Troubleshooting](/docs/code-plugins/troubleshooting.md).

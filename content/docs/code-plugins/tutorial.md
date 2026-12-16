---
title: "14.13 教程"
weight: 130
---

本节从头做一个小插件「心情记录」。它有一个页面，页面上有一个选择框和一个「保存」按钮，选择框的值来自项目文件夹中的
`mood.txt`，点击「保存」把当前选择写回这个文件。插件用到清单、`file` 权限、页面、节点、`winc/readFile`、`winc/writeFile`
以及页面事件，覆盖了写一个代码插件的基本流程。

插件用 Rust 和共享库 `winc-plugin` 写成，随后给出不依赖这个库的 Python 版本，并列出两者实际收发的原始 JSON 消息，
便于用其他语言实现。本节的两个版本都已在模拟 Winc 的脚本下运行验证，消息交换与下文一致。

## 准备

- Winc 的版本须包含代码插件，见 [14.1 概述](/docs/code-plugins/overview.md)。
- Rust 版本需要 Rust 工具链（edition 2024）。共享库 `winc-plugin` 在官方插件仓库 DEEIX-AI/winc-plugins 的
  `crates/winc-plugin` 中，见 [14.12 本地化、图标与打包](/docs/code-plugins/packaging.md)。下文用路径依赖引用它，需要时把仓库克隆到本机。
- Python 版本只需要 Python 3。

插件目录如下，本节逐个写出其中的文件：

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

## 第一步：语言文件

页面上的文字和插件的名称都放进语言文件。清单用 `%键%` 引用，进程用同一批文件取得界面文字，见
[14.12 本地化、图标与打包](/docs/code-plugins/packaging.md)。`locales/zh-CN.json`：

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

`locales/en-US.json` 的键相同，值为英文：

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

`error` 一项是进程回答 Winc 的请求失败时附带的说明。其余的键在下文使用。

## 第二步：清单

`plugin.json`：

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

逐项说明：

- `permissions` 中的两个 `process` 权限覆盖 `main.command` 启动的程序，一个给 macOS 和 Linux，一个给 Windows。没有被覆盖的程序不能启动，
  见 [14.3 权限与批准](/docs/code-plugins/permissions.md)。`"file"` 允许插件读写当前文件夹内的文件，下文的 `winc/readFile` 与
  `winc/writeFile` 需要它。
- `main.command` 按系统给出程序的路径，`${plugin:dir}` 是插件目录。这里直接指向 `cargo build --release` 的产物，开发时不必复制文件。
  发布时改为预编译程序，见本节末尾。
- `contributes.pages` 声明页面 `mood`，默认放在编辑器标签页中，见 [14.2 清单](/docs/code-plugins/manifest.md)。
- 按钮的 `command` 是 `page:<插件标识>.<页面标识>`，点击后打开这个页面。`where: "tabBar"` 把按钮放在标签栏。

## 第三步：进程

`Cargo.toml`：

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

路径按你克隆仓库的位置调整。`src/main.rs`：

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

要点：

- `serve(messages, handler)` 在标准输入输出上按 `Content-Length` 帧收发消息，直到收到 `winc/exit` 或输入结束。`Handler` 的 `notify`
  收到 Winc 发来的通知，`request` 收到 Winc 发来的请求。本插件没有 Winc 会发来的请求，一律回答「方法不存在」（`-32601`）。
- `winc/initialize` 的 `workspace` 是窗口打开的文件夹 `{path, remote}`，没有打开文件夹时为 `null`。文件夹变化时 Winc 发出
  `winc/workspaceChanged`，参数就是新的工作区，也可能是 `null`。远端项目的 `remote` 不为空，本插件只处理本机文件夹，
  见 [14.8 文档与文件](/docs/code-plugins/files.md)。
- `winc/pageOpened` 带有标签编号 `tab`。同一个页面可以有多个标签，所以每次 `winc/render` 和 `winc/update` 都带上 `tab`，见
  [14.6 页面](/docs/code-plugins/pages.md)。
- `host.request` 发出请求并等待应答，读取线程在另一个线程上接收应答，所以在通知处理函数里等待是安全的，等待期间到达的通知排队。
  `winc/readFile` 在文件不存在时返回错误，这里把错误当作「还没有记录」，选择框保持第一项。
- 选择框改变时 Winc 发出 `winc/change`，`property` 为 `value`，`value` 是选项的序号。整页重新渲染会把选择框恢复为渲染中给出的
  `value`，所以进程把当前序号记在自己的状态里，每次渲染都带上它，见 [14.6 页面](/docs/code-plugins/pages.md)。
- 点击「保存」时只更新 `status` 节点，用 `winc/update` 按 `id` 替换，不重发整个页面。不带 `edit` 权限、只带 `text` 的
  `winc/writeFile` 直接写磁盘，应答 `{"written": true}`，见 [14.9 编辑权限与差异](/docs/code-plugins/edit-permission.md) 对另一种行为的说明。

## 第四步：构建并加载

1. 在插件目录运行 `cargo build --release`。
2. 在 Winc 的「设置 → 插件」中选择「加载开发插件」，选择 `acme.mood-note` 目录，见 [10.1 节](/docs/develop.md#101-登记)。
   也可以先运行 `winc plugin check` 检查清单，它会指出没有被权限覆盖的程序、写错的页面标识等，见
   [14.2 清单](/docs/code-plugins/manifest.md) 的「校验与错误」。
3. 开启插件，在批准对话框中核对要启动的程序和「读写工作区目录内的文件」，确认。批准流程见 [7.3 节](/docs/enable-approve.md#73-批准)。
4. 打开一个文件夹，点击标签栏上的按钮，或在命令面板中执行页面的打开命令。页面显示选择框和按钮。选「低落」，点击「保存」，
   文件夹中出现 `mood.txt`，页面显示「已保存到 mood.txt」。关闭再打开页面，选择框回到「低落」。

修改了 `src/main.rs` 之后重新构建，再重新启动进程，因为 Winc 只比较启动命令和权限，不监视程序文件。重新启动的三个入口见
[14.4 进程的生命周期](/docs/code-plugins/lifecycle.md)。只修改 `plugin.json` 或语言文件时，Winc 自动重新读取。

## 消息的实际交换

下面是两个版本共有的消息。每条消息都以 `Content-Length: <字节数>` 和一个空行开头，正文是 UTF-8 的 JSON，这里只写正文。
`->` 表示插件进程发给 Winc，`<-` 表示 Winc 发给插件进程。

```text
<- {"jsonrpc":"2.0","method":"winc/initialize","params":{"protocol":1,"locale":"zh-CN","plugin":"acme.mood-note","settings":{},"workspace":{"path":"/work/demo","remote":null},"capabilities":{...}}}
<- {"jsonrpc":"2.0","method":"winc/pageOpened","params":{"page":"mood","tab":7}}
-> {"jsonrpc":"2.0","id":1,"method":"winc/readFile","params":{"path":"/work/demo/mood.txt"}}
<- {"jsonrpc":"2.0","id":1,"error":{"code":-32007,"message":"..."}}
-> {"jsonrpc":"2.0","method":"winc/render","params":{"page":"mood","tab":7,"nodes":[
     {"type":"heading","text":"今天的心情"},
     {"type":"select","id":"mood","options":["开心","一般","低落"],"value":0},
     {"type":"button","id":"save","text":"保存","primary":true},
     {"type":"text","id":"status","text":""}]}}
<- {"jsonrpc":"2.0","method":"winc/change","params":{"page":"mood","tab":7,"id":"mood","property":"value","value":2}}
<- {"jsonrpc":"2.0","method":"winc/click","params":{"page":"mood","tab":7,"id":"save"}}
-> {"jsonrpc":"2.0","id":2,"method":"winc/writeFile","params":{"path":"/work/demo/mood.txt","text":"低落\n"}}
<- {"jsonrpc":"2.0","id":2,"result":{"written":true}}
-> {"jsonrpc":"2.0","method":"winc/update","params":{"page":"mood","tab":7,"id":"status","node":{"type":"text","id":"status","text":"已保存到 mood.txt"}}}
```

为了排版，上面的 `winc/render` 分成了几行，真实的帧是一行 JSON。`winc/initialize` 的 `capabilities` 省略。
`winc/readFile` 的错误应答在文件不存在时由 Winc 返回，这里的 `-32007` 是读取失败的错误码，说明文字以 Winc 的语言为准。
错误码和限额见 [14.5 协议](/docs/code-plugins/protocol.md)。

## 用 Python 写同一个插件

协议只要求标准输入输出上的 JSON-RPC，任何语言都能实现。下面是不使用任何库的 Python 版本。它的 `request` 函数发出请求后继续读取，
直到收到同一个 `id` 的应答，其间到达的其他消息放入队列，稍后按顺序处理。

清单中把 `permissions` 与 `main` 换成：

```jsonc
"permissions": [{ "kind": "process", "command": "python3" }, "file"],
"main": { "command": "python3 ${plugin:dir}/main.py" }
```

`main.py`（页面文字直接写在脚本里，没有使用语言文件）：

```python
import json
import os
import sys
from collections import deque

MOODS = ["开心", "一般", "低落"]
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
        nodes = [{"type": "text", "text": "请先打开一个文件夹。"}]
    else:
        nodes = [
            {"type": "heading", "text": "今天的心情"},
            {"type": "select", "id": "mood", "options": MOODS, "value": state["mood"]},
            {"type": "button", "id": "save", "text": "保存", "primary": True},
            {"type": "text", "id": "status", "text": status},
        ]
    send({"method": "winc/render", "params": {"page": "mood", "tab": tab, "nodes": nodes}})


def save(tab):
    path = note_path()
    if path is None:
        return
    _, error = request("winc/writeFile", {"path": path, "text": MOODS[state["mood"]] + "\n"})
    status = "无法写入 mood.txt" if error else "已保存到 mood.txt"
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

用其他语言实现时需要注意的几点：

- 帧头只需要 `Content-Length`，值是正文的字节数而不是字符数。输出的每条消息都要带 `"jsonrpc": "2.0"`。
- 通知没有 `id`，不需要应答。Winc 发出的请求带 `id`，必须应答，成功用 `result`，失败用 `error`，见 [14.5 协议](/docs/code-plugins/protocol.md)。
- 向 Winc 发请求时 `id` 用整数，应答里的 `id` 与之相同，应答没有 `method` 字段。
- 读标准输入的循环不能因为在等某个应答而停止处理其余消息，否则 Winc 的写入队列写满后会停止进程，见 [14.4 进程的生命周期](/docs/code-plugins/lifecycle.md)。
- 标准输出只能写协议帧。调试信息写到标准错误，它会出现在插件的输出记录中。

## 下一步

- 想让页面成为某类文件的打开方式，在页面声明中加 `opens`，见 [14.6 页面](/docs/code-plugins/pages.md)。这时每个文件有自己的标签，
  进程用 `tab` 读取这个文件，见 [14.8 文档与文件](/docs/code-plugins/files.md)。
- 想读写编辑器里的文本，或让用户审阅修改，见 [14.8 文档与文件](/docs/code-plugins/files.md) 与 [14.9 编辑权限与差异](/docs/code-plugins/edit-permission.md)。
- 想使用更多的节点，见 [14.7 页面节点](/docs/code-plugins/nodes.md)。
- 发布时把程序编译到各个系统，在清单的 `main.binaries` 中写下载地址、SHA-256 和大小，`main.command` 指向 `${plugin:dir}/.winc-bin/` 中的程序，
  见 [14.12 本地化、图标与打包](/docs/code-plugins/packaging.md)。
- 开发中遇到的问题见 [14.14 开发与排错](/docs/code-plugins/troubleshooting.md)。

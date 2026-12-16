---
title: "14.11 其他能力"
weight: 110
---

本页说明代码插件在页面、文档和文件之外可以使用的能力：参与补全列表、给文档上色、标记文件和行、在状态栏显示文字、
使用 Winc 已运行的语言服务器、运行程序、请用户选择或输入、预先送入图片，以及用声明式用法触发动作。传输、
`winc/initialize`、通知与错误码的总则见 [14.5 协议](/docs/code-plugins/protocol.md)，页面见 [14.6 页面](/docs/code-plugins/pages.md)，
节点见 [14.7 页面节点](/docs/code-plugins/nodes.md)，文档与文件见 [14.8 文档与文件](/docs/code-plugins/files.md)。

## 能力一览

| 能力 | 消息 | 方向 | 前提 |
| ---- | ---- | ---- | ---- |
| 补全 | `winc/completion` | Winc 发给插件，请求 | 清单中的 `main.completion` 与 `main.documents` |
| 颜色 | `winc/setColors` | 插件发给 Winc，通知 | 跟踪该文档，见 [14.8 文档与文件](/docs/code-plugins/files.md) |
| 文件标记 | `winc/setFileMarks` | 插件发给 Winc，通知 | 无 |
| 行标记 | `winc/setLineMarks` | 插件发给 Winc，通知 | 跟踪该文档 |
| 状态栏文字 | `winc/setStatus`，`winc/statusClicked` | 前者由插件发出，后者由 Winc 发出，均为通知 | 无 |
| 语言服务器 | `winc/lspServers`，`winc/lspRequest` | 插件发给 Winc，请求 | 跟踪该文档 |
| 运行程序 | `winc/run` | 插件发给 Winc，请求 | `process` 权限覆盖所运行的程序 |
| 选择与输入 | `winc/showPick`，`winc/showInput`，`winc/chooseFile` | 插件发给 Winc，请求 | 最近 5 秒内有一次用户操作 |
| 图片 | `winc/putImage` | 插件发给 Winc，通知 | 无 |
| 动作 | `winc/action` | Winc 发给插件，通知 | 清单中的 `main:` 目标 |

下文各表中的「限额名」是 `winc/initialize` 的 `capabilities.limits` 中对应的字段名，协商方式见协议页。插件应以收到的值为准，
不要把本页的数字写死。通知的参数有误时，Winc 忽略这条消息并在插件的输出记录中写一行原因，累计过多的无效消息会使
Winc 停止进程，见协议页。请求的参数有误时返回 `-32602`。

## 补全

插件可以向 Winc 的补全列表加入候选，也可以筛选并重排语言服务器给出的候选。Winc 在需要补全时向插件发出请求
`winc/completion`，插件在时限内应答即可，不需要事先注册。

### 清单

清单顶层 `main` 中的 `completion` 声明插件参与哪些语言的补全：

| 字段 | 类型 | 必需 | 说明 |
| ---- | ---- | ---- | ---- |
| `languages` | 字符串数组 | 是 | Winc 为这些语言的文档询问插件。写语言标识，或写 `*` 表示所有语言。至少 1 项，至多 64 项，重复的项只保留一次 |
| `triggerCharacters` | 字符串数组 | 否 | 输入后立即打开补全列表的字符，每项恰为一个字符，至多 16 项（限额名 `completionTriggerCharacters`），重复的项只保留一次。默认为空 |
| `transform` | 布尔 | 否 | 为 `true` 时 Winc 同时把语言服务器的候选发给插件，并按应答中的 `keep` 取舍。默认为 `false` |

`completion` 不是对象、`languages` 缺失或为空、`triggerCharacters` 中有不是单个字符的项时，`main` 无效。未知的键被忽略并作为问题报告。

Winc 只询问进程正在跟踪的文档，因此 `languages` 中的语言还须被 `main.documents` 覆盖（该数组含有同一语言标识或 `*`），
否则不会发出请求。`main.documents` 的含义和需要的权限见 [14.2 清单](/docs/code-plugins/manifest.md)与 [14.8 文档与文件](/docs/code-plugins/files.md)。

```json
{
  "main": {
    "command": "${plugin:dir}/.winc-bin/acme-complete",
    "documents": ["toml"],
    "completion": {
      "languages": ["toml"],
      "triggerCharacters": ["."],
      "transform": false
    }
  }
}
```

### 请求 `winc/completion`

`capabilities.hostRequests` 列出了 `winc/completion`，插件可以据此判断当前的 Winc 是否会发出这个请求。请求的 `id` 是整数，应答须使用同一个 `id`。Winc 在发出请求之前先把文档的修改同步给插件（`winc/documentChanged`），
因此插件看到的文本与 `revision` 一致。

| 参数 | 类型 | 说明 |
| ---- | ---- | ---- |
| `document` | 整数 | 文档标识，与 `winc/documentOpened` 中的相同 |
| `revision` | 整数 | 请求所依据的文档版本 |
| `position` | 对象 | 光标位置 `{line, column}`，行号和列号都从 1 起，列按字符计 |
| `trigger` | 字符串 | `invoked`：用户手动调出，或由普通输入打开列表。`character`：输入了 `triggerCharacters` 中的字符。`incomplete`：上一次应答的 `isIncomplete` 为 `true`，用户继续输入时再次询问 |
| `character` | 字符串 | 只在 `trigger` 为 `character` 时出现，是输入的那个字符 |
| `items` | 数组 | 只在清单写了 `"transform": true` 时出现，是语言服务器的候选，见下文「转换语言服务器的候选」 |

输入的字符不在 `triggerCharacters` 中时，`trigger` 为 `invoked`，不会带 `character`。

没有为文档运行语言服务器时，只有用户手动调出补全或输入了触发字符，Winc 才会询问插件。

### 应答

应答的 `result` 是对象，也可以是 `null`（视为没有候选）。`result` 不是对象，或其中的 `items`、`keep` 不是数组时，整个应答被丢弃，
输出记录中写「应答不是对象，或其中的 "items" 和 "keep" 不是数组」。应答是 JSON-RPC 错误时，错误的 `message` 写入输出记录，列表不受影响。

| 字段 | 类型 | 必需 | 说明 |
| ---- | ---- | ---- | ---- |
| `items` | 数组 | 否 | 插件自己的候选，见下表。至多采用前 500 个（限额名 `completionItems`），其余被略去并在输出记录中写明个数 |
| `keep` | 整数数组 | 否 | 只在 `transform` 为 `true` 时有效，见下文 |
| `isIncomplete` | 布尔 | 否 | 为 `true` 时，用户继续输入后 Winc 再次询问，`trigger` 为 `incomplete`。默认为 `false` |

应答正文超过 256 KiB（限额名 `completionReplyBytes`）时不被解析，同样按上述无效应答处理。

#### 候选的字段

| 字段 | 类型 | 必需 | 说明 |
| ---- | ---- | ---- | ---- |
| `label` | 字符串 | 是 | 列表中显示的名称，不能为空 |
| `kind` | 整数 | 否 | LSP 的 `CompletionItemKind`，取 1 至 25，决定列表中的图标 |
| `detail` | 字符串 | 否 | 名称旁的简短说明 |
| `documentation` | 字符串 | 否 | 详细说明，Markdown 格式 |
| `filterText` | 字符串 | 否 | 按用户输入筛选时使用的文字，默认使用 `label` |
| `sortText` | 字符串 | 否 | 排序使用的文字，默认使用 `label` |
| `insertText` | 字符串 | 否 | 选中后插入的文字，默认使用 `label` |
| `snippet` | 布尔 | 否 | 为 `true` 时 `insertText` 按 LSP 代码片段语法解释，默认为 `false` |
| `range` | 对象 | 否 | 被替换的范围 `{start, end}`，两端都是 `{line, column}`。默认替换光标所在的词 |
| `additionalEdits` | 数组 | 否 | 选中时一并应用的其他修改，每项为 `{range, text}`，至多 16 项（限额名 `completionItemEdits`） |

可选字段写成 `null` 与不写相同。字段的约束：

- `range` 必须在文本之内，起点不在终点之后，两端在同一行，并且包含光标（起点不在光标之后，终点不在光标之前）。
- `additionalEdits` 的各项范围必须在文本之内，彼此不重叠，也不与 `range`（没有写 `range` 时为光标所在的词）重叠。端点相接和同一位置的多次插入不算重叠。
- 候选不会被再次解析，因此 `documentation`、`additionalEdits` 等须在应答中给全。

字段的类型不对或违反上述约束的候选被略去，输出记录中写「已略去 winc/completion 应答中 N 个无效的候选，其中第一个的 "字段" 有误」，其余候选照常使用。

### 转换语言服务器的候选

清单写了 `"transform": true` 时，Winc 先等语言服务器的候选到达，再把它们发给插件，列表在插件应答或超时之前不显示。请求中的
`items` 是服务器候选的当前顺序，至多 2000 个（限额名 `completionTransformItems`），每项包含：

| 字段 | 说明 |
| ---- | ---- |
| `label` | 候选名称 |
| `kind` | 有时才出现 |
| `detail` | 有时才出现 |
| `filterText` | 有时才出现 |
| `sortText` | 有时才出现 |
| `insertText` | 有时才出现。服务器没有给出 `insertText` 时，取其文本编辑中的新文字 |

数组中的下标就是候选的标识。应答中的 `keep` 列出要保留的候选下标，按其顺序显示：

- 不写 `keep` 时保留全部服务器候选。
- 越界的下标和重复的下标被忽略。
- 超过前 2000 个的服务器候选没有发给插件，它们保留在列表末尾，排在 `keep` 指出的候选之后。
- 插件自己的候选（`items`）按 `sortText`（没有时按 `label`）插入保留的候选之间，保留的候选顺序不变。

没有语言服务器给出候选时，转换模式的插件仍被询问，`items` 为空数组。多个插件都声明了 `transform` 时，按插件标识的先后依次处理，
共用同一个 300 毫秒的时限。

### 时限与取消

| 情形 | 时限 | 超时的后果 |
| ---- | ---- | ---- |
| 不转换服务器候选 | 请求发出后 1000 毫秒（限额名 `completionMs`） | 之后到达的应答被丢弃，输出记录中写「winc/completion 未在时限内应答」 |
| 转换服务器候选 | 服务器候选到达后 300 毫秒（限额名 `completionTransformMs`） | 显示服务器的候选，不做改动 |

- 不转换候选的插件与语言服务器同时被询问，先到的先显示，后到的并入已打开的列表。应答到达时列表已关闭或光标已离开该词，应答被丢弃。
- 转换模式下应答是错误，也按超时处理。
- 用户继续输入产生新请求时，Winc 向插件发出 `$/cancelRequest` 取消旧请求，插件可以不理会，其应答会被丢弃。
- 参与同一文档补全的多个插件按插件标识排序。

### 示例

用户在 TOML 文档的 `[package]` 之下输入 `ver`，插件给出一个候选并替换已输入的三个字符：

```text
Winc → 插件  {"jsonrpc":"2.0","id":41,"method":"winc/completion","params":{"document":3,"revision":18,"position":{"line":4,"column":4},"trigger":"invoked"}}
插件 → Winc  {"jsonrpc":"2.0","id":41,"result":{"items":[{"label":"version","kind":10,"detail":"包的版本","insertText":"version = \"${1:0.1.0}\"","snippet":true,"range":{"start":{"line":4,"column":1},"end":{"line":4,"column":4}}}],"isIncomplete":false}}
```

## 颜色

`winc/setColors` 为插件跟踪的文档的一些范围指定语义颜色。颜色叠加在 Winc 的词法着色和语言服务器的语义标记之上，
插件给出的范围优先。

| 参数 | 类型 | 必需 | 说明 |
| ---- | ---- | ---- | ---- |
| `document` | 整数 | 是 | 文档标识，须是插件正在跟踪的文档 |
| `revision` | 整数 | 是 | 颜色所依据的文档版本，须是 Winc 最近发给插件的 64 个版本之一（限额名 `revisions`） |
| `kinds` | 字符串数组 | 是 | 种类名称，至多 64 个（限额名 `colorKinds`），见下表 |
| `data` | 整数数组 | 是 | 每 4 个整数描述一段颜色，见下文。长度须是 4 的倍数，至多 100000 段（限额名 `colors`） |
| `lines` | 对象 | 否 | `{start, end}`，从 1 起的首行和末行，含末行。给出时只替换这些行 |

`data` 中每段的 4 个整数依次为：

1. 行号，从 1 起。
2. 列号，从 1 起，按字符计。
3. 长度，按字符计，至少为 1。
4. 种类，即 `kinds` 中的下标。

各整数须是不超过 9007199254740991 的正整数（种类下标从 0 起），下标超出 `kinds`，或给出 `lines` 时有段落在这些行之外，整条消息无效。

### 种类

`kinds` 中的名称与语言服务器语义标记的类别名称相同，Winc 把它们归并为内置的着色类别，颜色取自当前主题的语法色：

| 名称 | 着色类别 |
| ---- | -------- |
| `namespace`、`type`、`class`、`enum`、`interface`、`struct`、`typeParameter`、`typeAlias`、`typedef`、`union`、`concept`、`builtinType` | 类型 |
| `parameter`、`variable` | 变量 |
| `property`、`event` | 属性 |
| `enumMember` | 内置名称 |
| `function`、`method`、`macro` | 函数 |
| `keyword`、`modifier` | 关键字 |
| `comment` | 注释 |
| `string`、`regexp` | 字符串 |
| `number` | 数字 |
| `decorator` | 装饰器 |

不在表中的名称不会使消息无效，只是使用该种类的段被略去，输出记录中写「已略去 N 段种类无法识别的颜色」。

### 替换范围与版本

- 不写 `lines` 时，这条消息替换插件为该文档给出的全部颜色。`data` 为空数组就是清除。
- 写了 `lines` 时只替换这些行，其余行保留此前的颜色。
- 同一行上互相重叠的段，只保留起点靠前的那一段，其余被略去。
- 插件没有跟踪该文档时，消息被忽略，输出记录中写「已忽略 winc/setColors：插件没有跟踪文档 N」。`revision` 不在最近的 64 个版本之内时，消息被静默忽略。
- 给出的版本落后于文档的当前版本时，颜色随其后的修改平移，修改覆盖的行暂时没有颜色，等插件处理那些修改后再给出。较新的结果已经覆盖某范围时，
  迟到的旧结果被忽略，清除也算覆盖。
- 一个插件为一个文档最多保存 500000 段（限额名 `storedColors`）。局部更新会使总数超过上限时被拒绝，此前的颜色保留，输出记录中写
  「已清除插件给此文档的颜色：总数超过 500000 段的上限」。
- 颜色按插件分别保存，进程停止后随之清除。

```json
{
  "jsonrpc": "2.0",
  "method": "winc/setColors",
  "params": {
    "document": 3,
    "revision": 18,
    "kinds": ["keyword", "string"],
    "data": [1, 1, 6, 0, 1, 10, 7, 1]
  }
}
```

这条消息把文档第 1 行从第 1 列起的 6 个字符着为关键字，从第 10 列起的 7 个字符着为字符串。

## 改动标记

### 文件标记

`winc/setFileMarks` 像 Git 状态一样为文件着色，用来显示插件自己判断的改动。

| 参数 | 类型 | 必需 | 说明 |
| ---- | ---- | ---- | ---- |
| `marks` | 数组 | 是 | 标记列表，一条消息至多 10000 项（限额名 `marks`） |
| `replace` | 布尔 | 否 | 为 `true` 时这条消息替换插件此前的全部文件标记。否则只更新列出的文件。默认为 `false` |

每个标记是一个对象：

| 字段 | 类型 | 必需 | 说明 |
| ---- | ---- | ---- | ---- |
| `path` | 字符串 | 二选一 | 本机路径。相对路径相对于本机的工作区目录 |
| `remote` | 对象 | 二选一 | `{host, path}`，工作区所在 SSH 主机上的文件，`path` 以 `/` 开头且不含 `..`。两个字段不能同时给出 |
| `kind` | 字符串或 `null` | 是 | `added`、`modified`、`deleted`、`renamed`、`untracked`、`ignored` 或 `conflict`。`null` 表示移除这个文件的标记（`capabilities.fileMarkRemoval` 为 `true`） |

`kind` 缺失、不是上述取值，或位置字段有误时，整条消息无效。

显示规则：

- 文件树中该文件的名称、字母标记和标签的标题使用 Winc 的 Git 颜色。`ignored` 的文件以淡色显示，其下的各项同样处理。
- 工作区之内文件的各级目录显示一个小点，颜色取其下优先级最高的种类，顺序由低到高为 `untracked`、`added`、`renamed`、`modified`、`conflict`，
  `deleted` 和 `ignored` 不向上汇总，与 Git 的显示相同。
- 多个插件标记同一文件时，取插件标识排在前面的插件。插件的标记优先于 Winc 自己的 Git 状态。
- `remote` 的主机须是本窗口工作区所在且已连接的主机，否则该标记被略去，输出记录中写「已忽略 N 个不在本窗口主机上的文件标记」。无法换算为绝对路径的本机路径同样被略去。
- 进程停止后，插件的全部文件标记随之清除。

限额：

| 限额名 | 数值 | 说明 |
| ------ | ---- | ---- |
| `marks` | 10000 | 一条消息的标记数 |
| `fileMarks` | 100000 | 一个插件保留的标记数。超出的被略去，输出记录中写「已忽略 N 个文件标记：一个插件最多保留 100000 个」 |
| `markPathBytes` | 4096 | 换算后单条路径的字节数 |
| `markDepth` | 128 | 单条路径的段数 |
| `markPrefixes` | 200000 | 一个插件的路径树中的节点数，共用的前缀只计一次 |
| `markStorageBytes` | 16777216 | 路径树中各节点名称的总字节数 |

超出路径限额的标记被略去，已有标记不受影响。

```json
{
  "jsonrpc": "2.0",
  "method": "winc/setFileMarks",
  "params": {
    "replace": true,
    "marks": [
      { "path": "src/lib.rs", "kind": "modified" },
      { "path": "target", "kind": "ignored" }
    ]
  }
}
```

### 行标记

`winc/setLineMarks` 为插件跟踪的文档在行号栏旁画改动标记。

| 参数 | 类型 | 必需 | 说明 |
| ---- | ---- | ---- | ---- |
| `document` | 整数 | 是 | 文档标识，须是插件正在跟踪的文档 |
| `revision` | 整数 | 是 | 标记所依据的文档版本，须是最近 64 个发给插件的版本之一 |
| `marks` | 数组 | 是 | 至多 10000 项，每项 `{start, end, kind}` |

每项的字段：

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| `start` | 整数 | 起始行，从 1 起 |
| `end` | 整数 | 末行，从 1 起，含末行，不小于 `start`。`kind` 为 `deleted` 时不看这个字段，可以省略 |
| `kind` | 字符串 | `added`、`modified` 或 `deleted` |

- `deleted` 的标记画在 `start` 行之上。文档的行数加 1 表示在文档末尾删去了若干行。
- 一条消息替换插件此前为该文档给出的全部行标记。`marks` 为空数组时只释放这个插件的标记。
- 标记不能被点击。文档有插件的行标记时，Winc 不再为这个文档画自己的 Git 标记和未保存修改的标记，所有插件的标记合并后一起显示。
  重叠的标记合并，`modified` 优先于 `added`，相同位置的 `deleted` 只画一个。没有任何插件提供标记时，Git 标记恢复。
- 插件没有跟踪该文档时，消息被忽略，输出记录中写「已忽略 winc/setLineMarks：插件没有跟踪文档 N」。`revision` 不在最近的 64 个版本之内，
  或早于此前已接受的版本时，消息被静默忽略，空数组也是如此。
- 版本落后于文档的当前版本时，标记随之后的修改平移，修改覆盖的行上的标记隐藏，直到插件给出新的标记。超出该版本行数的标记被略去。
- 文档关闭或进程停止后，行标记随之清除。

```json
{
  "jsonrpc": "2.0",
  "method": "winc/setLineMarks",
  "params": {
    "document": 3,
    "revision": 18,
    "marks": [
      { "start": 12, "end": 14, "kind": "added" },
      { "start": 30, "end": 30, "kind": "modified" },
      { "start": 41, "kind": "deleted" }
    ]
  }
}
```

### 颜色与标记的共同限额

同一窗口内所有插件给出的颜色和行标记共用 64 MiB 的字节限额（限额名 `decorationBytes`）。超出时 Winc 先回收不可见且最早更新的文档的颜色和标记，
无法容纳的更新可能被丢弃。被回收的文档再次变为可见时，Winc 向受影响的插件重发一次完整的 `winc/documentChanged` 快照，
其中 `refresh` 为 `true`，版本号可以与此前相同。收到这样的快照，插件应重新给出该文档的颜色和行标记。

## 状态栏

`winc/setStatus` 在状态栏上显示一个只有文字的项，样式与状态栏上的插件按钮相同。

| 参数 | 类型 | 必需 | 说明 |
| ---- | ---- | ---- | ---- |
| `id` | 字符串 | 是 | 插件内的项标识，至多 64 个字符（限额名 `statusId`），不能为空。用同一个标识再次发送即更新这一项 |
| `text` | 字符串或 `null` | 是 | 显示的文字。`null` 移除这一项。不为 `null` 时去掉首尾空白，控制字符换成空格，不能为空。超过 48 个字符的部分截去，以省略号结尾（限额名 `statusText`） |
| `tooltip` | 字符串 | 否 | 鼠标悬停时显示的提示，至多 500 个字符（限额名 `statusTooltip`），保留换行 |
| `align` | 字符串 | 否 | `right`（默认）：排在插件的状态栏按钮旁边。`left`：排在状态栏右侧一组的开头 |

- 一个插件至多同时显示 4 项（限额名 `statusItems`）。再新增一项时被拒绝，输出记录中写「已忽略 winc/setStatus：一个插件最多显示 4 个状态栏项」，更新和移除已有的项不受影响。
- 状态栏的空间不够时，放不下的项不显示。用户关闭状态栏时，所有的项都不显示。
- 用户点击一项时，Winc 向插件发出通知 `winc/statusClicked`，参数为 `{id}`。点击算作用户使用了插件，后续 5 秒内可以使用一次需要用户操作的能力，见下文「用户操作」。
- 进程停止后，它的所有项随之移除。显示着状态项的进程不会因空闲而被停止。
- 项只显示文字，没有图标。

摘自官方插件 ipynb，用状态项显示当前笔记本的内核状态：

```json
{"jsonrpc":"2.0","method":"winc/setStatus","params":{"id":"kernel","text":"Python 3 · 空闲","tooltip":"内核空闲"}}
```

没有笔记本在前台时，同一个插件发送 `{"id":"kernel","text":null}` 移除这一项。

## 语言服务器

Winc 已经为文档运行了语言服务器时，插件可以借用它，不必自己再启动一个。这两个请求都要求插件正在跟踪该文档。

### `winc/lspServers`

列出 Winc 为文档运行的、已就绪的语言服务器，主服务器在前。

| 参数 | 类型 | 说明 |
| ---- | ---- | ---- |
| `document` | 整数 | 文档标识 |

应答为 `{servers: [{name, encoding}]}`：

| 字段 | 说明 |
| ---- | ---- |
| `name` | 服务器程序的文件名去掉扩展名。同一程序出现多次时，第二个起依次加 `#2`、`#3` |
| `encoding` | 服务器使用的位置编码：`utf-8`、`utf-16` 或 `utf-32` |

文档没有就绪的语言服务器时，`servers` 为空数组。

### `winc/lspRequest`

向其中一个服务器发出一个请求，并取回它的应答。

| 参数 | 类型 | 必需 | 说明 |
| ---- | ---- | ---- | ---- |
| `document` | 整数 | 是 | 文档标识 |
| `revision` | 整数 | 是 | 插件所读文档的版本，须等于文档的当前版本，否则返回 `-32002` |
| `method` | 字符串 | 是 | LSP 方法名，不能为空，至多 128 字节 |
| `params` | 对象 | 否 | 方法的参数，必须是对象。其中的 `textDocument` 必须也是对象 |
| `server` | 字符串 | 否 | 服务器名称，取自 `winc/lspServers`。默认为主服务器 |

应答为 `{result, server, encoding}`：`result` 是服务器的 `result` 原文，`server` 是实际接收请求的服务器名称，`encoding` 是它的位置编码。

- Winc 把 `params.textDocument.uri` 改写为服务器识别该文档所用的地址。方法以 `textDocument/` 开头，或 `params` 已有 `textDocument` 时才写入，缺少该字段时补上，
  其余字段原样转发。`params` 中的位置按服务器的 `encoding` 解释。
- 不接受的方法：`initialize`、`initialized`、`shutdown`、`exit`，以 `$/` 开头的方法，最后一段以 `did` 或 `willSave` 开头的方法（即文档的打开、修改、保存、关闭等同步通知）。
  这些由 Winc 负责。文档的修改会在请求之前自动同步给服务器。
- `workspace/executeCommand` 与 `winc/applyEdit` 使用同一个用户操作的许可：最近 30 秒内用户使用过插件，且该文档当时是活动文档或属于插件的文件页面。许可不被消耗。
  没有许可时返回 `-32004`。
- 服务器返回错误时，应答带着服务器自己的错误码和消息。

| 错误码 | 情形 |
| ------ | ---- |
| `-32602` | 参数有误，方法由 Winc 负责或超过长度，或文档没有叫这个名字的服务器（没有指定名称时是没有任何服务器）。说明为「文档没有这个名称的已关联语言服务器」 |
| `-32002` | 插件没有跟踪该文档，文档已关闭，或 `revision` 不是当前版本 |
| `-32004` | `workspace/executeCommand` 没有用户操作的许可 |
| `-32005` | 已有 8 个请求在进行（限额名 `lspRequests`） |
| `-32001` | 服务器的结果超过 4 MiB（限额名 `lspResultBytes`），说明为「语言服务器返回的结果超过 4 MiB」 |
| `-32007` | 请求超过 30 秒（限额名 `lspRequestMs`，毫秒），说明为「语言服务器未在时限内应答」。服务器已停止或无法接收时说明为「语言服务器已停止或无法接收该请求」 |
| `-32800` | 插件用 `$/cancelRequest` 取消了这个请求 |

插件停止时，它尚未应答的请求全部被取消。

```text
插件 → Winc  {"jsonrpc":"2.0","id":7,"method":"winc/lspRequest","params":{"document":3,"revision":18,"method":"textDocument/documentSymbol","params":{"textDocument":{}}}}
Winc → 插件  {"jsonrpc":"2.0","id":7,"result":{"result":[],"server":"rust-analyzer","encoding":"utf-16"}}
```

## 运行程序

`winc/run` 请 Winc 运行一个程序，等它结束后返回输出。程序不经 shell 启动，在工作区所在的主机上运行，因此工作区在 SSH 主机上时，
它运行在那台主机上。它是插件在远程主机上运行程序的途径，也受用户批准的 `process` 权限约束。插件进程自己在本机启动程序不经过这个请求，
例如官方插件 ipynb 的内核总在运行 Winc 的电脑上运行。

| 参数 | 类型 | 必需 | 说明 |
| ---- | ---- | ---- | ---- |
| `argv` | 字符串数组 | 是 | 程序和它的参数，1 至 1024 项（限额名 `argv`），第一项不能为空。各项都是原文，不展开变量，不经 shell |
| `cwd` | 对象 | 否 | 工作目录，`{path}` 或 `{remote: {host, path}}`，写法同文件位置。默认为工作区目录，没有打开目录时为本机的用户主目录 |
| `stdin` | 字符串 | 否 | 写入标准输入的文字，至多 512 KiB（限额名 `stdin`） |
| `timeout` | 数 | 否 | 时限，单位为秒，大于 0 且不超过 600（限额名 `runSeconds`）。默认为 60（限额名 `defaultRunSeconds`） |

没有 `env` 参数，程序使用 Winc 在该主机上的环境。

应答为：

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| `code` | 整数或 `null` | 退出码。程序被信号或超时结束时为 `null` |
| `stdout` | 字符串 | 标准输出的前 4 MiB（限额名 `output`），不是 UTF-8 的字节换成替换字符 |
| `stderr` | 字符串 | 标准错误的前 4 MiB，规则同上 |
| `stdoutTruncated` | 布尔 | 标准输出还有内容被丢弃时为 `true` |
| `stderrTruncated` | 布尔 | 标准错误还有内容被丢弃时为 `true` |
| `timedOut` | 布尔 | 因超时被结束时为 `true` |

### 权限与位置

- 请求按用户已批准的权限核对：`"process"` 覆盖任何程序，`{ "kind": "process", "command": "<程序名>" }` 覆盖同名程序，带 `args` 的写法要求 `argv` 的参数以所列各项开头。
  规则与声明式插件的权限相同，见 [14.3 权限与批准](/docs/code-plugins/permissions.md)和 [4. 权限](/docs/permissions.md)。
  不被覆盖时返回 `-32010`，说明为「插件没有执行此请求的权限。」
- 含有 `${plugin:dir}` 的启动方式权限不能授权 `winc/run`。这类权限只用于启动插件自己的进程，`argv` 是原文，不会代入变量。
- 本机的程序按有效的 `PATH` 查找。Windows 上没有扩展名或后缀只含数字的程序名按 `<程序名>.exe` 查找，与权限比较的规则一致。
- `cwd` 与工作区在不同的机器上时，程序在 `cwd` 所在的机器上运行。远程位置必须在本窗口工作区所在且已连接的 SSH 主机上，否则返回 `-32006`。
  工作区或连接在请求之后发生变化，也返回 `-32006`，说明为「工作区或 SSH 连接已更改，请求已取消。」
- 时限从 Winc 收到请求时开始计算，包含排队、查找程序和处理输出的时间。

### 并发与取消

- 一个插件同时进行的 `winc/run` 至多 8 个（限额名 `runJobs`），文件请求另计。超出时返回 `-32005`，说明为「插件已有 8 个同类请求在进行」。
  每个请求还预留约 8 MiB 的应答空间，所有请求共用 32 MiB（限额名 `replyBytes`），因此同时进行的 `winc/run` 实际上可能少于 8 个，
  这时返回 `-32005`，说明为「等待发送的应答过多，请稍后重试。」，稍后重试即可。
- 插件发出 `$/cancelRequest {id}` 取消自己的 `winc/run`，Winc 结束程序并以 `-32800` 应答，说明为「请求已取消」。取消是建议性的，迟到或未知的取消无效。
- 插件进程停止时，它运行的所有程序被结束，应答被丢弃。

### 错误

| 错误码 | 情形 |
| ------ | ---- |
| `-32602` | `argv`、`cwd`、`stdin` 或 `timeout` 有误 |
| `-32010` | 权限不覆盖 `argv` |
| `-32006` | `cwd` 不在本机，也不在工作区所在的已连接主机上，或工作区、连接已变化 |
| `-32007` | 程序无法启动，说明为「无法运行 <程序>：<原因>」 |
| `-32005` | 已达并发上限 |
| `-32800` | 已被取消 |

SSH 主机上的程序超时或连接中断时，Winc 无法确认程序是否已经运行，应答是错误而不是 `timedOut: true`，错误码为 `-32007`（超时）或 `-32006`（连接中断），说明为
「无法确认 SSH 命令是否已执行。请先检查执行结果再重试。」

```text
插件 → Winc  {"jsonrpc":"2.0","id":12,"method":"winc/run","params":{"argv":["git","rev-parse","--short","HEAD"],"timeout":10}}
Winc → 插件  {"jsonrpc":"2.0","id":12,"result":{"code":0,"stdout":"3f2a9c1\n","stderr":"","stdoutTruncated":false,"stderrTruncated":false,"timedOut":false}}
```

这个例子需要清单声明 `{ "kind": "process", "command": "git" }` 或 `"process"`。

## 选择与输入

三个请求都请用户当场回答，等用户回答后才应答。

### 用户操作

`winc/showPick`、`winc/showInput` 与 `winc/chooseFile` 各消耗一次用户操作：请求到达前 5 秒内（限额名 `interactionSeconds`）用户点击过插件的页面、运行过它的动作、打开过它的页面、点击过它的状态栏项，
或在 Winc 的列表或输入框中确认过。一次操作只能用一次。没有这样的操作，或 Winc 正在显示别的输入框、列表、提示框或文件名输入时，请求返回 `-32008`，不会抢走焦点。
没有用户操作时的说明为「winc/showPick 只在点击插件、运行动作或打开其页面之后的 5 秒内有效，且只能用一次」（方法名按实际请求），
Winc 正在显示别的内容时的说明为「Winc 正在显示别的列表或对话框」。

一个插件同时至多有一个这样的请求在等待用户（限额名 `prompts`）。已有一个在等待时，新请求同样返回 `-32008`，说明为「插件已有一个选择或输入在等待用户」。

用户确认选择或提交输入算作使用了插件，之后 5 秒内又可以用一次。

### `winc/showPick`

在 Winc 的快速打开面板中列出一组选项，用户可以输入文字筛选。

| 参数 | 类型 | 必需 | 说明 |
| ---- | ---- | ---- | ---- |
| `title` | 字符串 | 是 | 标题，至多 100 个字符（限额名 `promptTitle`）。面板右端显示「标题 · 插件名称」，标题为空时只显示插件名称 |
| `items` | 数组 | 是 | 选项，1 至 1000 项（限额名 `pickItems`） |
| `placeholder` | 字符串 | 否 | 筛选框的提示，至多 200 个字符。默认为「输入文字筛选」 |
| `selected` | 整数 | 否 | 起初选中的项的下标，须小于项数。默认为 0 |

每个选项的字段：

| 字段 | 类型 | 必需 | 说明 |
| ---- | ---- | ---- | ---- |
| `label` | 字符串 | 是 | 选项名称，不能只有空白，至多 200 个字符（限额名 `promptLabel`），控制字符换成空格 |
| `detail` | 字符串 | 否 | 选项的说明，至多 200 个字符 |

筛选同时匹配 `label` 和 `detail`。没有相符的选项时列表显示「没有相符的项」。

应答为 `{index}`，`index` 是所选选项在 `items` 中的下标，不受筛选后的顺序影响。用户关闭列表时为 `{index: null}`。

### `winc/showInput`

显示一个只有一个文本框的对话框。

| 参数 | 类型 | 必需 | 说明 |
| ---- | ---- | ---- | ---- |
| `title` | 字符串 | 是 | 对话框标题，至多 100 个字符 |
| `value` | 字符串 | 否 | 文本框的初始文字，至多 10000 个字符（限额名 `fieldText`） |
| `placeholder` | 字符串 | 否 | 文本框的提示，至多 200 个字符 |
| `password` | 布尔 | 否 | 为 `true` 时遮盖输入的文字，文本框的标签显示「密码」，否则显示「值」。默认为 `false` |

应答为 `{value}`，`value` 是提交的文字。用户取消时为 `{value: null}`。

### `winc/chooseFile`

打开系统的选择文件对话框，让用户选择已有的文件。输入框有焦点时不妨碍这个请求。

| 参数 | 类型 | 必需 | 说明 |
| ---- | ---- | ---- | ---- |
| `title` | 字符串 | 否 | 对话框标题，至多 100 个字符 |
| `extensions` | 字符串数组 | 否 | 限制可选的文件，至多 16 项（限额名 `chooseExtensions`），每项是不带点的扩展名，1 至 16 个字母、数字、`_`、`+` 或 `-`，比较时按小写处理 |
| `multiple` | 布尔 | 否 | 为 `true` 时可以选多个文件。默认为 `false` |

应答为 `{paths}`，`paths` 是按选择顺序排列的绝对路径。用户取消，或 Winc 无法显示对话框时为 `{paths: []}`，无法显示时另有提示。不能选择目录。参数有误时返回 `-32602`。

选中的文件至多 32 个（限额名 `dropFiles`），只保留本机的普通文件。它们由用户授权，插件可以用 `winc/readFile` 读取恰好这些路径，不需要 `file` 权限，授权的范围和期限见 [14.8 文档与文件](/docs/code-plugins/files.md)。
完成选择算作使用了插件。进程停止时，对话框的结果被丢弃。

```text
插件 → Winc  {"jsonrpc":"2.0","id":12,"method":"winc/chooseFile","params":{"title":"选择图片","extensions":["png","jpg"],"multiple":true}}
Winc → 插件  {"jsonrpc":"2.0","id":12,"result":{"paths":["/Users/me/Pictures/a.png"]}}
```

### 取消与停止

插件用 `$/cancelRequest {id}` 取消这些请求时，列表或对话框随之关闭，请求得到 `-32800`。进程停止时，列表或对话框关闭，不再应答。

摘自官方插件 ipynb，让用户选择笔记本的内核：

```text
插件 → Winc  {"jsonrpc":"2.0","id":9,"method":"winc/showPick","params":{"title":"选择内核","items":[{"label":"Python 3","detail":"python3"},{"label":"Julia 1.10","detail":"julia-1.10"}],"selected":0}}
Winc → 插件  {"jsonrpc":"2.0","id":9,"result":{"index":1}}
```

## 图片

`winc/putImage` 把一张图片预先放进进程的图片库，之后页面中的节点按键引用它。同一张图片被多处引用或需要反复更新时，
这比在每次 `winc/render` 中内嵌图片更省消息体积，换图时也不必重发页面。

| 参数 | 类型 | 必需 | 说明 |
| ---- | ---- | ---- | ---- |
| `key` | 字符串 | 是 | 图片的键，由插件自己命名。不能为空，至多 128 个字符（限额名 `imageKey`），不含控制字符 |
| `mime` | 字符串 | 放入时必需 | `image/png`、`image/jpeg`、`image/gif`、`image/webp` 或 `image/svg+xml` |
| `data` | 字符串或 `null` | 是 | 图片内容，标准 base64（带 `=` 补齐）。`null` 删除这个键的图片 |

- 同名的键被替换，引用它的页面随之更新。
- 解码后的字节数不能为 0，位图不超过 3000000 字节（限额名 `image`），SVG 不超过 2 MiB（限额名 `svg`）。超出时输出记录中写
  「图片大小为 N 字节，超过 M 字节的上限」。整条消息不超过 4 MiB（`winc/putImage` 与 `winc/render`、`winc/update` 同属允许较大消息的方法）。
- 每个进程的图片库最多 4096 项（限额名 `imageEntries`），总量与已打开页面中内嵌的图片共用 64 MiB（限额名 `images`）。放不下时，Winc 按放入的先后清除没有被页面引用的图片，
  清除之后仍放不下才拒绝，图片库不变，输出记录中写「清除未引用的图片后仍无法在 64 MiB 的限额内存放图片「键」」。因此插件应在不再需要某张图片时发送 `data: null` 释放它。
- 图片库属于进程，进程停止后清空，窗口关闭或停用插件时一并释放。脱离进程的页面保留它仍在引用的图片。

引用图片的方式：

| 位置 | 写法 |
| ---- | ---- |
| `image` 节点 | `key` 字段，不写 `mime` 和 `data` |
| `svg` 节点 | `key` 字段，所指的图片必须是 `image/svg+xml`，否则不显示。也可以用 `source` 直接给出 SVG 文本 |
| 容器的 `backdrop` | 同 `svg` 节点 |
| Markdown | 图片地址写成 `winc-image:<键>` |

位图的像素数、显示尺寸和点击区域等限制按节点计算，见 [14.7 页面节点](/docs/code-plugins/nodes.md)。键指向的图片不存在时节点不显示图片。

摘自官方插件 ipynb，放入图片并在之后释放：

```json
{"jsonrpc":"2.0","method":"winc/putImage","params":{"key":"3f9a0c","mime":"image/png","data":"iVBORw0KGgo..."}}
{"jsonrpc":"2.0","method":"winc/putImage","params":{"key":"3f9a0c","data":null}}
```

## 动作

声明式的按钮、菜单和快捷键可以触发代码插件，不需要插件页面。清单中它们的 `command` 写成 `main:<插件标识>.<动作标识>`，Winc 在触发时向插件进程发出通知 `winc/action`。

### 目标写法

| 写法 | 含义 |
| ---- | ---- |
| `main:<插件标识>.<动作标识>` | 触发本插件主进程的一个动作 |
| `page:<插件标识>.<页面标识>` | 打开本插件声明的页面，页面见 [14.6 页面](/docs/code-plugins/pages.md) |

- `<插件标识>` 必须是本插件自己的标识。指向其他插件、没有有效的 `main`，或 `page:` 指向未声明的页面时，该条目无效并被丢弃，
  报告为「…的值 … 不是此插件的动作」或「…不是此插件的页面」。
- `<动作标识>` 由插件自己约定，规则同命令标识：小写字母、数字、`-` 和 `_`。清单不列出动作，也不检查插件是否处理它。
- 可以写这两种目标的位置是 `contributes.keybindings`、`contributes.menus` 和 `contributes.buttons` 的 `command`。它们的字段、显示位置和 `when` 条件与声明式用法相同，
  见 [5.7 快捷键](/docs/contributions/keybindings.md)、[5.10 菜单](/docs/contributions/menus.md)和 [5.11 按钮](/docs/contributions/buttons.md)。
  动作不会单独列入命令面板，需要时给它配一个按钮、菜单项或快捷键。

### 触发过程

1. 用户点击按钮、选择菜单项或按下快捷键。
2. 进程没有运行时 Winc 先启动它。启动期间的动作排入启动队列，初始化完成后依次交付，上限和顺序见 [14.4 进程的生命周期](/docs/code-plugins/lifecycle.md)。
3. Winc 向进程发出 `winc/action`，参数为 `{action, context}`。`action` 是动作标识，`context` 说明触发的来源和对象，字段见 [14.5 协议](/docs/code-plugins/protocol.md)。
4. 触发动作算作用户使用了插件，此后 5 秒内插件可以使用一次需要用户操作的能力，例如 `winc/showPick`、`winc/showInput`、`winc/openUrl` 和 `winc/openFile`，30 秒内可以修改一次文档，见下文「用户操作」。

`context.source` 为 `button`、`menu`、`key` 或 `palette`，`context.target` 为 `editor`、`file`、`folder`、`tab`、`files`（文件树中多选）或 Git 菜单的位置名称。
对象有文件时带 `path` 与 `remote`，多选时为两个等长的列表 `paths` 与 `remote`。项目菜单的对象是项目目录，`target` 为 `folder`。
动作作用于插件自己的页面标签时，`context` 还带 `plugin`、`page` 和 `tab`。这样的动作可以经 `winc/setDirty` 的 `edits` 声明为会修改文档的动作，
Winc 随动作带上 `version`，见 [14.6 页面](/docs/code-plugins/pages.md)和 [14.8 文档与文件](/docs/code-plugins/files.md)。

### Git 菜单

菜单的 `where` 除文件、目录、标签、编辑区和项目外，还可以是 Git 视图中的对象：`commit`（提交）、`change`（提交视图中改动的文件）、`branch`（分支）、`tag`（标签）、`stash`（储藏）和 `repository`（仓库）。
目标是 `main:` 动作时，`context.target` 就是这个位置名称，并带着仓库根目录 `repository`（`{path, remote}`）和对象自己的字段：提交的完整提交号 `commit` 与说明 `subject`，
分支的短名 `branch` 和是否为远程分支的 `remoteBranch`，标签名 `tag`，储藏的名称 `stash`（例如 `stash@{0}`）与 `subject`，改动的文件还可能带 `commit` 和 `staged`。
各字段的完整定义见 [14.5 协议](/docs/code-plugins/protocol.md)。

### 处理动作的模式

动作是通知，没有应答。插件收到后通常做以下几件事，各自的消息见本页相应的小节和其他页：

- 用 `context` 里的路径决定对象，用 `winc/readFile` 或 `winc/getEditor` 取得内容。
- 用 `winc/run` 运行外部程序，用 `winc/showPick` 或 `winc/showInput` 向用户询问参数。
- 用 `winc/notify` 报告结果，用 `winc/setStatus` 显示进度，用 `winc/setFileMarks` 或 `winc/setLineMarks` 标出受影响的文件和行。

下面的插件在项目的右键菜单中加一项，运行 `cargo test` 并在状态栏显示结果：

```jsonc
{
  "id": "acme.tests",
  "name": "Test runner",
  "version": "1.0.0",
  "winc": ">=0.3.602",
  "permissions": [
    { "kind": "process", "command": "${plugin:dir}/.winc-bin/acme-tests" },
    { "kind": "process", "command": "cargo" }
  ],
  "main": {
    "command": "${plugin:dir}/.winc-bin/acme-tests",
    "platforms": ["macos", "linux"]
  },
  "contributes": {
    "menus": [
      { "command": "main:acme.tests.run", "where": ["project"], "title": "运行测试" }
    ]
  }
}
```

```text
Winc → 插件  {"jsonrpc":"2.0","method":"winc/action","params":{"action":"run","context":{"source":"menu","target":"folder","path":"/work/demo","remote":null}}}
插件 → Winc  {"jsonrpc":"2.0","method":"winc/setStatus","params":{"id":"tests","text":"测试运行中"}}
插件 → Winc  {"jsonrpc":"2.0","id":1,"method":"winc/run","params":{"argv":["cargo","test"],"cwd":{"path":"/work/demo"},"timeout":300}}
Winc → 插件  {"jsonrpc":"2.0","id":1,"result":{"code":0,"stdout":"...","stderr":"...","stdoutTruncated":false,"stderrTruncated":false,"timedOut":false}}
插件 → Winc  {"jsonrpc":"2.0","method":"winc/setStatus","params":{"id":"tests","text":"测试通过","tooltip":"cargo test 退出码 0"}}
```

## 用户操作

下列能力只在用户刚刚使用过插件之后有效，Winc 用这一限制防止进程在后台自行打开页面、弹出提示或修改文件。「使用」包括：点击插件页面中的控件和链接，
运行插件的动作，打开插件的页面，点击插件的状态栏项，以及在插件请求的列表或输入框中确认。

| 能力 | 时限 | 说明 |
| ---- | ---- | ---- |
| `winc/showPick`、`winc/showInput` | 5 秒 | 消耗一次，没有时返回 `-32008` |
| `winc/openUrl`、`winc/openFile` | 5 秒 | 消耗一次，没有时被忽略并写入输出记录，见 [14.5 协议](/docs/code-plugins/protocol.md)和 [14.8 文档与文件](/docs/code-plugins/files.md) |
| `winc/applyEdit` | 30 秒 | 消耗一次，没有时返回 `-32004`，见 [14.8 文档与文件](/docs/code-plugins/files.md) |
| `workspace/executeCommand`（`winc/lspRequest`） | 30 秒 | 不消耗，没有时返回 `-32004` |

只有收到消息之前发生的用户操作才能授权这条消息。进程退出时，尚未使用的许可作废。

## 错误码速查

本页各能力用到的错误码如下，完整的错误码表见 [14.5 协议](/docs/code-plugins/protocol.md)。

| 错误码 | 本页中的含义 |
| ------ | ------------ |
| `-32001` | 语言服务器的结果超过 4 MiB |
| `-32002` | 文档已关闭、没有被跟踪，或 `revision` 不是当前版本 |
| `-32004` | `workspace/executeCommand` 没有用户操作的许可 |
| `-32005` | 同类请求已达上限，或等待发送的应答过多 |
| `-32006` | `winc/run` 的位置不可达，工作区或连接已变化 |
| `-32007` | 程序无法启动，或语言服务器超时、不可用 |
| `-32008` | `winc/showPick`、`winc/showInput` 没有用户操作的许可，或 Winc 正在显示别的列表或对话框，或插件已有一个在等待 |
| `-32010` | `winc/run` 的权限不足 |
| `-32602` | 参数有误 |
| `-32800` | 请求已被取消 |

## 限额一览

下表汇总本页能力的限额名及其当前数值，与 `capabilities.limits` 中的字段一致。

| 限额名 | 数值 | 含义 |
| ------ | ---- | ---- |
| `completionItems` | 500 | 一次应答采用的候选数 |
| `completionTransformItems` | 2000 | 转换模式下发给插件的服务器候选数 |
| `completionReplyBytes` | 262144 | 应答正文的字节数 |
| `completionItemEdits` | 16 | 一个候选的 `additionalEdits` 项数 |
| `completionMs` | 1000 | 应答补全请求的时限，毫秒 |
| `completionTransformMs` | 300 | 转换模式的时限，毫秒 |
| `completionTriggerCharacters` | 16 | `triggerCharacters` 的项数 |
| `colors` | 100000 | 一条 `winc/setColors` 的段数 |
| `colorKinds` | 64 | 一条 `winc/setColors` 的种类数 |
| `storedColors` | 500000 | 一个插件为一个文档保存的段数 |
| `revisions` | 64 | 可以引用的最近版本数 |
| `decorationBytes` | 67108864 | 窗口内颜色和行标记共用的字节数 |
| `marks` | 10000 | 一条标记消息的标记数 |
| `fileMarks` | 100000 | 一个插件保留的文件标记数 |
| `markPathBytes` | 4096 | 文件标记路径的字节数 |
| `markDepth` | 128 | 文件标记路径的段数 |
| `markPrefixes` | 200000 | 文件标记路径树的节点数 |
| `markStorageBytes` | 16777216 | 文件标记路径树的名称总字节数 |
| `statusItems` | 4 | 一个插件的状态栏项数 |
| `statusId` | 64 | 状态栏项标识的字符数 |
| `statusText` | 48 | 状态栏项文字的字符数 |
| `statusTooltip` | 500 | 状态栏项提示的字符数 |
| `lspRequests` | 8 | 同时进行的 `winc/lspRequest` 数 |
| `lspRequestMs` | 30000 | `winc/lspRequest` 的时限，毫秒 |
| `lspResultBytes` | 4194304 | `winc/lspRequest` 结果的字节数 |
| `argv` | 1024 | `winc/run` 的参数个数 |
| `stdin` | 524288 | `winc/run` 的标准输入字节数 |
| `output` | 4194304 | `winc/run` 每路输出保留的字节数 |
| `runSeconds` | 600 | `winc/run` 的时限上限，秒 |
| `defaultRunSeconds` | 60 | `winc/run` 的默认时限，秒 |
| `runJobs` | 8 | 同时进行的 `winc/run` 数 |
| `pickItems` | 1000 | `winc/showPick` 的选项数 |
| `promptTitle` | 100 | 标题的字符数 |
| `promptLabel` | 200 | 选项名称、说明和提示的字符数 |
| `prompts` | 1 | 同时等待用户的选择或输入数 |
| `interactionSeconds` | 5 | 用户操作的许可时限，秒 |
| `editSeconds` | 30 | 修改文档的许可时限，秒 |
| `image` | 3000000 | 一张位图解码后的字节数 |
| `svg` | 2097152 | 一张 SVG 的字节数 |
| `images` | 67108864 | 一个进程图片库与内嵌图片共用的字节数 |
| `imageEntries` | 4096 | 图片库的项数 |
| `imageKey` | 128 | 图片键的字符数 |

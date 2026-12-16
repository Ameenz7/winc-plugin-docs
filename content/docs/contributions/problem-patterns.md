---
title: "问题模式"
weight: 90
---

命令的 `problemPattern` 用正则表达式从输出中识别问题的位置。后台运行的命令把识别出的问题显示为编辑器中的
诊断，终端运行的命令把匹配的行变成可点击的文件链接。

## 模式对象

`problemPattern` 可以是一个模式对象、一个模式名称，或至多 4 项的数组，数组的每一项是模式对象或名称。名称
见[命名的模式](#命名的模式)和[内置模式](#内置模式)。每个模式对象用正则表达式从输出中识别一个问题。

| 字段        | 类型   | 必需 | 说明                                       |
| ----------- | ------ | ---- | ------------------------------------------ |
| `regexp`    | 字符串 | 是   | 正则表达式，按行匹配，至多 1 KiB           |
| `file`      | 整数   | 是   | 文件路径所在的捕获组                       |
| `line`      | 整数   | 是   | 行号所在的捕获组                           |
| `message`   | 整数   | 是   | 说明文字所在的捕获组                       |
| `column`    | 整数   | 否   | 列号所在的捕获组                           |
| `endLine`   | 整数   | 否   | 结束行号所在的捕获组                       |
| `endColumn` | 整数   | 否   | 结束列号所在的捕获组                       |
| `severity`  | 整数   | 否   | 级别所在的捕获组                           |
| `code`      | 整数   | 否   | 问题代码所在的捕获组                       |

- 捕获组的序号为 1 至 9。正则表达式使用 Rust `regex` 的语法，无法解析时条目无效。
- 匹配前去掉输出中的 ANSI 控制序列。相对路径相对于命令的工作目录。在 Windows 上运行时，MSYS2 和
  Git Bash 中的程序报告的 `/c/Users/me/a.c` 按 `C:/Users/me/a.c` 解析。
- 行号和列号从 1 起。列号按行内的 UTF-8 字节计，与 clang、Go 等编译器的报告一致，只含 ASCII 的行上与按字符
  计相同。列号落在多字节字符中间时取该字符，超出行尾时取行尾。
- 级别不区分大小写。`error` 为错误，`warning` 或 `warn` 为警告，`info`、`information` 或 `note` 为信息，
  `hint` 为提示。没有级别或无法识别时按错误处理。
- 后台运行结束后，无论成败，识别出的问题作为诊断显示在对应文件中，与语言服务器的诊断显示方式相同，来源为插件名称。
  同一命令再次运行时替换上一次的结果，没有匹配时清除。插件的诊断与语言服务器的诊断互不影响。关闭项目、
  停用或移除插件时清除。每个命令至多保留 1000 条。失败通知的消息末尾注明识别出的问题数，例如「发现 2 个问题」，没有识别出问题时不写。
- 终端模块关闭时，写明在终端运行的命令改为后台运行，识别出的问题同样作为诊断显示。
- 终端运行不产生诊断。按住 ⌘（其他系统为 Ctrl）指向终端中一行时，先用该命令的模式匹配这一行，
  匹配到的位置成为可点击的文件链接，之后才使用终端原有的链接识别。

```jsonc
"problemPattern": {
  "regexp": "^(.+?):(\\d+):(\\d+): (error|warning): (.*)$",
  "file": 1, "line": 2, "column": 3, "severity": 4, "message": 5
}
```

## 命名的模式

多个命令使用同一组模式时，在清单顶层的 `problemPatterns` 中为它命名，命令中只写名称。

```jsonc
{
  "id": "acme.maven",
  "name": "Maven",
  "version": "1.0.0",
  "winc": ">=0.3.601",
  "permissions": [{ "kind": "process", "command": "mvn" }],
  "problemPatterns": {
    "maven": {
      "regexp": "^\\[(ERROR|WARNING)\\] (.+?):\\[(\\d+),(\\d+)\\] (.*)$",
      "severity": 1, "file": 2, "line": 3, "column": 4, "message": 5
    }
  },
  "contributes": {
    "commands": [
      { "id": "compile", "title": "Maven: Compile", "command": "mvn", "args": ["compile"],
        "in": "background", "problemPattern": "maven" },
      { "id": "test", "title": "Maven: Test", "command": "mvn", "args": ["test"],
        "in": "background", "problemPattern": "maven" }
    ]
  }
}
```

- `problemPatterns` 是对象，键为名称，以 ASCII 字母开头，只含字母、数字、`.`、`-` 和 `_`。值的写法与命令的
  `problemPattern` 相同，可以引用内置模式，不能引用本插件的其他名称。
- 名称只在本插件内有效。命令引用了未定义的名称时条目被丢弃，报告中列出可用的名称。
- 命名的模式有误时作为问题报告，引用它的命令随之被丢弃。
- 数组至多 4 项，一个名称算一项，名称展开出的多个模式不另计。

## 内置模式

以 `winc:` 开头的名称是 Winc 内置的模式，不必声明，可以单独使用，也可以与自己的模式写在同一个数组中，例如
`["winc:gcc", { "regexp": ..., ... }]`。

| 名称          | 识别的输出                                                                                     |
| ------------- | ---------------------------------------------------------------------------------------------- |
| `winc:gcc`    | gcc、clang 及格式相同的工具，格式为 `文件:行:列: 级别: 说明`。列可以省略，级别为 `error`、`warning` 或 `note`，可带 `fatal ` 或 `runtime ` 前缀，末尾的 `[-W…]` 作为问题代码 |
| `winc:rustc`  | rustc 与 cargo，包括 `--message-format=short` 的单行格式，默认格式中的 `--> 文件:行:列`，以及 `panicked at 文件:行:列` |
| `winc:tsc`    | TypeScript 编译器，格式为 `文件(行,列): error TS…: 说明`，以及 `--pretty` 的 `文件:行:列 - error TS…: 说明` |
| `winc:go`     | go build、go vet 与 go test，格式为 `文件.go:行:列: 说明`，列可以省略，可带 `vet: ` 前缀。另有测试失败时缩进的 `文件.go:行: 说明` |
| `winc:python` | Python 回溯中的 `File "文件", line 行`，跳过 `<frozen …>`、`<string>` 等不是文件的项。pytest 默认回溯末尾的 `文件.py:行: 异常类名`，类名以大写字母开头。另有 mypy 的 `文件:行: 级别: 说明  [代码]` 和 Ruff 的 `文件:行:列: 代码 说明` |

下面是各模式识别的输出示例。

```text
src/main.c:12:5: error: use of undeclared identifier 'count'
src/main.c:8:9: warning: unused variable 'tmp' [-Wunused-variable]
```

`winc:gcc` 识别出 `src/main.c` 第 12 行第 5 列的错误，以及第 8 行第 9 列的警告，后者的问题代码为
`-Wunused-variable`。

```text
src/lib.rs:4:5: error[E0308]: mismatched types
  --> src/lib.rs:10:9
thread 'tests::parse' panicked at src/lib.rs:31:9:
```

`winc:rustc` 识别出三个问题。第一行为错误，问题代码为 `E0308`。后两行没有级别，按错误处理，说明分别为
`--> src/lib.rs:10:9` 和 `thread 'tests::parse' panicked`。默认格式中的 `-->` 行不含错误说明和级别，
因此 cargo 与 rustc 的命令建议加上 `--message-format=short`，使每个问题的级别、问题代码和说明都在同一行中。

```text
src/app.ts(3,7): error TS2322: Type 'string' is not assignable to type 'number'.
src/app.ts:9:13 - error TS6133: 'unused' is declared but its value is never read.
```

`winc:tsc` 识别出两个错误，问题代码分别为 `TS2322` 和 `TS6133`。

```text
./main.go:9:2: undefined: Printl
vet: ./server.go:21:3: unreachable code
    handler_test.go:42: got 404, want 200
```

`winc:go` 识别出三个问题，均按错误处理，第三行没有列号。

```text
  File "/home/me/app/main.py", line 7, in <module>
main.py:12: error: Incompatible return value type (got "str", expected "int")  [return-value]
main.py:3:1: F401 `os` imported but unused
tests/test_total.py:14: AssertionError
```

`winc:python` 识别出四个问题。第一行的说明为 `File "/home/me/app/main.py", line 7, in <module>`。第二行为
错误，问题代码为 `return-value`。第三行没有级别，按错误处理，问题代码为 `F401`，说明从 `F401` 起到行尾为止。
第四行是 pytest 默认的 `--tb=auto` 在一项测试失败时写出的最后一行，按错误处理，说明为 `AssertionError`。
回溯中其他帧的 `文件.py:行: in 函数` 不算问题。用 `--tb=native` 时 pytest 写出 Python 回溯，由第一种格式识别，
每一帧各为一个问题。`--tb=short`、`--tb=line` 和 `--tb=no` 的输出不被识别。

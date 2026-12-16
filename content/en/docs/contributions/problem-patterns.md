---
title: "Problem Patterns"
weight: 90
---

The `problemPattern` of a command uses regular expressions to recognize the locations of problems in its output.
For a command that runs in the background, the recognized problems are shown as diagnostics in the editor. For a
command that runs in the terminal, matching lines become clickable file links.

## Pattern objects

`problemPattern` can be a pattern object, a pattern name, or an array of at most 4 items, where each item is a
pattern object or a name. For names, see [Named patterns](#named-patterns) and [Built-in patterns](#built-in-patterns). Each
pattern object uses a regular expression to recognize one problem in the output.

| Field       | Type    | Required | Description                                     |
| ----------- | ------- | -------- | ----------------------------------------------- |
| `regexp`    | string  | Yes      | The regular expression, matched line by line, at most 1 KiB |
| `file`      | integer | Yes      | The capture group that holds the file path      |
| `line`      | integer | Yes      | The capture group that holds the line number    |
| `message`   | integer | Yes      | The capture group that holds the message text   |
| `column`    | integer | No       | The capture group that holds the column number  |
| `endLine`   | integer | No       | The capture group that holds the end line number |
| `endColumn` | integer | No       | The capture group that holds the end column number |
| `severity`  | integer | No       | The capture group that holds the severity       |
| `code`      | integer | No       | The capture group that holds the problem code   |

- Capture groups are numbered 1 to 9. The regular expression uses the Rust `regex` syntax, and the entry is invalid
  when it cannot be parsed.
- ANSI control sequences are removed from the output before matching. A relative path is relative to the working
  folder of the command. When running on Windows, a path such as `/c/Users/me/a.c` reported by a program in MSYS2 or
  Git Bash is resolved as `C:/Users/me/a.c`.
- Line and column numbers start at 1. Column numbers count UTF-8 bytes within the line, which agrees with the reports
  of compilers such as clang and Go, and is the same as counting characters on a line that contains only ASCII. A
  column that falls in the middle of a multibyte character takes that character, and a column past the end of the
  line takes the end of the line.
- The severity is case-insensitive. `error` is an error, `warning` or `warn` is a warning, `info`, `information` or
  `note` is information, and `hint` is a hint. When there is no severity or it is not recognized, it is treated as an
  error.
- After a background run ends, whether it succeeded or failed, the recognized problems are shown as diagnostics in the
  corresponding files, in the same way as language server diagnostics, with the plugin name as the source. Running the
  same command again replaces the previous result, and the result is cleared when nothing matches. Diagnostics from a
  plugin and from a language server do not affect each other. They are cleared when the project is closed or the
  plugin is disabled or removed. At most 1000 are kept for each command. The message of a failure notification ends
  with the number of problems recognized, for example "2 problems found", and omits it when no problem was recognized.
- When the terminal module is off, a command that is set to run in the terminal runs in the background instead, and
  the recognized problems are likewise shown as diagnostics.
- A terminal run produces no diagnostics. While you hold ⌘ (Ctrl on other platforms) and point at a line in the
  terminal, the patterns of that command are matched against the line first, the matched locations become clickable
  file links, and only then is the terminal's own link recognition used.

```jsonc
"problemPattern": {
  "regexp": "^(.+?):(\\d+):(\\d+): (error|warning): (.*)$",
  "file": 1, "line": 2, "column": 3, "severity": 4, "message": 5
}
```

## Named patterns

When several commands use the same set of patterns, give it a name in the top-level `problemPatterns` of the manifest,
and write only the name in the commands.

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

- `problemPatterns` is an object whose keys are names. A name starts with an ASCII letter and contains only letters,
  digits, `.`, `-` and `_`. A value is written the same way as the `problemPattern` of a command. It can reference
  built-in patterns and cannot reference other names of this plugin.
- A name is valid only within this plugin. When a command references an undefined name, the entry is discarded, and
  the report lists the available names.
- When a named pattern is wrong, it is reported as a problem and the commands that reference it are discarded with it.
- An array has at most 4 items. A name counts as one item, and the patterns that a name expands to are not counted
  separately.

## Built-in patterns

Names that start with `winc:` are patterns built into Winc. They need no declaration, and you can use them alone or
write them in the same array as your own patterns, for example `["winc:gcc", { "regexp": ..., ... }]`.

| Name          | Output recognized                                                                              |
| ------------- | ---------------------------------------------------------------------------------------------- |
| `winc:gcc`    | gcc, clang and tools with the same format, `file:line:column: severity: message`. The column can be omitted, the severity is `error`, `warning` or `note` and can have a `fatal ` or `runtime ` prefix, and a trailing `[-W…]` is taken as the problem code |
| `winc:rustc`  | rustc and cargo, including the single-line format of `--message-format=short`, `--> file:line:column` in the default format, and `panicked at file:line:column` |
| `winc:tsc`    | The TypeScript compiler, `file(line,column): error TS…: message`, and `file:line:column - error TS…: message` with `--pretty` |
| `winc:go`     | go build, go vet and go test, `file.go:line:column: message`, where the column can be omitted and a `vet: ` prefix is allowed. Also the indented `file.go:line: message` when a test fails |
| `winc:python` | `File "file", line line` in Python tracebacks, skipping entries that are not files such as `<frozen …>` and `<string>`. Also `file.py:line: ExceptionClassName` at the end of the default pytest traceback, where the class name starts with an uppercase letter. Also `file:line: severity: message  [code]` from mypy and `file:line:column: code message` from Ruff |

Here are examples of the output that each pattern recognizes.

```text
src/main.c:12:5: error: use of undeclared identifier 'count'
src/main.c:8:9: warning: unused variable 'tmp' [-Wunused-variable]
```

`winc:gcc` recognizes the error at line 12, column 5 of `src/main.c` and the warning at line 8, column 9, whose problem
code is `-Wunused-variable`.

```text
src/lib.rs:4:5: error[E0308]: mismatched types
  --> src/lib.rs:10:9
thread 'tests::parse' panicked at src/lib.rs:31:9:
```

`winc:rustc` recognizes three problems. The first line is an error with the problem code `E0308`. The last two lines have
no severity and are treated as errors, with the messages `--> src/lib.rs:10:9` and `thread 'tests::parse' panicked`
respectively. The `-->` line in the default format contains neither the error message nor the severity, so for cargo
and rustc commands it is recommended to add `--message-format=short`, which puts the severity, problem code and
message of each problem on the same line.

```text
src/app.ts(3,7): error TS2322: Type 'string' is not assignable to type 'number'.
src/app.ts:9:13 - error TS6133: 'unused' is declared but its value is never read.
```

`winc:tsc` recognizes two errors, with the problem codes `TS2322` and `TS6133`.

```text
./main.go:9:2: undefined: Printl
vet: ./server.go:21:3: unreachable code
    handler_test.go:42: got 404, want 200
```

`winc:go` recognizes three problems, all treated as errors, and the third line has no column number.

```text
  File "/home/me/app/main.py", line 7, in <module>
main.py:12: error: Incompatible return value type (got "str", expected "int")  [return-value]
main.py:3:1: F401 `os` imported but unused
tests/test_total.py:14: AssertionError
```

`winc:python` recognizes four problems. The message of the first line is `File "/home/me/app/main.py", line 7, in <module>`.
The second line is an error with the problem code `return-value`. The third line has no severity and is treated as an
error, with the problem code `F401` and a message that runs from `F401` to the end of the line. The fourth line is the
last line that pytest writes with its default `--tb=auto` when a test fails. It is treated as an error, with the
message `AssertionError`. The other frames in the traceback, `file.py:line: in function`, are not problems. With
`--tb=native`, pytest writes a Python traceback, which the first format recognizes, and each frame is one problem. The
output of `--tb=short`, `--tb=line` and `--tb=no` is not recognized.

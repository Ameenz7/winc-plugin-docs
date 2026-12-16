---
title: "目录结构与路径"
weight: 30
aliases:
  - "/docs/organization/"
---

## 插件目录

已安装的插件位于配置文件 `config.json` 所在目录下的 `plugins` 目录。

| 平台 | 路径 |
| ---- | ---- |
| macOS | `~/Library/Application Support/winc/plugins` |
| Windows | `%APPDATA%\winc\plugins` |
| Linux | `$XDG_CONFIG_HOME/winc/plugins`，未设置时为 `~/.config/winc/plugins` |
| Windows 便携版 | 可执行文件旁的 `data\plugins` |

插件目录不存在时 Winc 不报告错误，首次安装插件时自动创建。「添加插件」菜单中的「打开插件目录」在系统的
文件管理器中打开它。

除插件目录外，用户还可以登记位于任意位置的开发插件目录，见[开发插件](/docs/usage/dev-plugins.md)。

## 插件的文件结构

```text
plugins/
└── acme.zig/
    ├── plugin.json
    ├── OVERVIEW.md
    ├── CHANGELOG.md
    ├── locales/
    │   ├── en-US.json
    │   └── zh-CN.json
    └── themes/
        └── night.json
```

- 插件目录下的每个子目录是一个插件。插件目录中的普通文件和指向目录的符号链接被忽略。
- 每个插件目录须直接包含普通文件 `plugin.json`，该文件不能是符号链接，大小不超过 1 MiB。
- 插件目录的名称不必与插件标识一致，Winc 以清单中的 `id` 识别插件。经设置页面安装的插件存放在以插件标识
  命名的目录中。
- 可选的 `locales/` 目录存放界面文字的翻译，见[多语言](/docs/manifest/localization.md)。
- 可选的 `OVERVIEW.md`、`README.md` 和 `CHANGELOG.md` 是介绍、说明和更新日志，可以在插件详情中查看，见
  [发布插件](/docs/usage/publish.md#发布前检查)。
- 其余文件的位置由清单决定，例如主题文件、语法文件、片段文件和图标。

以下名称由 Winc 使用，插件不得使用。

- 名称以 `~winc-plugin-` 开头的目录是安装过程使用的临时目录，会被忽略。
- 文件 `.winc-plugin-lock` 是安装与移除时使用的锁文件，不得删除或修改。
- 插件目录中的 `.winc-bin` 存放 Winc 为代码插件下载的预编译程序，见
  [本地化、图标与打包](/docs/code-plugins/packaging.md#预编译程序)。

## 路径规则

清单中所有指向插件内文件的路径须满足以下规则。

- 是相对于插件目录的路径，以 `/` 分隔，不使用 `\`。
- 不以 `/` 开头，不含 `..`，不含空段。
- 各段不以 `.` 或空格结尾，不含控制字符和 `\ : < > " | ? *`。
- 各段不使用 Windows 保留名，即 `con`、`prn`、`aux`、`nul`、`com1` 至 `com9`、`lpt1` 至 `lpt9`。段中第一个
  点号之前的部分同样受此限制，例如 `con.json` 无效。
- 解析符号链接之后仍位于插件目录之内。

这些规则保证同一插件在 macOS、Windows 和 Linux 上行为一致。

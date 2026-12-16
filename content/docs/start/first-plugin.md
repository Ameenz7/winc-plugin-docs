---
title: "第一个插件"
weight: 20
---

本页从零开始建立一个可以运行的声明式插件。Winc 可以生成一个完整的示例插件，你在它的基础上修改即可。
带页面的代码插件见[代码插件教程](/docs/code-plugins/tutorial.md)。

## 开启插件模块

插件功能是可选模块，默认关闭。在「设置 → 模块」中开启「插件」，设置中随即出现「插件」页面。

## 新建插件

以下三种方式生成同样的插件目录。

- 在「设置 → 插件」中打开「添加插件」菜单，选择「新建插件」。
- 在命令面板中执行「插件：新建插件…」。
- 在终端中运行 `winc plugin new <插件标识>`，见[命令行工具](/docs/usage/cli.md#new)。

前两种方式打开一个对话框，填写以下三行后点击「创建」。

| 行 | 说明 |
| -- | ---- |
| 插件标识 | 新插件的 `id`，例如 `acme.tools`，规则见[基本字段](/docs/manifest/fields.md#id) |
| 名称 | 新插件的显示名称 |
| 位置 | 插件目录所在的文件夹，默认为用户主目录。插件目录为 `<位置>/<标识>` |

插件目录已存在且不为空时，Winc 拒绝创建并在对话框中说明。写入中途失败时，已写入的文件被删除，修正问题后
可以直接重试。

创建完成后，Winc 把该目录登记为[开发插件](/docs/usage/dev-plugins.md)，并在编辑器中打开 `plugin.json`。
用命令行创建的目录不会自动登记，需要在「添加插件」菜单中选择「加载开发插件」，再选择该目录。

## 生成的内容

```text
acme.tools/
├── plugin.json
├── OVERVIEW.md
├── CHANGELOG.md
├── icons/
│   └── git-status.svg
└── locales/
    ├── en-US.json
    └── zh-CN.json
```

生成的清单如下，其中 `winc` 的下限是创建时所用的 Winc 版本。

```jsonc
{
  "$schema": "https://winc.si/schema/plugin.schema.json",
  "id": "acme.tools",
  "name": "%plugin.name%",
  "description": "%plugin.description%",
  "version": "0.1.0",
  "winc": ">=0.3.601",
  "permissions": [{ "kind": "process", "command": "git" }],
  "contributes": {
    "commands": [
      {
        "id": "git-status",
        "title": "%command.git-status%",
        "command": "git",
        "args": ["status", "--short", "--branch"],
        "in": "terminal",
        "when": { "projectFiles": [".git"] }
      }
    ],
    "buttons": [
      {
        "command": "git-status",
        "where": "toolbar",
        "title": "%command.git-status%",
        "icon": "icons/git-status.svg"
      }
    ]
  }
}
```

这份清单用到了几项最常用的内容。

- `permissions` 申请运行 `git` 的权限。启动程序的用法都须被权限覆盖，见[权限](/docs/manifest/permissions.md)。
- `commands` 声明一条在终端中运行 `git status --short --branch` 的命令，见[命令](/docs/contributions/commands.md)。
- 命令的 `when` 把它限定在含有 `.git` 的项目中，见[条件](/docs/manifest/when.md)。
- `buttons` 在插件栏中加入运行该命令的按钮。按钮随命令的条件显示，因此只出现在 Git 项目中，见
  [按钮](/docs/contributions/buttons.md)。
- 名称、说明与命令标题写在 `locales/en-US.json` 和 `locales/zh-CN.json` 中，清单以 `%键%` 引用，见
  [多语言](/docs/manifest/localization.md)。
- `OVERVIEW.md` 是插件的介绍，`CHANGELOG.md` 是更新日志，见[发布插件](/docs/usage/publish.md#发布前检查)。

`git` 在 macOS、Linux 和 Windows 上都以同名程序提供，因此示例在三种系统上都能运行。

## 开启并批准

新插件出现在「设置 → 插件」的「已安装」中，带有「开发」标记，默认关闭。打开它的开关时，Winc 列出插件申请的
权限并请你确认，确认之后插件的用法才生效，见[启用与批准](/docs/usage/enable-approve.md)。

开启后，在一个 Git 项目中可以看到插件栏上的按钮，命令面板中也有对应的命令。

## 修改与调试

1. 在 `plugin.json` 中逐项加入用法。保存后 Winc 在约 0.2 秒内重新读取插件，并在所有窗口中应用，不需要重启。
2. 编辑清单时，Winc 实时检查内容并补全字段，见[校验与编辑器支持](/docs/manifest/validation.md)。
3. 保存后查看插件详情中列出的问题。有问题的条目被单独丢弃，不影响其余部分。
4. 后台命令运行后，在插件详情的「运行记录」中查看每次运行的输出和结束方式，见
   [命令](/docs/contributions/commands.md#运行状态与输出记录)。
5. 需要新的权限时直接写入 `permissions`，保存后在提示中点击「允许」。
6. 按钮或命令没有出现时，按[诊断](/docs/usage/diagnostics.md)中的方法排查。

## 下一步

- 查阅[用法](/docs/contributions/_index.md)中各类用法的页面，加入你需要的内容。
- 发布前运行 `winc plugin check`，再按[发布插件](/docs/usage/publish.md)打包或推送到 Git 仓库。

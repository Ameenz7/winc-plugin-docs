---
title: "清单"
weight: 20
---

清单 `plugin.json` 描述一个插件的全部内容。这一组页面说明清单的公共部分，即与具体用法无关、各类用法都会
用到的字段和规则。每一类用法的字段见[用法](/docs/contributions/_index.md)。

| 页面 | 内容 |
| ---- | ---- |
| [基本字段](/docs/manifest/fields.md) | 清单的格式和结构，`id`、`name`、`version`、`winc`、`contributes` |
| [系统与按系统取值](/docs/manifest/platforms.md) | `platforms` 字段，以系统为键的对象，主机的判定 |
| [权限](/docs/manifest/permissions.md) | `permissions` 的三种权限，进程权限的覆盖规则 |
| [需要的程序](/docs/manifest/requires.md) | `requires` 字段，查找的时机和位置，安装命令 |
| [多语言](/docs/manifest/localization.md) | 语言文件，`%键%` 引用，查找顺序 |
| [变量](/docs/manifest/variables.md) | `${file:path}`、`${setting:键}` 等变量，替换规则，展开为参数 |
| [条件](/docs/manifest/when.md) | `when` 对象的字段和判定方式 |
| [命令目标](/docs/manifest/targets.md) | 快捷键、菜单、按钮和对话框按钮中 `command` 的写法 |
| [校验与编辑器支持](/docs/manifest/validation.md) | 清单级错误与条目级问题，结构说明，实时检查与补全 |

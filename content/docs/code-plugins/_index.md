---
title: "代码插件"
weight: 50
---

代码插件在声明式插件的基础上增加一个由插件作者提供的进程。进程经标准输入输出与 Winc 交换 JSON-RPC 消息，页面由
Winc 按进程发来的节点树绘制。代码插件同样可以使用[用法](/docs/contributions/_index.md)中的全部内容。

第一次接触时，建议依次阅读概述、教程、清单和权限四页，需要某类消息的参数时再查后面的各页。

## 入门

| 页面 | 内容 |
| ---- | ---- |
| [代码插件概述](/docs/code-plugins/overview.md) | 代码插件是什么，与声明式插件的区别，如何选择，所需的版本 |
| [教程](/docs/code-plugins/tutorial.md) | 从头写一个读写文件的小插件，含 Rust 与 Python 两个版本 |
| [代码插件的清单](/docs/code-plugins/manifest.md) | `main`、页面声明、动作目标和启动时机 |
| [代码插件的权限](/docs/code-plugins/permissions.md) | `file`、`edit` 和 `process` 权限，批准，用户操作的时间窗口 |
| [进程的生命周期](/docs/code-plugins/lifecycle.md) | 启动、空闲退出、崩溃限制、重新启动与停止 |

## 协议

| 页面 | 内容 |
| ---- | ---- |
| [协议](/docs/code-plugins/protocol.md) | 传输、初始化、错误码、顺序、取消和全部消息的索引 |
| [协议限额](/docs/code-plugins/limits.md) | `capabilities.limits` 的全部限额 |

## 页面

| 页面 | 内容 |
| ---- | ---- |
| [页面](/docs/code-plugins/pages.md) | 页面的位置、渲染与局部更新、事件、焦点和保留 |
| [页面节点](/docs/code-plugins/nodes.md) | 通用规则、图标、布局节点 |
| [内容与控件节点](/docs/code-plugins/nodes-content.md) | 文字、代码、表格、图片、按钮、输入和选择等节点 |

## 文档、文件与其他能力

| 页面 | 内容 |
| ---- | ---- |
| [文档与文件](/docs/code-plugins/files.md) | 读写文件、编辑器文档、文档事件和文件页面的保存 |
| [编辑权限与差异](/docs/code-plugins/edit-permission.md) | `edit` 权限、基线、保留与撤销、差异视图 |
| [文档视图与预览](/docs/code-plugins/document-views.md) | 文档视图、批注、暂存保存和预览页面 |
| [文档视图的消息](/docs/code-plugins/document-views-protocol.md) | 文档视图各条消息的字段 |
| [其他能力](/docs/code-plugins/capabilities.md) | 补全、颜色、标记、状态栏、语言服务器、运行程序、提示、图片、Git 菜单 |

## 开发与发布

| 页面 | 内容 |
| ---- | ---- |
| [本地化、图标与打包](/docs/code-plugins/packaging.md) | 语言文件、图标、预编译程序、官方插件的布局与共享库 |
| [开发与排错](/docs/code-plugins/troubleshooting.md) | 开发循环、脱离 Winc 测试、常见问题 |
| [官方示例插件](/docs/code-plugins/examples.md) | 六个官方代码插件的类型与可参考之处 |

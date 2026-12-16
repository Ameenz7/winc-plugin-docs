# Winc 插件开发文档

使用 [Hugo](https://gohugo.io/) 与 [Lotus Docs](https://lotusdocs.dev/) 主题构建的 Winc 插件开发文档站点。

## 本地预览

需要安装 Hugo（v0.170+ 需同时安装 [Dart Sass](https://sass-lang.com/dart-sass/)，例如 `brew install dart-sass`）与 Go。

```sh
hugo server
```

## 内容结构

英文正文在 `content/en/docs` 下，中文正文在 `content/zh/docs` 下，两者的文件一一对应。英文是默认语言，
中文页面的地址以 `/zh/` 开头。正文按以下六组组织，每组的 `_index.md` 列出组内各页。

| 目录 | 内容 |
| ---- | ---- |
| `start` | 入门。概述、第一个插件、目录结构与路径 |
| `manifest` | 清单的公共部分。基本字段、系统、权限、需要的程序、多语言、变量、条件、命令目标、校验 |
| `contributions` | 各类用法。主题、语言、命令、菜单、按钮、设置、对话框等 |
| `usage` | 使用与分发。安装、启用与批准、开发插件、命令行工具、发布、问题诊断、安全模型 |
| `code-plugins` | 代码插件。清单、权限、协议、页面与节点、文件与文档、其他能力、打包 |
| `reference` | 参考。清单字段一览、标识一览 |

页面之间的链接写成 `[文字](/docs/<目录>/<文件>.md#<标题>)`，构建时会检查链接指向的页面是否存在。图片放在
`static/images`，清单的结构说明放在 `static/schema/plugin.schema.json`，与 Winc 仓库中的
`crates/winc-config/plugin.schema.json` 保持一致。

## 部署

推送到 `main` 分支或手动触发工作流后，`.github/workflows/pages.yml` 会通过 GitHub Actions 自动构建并部署到 GitHub Pages。

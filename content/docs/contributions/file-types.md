---
title: "5.2 文件类型"
weight: 20
---

`languages` 中 `language` 字段为已有语言标识的条目，为该语言增加文件类型。

| 字段         | 类型       | 必需 | 说明                           |
| ------------ | ---------- | ---- | ------------------------------ |
| `language`   | 字符串     | 是   | 内置语言或插件定义的语言的标识 |
| `extensions` | 字符串数组 | 否   | 扩展名，不含开头的点号，可以含多段 |
| `fileNames`  | 字符串数组 | 否   | 完整文件名                     |
| `editor`     | 对象       | 否   | 该语言的编辑器默认值，见 [5.3 节](/docs/contributions/language-definitions.md)「编辑器默认值」 |

- 扩展名不含 `/`，不以 `.` 开头或结尾，比较时不区分大小写。可以含多段，例如 `blade.php`、`d.ts`，
  各段以 `.` 分隔且不能为空，空段、开头和结尾的 `.` 使条目无效。
- 文件名以 `.<扩展名>` 结尾，且点号之前的部分不为空时匹配。`blade.php` 匹配 `home.blade.php`，不匹配
  `blade.php` 和 `.blade.php`。
- 文件名不含 `/`，比较时区分大小写。
- 引用的语言既不是内置语言，也不是已启用插件定义的语言时，该条目在插件启用时被丢弃并报告。

## 识别顺序

打开文件时，Winc 按以下顺序确定语言，取第一个结果：

1. 用户设置 `editor.extensionLanguages` 中的扩展名。
2. 插件声明的完整文件名。
3. 插件声明的多段扩展名，匹配多项时取最长的一项。
4. 插件声明的单段扩展名。
5. 内置的文件名与扩展名规则。
6. 首行 `#!` 中的解释器。
7. 纯文本。

多段扩展名先于单段扩展名比较，因此同一插件可以让 `blade.php` 按 Blade 识别，同时 `php` 仍按 PHP 识别。
用户设置 `editor.extensionLanguages` 中的扩展名只按文件名的最后一段比较，不支持多段写法。插件文件类型
发生变化时，已打开的文档重新识别语言。

## 最小示例

```jsonc
{
  "id": "acme.zon",
  "name": "ZON files",
  "version": "1.0.0",
  "winc": ">=0.2.441",
  "contributes": {
    "languages": [
      { "language": "zig", "extensions": ["zon"], "fileNames": ["build.zig.zon"] }
    ]
  }
}
```

`build.zig.zon` 按 Zig 识别并着色，状态栏显示 Zig：

![build.zig.zon 按 Zig 识别](/images/g52-zon-as-zig.png)

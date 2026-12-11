# UestoVault

个人文档仓库（Obsidian vault + Git 同步）：按文档类型分目录归档，长期沉淀学习笔记与工程文档。

## 目录结构

| 目录 | 定位 |
|:---|:---|
| [`study-note-for-linux-and-arm/`](./study-note-for-linux-and-arm/README.md) | 嵌入式 Linux / ARM 平台的学习与工程笔记；内部再按「通用知识 / 具体项目」二级分类 |
| [`PPT Master 用法/`](./PPT%20Master%20用法/) | PPT Master 工具的使用文档、提示词速查与示例 |

保留但**不参与同步**的目录：

- `.obsidian/`：Obsidian 本地配置与插件（体积大、与机器相关）
- `.vscode/`：除 `*.code-workspace` 外的编辑器配置

## 分类与命名约定

- 顶层按「文档类型 / 主题」建目录，一个主题一个目录；
- 目录内文档使用两位数字前缀排序，`99-` 保留给未归档 / 杂项内容；
- 文档之间用相对路径互相引用（`./文件名.md` 或 `../目录/文件名.md`），
  不使用以 `/` 开头的仓库根路径，避免目录调整后链接失效；
- 路径中的空格与括号按 URL 编码写（`%20`、`%28`、`%29`）。

## 快速入口

- [嵌入式 Linux / ARM 学习与工程笔记（总索引）](./study-note-for-linux-and-arm/README.md)
  - [01-底层原理与工程构建](./study-note-for-linux-and-arm/01-底层原理与工程构建/)
  - [02-WAP2001工程文档](./study-note-for-linux-and-arm/02-WAP2001工程文档/)
- [PPT Master 用法指南](./PPT%20Master%20用法/PPT%20Master%20用法指南.md)
- [PPT Master 提示词速查卡](./PPT%20Master%20用法/PPT%20Master%20提示词速查卡.md)

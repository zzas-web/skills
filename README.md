# Codex 技能

## 学术文献综述

`literature-review` 面向新闻传播学与社会科学。从确定综述目的和目录开始，支持构造知网专业检索式、筛选和精读文献、综合证据、撰写研究述评以及核查引文。已有检索式、题录、PDF 或综述稿时，可从相应阶段接续。

## 使用方法

- **在本仓库使用**。克隆仓库并在 Codex 中打开其根目录。技能放在 `.agents/skills/literature-review`，Codex 会从项目中发现它。
- **在自己的项目使用**。把整个 `literature-review` 文件夹复制到项目的 `.agents/skills/`，保留文件夹内部结构。若要在多个项目中使用，可复制到个人主目录的 `.agents/skills/`。
- **调用技能**。在桌面应用通过 `@` 选择「学术文献综述」。在 Codex CLI 或 IDE 扩展中使用 `$literature-review`。

示例

> 使用 `$literature-review`。我的题目是《生成式人工智能在跨文化传播中的应用》。请先确定综述目的、拟定一级目录，并给出知网主检索式、扩大检索式和缩小检索式。

- [技能入口](.agents/skills/literature-review/SKILL.md)
- [文献综述工作模板](.agents/skills/literature-review/references/workflow-templates.md)
- [知网专业检索指南](.agents/skills/literature-review/references/cnki-search.md)

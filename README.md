# 文稿集合（wengao）

> 一个开放、协作、持续积累的中文文稿资料库。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Repo Status](https://img.shields.io/badge/status-active-brightgreen.svg)](https://github.com/zhongyu813/wengao)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## 目录

- [项目简介](#项目简介)
- [项目目标](#项目目标)
- [内容结构](#内容结构)
- [快速开始](#快速开始)
- [文稿规范](#文稿规范)
- [如何贡献](#如何贡献)
- [版本与更新](#版本与更新)
- [行为准则](#行为准则)
- [安全策略](#安全策略)
- [许可证](#许可证)
- [维护者](#维护者)
- [致谢](#致谢)

---

## 项目简介

**文稿集合** 是一个以 Markdown 为主要载体的中文文稿资料仓库，用于系统地收集、整理与沉淀各类文稿资料，包括但不限于：

- 技术笔记与实践总结
- 读书笔记与学习心得
- 方案设计、调研报告
- 随笔、散文与其他原创文字

本仓库秉持「开放、规范、可追溯」的原则，鼓励社区以 Pull Request 的方式共同维护与扩充内容。

> **说明**：当前仓库处于初始化阶段，正文文稿将随贡献逐步填充。本文中的示例目录与占位内容会在实际文稿入库后替换为真实条目。

## 项目目标

1. **知识沉淀**：将分散的文稿集中管理，形成可检索、可复用的知识资产。
2. **规范统一**：通过统一的格式与命名规范，保证每篇文稿的结构一致、易于阅读。
3. **开放协作**：任何人都可以通过规范的流程贡献内容、修正错误、补充资料。
4. **长期可追溯**：借助 Git 版本管理与更新日志，完整记录每篇文稿的演进历史。

## 内容结构

仓库的推荐目录结构如下：

```text
wengao/
├── README.md                 # 项目总说明（本文件）
├── LICENSE                   # 开源许可证
├── CONTRIBUTING.md           # 贡献指南
├── CHANGELOG.md              # 更新日志
├── CODE_OF_CONDUCT.md        # 行为准则
├── SECURITY.md               # 安全策略
├── .gitignore                # Git 忽略规则
├── .gitattributes            # Git 属性配置
├── docs/                     # 项目文档
│   ├── 文稿规范.md            # 文稿编写规范
│   ├── 使用指南.md            # 浏览与使用指南
│   └── FAQ.md                # 常见问题
├── .github/                  # GitHub 协作配置
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.md
│       ├── feature_request.md
│       └── config.yml
└── manuscripts/              # 文稿正文目录
    └── README.md             # 文稿索引
```

## 快速开始

### 浏览文稿

1. 访问仓库主页：[https://github.com/zhongyu813/wengao](https://github.com/zhongyu813/wengao)
2. 从 `manuscripts/` 目录进入，按分类浏览文稿。
3. 每篇文稿均以 Markdown 编写，可直接在 GitHub 网页端阅读。

### 本地克隆

```bash
git clone https://github.com/zhongyu813/wengao.git
cd wengao
```

### 查找内容

- 使用 GitHub 顶部的搜索框，输入关键词进行全文检索。
- 或使用本地命令：

```bash
# 在全部 Markdown 文件中搜索关键词
grep -rn "关键词" --include="*.md" .
```

## 文稿规范

所有文稿应遵循统一的编写规范，详见 [文稿规范](docs/文稿规范.md)。核心要求摘要如下：

- **文件命名**：使用小写字母、数字与连字符，例如 `hello-world.md`。
- **正文结构**：以一级标题开头，包含必要的元信息（标题、作者、日期、分类）。
- **编码格式**：统一使用 UTF-8 编码，换行符使用 LF。
- **引用来源**：引用外部资料时须注明出处，尊重原作者版权。

## 如何贡献

欢迎任何形式的贡献：新增文稿、修订错漏、完善文档、改进规范等。

开始前请先阅读 [贡献指南](CONTRIBUTING.md)，大致流程为：

1. Fork 本仓库或创建分支。
2. 按规范新增或修改内容。
3. 提交 Pull Request，并关联对应的 Issue。
4. 等待维护者审阅与合并。

如果你只是发现了错别字或格式问题，也可以直接通过 Issue 反馈。

## 版本与更新

项目的变更历史记录在 [CHANGELOG.md](CHANGELOG.md) 中，遵循 [语义化版本](https://semver.org/lang/zh-CN/) 与「保持更新日志」约定。

重要的里程碑会打上 Git 标签（tag），便于追踪与引用。

## 行为准则

为营造友好、包容的协作环境，所有参与者均须遵守 [行为准则](CODE_OF_CONDUCT.md)。

## 安全策略

如发现仓库中存在安全问题（如敏感信息泄露、恶意内容等），请不要公开提交 Issue，具体上报方式见 [安全策略](SECURITY.md)。

## 许可证

本项目采用 [MIT License](LICENSE) 开源。请在贡献或使用内容时遵守许可证条款，并尊重第三方资料的原始版权。

## 维护者

- **zhongyu813** — 项目创建者与主要维护者（[GitHub](https://github.com/zhongyu813)）

## 致谢

感谢所有为本项目贡献内容、提出建议或反馈问题的朋友。正是你们的参与，让这份文稿集合不断成长。

---

<p align="center">
  <em>让每一份文稿都有归宿，让每一段思考都可被看见。</em>
</p>

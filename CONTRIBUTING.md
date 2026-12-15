# 贡献指南

感谢你有兴趣为「文稿集合」贡献力量！本文件说明如何参与项目、提交内容以及我们期望的协作方式。

## 目录

- [开始前](#开始前)
- [贡献方式](#贡献方式)
- [提交文稿](#提交文稿)
- [提交流程](#提交流程)
- [Commit 规范](#commit-规范)
- [Pull Request 规范](#pull-request-规范)
- [审阅与合并](#审阅与合并)

## 开始前

- 阅读 [README.md](README.md) 了解项目定位。
- 阅读 [文稿规范](docs/文稿规范.md) 了解内容格式要求。
- 阅读 [行为准则](CODE_OF_CONDUCT.md)，参与即表示你同意遵守它。
- 对于较大改动，建议先开一个 Issue 讨论，避免重复劳动。

## 贡献方式

我们欢迎以下任意形式的贡献：

| 类型 | 说明 | 建议先开 Issue |
| --- | --- | --- |
| 新增文稿 | 提交一篇符合规范的新文稿 | 视规模而定 |
| 修订内容 | 修正错别字、事实错误、失效链接 | 否 |
| 完善文档 | 改进 README、规范文档、FAQ | 否 |
| 功能改进 | 增加脚本、工具、自动化流程 | 是 |
| 反馈问题 | 报告错误或提出建议 | 是 |

## 提交文稿

1. 在 `manuscripts/` 下按分类新建 Markdown 文件，命名遵循小写字母与连字符规则。
2. 文稿开头包含元信息区块，示例：

   ```markdown
   ---
   title: 文稿标题
   author: 作者名
   date: 2026-12-15
   category: 技术笔记
   ---

   # 文稿标题

   正文内容……
   ```

3. 确认文稿无版权争议；引用他人内容须注明出处。
4. 更新 `manuscripts/README.md` 中的文稿索引，加入新条目。

## 提交流程

```bash
# 1. Fork 仓库后，克隆你的 Fork
git clone https://github.com/<你的用户名>/wengao.git
cd wengao

# 2. 创建功能分支
git checkout -b feat/add-my-article

# 3. 修改内容并提交
git add .
git commit -m "docs: 新增《文稿标题》"

# 4. 推送到你的 Fork
git push origin feat/add-my-article
```

随后在 GitHub 上发起 Pull Request，目标分支为 `main`。

## Commit 规范

推荐采用约定式提交（Conventional Commits）风格：

- `docs:` — 文档或文稿内容的变更
- `fix:` — 修正错误
- `feat:` — 新增功能或结构
- `chore:` — 杂项维护（配置、依赖等）

示例：`docs: 修正使用指南中的错别字`

## Pull Request 规范

- 标题简明扼要，说明改动内容。
- 描述中说明「改了什么」与「为什么改」，并关联相关 Issue（如 `Closes #12`）。
- 一次 PR 尽量聚焦单一主题，便于审阅。
- 确保提交前已本地检查格式与链接有效性。

## 审阅与合并

- 维护者会在收到 PR 后进行审阅，可能提出修改意见，请及时响应。
- 合并方式通常采用 Squash Merge，以保持主分支历史清晰。
- 你的贡献将被记录在 [CHANGELOG.md](CHANGELOG.md) 与项目致谢中。

再次感谢你的参与！

# 多源文本翻译项目说明

## 1. 项目简介
本仓库用于管理多种形式的文本翻译工作，涵盖纸质书籍、电子书、学术论文以及长篇报告等材料。核心目标是将原文拆分、整理并生成高质量的中文产出，包括逐章译文、直译/意译双版本 PDF、术语表与研究笔记，为后续的知识传播与专题研究提供坚实基础。

## 2. 目录结构
```
project-root/
├─ 01_The Shallows How the Internet Is Changing the Way We Think, Read and Remember/
├─ 02_The Sharing Economy Rhetoric and Reality/
├─ 03_Digital Labour and Karl Marx/
├─ docs/
└─ README.md
```
- 每个项目目录下至少包含 `segmented/`（原文拆分稿）、`output/`（译稿与衍生成果）、`processing_spec.md`（项目说明）。
- `output/` 目录内按照成果类型再细分为 `bilingual/`、`summaries/`、`notes/`、`assets/` 等子目录。
- `docs/processing_spec.md` 为通用处理规范；各项目可在自身目录内补充定制规范。

## 3. 工作流程概览
1. **原文采集**：收集书籍或 PDF，完成 OCR、格式清洗和完整性校验。
2. **结构拆分**：按章节或逻辑段落拆分为 Markdown，保留 frontmatter 与页码、脚注信息。
3. **翻译执行**：
   - 书籍：按章节推进，输出中英对照稿与注释。
   - PDF/论文：优先生成直译（逐句对应）和意译（提升可读性）两个版本。
4. **术语与注释**：维护统一术语表，补充背景资料、延伸阅读、数据来源。
5. **质检流程**：包含自检、互审、终审三个阶段，检查信息完整性、术语一致性、格式标准。
6. **交付与归档**：生成最终稿（Markdown/PDF），更新版本号与变更记录，归档至知识库。

## 4. 输出形式
- **书籍类材料**：
  - `segmented/<chapter>.md`：原文拆分。
  - `output/bilingual/<chapter>.md`：段落对齐的中英对照稿。
  - `output/summaries/`：章节导读、主题摘要、思维导图。
- **PDF 或独立论文**：
  - `output/pdf/<slug>-zh-literal.{md,pdf}`：直译稿，严格对应原文结构。
  - `output/pdf/<slug>-zh-paraphrase.{md,pdf}`：意译稿，优化语序与表述。
  - `output/reports/translation-comparison.md`：记录直译/意译差异、难点与处理策略。
- **跨项目公共资源**：术语表、参考文献、决策日志等可以放置在 `docs/` 或 `shared/`。

## 5. 工具与自动化建议
- 文字处理：VS Code、Markdown All in One、统一 lint/拼写检查脚本。
- PDF/OCR：`ocrmypdf`、`pypdf` 或同类工具，必要时借助自定义脚本清理分页符与页眉。
- 术语管理：Google Sheets/CSV，定期导出到 `docs/terms/`，保证可追溯。
- 版本控制：采用特性分支，提交信息格式推荐 `[项目代号] 模块: 摘要`，如 `[DLKM] intro: add bilingual draft`。

## 6. 协作方式
- 建议使用任务看板（Notion / Trello / GitHub Projects）同步阶段、负责人与截止时间。
- 例会节奏：每周一次项目例会 + 根据需求安排翻译同步会，纪要记录在 `logs/daily.md`。
- 变更与决策：重要译法、删节或术语调整需记录于 `logs/decisions.md` 并在术语表中同步。

## 7. 仓库命名与远程设置
- 当需要在 GitHub 上重命名仓库时，先在网页端或 API 上完成名称调整。
- 本地仓库随后执行 `git remote set-url origin https://github.com/<user>/<new-repo-name>.git` 更新远程地址。
- 若启用多远程（如备份私仓），请同步更新其他 remote 的 URL。

## 8. 后续计划
- 为每个项目补齐 `processing_spec.md`，逐步完善术语表与自动化脚本。
- 引入质量检查脚本（如 frontmatter 校验、段落对齐检查）提升交付效率。
- 根据任务需求拓展更多语言方向或发布渠道，并在 README 中持续更新流程与工具说明。

> 如对流程或目录有任何调整，请在提交前更新本说明并记录变更原因。

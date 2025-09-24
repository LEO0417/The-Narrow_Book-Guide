# 多源文本翻译项目说明

## 1. 项目简介
本仓库用于管理多种形式的文本翻译与出版工作，涵盖纸质书籍、电子书、学术论文以及长篇报告等材料。核心目标是将原文拆分、整理并生成高质量的中文产出，包括逐章译文、直译/意译双版本 PDF、术语表与研究笔记，为后续的知识传播与专题研究提供坚实基础。

## 2. 目录结构
```
project-root/
├─ 01_The Shallows How the Internet Is Changing the Way We Think, Read and Remember/
├─ 02_The Sharing Economy Rhetoric and Reality/
├─ 03_Digital Labour and Karl Marx/
├─ docs/
│  ├─ processing_spec.md           # 通用工作规范（v1.2）
│  ├─ processing_spec_tests.md     # 规范校验用例（“单元测试”）
│  └─ ...                          # 术语表、模板等公共资源
└─ README.md
```
- 每个项目目录下至少包含 `segmented/`（原文拆分稿）、`output/`（译稿与衍生成果）、`processing_spec.md`（项目说明）。
- `output/` 目录内按照成果类型细分：
  - `literal/`：直译 Markdown + PDF；
  - `paraphrase/`：意译 Markdown + PDF；
  - `bilingual/`、`summaries/`、`assets/` 等按需启用。
- `docs/processing_spec.md` 为通用规范，`docs/processing_spec_tests.md` 提供可复检的质量检查项；各项目的专项规范补充细节或特例。

## 3. 工作流程概览
1. **原文采集**：收集书籍或 PDF，完成 OCR、格式清洗和完整性校验。
2. **结构拆分**：按章节或逻辑段落拆分为 Markdown，保留 frontmatter 与页码、脚注信息。
3. **翻译执行**：
   - 书籍：按章节推进，输出中英对照稿与注释。
   - PDF/论文：优先生成直译（逐句对应）和意译（提升可读性）两个版本，并在 `output/literal/`、`output/paraphrase/` 中维护。
4. **术语与注释**：维护统一术语表，补充背景资料、延伸阅读、数据来源。
5. **质检流程**：参考 `docs/processing_spec_tests.md` 进行结构、frontmatter、内容对齐、PDF 排版等检查；记录结果。
6. **交付与归档**：生成最终稿（Markdown/PDF），更新版本号与变更记录，归档至知识库。

## 4. 输出形式
- **书籍类材料**：
  - `segmented/<chapter>.md`：原文拆分。
  - `output/bilingual/<chapter>.md`：段落对齐的中英对照稿（导读、直译、意译、关键概念、衍生讨论）。
- **PDF 或独立论文**：
  - `output/literal/<slug>.{md,pdf}`：直译稿，严格对应原文结构。
  - `output/paraphrase/<slug>.{md,pdf}`：意译稿，优化语序与表述。
  - `docs/processing_spec_tests.md` 中列出 PDF 生成的标准化检查项。
- **跨项目公共资源**：术语表、参考文献、决策日志、测试脚本等在 `docs/` 或 `shared/` 目录下统一维护。

## 5. 工具与自动化建议
- 文字处理：VS Code、Markdown All in One、统一 lint/拼写检查脚本。
- PDF/OCR：`ocrmypdf`、`pypdf` 等；PDF 排版推荐 `pandoc + xelatex`（示例命令见通用规范）。
- 术语管理：Google Sheets/CSV，定期导出到 `docs/glossary`，保证可追溯。
- 版本控制：采用特性分支，提交信息格式推荐 `[项目代号] 模块: 摘要`，如 `[DLKM] intro: add paraphrase pdf`。

## 6. 协作方式
- 建议使用任务看板（Notion / Trello / GitHub Projects）同步阶段、负责人与截止时间。
- 例会节奏：每周一次项目例会 + 根据需求安排翻译同步会，纪要记录在 `logs/`。
- 变更与决策：重要译法、删节或术语调整需记录于 `logs/decisions.md` 并在术语表中同步。

## 7. 规范与测试
- 通用流程、最新实践与注意事项详见 `docs/processing_spec.md`。
- 质量检查项（结构、frontmatter、内容对齐、PDF 排版、工具版本等）详见 `docs/processing_spec_tests.md`。
- 项目级规范需在对应目录的 `processing_spec.md` 中记录，并引用/补充上述测试项。

## 8. 仓库命名与远程设置
- 需要在 GitHub 重命名仓库时，先在网页端或 API 上完成名称调整。
- 本地随后执行 `git remote set-url origin https://github.com/<user>/<new-repo-name>.git` 更新远程地址。
- 若启用多远程（如备份仓库），请同步更新其他 remote 的 URL。

## 9. 后续计划
- 为每个项目补齐 `processing_spec.md`，逐步完善术语表与自动化脚本。
- 引入 frontmatter/段落对齐检查脚本，结合 `processing_spec_tests.md` 做批量验证。
- 根据任务需求拓展更多语言方向或发布渠道，并在 README 中持续更新流程与工具说明。

> 如对流程或目录有任何调整，请在提交前更新本说明并记录变更原因。

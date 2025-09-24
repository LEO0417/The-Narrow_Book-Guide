# 多源文本翻译处理规范 v1.2

> 本规范为全仓库通用操作指南；项目级补充规范请存放于各材料目录下的 `processing_spec.md`。

## 近期更新（v1.2）
- 新增 **PDF 项目工作流**：以《Digital Labour and Karl Marx》为例，沉淀直译/意译双轨产出与 PDF 排版流程。
- 引入 **规范校验用例**：请参考 `docs/processing_spec_tests.md`，将关键路径转化为可复检的检查项。
- 强化 **项目回溯**：记录 TXT 书籍（如《浅薄》）与 PDF 项目的差异，便于跨项目迁移流程。

## 使用场景
- 适用于书籍、论文、长篇文章、访谈稿、PDF 汇编等多种载体的系统化拆解与翻译。
- 支持单次项目（单本书/单份报告）与持续项目（多份材料）并行执行，强调流程复用、成果沉淀。
- 可根据任务复杂度调整深度：快速评估可精简步骤，长期项目建议执行完整流程。

## 核心目标
- 构建统一的拆解、翻译、审校、排版工作流，保证跨项目一致性与可追溯性。
- 输出结构化成果：原文拆分稿、直译/意译译稿、PDF、术语表、注释与版本记录。
- 支撑协作：提供命名、分工、质检、变更管理等约定，配合 test checklist 进行质量把控。

## 项目准备
- **范围界定**：整理待处理材料清单，确认优先级、交付形式、截止时间。
- **敏感性评估**：记录版权、隐私、机密级别；需额外授权时同步标注。
- **格式清单**：收集所有原始文件（TXT、PDF、音频转写等），记录版本与来源。
- **工具约定**：统一编辑器、翻译辅助工具、术语管理方案、版本控制策略。

## 目录结构建议
```
project-root/
├─ docs/
│  ├─ processing_spec.md              # 通用规范（本文件）
│  ├─ processing_spec_tests.md        # 规范校验用例
│  ├─ glossary.md                     # 术语表（可选）
│  └─ templates/                      # 可复用模板（可选）
├─ <material-folder>/
│  ├─ <original-files>/               # 原文及素材
│  ├─ segmented/                      # 原文拆分 Markdown
│  ├─ output/
│  │  ├─ literal/                     # 直译稿 & PDF
│  │  ├─ paraphrase/                  # 意译稿 & PDF
│  │  ├─ bilingual/                   # 中英对照稿（书籍项目）
│  │  ├─ summaries/                   # 导读/摘要/可视化
│  │  └─ assets/                      # 图片、表格、脚注补充资料
│  └─ processing_spec.md              # 项目专项规范
└─ shared/                            # 脚本、公共配置、日志
```
- `<material-folder>` 建议使用主文件名或 `YYYYMMDD-主题`。
- 每个项目必须包含 `segmented/` 与 `output/`；其他目录按需增设。

## 元数据与命名
- frontmatter 推荐字段：`number`、`title`、`slug`、`kind`、`source`、`status`、`contributors`、`notes`。
- `number` 使用两位或三位数字串联保持可排序性：例如 `01-Intro`、`02-1`。
- slug 统一使用小写连字符，便于脚本处理。
- 译稿 frontmatter 中增加 `lang`（如 `zh-Hans`）与 `translation`（如 `literal`/`paraphrase`）。

## 基础工作流
1. **原文采集与清洗**
   - 校验文件完整性（页码、编码、字符损坏）。
   - PDF/扫描件需先 OCR，再人工校正跨页脚注、图表、公式。
   - 去除封面、版权页、广告等非正文内容。
2. **结构拆解**
   - 按章节/小节/段落拆分为 Markdown，保留 frontmatter。
   - 对无明显结构的资料，先划定逻辑段落（时间轴、主题转折等）。
   - 记录拆分策略：跨页表、脚注位置、异常排版。
3. **翻译执行**
   - 直译：逐段对齐原文，确保信息完整；保留数据、脚注、引用。
   - 意译：在覆盖原信息的前提下优化语序、表达，标注不可直译的文化语境。
   - 对于书籍项目，可在 `output/bilingual/` 维护导读、直译、意译、关键概念等区块。
4. **信息核对与术语**
   - 更新术语表（docs/glossary 或项目内 CSV），记录英文原词、缩写、使用上下文。
   - 明确资料来源与数据校验记录。
5. **审校与质检**
   - 自检：段落对应、术语一致性、格式。
   - 互审：根据 `processing_spec_tests.md` 执行关键检查。
   - 终审：确认风格符合项目定位、版权/隐私要求。
6. **排版与交付**
   - 生成 PDF：推荐 `pandoc + xelatex`，示例命令见下文。
   - 更新版本号（`v主.次.patch`）与变更说明。
   - 归档所有成果与测试记录至版本控制系统。

## PDF 项目工作流（《Digital Labour and Karl Marx》示例）
1. **拆分**：`segmented/01-introduction.md` 收录原始章节。
2. **直译**：在 `output/literal/` 建立 `01-1-*.md` 子文件及合订稿 `01-introduction-literal.md`。
3. **意译**：在 `output/paraphrase/` 创建与直译结构一致的 Markdown。
4. **排版命令**：
   ```bash
   pandoc path/to/markdown \
     -o path/to/output.pdf \
     --pdf-engine=xelatex \
     -V mainfont='Songti SC' \
     -V geometry:margin=2.5cm \
     -V fontsize=12pt \
     -V linestretch=1.3 \
     -N --toc
   ```
5. **校验**：运行 `processing_spec_tests.md` 中的 PDF 检查项，确认目录、字体、编号正确。

## TXT 书籍工作流回顾（《The Shallows》示例）
- 原文为整本 TXT，先拆分为 `segmented/NN-<slug>.md`。
- `output/bilingual/` 结构包含导读、直译、意译、关键概念、衍生讨论，所有段落与原文对齐。
- 维护 `glossary.md`、`logs/decisions.md` 记录术语与重要译法。
- 工作流可直接复用到其他书籍；若改为 PDF，则按上节新增直译/意译双 PDF 步骤。

## 翻译与编辑标准
- 直译与意译均需覆盖原文信息、引用与段落结构；意译仅在表达层面优化。
- 注脚统一使用 Markdown footnote，必要时附原文页码。
- 数据转换需注明原值与换算依据。
- 版本记录采用 `CHANGELOG` 或项目内 `logs/` 维护。

## 自动化与脚本建议
- frontmatter 校验脚本：检查必填字段与编号；可结合 `markdownlint`。
- 段落对齐脚本：对比原文拆分与译文段落数量。
- PDF 生成脚本：封装 `pandoc` 命令，避免重复配置。
- 测试执行脚本：按 `processing_spec_tests.md` 自动输出 PASS/FAIL 报告。

## 对接项目专项规范
- 项目规范沿用通用流程，并补充特定约定（命名、额外输出、排版要求等）。
- 若流程需调整（如省略双语稿），必须记录影响评估与补救措施。

## 质量保障
- 参考 `docs/processing_spec_tests.md` 的测试用例执行关键检查。
- 质检报告至少包含：信息覆盖率、术语一致性、格式/排版检查结果、待修复项。

## 版本记录
- v1.2：加入 PDF 项目实例、直译/意译排版流程、测试规范链接。
- v1.1：目录结构以材料为单位，明确项目专项规范位置。
- v1.0：建立准备、拆解、翻译、质检、归档等通用流程。

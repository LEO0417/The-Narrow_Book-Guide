# 《浅薄》内容处理规范 v0.5

## 目标
- 逐章拆分英文原文，输出独立的 Markdown 文件，并确保章节顺序与目录一致。
- 针对每个章节、旁支（Digression）及附录（Notes、Further Reading、Acknowledgments）制作英中对照文档，包含导读、双版本中文翻译、关键概念与衍生讨论。
- 持续维护本规范，记录约定、术语与未决事项，供后续同步调整使用。

## 数据源
- 原始文件：`01_The Shallows How the Internet Is Changing the Way We Think, Read and Remember.txt`
- 文本结构：含正式章节、若干 Digression（旁支/番外）、Notes、Further Reading、Acknowledgments 以及末尾重复目录（可忽略）。

## 分章与编号约定
- 以目录出现的顺序为基准，按两位数字编号（`01`、`02`……），保持与原始章节/旁支对应。
- 建议顺序及命名：
  | 序号 | 原文标题 | 说明 |
  | --- | --- | --- |
  | 01 | Prologue — The Watchdog And The Thief | 序言 |
  | 02 | Hal And Me | Chapter One |
  | 03 | The Vital Paths | Chapter Two |
  | 04 | A Digression On What The Brain Thinks About When It Thinks About Itself | Digression（附 Chapter Two） |
  | 05 | Tools Of The Mind | Chapter Three |
  | 06 | The Deepening Page | Chapter Four |
  | 07 | A Digression On Lee de Forest And His Amazing Audion | Digression（附 Chapter Four） |
  | 08 | A Medium Of The Most General Nature | Chapter Five |
  | 09 | The Very Image Of A Book | Chapter Six |
  | 10 | The Juggler's Brain | Chapter Seven |
  | 11 | A Digression On The Buoyancy Of IQ Scores | Digression（附 Chapter Seven） |
  | 12 | The Church Of Google | Chapter Eight |
  | 13 | Search, Memory | Chapter Nine |
  | 14 | A Digression On The Writing Of This Book | Digression（附 Chapter Nine） |
  | 15 | A Thing Like Me | Chapter Ten |
  | 16 | Epilogue — Human Elements | 结语 |
  | 17 | Notes | 注释汇总 |
  | 18 | Further Reading | 延伸阅读 |
  | 19 | Acknowledgments | 致谢 |
- 编号变动请在此表同步更新。

## 目录结构（项目内）
```
01_The Shallows How the Internet Is Changing the Way We Think, Read and Remember/
├─ 01_The Shallows How the Internet Is Changing the Way We Think, Read and Remember.txt
├─ segmented/
│  ├─ 01-prologue-the-watchdog-and-the-thief.md
│  ├─ 02-hal-and-me.md
│  └─ ...
├─ output/
│  └─ bilingual/
│     ├─ 01-prologue-the-watchdog-and-the-thief.md
│     ├─ 02-hal-and-me.md
│     └─ ...
└─ processing_spec.md
```
- `segmented/NN-<slug>.md`：仅包含英文原文，保留段落结构。
- `output/bilingual/NN-<slug>.md`：双语版及增量内容；如需导读/摘要，可在 `output/` 下新增 `summaries/` 等子目录。
- `<slug>` 使用小写字母与连字符，依据章节英文标题生成。

### 文件命名与 Frontmatter 约定
- 编号使用两位字符串：在双语文档中 `number: "01"`（字符串）以便排序稳定；原文文件可为数值或字符串。
- 统一字段建议：
  - 原文文件：`number`、`title`、`slug`（可选）、`kind`、`source`。
  - 双语文件：`number`、`title`、`slug`、`kind`、`source`、`status`（默认 `draft`）。
  - `kind` 取值：`prologue`/`chapter`/`digression`/`epilogue`/`appendix`。

## Markdown 模板建议
### 原文文件（示例）
```markdown
---
number: 01
title: "Prologue — The Watchdog And The Thief"
kind: "prologue"
source: "The Shallows"
---

# Prologue — The Watchdog And The Thief

<English paragraphs, preserving original line breaks where sensible>
```
- Frontmatter 方便后续自动化处理，可按需扩展（例如添加 `word_count`、`notes` 字段）。
- 保留原段落，去除多余空行；引文使用 Markdown 引用块。

### 双语文件（示例）
```markdown
---
number: "01"
title: "Prologue — The Watchdog And The Thief"
slug: "prologue-the-watchdog-and-the-thief"
kind: "prologue"
source: "The Shallows"
status: "draft"
---

# Prologue — The Watchdog And The Thief

## 导读
> （待补充：概述本章核心观点、阅读路径或背景提示。）

## English Original
<段落逐段拷贝原文>

## 中文翻译·直译
<逐段直译，严守原句结构与信息点。>

## 中文翻译·意译
<在保持核心信息前提下适度润色，可优化语序、逻辑衔接与文化表达。>

## 关键概念
- `Term` — 简短释义 / 中文说明（必要时附英文原词）。

## 衍生讨论
- 讨论话题 1：<要点或延伸问题>
- 讨论话题 2：<……>
```
- 两个中文版本需与英文段落一一对应，可使用段落编号或引用确保对齐。
- Digression 与附录页面同样遵循上述模板。

## 翻译与编辑规范
- **意译两步**：先“完整覆盖”——逐段复制直译内容确保信息不丢失；再“逐段润色”——按自然中文表达改写每段，保持与英文段落一一对应。
- **双版本输出**：先完成直译版以确保信息完整，再在意译版中适度润色；若有删补请用注释说明理由。
- **逐段对齐**：直译与意译均需与英文原文逐段对应；不得合并或省略段落（除非明确标注并说明理由）。
- **术语对照**：首次出现的专有名词，在中文释义后括号保留英文，如“神经可塑性（neuroplasticity）”。
- **引文/诗歌**：使用 Markdown 引用块，必要时保留原标点与换行。
- **脚注**：使用 Markdown footnote 语法 `[^1]`，在文末集中列出，可在双语段落中复用同一编号。
- **复核流程**：翻译完成后建议校对英中文对照、术语一致性及格式（标题层级、列表、引用等）。
- **意译覆盖**：意译版需完整复述原段落信息，篇幅可压缩但不得遗漏核心事实、论据与例证，必要时可合并数段，但应维持与直译段落一一对照。
- **意译流程**：先为每个英文段落列出要点，再撰写最终意译；完成后自检意译字数不少于直译的 60%，并确认所有引用、案例与论断已被涵盖。

### 注脚与《Notes》对齐
- 保留原书注脚的相对编号（如 `[^1]`、`[^2]`），并在文末注明对应到《Notes》中的条目位置，格式示例：
  - `[^1]: 对应原书注释，见《Notes》中 Prologue 条目第 1 条。`
  - `[^1]: 对应原书注释，见《Notes》中 One 条目第 1 条。`
  - `[^1]: 对应原书注释，见《Notes》中 Two 条目第 1 条。`
- 章节与《Notes》标题映射：
  - Prologue → Prologue；Chapter One（Hal And Me）→ One；Chapter Two（The Vital Paths）→ Two；以此类推。
  - Digression 与附录页面同样在注脚说明中标注其所附属的章节或自身标题。

## 工作流建议
1. 依据章节表提取英文原文至 `segmented/`（已完成）。
2. 为每章建立双语模板（`output/bilingual/`），填入导读与 English Original。
3. 翻译阶段：
   - 直译：逐段直译并落注脚。
   - 意译：先“完整覆盖”（复制直译确保全量），再逐段润色为自然中文表达。
4. 增量编辑：补充关键概念、衍生讨论、必要的译者注。
5. 质量检查：
   - 段落一一对齐；意译长度自检≥直译 60%；术语与专有名词一致。
   - 注脚映射到《Notes》对应条目，格式统一。
6. 记录版本变更与术语统一在本规范文件。

## 已确认事项
- “导读”作为每章开头的摘要/阅读提示，不使用“倒读”表述。
- Digression（旁支章节）与主章节、附录一并翻译并生成双语文档。
- Notes、Further Reading、Acknowledgments 需与其他章节同等处理。
- 中文翻译需提供直译与意译两个版本。

## 当前进度（备忘）
- 已拆分原文并生成 `segmented/01–19`。
- 已生成并填充 01–03 章的双语模板与内容（导读、直译、意译、概念/讨论、注脚对齐）。

## 待确认事项
- 暂无；如后续有新增要求请在此处记录。

## 版本记录
- v0.5：迁移至以材料文件夹为核心的目录结构，更新路径说明。
- v0.4：补充 frontmatter 统一字段、逐段对齐与注脚映射规范，完善工作流与质检清单，并记录当前进度。
- v0.3：补充意译覆盖与流程要求，设定意译长度与信息保留自检标准。
- v0.2：更新导读术语，明确 Digression 与附录翻译要求，新增双版本翻译规范。
- v0.1：建立初版规范草案。

# 《数字劳动与卡尔·马克思》处理规范 v0.2

## 目标
- 以章节为单位拆分原文 Markdown，并保留完备的 frontmatter 以支持自动化处理。
- 为直译、意译两种中文输出建立独立目录与模板，保证信息覆盖、术语一致与版式可追溯。
- 记录从拆分、翻译到 PDF 排版的全过程经验，便于后续材料复用。
- 建立可复检的校验清单（参见 `processing_spec_tests.md`），确保交付品质稳定。

## 数据源
- 原始文件：`DIGITAL LABOUR AND KARL MARX.pdf`
- 来源说明：Christian Fuchs 著《Digital Labour and Karl Marx》电子版（存放于本项目文件夹）。
- OCR 状态：原始 PDF 可直接提取文字，无需额外 OCR。

## 内容范围
- 当前 PDF 覆盖内容：封面、版权信息、目录、致谢、第一章《Introduction》（含 1.1、1.2）。
- 未收录章节：目录所列 Part I、Part II 及后续章节；待获取完整版后按本规范扩展。

## 拆分约定
- 章节编号使用两位数字：`01` 对应《Introduction》；后续章节沿用 `02`、`03`。
- 原文 Markdown：统一命名 `segmented/NN-<slug>.md`，frontmatter 包含 `number`、`title`、`slug`、`kind`、`source`。
- 直译 / 意译 Markdown：统一放置于 `output/literal`、`output/paraphrase`，frontmatter 新增 `status`、`lang`、`translation` 字段描述翻译形态。
- 字幕、脚注、引用仍使用 Markdown 原生语法；若出现脚注，统一转成 `[^n]` 格式。

## 清洗与格式
- 保留目录以供参考，但不单列输出。
- 处理跨行断字与连字符（如 `digi- tal` → `digital`），合并不必要换行。
- 将特殊排版符号转换为 ASCII：`—`→`--`，`–`→`-`，`ﬁ`/`ﬂ`→`fi`/`fl` 等。
- 删除页眉页脚与多余空格，保留段落之间的空行。

## 输出成果结构
```
03_Digital Labour and Karl Marx/
├─ DIGITAL LABOUR AND KARL MARX.pdf
├─ processing_spec.md
├─ processing_spec_tests.md
├─ segmented/
│  └─ 01-introduction.md
└─ output/
   ├─ literal/
   │  ├─ 01-1-1-the-need-for-studying-digital-labour.md
   │  ├─ 01-1-2-the-disappearance-and-return-of-karl-marx.md
   │  ├─ 01-introduction-literal.md
   │  └─ 01-introduction-literal.pdf
   ├─ paraphrase/
   │  ├─ 01-1-1-the-need-for-studying-digital-labour.md
   │  ├─ 01-1-2-the-disappearance-and-return-of-karl-marx.md
   │  ├─ 01-introduction-paraphrase.md
   │  └─ 01-introduction-paraphrase.pdf
   └─ bilingual/        # 预留；待引入双语对照模板时启用
```

## 流程总结
### 2024-02-03 · 直译 / 意译 PDF 交付路线
1. **拆分与清洗**：基于 `segmented/01-introduction.md` 建立直译、意译子文档，确保段落顺序与原文对齐。
2. **直译产出**（`output/literal/`）：逐段保证信息点完整，保留原始数据、引用与注释。合并章节后生成 `01-introduction-literal.md`。
3. **意译产出**（`output/paraphrase/`）：在确保信息覆盖的前提下进行语言润色，并补充背景、转义解释。形成汇总稿 `01-introduction-paraphrase.md`。
4. **PDF 排版**：使用 `pandoc` + `xelatex`，设定字体 `Songti SC`、行距 1.3、页边距 2.5 cm，并生成自动目录与编号。命令示例：
   ```bash
   pandoc <markdown> -o <pdf>      --pdf-engine=xelatex      -V mainfont='Songti SC'      -V geometry:margin=2.5cm      -V fontsize=12pt      -V linestretch=1.3      -N --toc
   ```
5. **版本留痕**：直译与意译保持分目录存放；所有 Markdown 都在 frontmatter 中标注 `translation: literal|paraphrase`，便于后续脚本过滤。

### 历史参考 · 《浅薄》（TXT）项目
- **数据形态**：原始文本为纯 TXT，章节、旁支、附录依次排布。
- **处理流水**：
  1. 拆分为 `segmented/NN-<slug>.md`，记录 frontmatter。
  2. 在 `output/bilingual/` 生成导读、直译、意译、关键概念与衍生讨论模块，保持逐段对齐。
  3. 维护术语表、变更记录与进度看板，确保多章节协作可追溯。
- **迁移到 PDF 项目时的借鉴**：沿用 frontmatter 结构、对齐策略与双版本译文的写作顺序；新增直译 / 意译分别成册的排版流程。

## 校验用例汇编
- 详见《processing_spec_tests.md》；包含文件结构、frontmatter、翻译对齐、PDF 生成等可重复执行的检查脚本/步骤。

## 当前进度
- [x] 建立项目目录与处理规范。
- [x] 拆分《Introduction》原文。
- [x] 完成 1.1、1.2 直译 Markdown。
- [x] 完成 1.1、1.2 意译 Markdown。
- [x] 生成直译合订 PDF。
- [x] 生成意译合订 PDF。
- [ ] 引入双语模板并回填导读/术语（待后续阶段）。

## 待办与风险
- 仍需确认是否能获取全书 PDF；若仅有第一章，应在成果说明中强调范围限制。
- 后续章节加入时需同步更新直译 / 意译合订稿并重新生成 PDF。
- 一旦引入双语模板，需扩展校验用例覆盖双语排版。

## 版本记录
- v0.2（2024-02-03）：补充直译/意译 PDF 工作流、历史参考与校验用例链接，更新成果结构与进度。
- v0.1：创建初版规范，记录拆分与清洗规则。

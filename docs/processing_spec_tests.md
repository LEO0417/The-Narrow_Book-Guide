# 《数字劳动与卡尔·马克思》规范校验用例 v0.1

> 所有检查默认在项目根目录 `03_Digital Labour and Karl Marx/` 执行。

## 结构完整性
- **T-STRUCT-001**：确认核心目录存在：`segmented/`、`output/literal/`、`output/paraphrase/`、`processing_spec.md`、`processing_spec_tests.md`。
- **T-STRUCT-002**：`output/literal/` 与 `output/paraphrase/` 中必须同时存在 `01-1-*.md` 子文档、`01-introduction-*.md` 合订稿以及对应 `.pdf`。

## Frontmatter 校验
- **T-FRONT-001**：`segmented/01-introduction.md` frontmatter 包含 `number`、`title`、`slug`、`kind`、`source`。
- **T-FRONT-002**：`output/literal/*.md` frontmatter 需额外包含 `status`、`lang`、`translation: literal`；意译文件则标注 `translation: paraphrase`。
- **T-FRONT-003**：直译与意译的 `number` 字段保持与原节编号一致（如 `01-1.1`）。

## 内容对齐
- **T-CONTENT-001**：直译稿需覆盖原文所有段落、数据与引用；可通过对比 `segmented/01-introduction.md` 与 `output/literal/01-1-*.md` 逐段确认。
- **T-CONTENT-002**：意译稿应在保持核心信息的同时提供更顺畅的中文表达，不得删除事实或数据。
- **T-CONTENT-003**：意译合订稿与直译合订稿的节标题、编号需严格一致（`## 1.1 ...` / `## 1.2 ...`）。

## PDF 生成检查
- **T-PDF-001**：运行 `pandoc` 命令重新生成 `01-introduction-literal.pdf` 后，应无字体缺失报错，目录与页码正确。
- **T-PDF-002**：同样重新生成意译 PDF，检查封面信息、目录、编号是否匹配 Markdown。
- **T-PDF-003**：核对 PDF 中中文字体为宋体类（Songti SC），行距约 1.3，页边距 2.5 cm。

## 工具与再现性
- **T-TOOL-001**：`pandoc --version` 与 `xelatex --version` 可用，版本信息需记录在交付说明中。
- **T-TOOL-002**：若在新环境重建，执行 `make pdf`（待后续加入脚本）或直接运行上述 `pandoc` 命令，输出应与仓库中的 PDF 一致。

## 变更同步
- **T-CHANGE-001**：规范变更后，`processing_spec.md` 与本测试文件需同时更新版本号与日期。
- **T-CHANGE-002**：新增章节时需追加对应的直译/意译 Markdown、PDF，并在此文件中新建测试用例编号。

> 建议将上述检查嵌入自动化脚本或定期人工复核，确保跨章节扩展时质量稳定。

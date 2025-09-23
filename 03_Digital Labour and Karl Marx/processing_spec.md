---
title: "Digital Labour and Karl Marx 项目说明"
version: "v1.0.0"
status: "active"
last_updated: "2025-09-23"
contributors:
  - name: "待定"
    role: "项目负责人"
  - name: "待定"
    role: "翻译与审校"
source_material:
  title: "Digital Labour and Karl Marx"
  author: "Christian Fuchs"
  original_publication_year: 2014
  repository_folder: "03_Digital Labour and Karl Marx"
---

# 1. 项目概览
- **项目目标**：围绕 Christian Fuchs《Digital Labour and Karl Marx》，构建完整的中文知识输出，包括译文、导读、术语表与研究笔记，服务于“数字劳动”主题的学习与传播。
- **核心关注**：数字劳动的概念演进、马克思主义劳动价值论的当代应用、全球 ICT 产业链劳动形态（矿工、硬件装配、社交媒体平台用户等）。
- **团队构成**：推荐至少配置项目负责人、首席译者、审校、研究支持与排版发布五个角色；具体分工须在任务看板上确认。
- **当前进度**：`segmented/` 已完成首章原文抽取；译稿与术语表待建立。

# 2. 源材料与版权
- 原文来源：Routledge 2014 年出版的英文版《Digital Labour and Karl Marx》，仓库内文件 `数字劳动英文论文1：9781315880075_previewpdf.pdf`。
- 使用范围：仅限内部研究与学习，禁止未经授权的公开传播；如需发表译文，须补充版权核查与授权记录。
- 参考资料：鼓励补充 Fuchs 其他著作、数字劳动研究论文与相关政策文件，统一归档至 `03_Digital Labour and Karl Marx/output/assets/refs/`（目录待创建）。

# 3. 交付物清单
| 交付物 | 说明 | 目标交付时间 | 负责人 |
| --- | --- | --- | --- |
| `output/bilingual/01-introduction.md` | 第一章中英对照稿，保留段落编号与脚注 | T+10 工作日 | 待定 |
| `output/summaries/overview.md` | 全书导读，1000-1500 字，突出数字劳动关键框架 | T+15 工作日 | 待定 |
| `output/assets/figures/` | 与书中图表对应的可编辑文件（CSV/Markdown） | 视章节进度而定 | 待定 |
| `docs/terms/digital-labour-glossary.md` | 术语表，记录中英文、释义、来源页码 | T+12 工作日 | 待定 |
| `logs/decisions.md` | 重大翻译决策与审批记录 | 持续更新 | 项目负责人 |

> 注：“T”为正式启动日。实际排期需由 PM 在看板中确认，并在每次会议后更新。

# 4. 仓库结构约定
```
03_Digital Labour and Karl Marx/
├─ segmented/                         # 原文拆分稿（保持与源段落对齐）
│  └─ 01-digital-labour-and-karl-marx.md
├─ output/
│  ├─ bilingual/                      # 中英双语稿，命名按章节编号
│  ├─ summaries/                      # 导读、摘要、思维导图
│  ├─ notes/                          # 研究笔记、引用标注
│  └─ assets/
│     ├─ figures/                     # 重新绘制或提取的图表
│     └─ refs/                        # 参考资料扫描件、补充阅读
├─ processing_spec.md                 # 项目说明（本文档）
└─ logs/
   ├─ daily.md                        # 日常进度记录（可选）
   └─ decisions.md                    # 变更与决策记录
```
- 所有新增 Markdown 文件需包含 frontmatter，字段至少包括 `number`/`title`/`status`/`contributors`。
- 与其他项目共享的模板、脚本放置在仓库 `shared/` 或 `docs/templates/`，避免重复维护。

# 5. 工作流说明
## 5.1 前期准备
1. 校验 `segmented/01-digital-labour-and-karl-marx.md` 的段落完整性，记录分页、脚注、图表位置。
2. 制定术语初稿：识别“数字劳动”“剥削”“价值链”等关键概念，查询既有翻译惯例，写入术语表草稿。
3. 搭建任务看板（Notion/Trello/GitHub Projects 皆可），引入以下字段：`章节`、`任务类型`、`负责人`、`截止日期`、`进度`、`风险`。

## 5.2 翻译与内容生产
- **直译层**：逐段翻译，严格对齐原文，使用 Markdown 表格或并排段落实现对照输出；标注页码及引用来源。
- **意译层**：在直译完成后处理，强调中文可读性，可适度拆分长句，但需在注释中保持与原文段落的映射关系。
- **注释层**：解释专业术语、历史背景、数据来源；建议采用 Markdown footnote 并同时更新 `notes/`。
- **研究笔记**：将延伸阅读、交叉引用、案例比较等内容整理为 `output/notes/` 下的专题文档。

## 5.3 质检流程
1. **自检**：译者完成自查表，确认术语一致性、段落对齐、格式规范。
2. **互审**：第二名成员进行对照审校，使用“建议/问题/待确认”三列记录；审校意见需在 48 小时内闭环。
3. **终审**：项目负责人重点审核论述逻辑、术语统一、版权声明与风格一致性。
4. **发布回合**：终审通过后生成 `v主.次.patch` 版本号，并在 `logs/decisions.md` 内记录摘要和影响范围。

# 6. 术语与风格基线
- 术语首次出现时采用“中文（英文原词）”格式，后续如无歧义可仅保留中文。
- 引用马克思、恩格斯原著概念时，优先采用《马克思恩格斯全集》中官方译法，并在术语表中附页码。
- 文风保持学术与政策解读兼顾：句式精炼、逻辑清晰，必要时使用要点列表辅助阅读。
- 数据单位与货币换算需同时给出原始值与换算依据；涉及年份的历史资料推荐在脚注注明来源。

# 7. 工具配置建议
- 文本处理：VS Code + Markdown All in One；批量校验 frontmatter 可使用自定义 Node/Python 脚本。
- 术语管理：Google Sheets 或 csv 格式，提供拼写校验与变更追踪；每次版本更新时导出静态副本置于 `docs/terms/`。
- OCR/清洗：若后续引入扫描版章节，可使用 `ocrmypdf` + `pypdf` 脚本；输出前需人工校对特殊符号。
- 版本控制：采用 Git 分支模式，特性分支命名 `feature/<chapter>-<task>`；合并前通过 `lint`/`spell-check` 自检脚本。

# 8. 风险与缓解
- **版权风险**：译稿对外发布前需完成授权核查；未获授权期间限制访问权限。
- **术语不一致**：建立每周例会清单，对重点术语达成共识并同步更新术语表。
- **进度拖延**：PM 在周会中更新燃尽图，若某章节延期超过 2 个工作日，立即调整资源或缩减当周目标。
- **资料缺失**：收集不到原书图表时，记录缺口并在 `issues/` 中创建条目，标注所需页码。

# 9. 提交与发布规范
- 每次提交前运行 `scripts/check_frontmatter.py`（待实现）校验必填字段；脚本缺失时需人工确认。
- Git 提交信息格式推荐：`[DLKM] <章节/模块>: <概要>`，例如 `[DLKM] intro: add bilingual draft`
- 合并请求描述需包含：修改摘要、影响范围、检查清单结果、未解决事项。
- 发布版本在 `output/` 目录生成 `release-notes-vX.Y.Z.md`，概述本轮完成的章节与剩余风险。

# 10. 协作与沟通
- 例会频率建议：每周一次项目例会（回顾进度 + 下周计划），翻译小组根据需求加开同步会。
- 会议纪要、决策与行动项统一在 `logs/daily.md` 维护，并在 24 小时内补齐。
- 外部协作（学术顾问、行业专家）需提前准备读稿提纲与具体问题，反馈纳入 `notes/`。

# 11. 版本记录
- **v1.0.0 (2025-09-23)**：建立项目专用说明文档，明确交付物、流程、目录与风险控制。

> 如需调整本说明，请提交 PR 并在 `版本记录` 中追加条目，确保团队对变更有完整追踪。

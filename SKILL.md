---
name: ppt-deep-search
description: >-
  面向明确请求“PPT深度研究”的任务。先确认论文、网页等原始来源，再整理可追溯的材料并使用 html-report-gen 交付 HTML 分析报告。
---

# PPT Deep Search

负责来源选择、确认和材料准备，再委派独立子 agent 制作报告。

## HITL 交互

- 默认用中文与用户交互。
- 用来源确认模板请用户批准原始来源，等待确认后再开始资料抓取、解析和报告制作。

## Workspace Skill 索引

- 网页抓取与论文解析分别由子 agent 使用 `web-article-capture` 和 `grobid-docling-pdf`（仓库路径 `skills/grobid_pdf_skill/SKILL.md`）。优先使用工作区现有文件。缺少对应解析技能时，可将其 clone 到当前工作根目录内。
  - https://github.com/MozhiJiawei/web-article-capture
  - https://github.com/MozhiJiawei/grobid_pdf_skill
- 分析报告由独立角色 `source_understanding_report_writer` 使用工作区的 `html-report-gen` 制作和实测。

## 工作流程

加载 [来源准备与报告交接](references/source-understanding.md)，按模板确认来源并回收网页或论文解析结果。材料就绪后，按同一参考中的报告模板启动无继承上下文的 `source_understanding_report_writer`。收回并核对报告入口、AST、相对路径资源和实测结果，连同来源记录交付。演示文稿制作由后续流程负责。

## 工作区

- 使用本次已确定的 `<work-root>`。普通任务的来源目录是 `<work-root>/ppt-deep-search/sources/`，报告目录是 `<work-root>/html-report-gen/`。
- 父级提供 `<absolute-task-workspace>` 时，在该任务目录下使用同样的 `ppt-deep-search/sources/` 和 `html-report-gen/` 相对路径。传给下级的 `<work-root>` 沿用父级分配的路径。

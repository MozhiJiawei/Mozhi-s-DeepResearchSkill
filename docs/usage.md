# 使用方式

`ppt-deep-search` 先与用户确认原始来源，再按来源类型准备材料，最后用 `html-report-gen` 交付 HTML 分析报告。适合在制作演示文稿之前理解论文、网页、PDF、Markdown 或仓库材料中的技术问题和证据。

## 可直接复制的启动 prompt

```text
请对以下材料做一次 PPT深度研究。

- 主题：<填写主题>
- 原始材料：<填写 URL、PDF 路径、Markdown 路径或仓库路径>

请先让我确认原始来源。我允许你按技能要求委派网页抓取、论文解析、报告制作和文案审校。确认后整理材料并完成 HTML 分析报告，交付 index.html、AST.md、相对路径资源和实测结果。
```

## 流程

1. 记录候选原始来源，按模板请用户确认。收到批准后开始准备材料。
2. 网页按页面委派给 `web_source_capturer`，论文按篇委派给 `paper_source_parser`。已确认的本地材料沿用其路径。把来源选择记录和解析包落在 `ppt-deep-search/sources/`。
3. 材料准备好后，负责深搜的 agent 将用户要求、已确认的来源材料和独占输出目录交给无继承上下文的 `source_understanding_report_writer`。报告子 agent 使用 `html-report-gen` 制作报告、委派独立文案审校并进行浏览器实测。
4. 负责深搜的 agent 收回报告入口、AST、资源和实测结果，连同来源记录交付。后续演示文稿由调用方另行编排。

## 工作目录与交付

普通任务用本次 `<work-root>`，默认是 `.tmp/runs/<run-id>/`。父级分配了独占任务目录时，改用该目录作为下面两组相对路径的起点。各级子 agent 仍沿用同一个工作根目录。

| 相对路径 | 内容 |
| --- | --- |
| `ppt-deep-search/sources/source-selection.md` | 原始来源清单与选择记录 |
| `ppt-deep-search/sources/web/<source-slug>/` | 单个网页的 source package |
| `ppt-deep-search/sources/papers/<source-slug>/` | 单篇论文的结构化解析结果和图表 |
| `html-report-gen/index.html` | 直接打开的 HTML 分析报告 |
| `html-report-gen/AST.md` | 报告大纲 |
| `html-report-gen/` 内的相对资源 | 报告引用的图片、样式和交互资源，和入口一起交付 |

完成时简述报告在实际浏览器中的检查结果和遇到的限制。具体实测项目遵循 `html-report-gen`。

## 依赖预检

在主工作区根目录运行：

```powershell
python skills/ppt-deep-search/verify_dependencies.py
```

本地检查范围见[依赖说明](dependencies.md)。

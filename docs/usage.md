# 使用方式

`ppt-deep-search` 是生成 PPT 前的来源理解审阅流程。来源理解 HTML 使用 `hw-ppt-gen-html` 的 **Report 模式**，交付可纵向滚动的报告。它不生成 PPT、不规划页数目录、不产出内容简报；做到 `source_understanding_review.html` 并完成审批后结束。

## 适用场景

使用这个 skill 处理以下任务：

- 从论文、网页、Markdown、仓库分析、PDF、笔记或原始材料中整理技术理解。
- 在正式生成 HTML 演示文稿之前，先确认来源证据、关键机制、可用图片和证据边界。
- 把网页 source package、论文解析结果、Source Understanding HTML、截图和视觉 QA 记录留在同一个运行目录中，便于后续人工审阅或另起 PPT-GEN 任务。

不要用它做演示文稿视觉渲染、版式模板、字体配色、导出 PPT、页数规划、目录规划、SCQA 或逐页观点生成。这些属于下游 PPT-GEN。

## 可直接复制的启动 prompt

```text
请对以下材料进行“PPT深度研究”，先完成来源理解审阅，不要直接生成正式 PPT：

- 主题：<填写主题>
- 原始材料：<粘贴 URL、PDF 路径、Markdown 路径或仓库路径>
- 任务名：<task-name>

请使用 workspace 根目录下的 `.tmp/runs/<run-id>/ppt-deep-search/` 作为本轮唯一运行目录。
我允许你按 skill 契约启动必要的子 agent，包括网页来源抓取 agent、论文解析 agent、Source Understanding HTML 制作 agent，以及独立视觉 QA checker；每个 agent 只处理分配给它的来源或交付物。
请先向我确认原始来源，待我批准后再继续。完成后交付 `review/source_understanding_review.html`、导出截图、`review/visual-qa.md`、`sources/**`，并等待我审批后再写入 `baselines/015-source-understanding.md`。
```

若任务不包含网页或论文，对应的来源处理 agent 不需启动；HTML 制作 agent（角色名仍为 `source_understanding_deck_maker`）和独立视觉 QA checker 仍是 HTML 审阅交付链的组成部分。角色名中的 `deck` 不决定交付模式，实际按该角色 prompt 指定的滚动 Report 执行。

## 标准流程

默认走 human-in-the-loop：

1. 确认 Source Understanding 的原始来源。
2. 对网页来源调用 `web-article-capture`，对论文来源调用 `grobid-docling-pdf`，把结构化来源产物写入 `<workspace-root>/sources/`。
3. HTML 制作 agent 按 `hw-ppt-gen-html` 的 Report 流程记录 `delivery_mode.md`、完成来源理解规划，并制作滚动式 `review/source_understanding_review.html`；正文不采用 `section.slide` 翻页结构。
4. 使用 `render_html_report.py`，把桌面全页 PNG 和 Report manifest 导出到 `review/source-understanding-images/`。
5. 委派独立视觉 QA checker 实际查看报告长图，必要时按原尺寸分段检查，并按章节或屏段记录 `Primary Visual Checks`，写入 `review/visual-qa.md`。
6. 请求用户审批 Source Understanding，并保存 `baselines/015-source-understanding.md`。

审批通过后，本 skill 的职责结束。后续是否生成 PPT，由用户另起请求交给 PPT-GEN。

## 工作目录

一次运行只使用一个 `workspace-root`：

- 默认路径：`.tmp/runs/<run-id>/ppt-deep-search/`
- forward-test 路径：`.tmp/runs/<run-id>/ppt-deep-search/`
- 用户指定输出目录时，以用户指定目录为准

所有临时笔记、baseline、资产和 QA 输出都放在这个目录下。

同一次工作的 `work-root` 是父级分配的 run root 或明确指定的 retained work root；这里的 `workspace-root` 是它下面的 `ppt-deep-search/`。HTML helper 的 `delivery_mode.md` 和规划过程文件按其契约写入同一 `work-root` 下的 `hw-ppt-gen-html/`，最终报告、截图和视觉 QA 则交付到上述 `ppt-deep-search/review/`。

最终要求产物：

- `<workspace-root>/review/source_understanding_review.html`
- `<workspace-root>/review/source-understanding-images/`
- `<workspace-root>/review/visual-qa.md`
- `<workspace-root>/baselines/015-source-understanding.md`
- `<workspace-root>/sources/**`

截图目录包含 `desktop-full.png` 和 `report-render-manifest.json`；视觉 QA 记录位于 `review/visual-qa.md`。

## 校验命令

下列命令均从主工作区根目录（含 `skills/` 的目录）运行；请先在终端进入实际 checkout 路径：

```powershell
python skills/ppt-deep-search/verify_dependencies.py
```

Source Understanding HTML 写完后，把 `<run-id>` 替换为本轮运行目录名，再运行：

```powershell
python skills/hw-ppt-gen-html/scripts/render_html_report.py `
  ".tmp/runs/<run-id>/ppt-deep-search/review/source_understanding_review.html" `
  ".tmp/runs/<run-id>/ppt-deep-search/review/source-understanding-images"
```

该命令与 Report 模式对应，导出桌面整页长图，并检查滚动报告结构、正文规模、横向溢出、可见破图和图片 `alt`。退出码为 `0` 且 Report manifest 的 `status` 为 `succeeded` 后，仍须由未参与制作的独立 checker 实际查看长图，按章节或屏段写入 `Primary Visual Checks`，给出 `PASS` 后才进入用户审批。

本 skill 中的 `scripts/validate_source_understanding_html.py` 仅保留为历史翻页 Deck 工具，不属于当前 Report 的依赖自检、forward-test 或验收路径。当前五个 forward-test 案例均要求滚动 Report、桌面全页 PNG、成功的 Report manifest 和按章节/屏段记录的独立 QA；baseline 只在审批通过后保存。历史 Deck 的截图记录不能证明当前 Report 流程已完成验收。

## 完成标准

- 所有来源产物和审阅产物都位于同一个 `workspace-root`，且来源与结论可追溯。
- HTML 是可纵向滚动的 Report，未以 `section.slide` 为主结构。
- Report 导出命令通过，`review/source-understanding-images/desktop-full.png` 存在，且对应 `report-render-manifest.json` 的 `status` 为 `succeeded`。
- 独立 checker 已写入 `review/visual-qa.md`，其发现的阻断问题已处理。
- 用户已审阅 HTML；只有审批通过后才保存 baseline。
- 未在本流程中提前生成 PPT 页数、目录、SCQA、逐页观点或正式演示文稿。

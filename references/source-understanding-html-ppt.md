# Source Understanding HTML PPT

本文件规定如何编排多 Agent，完成内容解析与 Source Understanding 制作。
必须按对应模板委派子 agent；主 agent 补全动态占位，不重复稳定角色中的静态要求。

稳定子 agent 角色定义放在本 skill 子仓的 `.codex/agents/*.toml`。TOML 保存原 prompt 中已调好的静态要求；本文件继续保存每次任务的动态占位内容。

每次委派都必须补全三个绝对路径：主工作区根目录 `<absolute-workspace-root>`、本次用户工作的 `<absolute-work-root>`、该子 agent 独占的输出路径。所有后代委派必须原样传递 `<absolute-work-root>`，不得另建工作目录。`<workspace-root>` 专指 `<absolute-work-root>/ppt-deep-search/`。

## 来源准备 HITL（主Agent完成）

先根据用户输入的信源、主题和已知缺口判断输入类型。所有场景都写入 `<workspace-root>/sources/source-selection.md`。
  - 输入类型：`web`、`paper` 或 `local`（本地 Markdown、仓库、笔记或已有解析包）。
  - 原始来源清单。

```text
请先确认 Source Understanding 的信息来源。

原始材料（最多 3 个）：
1. <标题> — <URL 或本地绝对路径>
   选择理由：<为什么它是原始/高相关来源>
2. <标题> — <URL 或本地绝对路径>
   选择理由：<为什么它是原始/高相关来源>
3. <标题> — <URL 或本地绝对路径>
   选择理由：<为什么它是原始/高相关来源>

1. 批准
```

## 信息爬取（委派子Agent完成）

### 网页

来源按页面分别委派给 Codex custom agent `web_source_capturer`。每个子 agent 只处理一个网页，产出独立 source package，并运行页面 validator。

给子 agent 的动态补充：
```text
主工作区根目录：<absolute-workspace-root>
当前工作根目录：<absolute-work-root>

网页：
- 标题：<title>
- URL：<url>
- Source slug：<source-slug>

输出目录：
<workspace-root>/sources/web/<source-slug>/
```

### 论文

来源按论文分别委派给 Codex custom agent `paper_source_parser`。每个子 agent 只处理一篇论文

给子 agent 的动态补充：
```text
主工作区根目录：<absolute-workspace-root>
当前工作根目录：<absolute-work-root>

论文：
- 标题：<title>
- URL：<url>
- Source slug：<source-slug>

输出目录：
<workspace-root>/sources/papers/<source-slug>/
```

### 本地材料

本地 Markdown、仓库、笔记或已有解析包在来源确认后，按实际路径交给 deck maker；不为了套用网页/论文模板虚构 URL，也不重复解析已可用的来源包。需要重新解析本地 PDF 时，按论文流程交给 `paper_source_parser`，将 URL 字段替换为 PDF 绝对路径。

## 制作 Source Understanding HTML（委派子 Agent 完成）

委派 Codex custom agent `source_understanding_deck_maker` 制作 Source Understanding HTML deck。

给子 agent 的动态补充，信息源仅提供与该子 agent 相关的；这里的交付件是来源理解审阅 deck，不是下游正式 PPT：
```text
主工作区根目录：<absolute-workspace-root>
当前工作根目录：<absolute-work-root>

信息源： <path1>, <path2>, <path3>, ...

输出目录：
<workspace-root>/review/

HTML 文件：
<workspace-root>/review/source_understanding_review.html

导出截图目录：
<workspace-root>/review/source-understanding-images/

视觉 QA 记录：
<workspace-root>/review/visual-qa.md

交付模式：Deck（section.slide 翻页 HTML）
```

## 截图与独立视觉 QA Gate

主 agent 回收 HTML 后，确认截图与 QA 针对同一版 HTML。制作者使用 `hw-ppt-gen-html` 时仍须遵守其导出与 checker 契约；helper 的过程产物沿用同一个 `<absolute-work-root>`。

从主工作区根目录运行本 skill 的截图校验入口，将占位替换为实际绝对路径：

```powershell
python skills/ppt-deep-search/scripts/validate_source_understanding_html.py "<workspace-root>/review/source_understanding_review.html" all "<workspace-root>/review/source-understanding-images"
```

该入口针对 `section.slide` 逐页导出 PNG，并检查键盘翻页和部分图片缩放条件；退出码为 0 只说明这些机器检查通过，不能代替视觉审查，也不适用于滚动式 Report。

截图导出通过后，委派未参与 HTML 制作的 Codex custom agent `html_ppt_visual_qa_checker`。已有同版截图的独立 QA 时可回收该结果，不要把制作者自查当成独立 QA。动态补充如下：

```text
主工作区根目录：<absolute-workspace-root>
当前工作根目录：<absolute-work-root>
独占输出路径：<workspace-root>/review/visual-qa.md

HTML：<workspace-root>/review/source_understanding_review.html
导出图片：<workspace-root>/review/source-understanding-images/*.png
将视觉 QA 记录写入：<workspace-root>/review/visual-qa.md
```

checker 必须实际查看全部导出 PNG，记录逐页 `Primary Visual Checks` 并给出 `PASS` 或 `FAIL`。若返回 `FAIL`，由制作者修复 HTML，重新导出截图并重新委派 checker；只有同版 HTML、截图和独立 QA 均通过后，才进入人类审批。

## 审批 Gate（主Agent完成）

截图导出与独立视觉 QA 通过后，请用户审阅是否批准作为后续证据基线：

```text
请审阅 source-understanding HTML：
<workspace-root>/review/source_understanding_review.html

是否批准该来源理解作为本轮 Source Understanding 结果？

1. 批准
```

审批通过后，保存 `<workspace-root>/baselines/015-source-understanding.md`。

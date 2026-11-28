# 来源准备与报告交接

网页抓取、论文解析和报告制作按下列模板委派。启动子 agent 时仅替换模板占位符。

稳定子 agent 角色定义放在本 skill 子仓的 `.codex/agents/*.toml`。角色的固定要求写在 TOML 中，每次任务的动态输入按本文模板填写。

每次委派都必须补全三个绝对路径：主工作区根目录 `<absolute-workspace-root>`、本次用户工作的 `<absolute-work-root>`、该子 agent 独占的输出路径。所有后代委派必须原样传递 `<absolute-work-root>`，不得另建工作目录。`<workspace-root>` 默认为 `<absolute-work-root>/ppt-deep-search/`。若父级提供独占任务目录 `<absolute-task-workspace>`，则使用 `<absolute-task-workspace>/ppt-deep-search/`。

## 来源准备 HITL（主Agent完成）

先根据用户输入的信源、主题和已知缺口判断输入类型。所有场景都写入 `<workspace-root>/sources/source-selection.md`。
  - 输入类型：`web` 或 `paper`。
  - 原始来源清单。

```text
请先确认 Source Understanding 的信息来源。。

原始页面（最多 3 个）：
1. <标题> — <URL>
   选择理由：<为什么它是原始/高相关来源>
2. <标题> — <URL>
   选择理由：<为什么它是原始/高相关来源>
3. <标题> — <URL>
   选择理由：<为什么它是原始/高相关来源>

1. 批准
```

## 信息爬取（委派子Agent完成）

来源确认通过后再开始抓取或解析。

### 网页

来源按页面分别委派给 Codex custom agent `web_source_capturer`。每个子 agent 只处理一个网页，产出独立 source package，并运行页面 validator。

给子agnet的动态补充：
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

给子agnet的动态补充：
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

## 分析报告（委派子 Agent 完成）

回收已确认来源的网页 source package、论文解析结果与本地材料路径。遇到来源不可访问、解析不完整或证据冲突时，记录限制并在来源准备阶段处理。

材料就绪后，负责深搜的 agent 使用 `spawn_agent` 启动 `agent_type: source_understanding_report_writer`，设置 `fork_turns: "none"`。子 agent 按角色定义加载 `html-report-gen`，基于用户要求和已确认的材料完成报告、独立文案审校和浏览器实测。

报告默认写入 `<absolute-work-root>/html-report-gen/`。父级给出 `<absolute-task-workspace>` 时，使用 `<absolute-task-workspace>/html-report-gen/`。发送以下动态输入：

```text
主工作区根目录：<absolute-workspace-root>
当前工作根目录：<absolute-work-root>
用户的报告要求：<user-report-requirements>
已确认的来源材料：<absolute-source-material-paths>
独占报告输出目录：<absolute-report-output-dir>
```

负责深搜的 agent 收回 `index.html`、`AST.md`、相对路径资源和实测结果，核对后连同来源记录交付，至此结束本流程。

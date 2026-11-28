# 架构概览

`ppt-deep-search` 负责在 PPT 前期研究中选择来源、等待确认和准备材料。确认后的材料交给独立报告子 agent，后续 PPT 可使用报告和来源记录。

## 逻辑视图

```text
主题 + 用户材料
  ↓
选择并确认原始来源
  ↓
网页 source package / 论文解析结果 / 本地材料路径
  ↓
source_understanding_report_writer → html-report-gen
  ↓
index.html + AST.md + 相对资源 + 实测结果
```

来源记录保存输入与材料之间的对应关系。报告技能依据这些材料组织技术解释和证据，完成独立文案审校与浏览器实测。

## 运行视图

1. 负责深搜的 agent 选定本次工作根和任务目录，把来源选择写入 `ppt-deep-search/sources/source-selection.md`，按模板请求确认。
2. 确认后，分别委派每个网页和每篇论文的来源准备任务，回收验证过的来源包。用户确认的本地文件可沿用原路径。
3. 材料就绪后，负责深搜的 agent 启动无继承上下文的 `source_understanding_report_writer`，传入用户要求、已确认来源的材料路径和独占输出目录。报告子 agent 加载 `html-report-gen`，完成制作、独立文案审校和实测。
4. 负责深搜的 agent 核对报告入口、AST、相对资源和实测结果，连同来源记录交付。

普通任务的 `ppt-deep-search/sources/` 和 `html-report-gen/` 位于同一个 `<work-root>` 下。父级传入独占任务目录时，两组相对路径位于该任务目录下。后代子 agent 继续沿用原 `<work-root>`，每个来源有独占的输出路径。

## 开发视图

| 资产 | 维护职责 |
| --- | --- |
| `SKILL.md` | 触发条件、来源确认、协作技能和交付边界 |
| `references/source-understanding.md` | 来源确认模板、子 agent 的动态输入和报告交接路径 |
| `.codex/agents/*.toml` | 网页抓取、论文解析和报告制作角色的静态定义 |
| `verify_dependencies.py`、`scripts/validate_markdown_size.py` | 本地文件、角色定义和 Markdown 大小检查 |
| `forward-tests/ppt-deep-search/` | 通过模拟来源确认检验来源准备、报告交付、证据范围和任务边界 |
| `docs/`、`docs.manifest.yml` | 使用说明、依赖、架构和历史示例 |
| `scripts/validate_source_understanding_html.py` | 旧版翻页 Deck 的历史校验工具 |

## 多 Agent 职责

| 角色 | 执行范围 | 交接 |
| --- | --- | --- |
| 负责深搜的 agent | 选择来源并等待批准，组织来源准备和报告制作，收回并核对结果 | 来源选择记录、报告及实测结果 |
| `web_source_capturer` | 抓取并校验一个网页 | `sources/web/<source-slug>/` |
| `paper_source_parser` | 解析一篇论文并整理图表 | `sources/papers/<source-slug>/` |
| `source_understanding_report_writer` | 在独立上下文中使用 `html-report-gen` 制作、审校并实测报告 | `index.html`、`AST.md`、相对资源和实测结果 |
| 报告文案审校子 agent | 按 `html-report-gen` 审校已有报告的表达，保留证据范围 | 审校结果交回报告制作者复核 |

维护运行流程时，同步检查参考模板、子 agent 定义、依赖预检和 forward-test。运行本地预检：

```powershell
python skills/ppt-deep-search/verify_dependencies.py --skip-services
```

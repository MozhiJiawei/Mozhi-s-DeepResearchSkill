# 依赖说明

使用 `ppt-deep-search` 前，可先让 agent 检查工作区的来源处理工具和报告入口。

## 检查命令

在主工作区根目录运行：

```powershell
python skills/ppt-deep-search/verify_dependencies.py
```

`--skip-services` 是 workspace 协议的兼容参数。本地文件和校验器检查照常执行。

## 运行依赖

| 类型 | 使用场景 |
| --- | --- |
| Python 3.9+ | 执行本地预检和 Markdown 大小检查 |
| Codex 子 agent | 两个来源角色分别处理网页和论文。`source_understanding_report_writer` 在独立上下文中制作报告，并按 `html-report-gen` 委派独立文案审校 |
| `skills/web-article-capture` | 需要新网页来源包时使用该技能的抓取和校验能力 |
| `skills/grobid_pdf_skill` | 需要新论文解析包时使用该技能的 GROBID 服务及 PDF 解析工具 |
| 网络访问 | 用于获取远程来源。已有本地材料可以直接使用 |
| `skills/html-report-gen` 与浏览器 | 从准备好的来源生成报告，按报告技能打开页面、检查资源和验证交互 |

## 本地预检范围

`verify_dependencies.py` 检查 Python 版本、两个来源角色和报告制作角色的定义与名称，以及编排参考、校验器和 forward-test 文件。它检查三个协作技能的入口，并额外检查网页来源包的校验脚本和输出约定。Markdown 大小检查会先自测，再检查本子仓。

网页可访问性、论文服务可用性、子 agent 调度、报告页面与交互都由实际流程或相应技能验证。

## 缺失时如何处理

- 协作技能文件缺失时，先检查其子模块登记和 checkout 状态，并按工作区规则初始化子模块。
- 本子仓文件缺失时，从受控版本恢复相应角色、参考文档、校验脚本或 forward-test fixture。
- 网页抓取或论文解析遇到运行错误时，按对应技能的依赖文档排查。
- 报告文案审校或浏览器实测无法执行时，按 `html-report-gen` 检查当前运行环境的子 agent 或浏览器能力。

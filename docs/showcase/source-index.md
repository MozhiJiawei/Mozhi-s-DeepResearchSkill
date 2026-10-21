# Source Understanding 样例来源索引

本页记录[能力展示](../reference.md)中三份历史 Deck 对应的原始输入来源。URL 从仓库现有 forward-test 的 `candidate/input/source-request.md` 提取，主题、版本线索与公开 HTML 交叉核对；不是根据样例名称猜出的链接。

`docs/showcase/latest/` 只保留生成后的 HTML 和必要静态资源，没有归档原始 source package、抓取日志、独立 QA 记录或审批 baseline。下列索引可用于定位输入材料，不能证明原网页当前可访问、采集完整、技术主张成立或当次审批已通过。

## Aegaeon GPU Pooling

- 输入记录：`forward-tests/ppt-deep-search/aegaeon-gpu-pooling-hitl/candidate/input/source-request.md`。
- 原始论文：*Aegaeon: Effective GPU Pooling for Concurrent LLM Serving on the Market*。
- [ACM DOI 页面](https://dl.acm.org/doi/10.1145/3731569.3764815)。
- [输入指定的论文 PDF](https://ennanzhai.github.io/pub/sosp25-aegaeon.pdf)。
- HTML 对应线索：页眉标注 `Aegaeon / SOSP 2025`，正文围绕 token-level autoscaling，引用 Figure 2、6、11、18 等图表。
- 边界：公开目录没有保存下载 PDF、XML 或论文级图片索引，无法仅凭这份副本回溯具体下载版本及完整解析过程。

## RTX Spark Agent PC

- 输入记录：`forward-tests/ppt-deep-search/rtx-spark-agent-pc-web-evidence-hitl/candidate/input/source-request.md`。
- [NVIDIA Newsroom：NVIDIA and Microsoft Reinvent Windows PCs for the Age of Personal AI](https://nvidianews.nvidia.com/news/nvidia-microsoft-windows-pcs-agents-rtx-spark)。输入与 HTML 标注日期为 2026-05-31。
- [NVIDIA RTX Spark 产品页](https://www.nvidia.com/sv-se/products/rtx-spark/)。这是输入指定的瑞典语 URL；HTML 也注明抓取语言与站点跳转限制。
- [NVIDIA GTC Taipei 2026 Keynote](https://www.nvidia.com/en-tw/gtc/taipei/keynote/)。HTML 将其作为发布场景，注明页面没有逐字稿。
- [NVIDIA Blog：Microsoft Build 合作材料](https://blogs.nvidia.com/blog/rtx-ai-garage-computex-spark-local-agents/)。输入使用描述性标题，未归档网页原始标题快照。
- [Microsoft Build 2026 Live Blog 指定条目](https://news.microsoft.com/build-2026-live-blog?live-feed-entry-id=4927)。HTML 明确 entry 4927 是欢迎条目，不能单独支撑 RTX Spark 技术细节；这比输入中的微软侧判断更窄。
- HTML 对应线索：第 2 页列出上述五类来源与各自用途，第 3 页区分官方英文表述和中文媒体化转述。
- 边界：公开 HTML 提及 source package 校验通过，但展示目录未附 source package 或 validator 输出，本索引不把这段自述当作可复核的验收记录。

## Stochastic KV Routing

- 输入记录：`forward-tests/ppt-deep-search/stochastic-kv-routing-hitl/candidate/input/source-request.md`。
- 原始论文：*Stochastic KV Routing: Enabling Adaptive Depth-Wise Cache Sharing*。
- [arXiv 摘要页](https://arxiv.org/abs/2604.22782)。
- [输入指定的 PDF](https://arxiv.org/pdf/2604.22782)。输入链接未锁定版本；公开 HTML 页眉明确标注 `arXiv:2604.22782v1`。
- [OpenReview 页面](https://openreview.net/forum?id=OIjG090dIg)。它出现在输入来源清单中；公开 HTML 没有记录是否单独抓取此页面。
- HTML 对应线索：R-CLA、跨层 KV 共享、Figure 4、Table 2、Tables 4–5，以及 Appendix C / Figure 8；不应将该样例描述成 chunk prefill 或 Decode-Context Parallelism 路由系统。
- 边界：展示目录没有原 PDF、XML 或完整解析包，不能从现有副本确认当次解析覆盖率，也不能将模拟效率表格等同生产部署收益。

## 刷新时保留什么

刷新样例时同步更新准确标题、原始 URL、版本线索、输入位置和缺失证据说明。若没有 source package 或 QA 原件，就保留缺口；不要补造来源、抓取结果、审批状态或测试结论。

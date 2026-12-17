![Yang-Shuai666 · Retrieval, Agents and Evaluation](./profile.svg)

## 你好，我是大大帅（YS）

我在做帮助人读论文的 AI 工具。用中文提问，系统去英文论文里找依据，回答时附上页码。遇到几篇论文说法不同的情况，我希望能看清 **模型读了哪些段落，又是怎么得出结论的**。

[个人网站](https://yang-shuai666.github.io/)　·　[论文助手](https://github.com/Yang-Shuai666/paper-research-agent)　·　[团队周报](https://yang-shuai666.github.io/Physics-AI-Forum/)

## 研究与实践

### [Paper Research Agent](https://github.com/Yang-Shuai666/paper-research-agent)　跨语言论文问答

> **如果检索找对了段落，但关键结论写在下一段，怎么办？**

这是我在做检索增强生成（RAG）时遇到的一个问题。我让系统在命中片段后，向前后各多读最多两个同页片段。在 26 道可回答题中，完整回答的题数从 **17 道增加到 21 道**。

我把论文问答拆成三个可以单独检查的环节。

- **找证据**　将中文问题改写为英文检索词，用 BGE-M3 和 BM25 分别检索，再用原始中文问题重排候选段落。
- **读原文**　遇到跨论文比较，Agent 可以列出论文、搜索全文、读取指定页或对比论文。每次调用都记录参数、耗时和结果摘要。
- **核对引用**　保留文件名、章节和页码，检查引用编号是否有效。引用是否真的支持结论，另做评测。

[查看界面演示](https://github.com/Yang-Shuai666/paper-research-agent/blob/main/docs/demo-agent.png)　·　[阅读系统架构](https://github.com/Yang-Shuai666/paper-research-agent#架构)　·　[本地运行](https://github.com/Yang-Shuai666/paper-research-agent#快速开始)

### 实验记录

| 想验证的问题 | 对照实验 | 结果 |
| --- | --- | --- |
| 相关证据能否排得更靠前？ | 26 题，纯向量检索 → 混合检索、改写与重排 | nDCG@10 从 0.744 升至 **0.862** |
| 多读相邻段落有用吗？ | 30 题中取 26 道可回答题，关闭 → 开启上下文扩展 | 完整率从 65.4% 升至 **80.8%** |
| 多步调用值得等待吗？ | 10 题，单轮 RAG → Agent | 完整率从 60% 升至 **70%**，中位耗时从 5.3 秒增至 **8.2 秒** |

这些结果来自[项目自建评测集](https://github.com/Yang-Shuai666/paper-research-agent#评估结果)。在最后一组里，多步调用只多答完整了 1 道题。我更想继续验证的是，能否提前识别哪些问题值得多花这几秒。

<details>
<summary><b>展开查看工程实现与技术栈</b></summary>

- **文档处理**　用 PyMuPDF 提取正文，过滤参考文献，按章节和句子切分并保留来源。
- **检索与存储**　用 Chroma 存放向量，以加权 RRF 合并两路排名，再用跨编码器重排。
- **服务与调试**　用 Python 和 FastAPI 提供接口，通过 DeepSeek Function Calling 调用工具，每轮问答最多执行 6 步。
- **运行环境**　共享 GPU 上自动选卡，限制进程显存占用，缓存查询改写结果。

</details>

## 团队协作与写作

**[Physics AI Forum](https://github.com/Yang-Shuai666/Physics-AI-Forum)**　把团队的 Markdown 周报汇总成可讨论的学习档案。GitHub Actions 在发布前检查格式与图片，读者可以通过 giscus 在每篇周报下讨论实验和下一步计划。

**[个人技术笔记](https://yang-shuai666.github.io/)**　我用 Jekyll 和 GitHub Pages 记录 AI 实践、工程问题和建站经验。[查看网站源码](https://github.com/Yang-Shuai666/Yang-Shuai666.github.io)

---

如果你也在做论文检索、Agent 评测，或遇到过引用看似准确却答非所问的例子，欢迎[带着问题和原文来讨论](https://github.com/Yang-Shuai666/paper-research-agent/issues)。

# 中文资源汇总（Agent 开发）

下面是为你筛选的优质中文资源，覆盖从入门概念到实战项目，尤其适合有 Java 背景、希望用中文学习 Agent 开发的人。

---

## 一、中文开源教程 / 仓库（强烈推荐）

- ai-agents-from-zero（2026 最系统速成指南，中文/实战）
  - 仓库地址：[didilili/ai-agents-from-zero](https://github.com/didilili/ai-agents-from-zero)
  - 特点：完整学习路径 + 实战项目 + 面试题库，覆盖 LangChain / LangGraph / MCP / RAG 等

- hello-agents（DataWhale，中文交互式教科书）
  - 仓库地址：[datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents)
  - 特点：从零手搓 Agent 框架，适合理解原理与工程实践

- awesome-agentic-ai-zh（中文学习地图）
  - 仓库地址：[WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh)
  - 特点：三语（繁中/简中/English），包含阶段化路线与大量项目

- agent-craft（系统化 LangChain/RAG/LangGraph 全栈实战）
  - 仓库地址：[Annyfee/agent-craft](https://github.com/Annyfee/agent-craft)
  - 特点：万字博客 + 开源示例，适合跟着实战

- yu-ai-agent（鱼皮/企业级智能体示例，含 Java）
  - 仓库地址：[liyupi/yu-ai-agent](https://github.com/liyupi/yu-ai-agent)
  - 特点：Java/Spring 结合的企业级项目，适合 Java 开发者参考

- learn-hermes-agent（27 章手把手教程）
  - 仓库地址：[longyunfeigu/learn-hermes-agent](https://github.com/longyunfeigu/learn-hermes-agent)
  - 特点：章节分明，逐步实现 Agent 循环、工具、记忆等模块

---

## 二、中文长文 / 学习路线（博客与社区）

- 腾讯云开发者社区：Agent 开发学习指南 / 全景避坑（实用长文）
  - 阅读链接：[腾讯云开发者 - Agent 学习指南](https://cloud.tencent.com/developer/article/2662031)

- CSDN 教程与总结（搜索“Agent 开发 2026”）
  - 示例汇总文：[CSDN - ai agents 教程](https://blog.csdn.net/bugyinyin/article/details/155774784)

- 牛客 / 掘金 学习路线帖（社区经验、项目建议）
  - 阅读链接：[牛客讨论 - Agent 学习路线](https://www.nowcoder.com/discuss/864821937527128064)

---

## 三、中文视频教程（边看边做最有效）

- B 站：2026 年 agent 零基础全套教程（实战视频）
  - 视频链接：[Bilibili 教程](https://www.bilibili.com/video/BV14acSzBEE2/)

- CodeFather（程序员鱼皮）课程（LangChain4j / LangGraph / Java 实战，付费）
  - 课程平台：[CodeFather](https://www.codefather.cn/)

---

## 四、国内模型与平台（便于低延迟与合规部署）

- 阿里百炼（阿里云模型平台）
  - 控制台链接：[阿里百炼控制台](https://bailian.console.aliyun.com/)
  - 优点：国内低延迟、企业对接、支持微调

- 本地部署方案（部分中文教程）：Ollama、LLM 本地化部署
  - Ollama 官方：[Ollama](https://ollama.ai/)（可搜索中文部署教程）

---

## 五、向量数据库 & 工具（中文文档 / 入门教程）

- PGVector（PostgreSQL 插件）
  - 仓库/文档：[pgvector/pgvector](https://github.com/pgvector/pgvector)
  - 中文教程：搜索 “PGVector 教程” 可找到大量入门文章

- Weaviate / Milvus
  - 官方网站：[Weaviate](https://weaviate.io/)  、 [Milvus](https://milvus.io/)
  - 两者都有中文社区教程与部署指南

- Chroma / Pinecone
  - Chroma（轻量本地），Pinecone（托管服务），均有中文介绍文章

---

## 六、论文与理论的中文解读

建议搜索并阅读以下关键词的中文解读：
- ReAct 模式（"ReAct 模式 讲解"）
- RAG（检索增强生成）中文教程
- Chain-of-Thought（思维链）中文示例

常见平台：掘金、知乎、CSDN、B 站技术讲解视频

---

## 七、社区与问答（中文）

- LangChain / Agent 中文社区（GitHub Discussions、微信群、QQ群、掘金专栏）
- Hugging Face 中国社区、阿里云 & 腾讯云开发者社区
- Stack Overflow（中文或英文均可），技术交流活跃

---

## 八、面向 Java 开发者的学习建议（中文）

1. 优先阅读并运行 **yu-ai-agent**、**LangChain4j 官方示例**，用 Java 将 Python 示例的工作流复现
2. 在入门阶段（预备 4 周）使用 Java 实现 API 调用与简单 RAG 流程，必要时参考 Python 示例理解细节
3. 关注 Spring AI 与 LangChain4j 的中文示例，逐步把 Agent 集成到 Spring Boot 服务中
4. 把每周练习和学习笔记用中文写入仓库，便于复盘和分享

---

如果你希望：
- 我将这些中文资源的要点加入到 README（我已添加指向本文件的链接）；
- 或者把预备阶段的中文版本（BEGINNER_CN.md）也加入仓库；

请回复你的选择：
A. 只保留当前 RESOURCES_CN.md（已创建）
B. 再添加中文预备学习计划 BEGINNER_CN.md（包含 4 周详细步骤与练习）
C. 我还需要一个 Java 示例骨架和中文 README（最小 RAG demo）

---

*文件已添加到仓库：RESOURCES_CN.md*

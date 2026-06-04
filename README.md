# Java 开发者的 Agent 开发学习路线

> 🎯 **目标**：Java 开发转 Agent 开发，3 个月从入门到精通  
> 👤 **适合人群**：有 Java 开发经验，想学习 AI Agent 开发  
> ⏱️ **学习周期**：3 个月（12 周）  
> 📚 **主要技术栈**：LangChain4j / Spring AI / LangGraph4j / RAG / 提示词工程

---

## 📋 目录

1. [学习规划](#学习规划)
2. [核心知识体系](#核心知识体系)
3. [详细学习路线](#详细学习路线)
4. [实战项目](#实战项目)
5. [资源汇总](#资源汇总)
6. [面试准备](#面试准备)

---

## 🎯 学习规划

### 学习时间安排
- **总周期**：12 周（3 个月）
- **每周学习时间**：20-30 小时
- **学习方式**：理论学习 + 代码实践 + 项目开发

### 三个阶段

| 阶段 | 周数 | 主题 | 目标 |
|------|------|------|------|
| **第一阶段** | 第 1-4 周 | AI 基础 + LangChain4j 入门 | 掌握基础概念，能运行第一个 Agent |
| **第二阶段** | 第 5-8 周 | Agent 核心架构 + 框架深度学习 | 理解 Agent 工作流，开发实际项目 |
| **第三阶段** | 第 9-12 周 | 高级特性 + 企业级应用 | 掌握优化技巧，完成完整项目 |

---

## 🧠 核心知识体系

```
AI Agent 开发知识体系
│
├─ 基础层
│  ├─ 大模型基础
│  ├─ 提示词工程
│  └─ API 调用
│
├─ 核心层（Agent 四大件）
│  ├─ 感知（Perception）：多模态输入
│  ├─ 记忆（Memory）：短期 + 长期 + 向量化
│  ├─ 规划（Planning）：任务拆解、流程管理
│  └─ 行动（Action）：工具调用、反思优化
│
├─ 工程层
│  ├─ LangChain4j 框架
│  ├─ Spring AI 集成
│  ├─ LangGraph4j 工作流
│  └─ RAG 知识库
│
└─ 实战层
   ├─ 工具调用（Tool Calling）
   ├─ 多 Agent 协作
   ├─ 向量数据库
   └─ 生产部署
```

---

## 📅 详细学习路线

### 第一阶段：AI 基础 + LangChain4j 入门（第 1-4 周）

#### 第 1 周：AI 基础知识
**学习目标**
- 理解大语言模型基本原理
- 掌握提示词工程基础
- 能调用开源或商用大模型 API

**学习内容**
| 主题 | 学习资源 | 时间 |
|------|---------|------|
| **LLM 基础原理** | [Hugging Face NLP Course](https://huggingface.co/course) | 4h |
| **提示词工程（Prompt Engineering）** | [吴恩达提示词工程课程](https://www.deeplearning.ai/short-courses/chatgpt-prompt-engineering-for-developers/) | 3h |
| **API 调用实践** | [OpenAI API 文档](https://platform.openai.com/docs/api-reference) 或 [阿里百炼](https://bailian.console.aliyun.com/) | 3h |

**实践任务**
```java
// 任务 1：调用大模型 API 完成简单对话
// 任务 2：尝试不同的提示词，观察输出差异
// 任务 3：用 Java HttpClient 封装 API 调用
```

**检查清单**
- [ ] 理解 Transformer 模型基本概念
- [ ] 能写出有效的提示词
- [ ] 能用 Java 调用至少一个大模型 API

---

#### 第 2 周：LangChain4j 基础
**学习目标**
- 掌握 LangChain4j 核心概念
- 能构建简单的 Chain
- 理解 Memory 和 Prompt 模板

**学习内容**
| 主题 | 学习资源 | 时间 |
|------|---------|------|
| **LangChain4j 架构** | [LangChain4j 官方文档](https://github.com/langchain4j/langchain4j) | 3h |
| **ChatModel 和 EmbeddingModel** | 官方示例 + 源码阅读 | 2h |
| **Prompt 模板** | 官方教程 + 自己实践 | 2h |
| **Memory 管理** | 官方文档 + 代码示例 | 2h |

**实践任务**
```java
// 任务 1：创建 ChatMessage + ChatModel 进行多轮对话
// 任务 2：使用 Prompt 模板构建动态提示词
// 任务 3：实现 ChatMemory，保留对话历史
// 任务 4：对比不同的 Memory 实现
```

**代码示例仓库**
- [LangChain4j 官方示例](https://github.com/langchain4j/langchain4j-examples)

**检查清单**
- [ ] 能用 LangChain4j 构建基础 Chain
- [ ] 理解 ChatModel、EmbeddingModel、Memory 的关系
- [ ] 能编写 Prompt 模板

---

#### 第 3 周：RAG 基础（检索增强生成）
**学习目标**
- 理解 RAG 概念和工作流
- 掌握向量化和相似度搜索
- 能构建简单的知识库应用

**学习内容**
| 主题 | 学习资源 | 时间 |
|------|---------|------|
| **RAG 概念** | [什么是 RAG？](https://www.llamaindex.ai/blog/retrieval-augmented-generation-rag) | 2h |
| **向量数据库** | [Weaviate](https://weaviate.io/) 或 [Milvus](https://milvus.io/) 入门 | 3h |
| **Embedding 模型** | OpenAI Embedding / 本地模型（M3E、BAAI）| 2h |
| **检索策略** | BM25 vs 向量检索 vs 混合检索 | 2h |

**实践任务**
```java
// 任务 1：使用 LangChain4j 加载和分块文档
// 任务 2：将文档转换为向量并存储
// 任务 3：构建简单的检索系统
// 任务 4：实现 RAG 流程：用户问题 → 检索相关文档 → 生成答案
```

**检查清单**
- [ ] 理解 RAG 的优势和适用场景
- [ ] 能使用向量数据库进行相似度搜索
- [ ] 能构建基础的文档问答系统

---

#### 第 4 周：工具调用与第一个 Agent
**学习目标**
- 理解 Tool Calling 机制
- 能定义和使用工具
- 构建第一个简单的 Agent

**学习内容**
| 主题 | 学习资源 | 时间 |
|------|---------|------|
| **Tool Calling 概念** | [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling) | 2h |
| **LangChain4j Tools** | 官方文档 + 源码 | 2h |
| **Agent 基础架构** | [ReAct 论文简解](https://arxiv.org/abs/2210.03629) | 2h |
| **Agent 实现** | LangChain4j Agent 示例 | 2h |

**实践任务**
```java
// 任务 1：定义自定义工具（如天气查询、计算器）
// 任务 2：让 LLM 自动调用工具
// 任务 3：构建反思循环（Reflection Loop）
// 任务 4：实现简单的 ReAct Agent
```

**第一阶段总结项目**
> **项目名称**：智能问答助手 v1.0
> - 功能：结合 RAG + Tool Calling，构建简单的问答系统
> - 技术栈：LangChain4j + 向量数据库 + 工具调用
> - 预计时间：4-6 小时

**检查清单**
- [ ] 理解 Tool Calling 的执行流程
- [ ] 能定义和注册自定义工具
- [ ] 能构建基础的 Agent 循环

---

### 第二阶段：Agent 核心架构 + 框架深度学习（第 5-8 周）

#### 第 5 周：Agent 工作流设计
**学习目标**
- 理解 Agent 的四大核心模块
- 掌握不同的 Agent 架构模式
- 能设计 Agent 工作流

**学习内容**
| 主题 | 内容详解 | 时间 |
|------|---------|------|
| **感知（Perception）** | 多模态输入处理、上下文理解 | 2h |
| **记忆（Memory）** | 短期记忆、长期记忆、向量记忆 | 3h |
| **规划（Planning）** | 任务分解、工作流编排 | 2h |
| **行动（Action）** | 工具调用、反思优化 | 2h |

**Agent 架构模式**
```
1. ReAct 模式
   思考(Think) → 行动(Act) → 观察(Observe) → 思考...

2. Plan & Execute 模式
   制定计划 → 执行任务 → 验证结果 → 调整计划

3. Tool Use 模式
   选择工具 → 调用工具 → 处理结果 → 返回答案

4. 多 Agent 协作模式
   Agent A ↔ Agent B ↔ Agent C
```

**实践任务**
```java
// 任务 1：实现自定义 Memory 系统
// 任务 2：设计 Agent 的决策流程
// 任务 3：实现 Agent 的反思机制
// 任务 4：对比不同架构的 Agent 性能
```

**检查清单**
- [ ] 理解感知、记忆、规划、行动四个模块
- [ ] 能选择合适的 Agent 架构
- [ ] 能设计 Agent 的工作流程

---

#### 第 6 周：LangGraph4j 高级工作流
**learning truncated for brevity...
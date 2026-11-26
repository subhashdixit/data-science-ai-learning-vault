# AI Systems

*Last updated: 27 November 2026 · Simple explanations, editable processes and detailed topic notes.*

**Contents**

- [01 · Start here](#ai-start)
- [02 · Follow one complete process](#ai-worked-process)
- [03 · AI approaches and application types](#ai-ai-approaches-and-application-types)
    - [3.1 · Methods and System Types](#ai-methods-and-system-types)
    - [3.2 · System Concepts and Workflow](#ai-system-concepts-and-workflow)
- [04 · AI Systems and Applications](#ai-ai-systems-and-applications)
- [05 · Choose the smallest workflow that can solve the task](#practice-choose-the-smallest-workflow-that-can-solve-the-task)
- [06 · What AI applications do and how their components fit together](#what-ai-applications-do-and-how-their-components-fit-together)
- [07 · 06 - AI Systems](#ai-06---ai-systems)
    - [7.1 · 06-AI-Systems/01-Methods-and-System-Types/02-RAG/README|RAG (Retrieval-Augmented Generation)]]](#ai-06-ai-systems01-methods-and-system-types02-ragreadmerag-retrieval-augmented-generation)
    - [7.2 · 06-AI-Systems/01-Methods-and-System-Types/03-Agents/README|AI Agents]]](#ai-06-ai-systems01-methods-and-system-types03-agentsreadmeai-agents)
    - [7.3 · 06-AI-Systems/01-Methods-and-System-Types/01-Prompt-Engineering/README|Prompt Engineering]]](#ai-06-ai-systems01-methods-and-system-types01-prompt-engineeringreadmeprompt-engineering)
- [08 · Prerequisites](#ai-prerequisites)
- [09 · Tools & Frameworks](#ai-tools--frameworks)
- [10 · Real-World Applications](#ai-real-world-applications)
- [11 · Artificial intelligence and classical methods](#ai-foundations-and-classical-methods)
    - [11.1 · AI Foundations and Classical AI](#ai-foundations-and-classical-methods-ai-foundations-and-classical-ai)
    - [11.2 · Artificial Intelligence](#ai-foundations-and-classical-methods-artificial-intelligence)
    - [11.3 · Choose how the system should decide](#ai-foundations-and-classical-methods-practice-choose-how-the-system-should-decide)
    - [11.4 · Artificial intelligence](#ai-artificial-intelligence)
    - [11.5 · Classical AI](#ai-foundations-and-classical-methods-classical-ai)
        - [11.5.1 · Search](#ai-foundations-and-classical-methods-search)
        - [11.5.2 · Planning](#ai-foundations-and-classical-methods-planning)
        - [11.5.3 · Reasoning](#ai-foundations-and-classical-methods-reasoning)
    - [11.6 · Choose the simplest viable approach to routing messages](#ai-foundations-and-classical-methods-practical-case)
- [12 · Agent Fundamentals](#agents-overview-agent-fundamentals)
    - [12.1 · Agent Fundamentals](#agents-overview-agent-fundamentals-agent-fundamentals)
- [13 · RAG Fundamentals](#rag-overview-rag-fundamentals)
    - [13.1 · RAG Fundamentals](#rag-overview-rag-fundamentals-rag-fundamentals)
- [14 · How search, ranking, and recommendations relate](#search-ranking-and-recommendations-overview-how-search-ranking-and-recommendations-relate)
    - [14.1 · How search, ranking, and recommendations relate](#search-ranking-and-recommendations-overview-how-search-ranking-and-recommendations-relate-how-search-ranking-and-recommendations-relate)
- [15 · Candidate retrieval, scoring, and evaluation](#search-ranking-and-recommendations-overview-candidate-retrieval-scoring-and-evaluation)
    - [15.1 · Candidate retrieval, scoring, and evaluation](#search-ranking-and-recommendations-overview-candidate-retrieval-scoring-and-evaluation-candidate-retrieval-scoring-and-evaluation)
- [16 · Prompt Engineering](#ai-prompt-engineering)
- [17 · Treat prompts as testable instructions](#practice-treat-prompts-as-testable-instructions)
- [18 · Prompt Design Principles](#prompt-design-principles)
- [19 · Few Shot Prompting](#few-shot-prompting)
- [20 · Chain of Thought Prompting](#chain-of-thought-prompting)
- [21 · Zero Shot Prompting](#zero-shot-prompting)
- [22 · Self Consistency](#self-consistency)
- [23 · Tree of Thoughts](#tree-of-thoughts)
- [24 · ReAct Prompting](#react-prompting)
- [25 · Prompt Optimization](#prompt-optimization)
- [26 · Extract invoice data into a constrained schema](#practical-case)
- [27 · Key Concepts](#ai-key-concepts)
    - [27.1 · prompt-fundamentals|Prompt Fundamentals]]](#ai-prompt-fundamentalsprompt-fundamentals)
    - [27.2 · zero-shot-prompting|Zero-Shot Prompting]]](#ai-zero-shot-promptingzero-shot-prompting)
    - [27.3 · few-shot-prompting|Few-Shot Prompting]]](#ai-few-shot-promptingfew-shot-prompting)
    - [27.4 · chain-of-thought|Chain-of-Thought (CoT)]]](#ai-chain-of-thoughtchain-of-thought-cot)
    - [27.5 · advanced-prompting|Advanced Prompting Techniques]]](#ai-advanced-promptingadvanced-prompting-techniques)
    - [27.6 · prompt-optimization|Prompt Optimization]]](#ai-prompt-optimizationprompt-optimization)
- [28 · Advanced Topics](#ai-advanced-topics)
- [29 · Common Pitfalls](#ai-common-pitfalls)
- [30 · Best Practices](#ai-best-practices)
- [31 · Retrieval Augmented Generation](#ai-retrieval-augmented-generation)
- [32 · Trace an answer back to its evidence](#practice-trace-an-answer-back-to-its-evidence)
- [33 · Vector Databases](#vector-databases)
    - [33.1 · Pinecone](#pinecone)
    - [33.2 · Weaviate](#weaviate)
    - [33.3 · Milvus](#milvus)
    - [33.4 · Chroma](#chroma)
    - [33.5 · FAISS](#faiss)
- [34 · Embedding Models](#embedding-models)
- [35 · Retrieval Strategies](#retrieval-strategies)
    - [35.1 · Dense Retrieval](#dense-retrieval)
    - [35.2 · Sparse Retrieval](#sparse-retrieval)
    - [35.3 · Hybrid Retrieval](#hybrid-retrieval)
    - [35.4 · Re Ranking](#re-ranking)
- [36 · Chunking Strategies](#chunking-strategies)
- [37 · Evaluation of RAG](#evaluation-of-rag)
- [38 · Document Ingestion Parsing and Metadata](#document-ingestion-parsing-and-metadata)
- [39 · Corpus Freshness Deletes and Access Control](#corpus-freshness-deletes-and-access-control)
- [40 · Query Rewriting and Metadata Filtering](#query-rewriting-and-metadata-filtering)
- [41 · Context Budget Citation and Abstention](#context-budget-citation-and-abstention)
- [42 · Evaluation Sets and Hard Negatives](#evaluation-sets-and-hard-negatives)
    - [42.1 · Retrieval Recall vs Answer Groundedness](#retrieval-recall-vs-answer-groundedness)
    - [42.2 · Citation Correctness and Unanswerable Questions](#citation-correctness-and-unanswerable-questions)
    - [42.3 · Regression Tests and Human Rubrics](#regression-tests-and-human-rubrics)
- [43 · Knowledge Base RAG Lab](#knowledge-base-rag-lab)
- [44 · Diagnose an answer quoted from last year's policy](#ai-diagnose-an-answer-quoted-from-last-years-policy)
- [45 · RAG (Retrieval-Augmented Generation)](#ai-rag-retrieval-augmented-generation)
- [46 · Key Concepts](#ai-key-concepts-2)
    - [46.1 · rag-architecture|RAG Architecture]]](#ai-rag-architecturerag-architecture)
    - [46.2 · vector-embeddings|Vector Embeddings]]](#ai-vector-embeddingsvector-embeddings)
    - [46.3 · chunking-strategies|Chunking Strategies]]](#ai-chunking-strategieschunking-strategies)
    - [46.4 · vector-databases|Vector Databases]]](#ai-vector-databasesvector-databases)
    - [46.5 · retrieval-methods|Retrieval Methods]]](#ai-retrieval-methodsretrieval-methods)
    - [46.6 · rag-evaluation|RAG Evaluation]]](#ai-rag-evaluationrag-evaluation)
- [47 · Advanced Techniques](#ai-advanced-techniques)
- [48 · Common Pitfalls](#ai-common-pitfalls-2)
- [49 · Best Practices](#ai-best-practices-2)
- [50 · AI Agents](#ai-ai-agents)
- [51 · Make a tool workflow observable and bounded](#practice-make-a-tool-workflow-observable-and-bounded)
- [52 · Single Agent Systems](#single-agent-systems)
    - [52.1 · ReAct Agents](#react-agents)
    - [52.2 · Tool Use](#tool-use)
    - [52.3 · Planning Agents](#planning-agents)
- [53 · Multi Agent Systems](#multi-agent-systems)
    - [53.1 · Agent Communication](#agent-communication)
    - [53.2 · Coordination](#coordination)
    - [53.3 · AutoGen](#autogen)
- [54 · Agent Memory](#agent-memory)
- [55 · Agent Frameworks](#agent-frameworks)
    - [55.1 · LangChain](#langchain)
    - [55.2 · LangGraph](#langgraph)
    - [55.3 · LlamaIndex](#llamaindex)
    - [55.4 · AutoGPT](#autogpt)
    - [55.5 · BabyAGI](#babyagi)
- [56 · Agent Evaluation](#agent-evaluation)
- [57 · Workflows vs Dynamic Planning](#workflows-vs-dynamic-planning)
- [58 · Tool Schemas Arguments and Result Validation](#tool-schemas-arguments-and-result-validation)
- [59 · State Checkpointing and Idempotent Actions](#state-checkpointing-and-idempotent-actions)
- [60 · Retry Timeout and Recovery Policies](#retry-timeout-and-recovery-policies)
- [61 · Permissions and Human Approval](#permissions-and-human-approval)
- [62 · Trace Based Evaluation](#trace-based-evaluation)
    - [62.1 · Task Success Tool Correctness and Cost](#task-success-tool-correctness-and-cost)
    - [62.2 · Failure Replay and Regression Cases](#failure-replay-and-regression-cases)
- [63 · Bounded Tool Workflow Lab](#bounded-tool-workflow-lab)
- [64 · Make a parcel investigation repeatable](#ai-make-a-parcel-investigation-repeatable)
- [65 · Key Concepts](#ai-key-concepts-3)
    - [65.1 · agent-architecture|Agent Architecture]]](#ai-agent-architectureagent-architecture)
    - [65.2 · agent-patterns|Agent Patterns]]](#ai-agent-patternsagent-patterns)
    - [65.3 · tool-use|Tool Use & Function Calling]]](#ai-tool-usetool-use--function-calling)
    - [65.4 · agent-memory|Agent Memory Systems]]](#ai-agent-memoryagent-memory-systems)
    - [65.5 · multi-agent-systems|Multi-Agent Systems]]](#ai-multi-agent-systemsmulti-agent-systems)
    - [65.6 · agent-planning|Planning & Reasoning]]](#ai-agent-planningplanning--reasoning)
- [66 · Advanced Topics](#ai-advanced-topics-2)
- [67 · Common Pitfalls](#ai-common-pitfalls-3)
- [68 · Best Practices](#ai-best-practices-3)
- [69 · LLM Applications](#ai-llm-applications)
- [70 · Evaluate a real task rather than fluency](#practice-evaluate-a-real-task-rather-than-fluency)
- [71 · Code Generation](#code-generation)
- [72 · Content Generation](#content-generation)
- [73 · Data Analysis](#data-analysis)
- [74 · Customer Support](#customer-support)
- [75 · Research Assistance](#research-assistance)
- [76 · Build a support draft that operators can verify](#ai-build-a-support-draft-that-operators-can-verify)
- [77 · Search Ranking and Recommendations](#ai-search-ranking-and-recommendations)
- [78 · Find whether retrieval or ranking failed](#practice-find-whether-retrieval-or-ranking-failed)
- [79 · Search and Ranking](#search-and-ranking)
    - [79.1 · Information Retrieval](#information-retrieval)
    - [79.2 · Search Engines](#search-engines)
    - [79.3 · Learning to Rank](#learning-to-rank)
    - [79.4 · Neural Ranking Models](#neural-ranking-models)
    - [79.5 · Indexing Inverted Indexes and BM25](#indexing-inverted-indexes-and-bm25)
    - [79.6 · Vector Similarity and Approximate Nearest Neighbors](#vector-similarity-and-approximate-nearest-neighbors)
    - [79.7 · Candidate Generation Reranking and Rank Fusion](#candidate-generation-reranking-and-rank-fusion)
    - [79.8 · Relevance Judgments Recall at K MRR and NDCG](#relevance-judgments-recall-at-k-mrr-and-ndcg)
    - [79.9 · Query Understanding and Search Error Analysis](#query-understanding-and-search-error-analysis)
- [80 · Recommendation Systems](#recommendation-systems)
    - [80.1 · Collaborative Filtering](#collaborative-filtering)
        - [80.1.1 · User Based](#user-based)
        - [80.1.2 · Item Based](#item-based)
        - [80.1.3 · Matrix Factorization](#matrix-factorization)
    - [80.2 · Content Based Filtering](#content-based-filtering)
    - [80.3 · Hybrid Methods](#hybrid-methods)
    - [80.4 · Deep Learning for RecSys](#deep-learning-for-recsys)
        - [80.4.1 · Neural Collaborative Filtering](#neural-collaborative-filtering)
        - [80.4.2 · Graph Neural Networks](#graph-neural-networks)
    - [80.5 · Evaluation Metrics](#evaluation-metrics)
    - [80.6 · Popularity Baselines and Cold Start](#popularity-baselines-and-cold-start)
    - [80.7 · Implicit Feedback Negative Sampling and Exposure Bias](#implicit-feedback-negative-sampling-and-exposure-bias)
    - [80.8 · Candidate Generation and Multi Stage Ranking](#candidate-generation-and-multi-stage-ranking)
    - [80.9 · Diversity Coverage and Long Term Utility](#diversity-coverage-and-long-term-utility)
    - [80.10 · Time Based Offline Evaluation and Online Experiments](#time-based-offline-evaluation-and-online-experiments)
    - [80.11 · Recommendation System Lab](#recommendation-system-lab)
- [81 · Find where a relevant item disappears](#ai-find-where-a-relevant-item-disappears)
- [82 · When to use prompting, retrieval, or a tool workflow](#when-to-use-prompting-retrieval-or-a-tool-workflow)
- [83 · Route a document assistant through evidence and actions](#ai-route-a-document-assistant-through-evidence-and-actions)

<a id="ai-start"></a>
## 01 · Start here

**An AI system combines models, data, rules and software to complete a useful task.** A model produces an output; the system decides how to collect inputs, check that output and use it.

| Need | Starting approach | Main limit to check |
|---|---|---|
| Fixed, explicit business rule | Rules or ordinary software | Exceptions and rule maintenance |
| Learn patterns from labeled records | Predictive ML | Generalization and available labels |
| Produce or transform content | Generative model | Unsupported or inconsistent output |
| Answer from a document collection | Retrieval-augmented generation (RAG) | Retrieval, permissions and evidence |
| Follow known steps | Explicit workflow | Failure handling between steps |
| Choose steps/tools from observations | Bounded agent loop | Control, cost and incorrect actions |
| Find/rank useful items | Search/recommendation pipeline | Candidate coverage, ranking and feedback bias |

Classical AI includes search, logic, planning and constraint solving. Machine learning learns from data; deep learning uses multilayer neural models. These approaches can work together. An LLM is one component, not a replacement for databases, permissions, tests or application logic.


<a id="ai-worked-process"></a>
## 02 · Follow one complete process

**Answer a staff question from an internal policy collection.** The system must find permitted evidence before writing an answer.

![A retrieval system checks relevance and permissions before generating a cited answer](../images/curriculum/06-AI-Systems/001-ai-grounded-rag.png)

| Step | Work | Check |
|---:|---|---|
| 1 | Parse and version documents | Keep source ID, revision, section and access metadata |
| 2 | Split into meaningful chunks | Preserve context without making every chunk huge |
| 3 | Build lexical/vector indexes | Embeddings and index configuration have versions |
| 4 | Retrieve candidates for the question | Measure whether the needed evidence is retrieved |
| 5 | Filter permissions and rerank relevance | Never send unauthorized content to generation |
| 6 | Generate using the supplied evidence | Ask for supported claims and source references |
| 7 | Check citations and answer | Referenced text must support the actual claim |
| 8 | Abstain or ask for clarification when needed | Do not fill missing evidence with a confident guess |

A correct-sounding answer can still cite the wrong passage. Evaluate retrieval separately from answer faithfulness, completeness and task success. Include unanswerable questions, conflicting versions and permission boundaries in the evaluation set.

![An agent observes tool results and continues only within explicit limits](../images/curriculum/06-AI-Systems/002-ai-bounded-agent-loop.png)

**An agent loop:** receive goal → select an allowed action → validate arguments → execute → inspect the actual result → stop or continue. Keep state, tool results and failures. Set step/time/cost limits; require the relevant authorization before an external action. A suggested tool call is not proof that the action succeeded.

| Framework concept | Role | What remains your responsibility |
|---|---|---|
| LangChain components | Connect models, tools and retrieval pieces | Data quality, contracts and task evaluation |
| LangGraph | Coordinate stateful workflows/agent execution | Correct state transitions and side-effect recovery |
| Other agent SDKs/frameworks | Tool orchestration and agent abstractions | Permissions, bounded behavior and observed outcomes |

Framework APIs change. Read the installed version's documentation before implementing examples. [LangGraph overview](https://langchain-ai.github.io/langgraph/) describes its orchestration role.

![Search and recommendation narrow candidates before ranking and measuring outcomes](../images/curriculum/06-AI-Systems/003-ai-search-ranking.png)

**Search and recommendation:** retrieve candidates first, apply eligibility rules, then rank. Candidate recall limits what a ranker can recover. Offline relevance measures and online user/business outcomes answer different questions. Account for position bias, cold start and feedback loops.


<a id="ai-ai-approaches-and-application-types"></a>
## 03 · AI approaches and application types

Artificial intelligence covers systems that reason, plan, predict, or act. Machine learning learns patterns from examples. Deep learning uses deep neural networks. Generative AI produces outputs such as text, images, and audio and can be part of a larger application.

| Approach | What it does | When it helps | Example |
| --- | --- | --- | --- |
| Classical search and planning | Explores choices using rules and a goal | States and actions can be described explicitly | Find a delivery route |
| Prompting | Gives a model instructions and context | The necessary evidence is already supplied | Extract invoice fields |
| Retrieval augmented generation | Retrieves source material before generating an answer | Answers depend on a document collection | Answer a policy question with citations |
| Agent workflow | Lets a model choose permitted tools or actions | A task needs several steps and external actions | Check a parcel and draft a support response |
| Search and recommendations | Retrieves and ranks useful items | A person needs help finding relevant items | Rank products for a query |

The definitions and comparisons belong here. The child notes teach the particular techniques, calculations, failure cases, and practical workflows.


<a id="ai-methods-and-system-types"></a>
### 3.1 · Methods and System Types

1. [Prompt engineering](AI-Systems.md).
2. [Retrieval augmented generation](AI-Systems.md).
3. [Agents](AI-Systems.md).
4. [LLM applications](AI-Systems.md).
5. [Search, ranking, and recommendations](AI-Systems.md).


<a id="ai-system-concepts-and-workflow"></a>
### 3.2 · System Concepts and Workflow

1. [System design and evaluation](AI-Systems.md).


<a id="ai-ai-systems-and-applications"></a>
## 04 · AI Systems and Applications




<a id="practice-choose-the-smallest-workflow-that-can-solve-the-task"></a>
## 05 · Choose the smallest workflow that can solve the task

A model is one station in a service desk. Some requests need a form, some need a reference lookup, and some need an approved action.


**Identify the job** → **Choose the workflow** → **Evaluate the outcome**

Summarize provided notes with a prompt, answer from approved policy with retrieval, and use a narrowly scoped tool only when the request requires an action. Compare each flow on reviewed examples.


| Situation | What to try |
| --- | --- |
| All evidence is in the input | Use a prompt and a clear output contract. |
| Facts live in a changing collection | Use retrieval and verify support for claims. |
| The task requires a real action | Use typed tools, policy checks, and approvals. |


<a id="what-ai-applications-do-and-how-their-components-fit-together"></a>
## 06 · What AI applications do and how their components fit together

![An AI application combines a model with a task contract, context selection, optional tools, and an evaluation loop. A returns assistant, for instance, receives a question, retrieves the relevant policy, drafts a citation-backed response, and hands uncertain cases to support. Design each boundary so you know which layer failed when a test case disappoints.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/003-what-ai-applications-do-and-how-their-components-fit-together.png)

An AI application combines a model with a task contract, context selection, optional tools, and an evaluation loop. A returns assistant, for instance, receives a question, retrieves the relevant policy, drafts a citation-backed response, and hands uncertain cases to support. Design each boundary so you know which layer failed when a test case disappoints.


<a id="ai-06---ai-systems"></a>
## 07 · 06 - AI Systems

**💙 AI Systems Section**
Building production AI systems using Large Language Models. Covers RAG, AI Agents, Prompt Engineering, and advanced LLM application patterns.

---


<a id="ai-06-ai-systems01-methods-and-system-types02-ragreadmerag-retrieval-augmented-generation"></a>
### 7.1 · 06-AI-Systems/01-Methods-and-System-Types/02-RAG/README|RAG (Retrieval-Augmented Generation)]]

Vector databases, semantic search, and retrieval-augmented generation systems


<a id="ai-06-ai-systems01-methods-and-system-types03-agentsreadmeai-agents"></a>
### 7.2 · 06-AI-Systems/01-Methods-and-System-Types/03-Agents/README|AI Agents]]

Building autonomous agents with tool use, memory, and multi-step reasoning


<a id="ai-06-ai-systems01-methods-and-system-types01-prompt-engineeringreadmeprompt-engineering"></a>
### 7.3 · 06-AI-Systems/01-Methods-and-System-Types/01-Prompt-Engineering/README|Prompt Engineering]]

Effective prompting techniques, few-shot learning, and prompt optimization

---


<a id="ai-prerequisites"></a>
## 08 · Prerequisites

From [Language models](../04-Deep-Learning/Deep-Learning.md#dl-language-models):
- Large Language Models fundamentals
- Transformer architecture
- Fine-tuning and inference

From [[05-NLP]]:
- Text embeddings
- NLP applications
- Tokenization

---


<a id="ai-tools--frameworks"></a>
## 09 · Tools & Frameworks

**LLM Frameworks:**
- **LangChain** - LLM application framework
- **LlamaIndex** - Data framework for LLMs
- **Haystack** - NLP framework with LLM support
- **Semantic Kernel** - Microsoft's LLM SDK

**Vector Databases:**
- **Pinecone** - Managed vector database
- **Weaviate** - Open-source vector search
- **ChromaDB** - Embedded vector database
- **FAISS** - Facebook's vector similarity search

**LLM APIs:**
- **OpenAI API** - GPT-4, GPT-3.5
- **Anthropic API** - Claude models
- **Cohere API** - Embeddings and generation
- **Hugging Face** - Open-source models

**Monitoring & Evaluation:**
- **LangSmith** - LangChain debugging
- **Weights & Biases** - Experiment tracking
- **Arize Phoenix** - LLM observability

---


<a id="ai-real-world-applications"></a>
## 10 · Real-World Applications

**✅ Production Use Cases**
- **Customer Support:** AI chatbots with knowledge bases
- **Document Q&A:** Question answering over private documents
- **Code Assistant:** AI-powered code generation and explanation
- **Research Assistant:** Automated literature review and summarization
- **Data Analysis:** Natural language to SQL/Python
- **Content Generation:** Blog posts, marketing copy, summaries

---


<a id="ai-foundations-and-classical-methods"></a>
## 11 · Artificial intelligence and classical methods




<a id="ai-foundations-and-classical-methods-ai-foundations-and-classical-ai"></a>
### 11.1 · AI Foundations and Classical AI




<a id="ai-foundations-and-classical-methods-artificial-intelligence"></a>
### 11.2 · Artificial Intelligence

One document for the AI overview and classical approaches to search, planning, and reasoning.


<a id="ai-foundations-and-classical-methods-practice-choose-how-the-system-should-decide"></a>
### 11.3 · Choose how the system should decide

A route planner combines a map, rules, and estimates. Different parts solve different problems.


**Represent** → **Choose a method** → **Evaluate**

To route a delivery, use a search algorithm over legal roads, a learned estimate of traffic delay, and a planning constraint for delivery time windows.


| Situation | What to try |
| --- | --- |
| Rules are explicit and stable | Start with rules or search. |
| Patterns vary with many inputs | Learn from representative examples. |
| Both constraints and uncertainty matter | Combine learned estimates with explicit checks. |


<a id="ai-artificial-intelligence"></a>
### 11.4 · Artificial intelligence

![AI covers systems that reason, plan, predict, or act toward a goal. A route planner can search explicit rules, a model can learn from examples, and an application can combine both. Choose the method by the decision and the kind of evidence available.](../images/curriculum/03-Artificial-Intelligence/003-artificial-intelligence.png)

> **Definition.** AI covers systems that reason, plan, predict, or act toward a goal. A route planner can search explicit rules, a model can learn from examples, and an application can combine both. Choose the method by the decision and the kind of evidence available.

→ machine learning → neural networks → modern generative AI


<a id="ai-foundations-and-classical-methods-classical-ai"></a>
### 11.5 · Classical AI

Classical AI represents states, rules, and goals explicitly. It works well when the environment is known and solutions must satisfy clear constraints, such as scheduling shifts. For noisy signals such as image labels, learning may be a better component. A hybrid system can learn a score and use explicit constraints to choose actions.


<a id="ai-foundations-and-classical-methods-search"></a>
#### 11.5.1 · Search

![Define the start state, legal moves, goal, and costs. Breadth-first search finds a path with the fewest edges on an unweighted graph. Dijkstra's algorithm finds minimum cost with nonnegative edges. A* prioritizes path cost plus a heuristic estimate of remaining cost.](../images/curriculum/03-Artificial-Intelligence/005-search.png)

Define the start state, legal moves, goal, and costs. Breadth-first search finds a path with the fewest edges on an unweighted graph. Dijkstra's algorithm finds minimum cost with nonnegative edges. A* prioritizes path cost plus a heuristic estimate of remaining cost. Check the heuristic assumptions before relying on optimality.

**Worked process — Uniform-cost search expands the cheapest known path first**

![Uniform-cost search expands the cheapest known path first. Edges A→B cost 1, A→C cost 4, B→C cost 2; start A, goal C. From A, tentative costs B=1 and C=4. Expand B next and update C to 1+2=3. The selected path A→B→C costs 3, beating direct A→C cost 4.](../images/curriculum/03-Artificial-Intelligence/009-search-worked-calculation.png)

Edges A→B cost 1, A→C cost 4, B→C cost 2; start A, goal C.

Maintain a priority queue by cumulative path cost. Expand the least-cost unsettled state and relax outgoing edges under nonnegative costs.

From A, tentative costs B=1 and C=4. Expand B next and update C to 1+2=3.

The selected path A→B→C costs 3, beating direct A→C cost 4.

**When this helps.** Useful when total path cost is the objective and the edge-cost assumptions hold.

**Check before applying.** Negative costs invalidate the usual uniform-cost guarantee. State revisits and stale queue entries need explicit handling.


<a id="ai-foundations-and-classical-methods-planning"></a>
#### 11.5.2 · Planning

![A plan is a sequence of actions whose preconditions hold and whose effects reach a goal. For a delivery, driving requires a loaded vehicle and changes its location. Plans based on deterministic effects need replanning or a separate policy when actions can fail or the world changes.](../images/curriculum/03-Artificial-Intelligence/006-planning.png)

A plan is a sequence of actions whose preconditions hold and whose effects reach a goal. For a delivery, driving requires a loaded vehicle and changes its location. Plans based on deterministic effects need replanning or a separate policy when actions can fail or the world changes.


<a id="ai-foundations-and-classical-methods-reasoning"></a>
#### 11.5.3 · Reasoning

![Represent known facts and use rules to derive consequences or check consistency. A rule engine explains which facts led to a conclusion. Its answer can still be wrong if the facts are incomplete or the rules miss exceptions. Use probabilistic reasoning when uncertain evidence is central to the task.](../images/curriculum/03-Artificial-Intelligence/007-reasoning.png)

Represent known facts and use rules to derive consequences or check consistency. A rule engine explains which facts led to a conclusion. Its answer can still be wrong if the facts are incomplete or the rules miss exceptions. Use probabilistic reasoning when uncertain evidence is central to the task.


<a id="ai-foundations-and-classical-methods-practical-case"></a>
### 11.6 · Choose the simplest viable approach to routing messages

![Situation. Start with deterministic routing for known account-status codes. For ambiguous text with labeled historical examples, test a classifier. Use generation for drafting a response only if the evidence and approval process can constrain what is sent. Reason through it. Measure abstention, misrouting, and operator load against a rules baseline, using a later set of tickets. Review disagreements from new products and languages independently. Verify. Document the human override and the fallback when confidence is low. Choose which stage needs rules, a learned decision, or an open-ended output based on the cost of correcting an error.](../images/curriculum/03-Artificial-Intelligence/008-practical-case.png)

Start with deterministic routing for known account-status codes. For ambiguous text with labeled historical examples, test a classifier. Use generation for drafting a response only if the evidence and approval process can constrain what is sent.

Measure abstention, misrouting, and operator load against a rules baseline, using a later set of tickets. Review disagreements from new products and languages independently.

Document the human override and the fallback when confidence is low. Choose which stage needs rules, a learned decision, or an open-ended output based on the cost of correcting an error.


<a id="agents-overview-agent-fundamentals"></a>
## 12 · Agent Fundamentals




<a id="agents-overview-agent-fundamentals-agent-fundamentals"></a>
### 12.1 · Agent Fundamentals

![An agent is a model-driven controller that can choose among permitted actions and use their results to decide what to do next. If a support request always follows three known steps, a fixed workflow is simpler to test. Use dynamic selection only where varied inputs actually require it.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/003-agent-fundamentals.png)

> **Definition.** An agent is a model-driven controller that can choose among permitted actions and use their results to decide what to do next. If a support request always follows three known steps, a fixed workflow is simpler to test. Use dynamic selection only where varied inputs actually require it.


<a id="rag-overview-rag-fundamentals"></a>
## 13 · RAG Fundamentals




<a id="rag-overview-rag-fundamentals-rag-fundamentals"></a>
### 13.1 · RAG Fundamentals

![Retrieval-augmented generation supplies task-specific evidence at inference time. Retrieve policy passages, select the relevant edition, then answer with supported claims and citations. It helps when sources change frequently or the generator needs private authorized context. It cannot guarantee correctness if retrieval misses the answer.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/003-rag-fundamentals.png)

<details class="note-animation">

![Animated progression. Query and filter. Find eligible policy documents using subject, effective date, and access rules. Retrieve and rank. Check whether the current clause reaches the context. Preserve its source ID. Answer or abstain. Support each policy claim with the retrieved passage, or report missing evidence.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/004-rag-fundamentals-animation.gif)


Retrieval-augmented generation supplies task-specific evidence at inference time. Retrieve policy passages, select the relevant edition, then answer with supported claims and citations. It helps when sources change frequently or the generator needs private authorized context. It cannot guarantee correctness if retrieval misses the answer.


<a id="search-ranking-and-recommendations-overview-how-search-ranking-and-recommendations-relate"></a>
## 14 · How search, ranking, and recommendations relate




<a id="search-ranking-and-recommendations-overview-how-search-ranking-and-recommendations-relate-how-search-ranking-and-recommendations-relate"></a>
### 14.1 · How search, ranking, and recommendations relate

![Search responds to an explicit query, while recommendations propose items from behavior or context. Both select candidates and rank a shortlist. Imagine a bookstore: search serves an exact title query, while recommendations suggest books a reader may enjoy. They share infrastructure but each has a different success definition.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/003-how-search-ranking-and-recommendations-relate.png)

Search responds to an explicit query, while recommendations propose items from behavior or context. Both select candidates and rank a shortlist. Imagine a bookstore: search serves an exact title query, while recommendations suggest books a reader may enjoy. They share infrastructure but each has a different success definition.


<a id="search-ranking-and-recommendations-overview-candidate-retrieval-scoring-and-evaluation"></a>
## 15 · Candidate retrieval, scoring, and evaluation




<a id="search-ranking-and-recommendations-overview-candidate-retrieval-scoring-and-evaluation-candidate-retrieval-scoring-and-evaluation"></a>
### 15.1 · Candidate retrieval, scoring, and evaluation

![A first-stage system retrieves hundreds from a large corpus, then a scorer orders the shortlist. Evaluate candidate recall before final rank quality. If 70 of 100 relevant items never reach the reranker, it cannot make full recall possible.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/004-candidate-retrieval-scoring-and-evaluation.png)

A first-stage system retrieves hundreds from a large corpus, then a scorer orders the shortlist. Evaluate candidate recall before final rank quality. If 70 of 100 relevant items never reach the reranker, it cannot make full recall possible.


<a id="ai-prompt-engineering"></a>
## 16 · Prompt Engineering

**💙 Effective Communication with LLMs**
The art and science of crafting prompts to get desired outputs from language models. Learn zero-shot, few-shot, chain-of-thought, and advanced prompting techniques.

---


<a id="practice-treat-prompts-as-testable-instructions"></a>
## 17 · Treat prompts as testable instructions

A good work order describes the input, desired output, and what to do when information is missing.


**Specify** → **Demonstrate** → **Test**

Ask a model to extract rent and currency into a defined schema. Test a normal listing, conflicting prices, and missing currency. If unsupported values appear, require a null and verify the output separately.


| Situation | What to try |
| --- | --- |
| Output fields vary | Give a schema and validate it outside the model. |
| Task language is ambiguous | Add concrete examples and a fallback. |
| Needed facts are missing | Provide authorized context or allow abstention. |


<a id="prompt-design-principles"></a>
## 18 · Prompt Design Principles

![State the task, provide bounded context, describe the output contract, and define what to do when evidence is absent. For invoice extraction specify currency, decimal conventions, permitted keys, and null for unreadable values. Validate the returned schema and audit a sample against the source.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/01-Prompt-Engineering/003-prompt-design-principles.png)

State the task, provide bounded context, describe the output contract, and define what to do when evidence is absent. For invoice extraction specify currency, decimal conventions, permitted keys, and null for unreadable values. Validate the returned schema and audit a sample against the source.


<a id="few-shot-prompting"></a>
## 19 · Few Shot Prompting

![Few-shot prompting adds representative examples of inputs and outputs. Include at least one difficult boundary case, such as a missing amount that must map to null. Avoid examples pulled from your final test set or a series of near-duplicates that teaches a fragile shortcut.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/01-Prompt-Engineering/004-few-shot-prompting.png)

Few-shot prompting adds representative examples of inputs and outputs. Include at least one difficult boundary case, such as a missing amount that must map to null. Avoid examples pulled from your final test set or a series of near-duplicates that teaches a fragile shortcut.


<a id="chain-of-thought-prompting"></a>
## 20 · Chain of Thought Prompting

![Ask for a concise, checkable explanation, calculation, or supporting evidence when you need auditability. For a total, require the line items and final sum rather than hidden reasoning. Validate observable steps independently because a plausible explanation can accompany an incorrect answer.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/01-Prompt-Engineering/005-chain-of-thought-prompting.png)

Ask for a concise, checkable explanation, calculation, or supporting evidence when you need auditability. For a total, require the line items and final sum rather than hidden reasoning. Validate observable steps independently because a plausible explanation can accompany an incorrect answer.


<a id="zero-shot-prompting"></a>
## 21 · Zero Shot Prompting

![Zero-shot prompts use an instruction and task input without worked examples. This is a cheap baseline for clear tasks with familiar conventions, such as cleaning a formatting pattern. Add examples when held-out failures reveal an ambiguity or an unusual schema.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/01-Prompt-Engineering/006-zero-shot-prompting.png)

Zero-shot prompts use an instruction and task input without worked examples. This is a cheap baseline for clear tasks with familiar conventions, such as cleaning a formatting pattern. Add examples when held-out failures reveal an ambiguity or an unusual schema.


<a id="self-consistency"></a>
## 22 · Self Consistency

![Run multiple independent attempts and aggregate their observable answers, such as a majority vote over normalized labels. This can improve robustness when errors are varied. It costs more and can amplify a systematic misconception, so compare against a single response and measure agreement versus correctness.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/01-Prompt-Engineering/007-self-consistency.png)

Run multiple independent attempts and aggregate their observable answers, such as a majority vote over normalized labels. This can improve robustness when errors are varied. It costs more and can amplify a systematic misconception, so compare against a single response and measure agreement versus correctness.

**Worked process — Repeated candidates need a defined aggregation and truth check**

![Repeated candidates need a defined aggregation and truth check. Five generated candidates yield answers A,A,B,A,C. Counts are A=3, B=1, C=1. Majority selects A with vote share 3/5=.6. The vote share describes agreement in this sample. Check whether selected A is actually correct on a held-out task set.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/01-Prompt-Engineering/012-self-consistency-worked-calculation.png)

Five generated candidates yield answers A,A,B,A,C.

Generate candidates with a controlled sampling setup, normalize their answer representation, aggregate under a specified voting rule, then evaluate against known outcomes.

Counts are A=3, B=1, C=1. Majority selects A with vote share 3/5=.6.

The vote share describes agreement in this sample. Check whether selected A is actually correct on a held-out task set.

**When this helps.** Useful when multiple candidate paths improve the task under a measured generation budget.

**Check before applying.** Correlated errors can make all candidates agree on a wrong answer. More samples increase cost and latency.


<a id="tree-of-thoughts"></a>
## 23 · Tree of Thoughts

![Explore a bounded set of candidate solutions, score them against explicit checks, and keep the strongest candidates. A schedule-planning application can generate three feasible schedules and select the cheapest one after a deterministic constraint check. Avoid excessive branching when the task has a straightforward algorithm.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/01-Prompt-Engineering/008-tree-of-thoughts.png)

Explore a bounded set of candidate solutions, score them against explicit checks, and keep the strongest candidates. A schedule-planning application can generate three feasible schedules and select the cheapest one after a deterministic constraint check. Avoid excessive branching when the task has a straightforward algorithm.


<a id="react-prompting"></a>
## 24 · ReAct Prompting

![A tool-using prompt can alternate decisions with observations supplied by allowed tools. Provide a strict schema, use read-only tools where possible, and place a limit on steps and cost. Ask for a concise task result and supporting evidence rather than a private reasoning trace.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/01-Prompt-Engineering/009-react-prompting.png)

A tool-using prompt can alternate decisions with observations supplied by allowed tools. Provide a strict schema, use read-only tools where possible, and place a limit on steps and cost. Ask for a concise task result and supporting evidence rather than a private reasoning trace.


<a id="prompt-optimization"></a>
## 25 · Prompt Optimization

![Version prompts and measure them on a representative held-out set. Compare correctness, schema pass rate, abstention, cost, and latency against the previous version. Change one element at a time when diagnosing a failure and reserve final test examples for comparison after the prompt is fixed.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/01-Prompt-Engineering/010-prompt-optimization.png)

Version prompts and measure them on a representative held-out set. Compare correctness, schema pass rate, abstention, cost, and latency against the previous version. Change one element at a time when diagnosing a failure and reserve final test examples for comparison after the prompt is fixed.


<a id="practical-case"></a>
## 26 · Extract invoice data into a constrained schema

![Situation. Ask for invoice date, currency, tax, and total as typed fields. Supply a missing-field policy and a valid example with ambiguous currency. Separate document content from the task directions. Reason through it. Validate type, currency code, and totals downstream. A schema-conformant result can still be numerically wrong. Test printed text reading 120 total and 20 tax, plus a case where the total is absent. Verify. Version the prompt and compare against a locked set with accuracy by field and false fill rate. A shorter prompt with deterministic validation may beat several pages of instructions.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/01-Prompt-Engineering/011-practical-case.png)

Ask for invoice date, currency, tax, and total as typed fields. Supply a missing-field policy and a valid example with ambiguous currency. Separate document content from the task directions.

Validate type, currency code, and totals downstream. A schema-conformant result can still be numerically wrong. Test printed text reading 120 total and 20 tax, plus a case where the total is absent.

Version the prompt and compare against a locked set with accuracy by field and false fill rate. A shorter prompt with deterministic validation may beat several pages of instructions.


<a id="ai-key-concepts"></a>
## 27 · Key Concepts




<a id="ai-prompt-fundamentalsprompt-fundamentals"></a>
### 27.1 · prompt-fundamentals|Prompt Fundamentals]]

**💙 Anatomy of a Good Prompt**
A well-structured prompt has clear instructions, context, examples (optional), and output format specification.

**Prompt Structure:**
```mermaid
graph TD
    A[Effective Prompt] --> B[Role/Context]
    A --> C[Clear Instructions]
    A --> D[Examples Optional]
    A --> E[Output Format]
    A --> F[Constraints]
```

**Components:**

1. **Role/Context**
   - Set the model's perspective
   - "You are an expert data scientist..."
   - Provides framing for the task

2. **Task Instructions**
   - Clear, specific, unambiguous
   - "Classify the sentiment as positive, negative, or neutral"
   - Avoid vague requests

3. **Examples (Few-Shot)**
   - Show desired input-output pairs
   - 1-5 examples typically enough
   - Use diverse, representative cases

4. **Output Format**
   - Specify desired format (JSON, markdown, bullet points)
   - Helps with parsing and consistency
   - Example: "Return answer as JSON: {\"sentiment\": \"...\", \"confidence\": 0.95}"

5. **Constraints**
   - Length limits, tone, what to avoid
   - "Answer in 2-3 sentences"
   - "Use simple language for a 10-year-old"

---


<a id="ai-zero-shot-promptingzero-shot-prompting"></a>
### 27.2 · zero-shot-prompting|Zero-Shot Prompting]]

**💙 No Examples Needed**
Relying on model's pre-trained knowledge without providing examples. Works for common, well-defined tasks.

**When Zero-Shot Works:**
- Simple, common tasks (classification, summarization)
- Clear, unambiguous instructions
- Powerful models (GPT-4, Claude)

**Example:**
```
Task: Classify the sentiment of the following review.
Review: "This product exceeded my expectations! Great quality."
Sentiment:
```

**💡 Zero-Shot Best Practices**
- Be extremely clear and specific
- Define all terms and categories
- Specify output format explicitly
- Test with edge cases

---


<a id="ai-few-shot-promptingfew-shot-prompting"></a>
### 27.3 · few-shot-prompting|Few-Shot Prompting]]

**💙 Learning from Examples**
Providing input-output examples to demonstrate the task pattern. Significantly improves performance on complex tasks.

**Few-Shot Pattern:**
```mermaid
graph LR
    A[Example 1] --> B[Example 2]
    B --> C[Example 3]
    C --> D[Actual Query]
    D --> E[Model Output]
```

**Example:**
```
Classify entities in the text as PERSON, LOCATION, or ORGANIZATION.

Text: "Steve Jobs founded Apple in Cupertino."
Entities: Steve Jobs (PERSON), Apple (ORGANIZATION), Cupertino (LOCATION)

Text: "Microsoft CEO Satya Nadella spoke at the Seattle conference."
Entities: Microsoft (ORGANIZATION), Satya Nadella (PERSON), Seattle (LOCATION)

Text: "Barack Obama visited Paris last week."
Entities:
```

**Few-Shot Guidelines:**
- **Number:** 2-5 examples usually optimal
- **Diversity:** Cover different cases and edge cases
- **Format consistency:** Keep format identical across examples
- **Order:** Sometimes order matters (put similar examples near query)

**✅ When to Use Few-Shot**
- Complex or nuanced tasks
- Custom output formats
- Domain-specific terminology
- When zero-shot performance is insufficient

---


<a id="ai-chain-of-thoughtchain-of-thought-cot"></a>
### 27.4 · chain-of-thought|Chain-of-Thought (CoT)]]

**💙 Reasoning Step-by-Step**
Prompting the model to show its reasoning process before giving the final answer. Dramatically improves complex reasoning tasks.

**CoT Flow:**
```mermaid
graph LR
    A[Problem] --> B[Step 1: Reasoning]
    B --> C[Step 2: Reasoning]
    C --> D[Step 3: Reasoning]
    D --> E[Final Answer]
```

**Zero-Shot CoT (Simplest):**
```
Question: Roger has 5 tennis balls. He buys 2 more cans of tennis balls. 
Each can has 3 tennis balls. How many tennis balls does he have now?

Let's think step by step:
```

**Few-Shot CoT (Best Performance):**
```
Question: Mary has 3 apples. She buys 2 more. How many does she have?
Answer: Let's think step by step.
1. Mary starts with 3 apples
2. She buys 2 more
3. 3 + 2 = 5
Therefore, Mary has 5 apples.

Question: Roger has 5 tennis balls. He buys 2 more cans. Each can has 3 balls. How many does he have now?
Answer: Let's think step by step.
```

**When CoT Helps:**
- Math word problems
- Multi-hop reasoning
- Logic puzzles
- Complex decision-making

**💡 CoT Variants**
- **Zero-Shot CoT:** Add "Let's think step by step"
- **Few-Shot CoT:** Show reasoning in examples
- **Self-Consistency:** Generate multiple CoT, pick most common answer
- **Tree of Thoughts:** Explore multiple reasoning paths

---


<a id="ai-advanced-promptingadvanced-prompting-techniques"></a>
### 27.5 · advanced-prompting|Advanced Prompting Techniques]]

**💙 Beyond Basic Prompts**
Sophisticated prompting strategies for complex tasks and better reliability.

**Advanced Techniques:**

**1. Role Prompting:**
```
You are an expert SQL developer with 10 years of experience in database optimization.
Your task is to write an efficient query that...
```
- Sets expertise level and perspective
- Improves quality for specialized tasks

**2. Structured Output:**
```
Return your answer as JSON with the following schema:
{
  "summary": "Brief summary",
  "key_points": ["point1", "point2"],
  "confidence": 0.95
}
```
- Ensures parseable outputs
- Critical for programmatic use

**3. Constraints and Guardrails:**
```
Rules:
- Do not make up information
- If uncertain, say "I don't know"
- Cite sources when available
- Keep responses under 100 words
```

**4. Multi-Step Prompts:**
```
Step 1: Analyze the problem
Step 2: List possible solutions
Step 3: Evaluate each solution
Step 4: Recommend the best solution with justification
```

**5. Self-Critique:**
```
First, provide your answer.
Then, critique your answer for potential issues.
Finally, provide an improved answer based on your critique.
```

---


<a id="ai-prompt-optimizationprompt-optimization"></a>
### 27.6 · prompt-optimization|Prompt Optimization]]

**💙 Iterative Improvement**
Systematically improving prompts through testing, analysis, and refinement.

**Optimization Cycle:**
```mermaid
graph TD
    A[Initial Prompt] --> B[Test on Examples]
    B --> C[Analyze Failures]
    C --> D[Refine Prompt]
    D --> E[Test Again]
    E --> F{Good Enough?}
    F -->|No| C
    F -->|Yes| G[Deploy]
```

**Optimization Strategies:**

1. **Add Examples**
   - Include edge cases in few-shot
   - Cover failure modes

2. **Clarify Instructions**
   - Remove ambiguity
   - Define terms explicitly
   - Add constraints

3. **Adjust Format**
   - Specify output structure
   - Add delimiters, markers
   - Use JSON schema

4. **Add Reasoning Steps**
   - Request chain-of-thought
   - Break into sub-tasks

5. **Test Systematically**
   - Build evaluation set
   - Track metrics (accuracy, consistency)
   - A/B test variations

**💡 Optimization Tools**
- **Promptfoo:** Prompt testing framework
- **LangSmith:** LangChain evaluation
- **Weights & Biases:** Experiment tracking
- **Manual review:** Still essential

---


<a id="ai-advanced-topics"></a>
## 28 · Advanced Topics

**🔮 Prompt Compression**
Reducing token usage while maintaining quality:
- Remove verbose examples
- Use abbreviations
- Compress with specialized models
- Critical for long contexts

**🔮 Adversarial Prompting**
Testing robustness against edge cases:
- Injection attacks
- Contradictory instructions
- Malformed inputs
- Safety testing

**🔮 Automatic Prompt Engineering**
Using AI to generate/optimize prompts:
- **DSPy:** Programmatic prompt optimization
- **APE (Automatic Prompt Engineer):** LLM generates prompts
- **Gradient-based:** Optimize prompts like model weights

**🔮 Meta-Prompting**
LLM generates prompts for other LLMs:
- Describe task, LLM writes prompt
- Iterative refinement
- Better than manual sometimes

---


<a id="ai-common-pitfalls"></a>
## 29 · Common Pitfalls

**⚠️ Vague Instructions**
- **Problem:** "Summarize this" - how long? what style?
- **Solution:** "Summarize in 3 bullet points, technical audience"

**⚠️ Too Many Instructions**
- **Problem:** Overloading prompt with rules
- **Solution:** Prioritize key instructions, use examples

**⚠️ Inconsistent Examples**
- **Problem:** Few-shot examples vary in format
- **Solution:** Use identical structure across all examples

**⚠️ Not Testing Edge Cases**
- **Problem:** Prompt works on happy path only
- **Solution:** Test with empty input, long input, malformed data

---


<a id="ai-best-practices"></a>
## 30 · Best Practices

**💡 Prompt Design Principles**
- **Be specific:** Clear, concrete instructions
- **Provide context:** Background info, role, purpose
- **Show, don't tell:** Use examples when possible
- **Specify format:** JSON, bullet points, etc.
- **Iterate:** Test and refine continuously

**💡 Common Patterns**
- **Classification:** Few-shot with all classes shown
- **Extraction:** Specify output format (JSON), show examples
- **Generation:** Set tone/style, give constraints
- **Reasoning:** Use chain-of-thought
- **Summarization:** Specify length and key points

**💡 Testing Strategy**
- Create evaluation dataset (20-50 examples)
- Cover edge cases (empty, long, ambiguous)
- Measure accuracy/quality metrics
- Compare prompt variations (A/B test)
- Review failures manually

---


<a id="ai-retrieval-augmented-generation"></a>
## 31 · Retrieval Augmented Generation




<a id="practice-trace-an-answer-back-to-its-evidence"></a>
## 32 · Trace an answer back to its evidence

RAG is an open-book test. Finding the right page and reasoning from it are separate skills.


**Index authorized sources** → **Retrieve evidence** → **Answer or abstain**

For a question about late fees, label the paragraph supporting the answer. Test whether retrieval returns it, then whether the answer states only what the paragraph supports. Include an unanswerable case.


| Situation | What to try |
| --- | --- |
| The passage never arrives | Fix ingestion, chunking, or candidate retrieval. |
| The right passage is low in the list | Check ranking and context budget. |
| The answer ignores correct evidence | Improve synthesis or enforce a clearer fallback. |


<a id="vector-databases"></a>
## 33 · Vector Databases

A vector index accelerates nearest-neighbor search over embeddings. A database may also provide metadata filters, persistence, and updates. Benchmark recall against exact search and record latency, resource use, and adherence to source permissions.


<a id="pinecone"></a>
### 33.1 · Pinecone

![Pinecone is a managed vector database option. Evaluate it when operational ownership of indexes should be minimized, and compare filtering semantics, deletion freshness, data residency, price, and migration effort against project needs.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/006-pinecone.png)

Pinecone is a managed vector database option. Evaluate it when operational ownership of indexes should be minimized, and compare filtering semantics, deletion freshness, data residency, price, and migration effort against project needs.


<a id="weaviate"></a>
### 33.2 · Weaviate

![Weaviate is a vector database option for searchable objects and metadata. Consider it when document properties and multiple query styles are important. Verify how filters interact with ranking and reproduce benchmarks against the same embedding model and corpus.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/007-weaviate.png)

Weaviate is a vector database option for searchable objects and metadata. Consider it when document properties and multiple query styles are important. Verify how filters interact with ranking and reproduce benchmarks against the same embedding model and corpus.


<a id="milvus"></a>
### 33.3 · Milvus

![Milvus is a vector database designed for similarity search at scale. Select index settings empirically by measuring approximate recall, indexing cost, and latency at expected traffic. Test update and deletion behavior for the ingestion contract.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/008-milvus.png)

Milvus is a vector database designed for similarity search at scale. Select index settings empirically by measuring approximate recall, indexing cost, and latency at expected traffic. Test update and deletion behavior for the ingestion contract.


<a id="chroma"></a>
### 33.4 · Chroma

![Chroma can be useful for a contained prototype or embedding-backed document collection. Evaluate persistence, backups, synchronization, and deployment requirements before treating a prototype as production ready.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/009-chroma.png)

Chroma can be useful for a contained prototype or embedding-backed document collection. Evaluate persistence, backups, synchronization, and deployment requirements before treating a prototype as production ready.


<a id="faiss"></a>
### 33.5 · FAISS

![FAISS provides similarity-search algorithms and indexes. Use it when you control the surrounding persistence and authorization design. An index library alone does not implement a document store, access control, or a source freshness workflow.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/010-faiss.png)

FAISS provides similarity-search algorithms and indexes. Use it when you control the surrounding persistence and authorization design. An index library alone does not implement a document store, access control, or a source freshness workflow.


<a id="embedding-models"></a>
## 34 · Embedding Models

![An embedding model maps a passage or query to a vector. Match training language and domain to the corpus, and respect query/document formatting conventions. Evaluate nearest neighbors for rare names, negations, domain abbreviations, and out-of-language inputs.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/011-embedding-models.png)

An embedding model maps a passage or query to a vector. Match training language and domain to the corpus, and respect query/document formatting conventions. Evaluate nearest neighbors for rare names, negations, domain abbreviations, and out-of-language inputs.


<a id="retrieval-strategies"></a>
## 35 · Retrieval Strategies

Select retrieval based on what cues distinguish the desired passage. Lexical scores handle exact terms and identifiers, while vector similarity helps with paraphrases. Compare their candidate-level recall before tuning generation.


<a id="dense-retrieval"></a>
### 35.1 · Dense Retrieval

![Dense retrieval searches by semantic vector similarity. It can recover a passage when a question and source use different wording. Rare codes, precise numbers, and negation can still require lexical retrieval and validation.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/013-dense-retrieval.png)

Dense retrieval searches by semantic vector similarity. It can recover a passage when a question and source use different wording. Rare codes, precise numbers, and negation can still require lexical retrieval and validation.

**Worked process — Dense retrieval ranks vectors after a defined similarity calculation**

![Dense retrieval ranks vectors after a defined similarity calculation. Query=(1,1); document A=(1,0), B=(1,1), C=(−1,0). Cosines: A=.707107, B=1, C=−.707107. Top-1 returns B. If B is an outdated or inaccessible policy, metadata filtering must change eligibility before answering.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/029-dense-retrieval-worked-calculation.png)

Query=[1,1]; document A=[1,0], B=[1,1], C=[−1,0].

Encode query and documents using compatible models, normalize if the metric requires it, filter eligible documents, then search.

Cosines: A=.707107, B=1, C=−.707107.

Top-1 returns B. If B is an outdated or inaccessible policy, metadata filtering must change eligibility before answering.

**When this helps.** Evaluate retrieval recall on known evidence documents before tuning answer style.

**Check before applying.** Approximate search can return a different candidate set from exact search. Similarity alone does not establish source validity or answer support.


<a id="sparse-retrieval"></a>
### 35.2 · Sparse Retrieval

![Sparse retrieval compares weighted token matches, often with BM25. It handles distinctive names and versions efficiently. It can miss synonyms or paraphrases, so examine retrieval errors by query type.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/014-sparse-retrieval.png)

Sparse retrieval compares weighted token matches, often with BM25. It handles distinctive names and versions efficiently. It can miss synonyms or paraphrases, so examine retrieval errors by query type.


<a id="hybrid-retrieval"></a>
### 35.3 · Hybrid Retrieval

![Hybrid retrieval combines lexical and dense candidate sets. A fusion rule can aggregate ranks without assuming scores share the same scale. Compare with each component alone on a held-out query set and cap the candidate budget.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/015-hybrid-retrieval.png)

Hybrid retrieval combines lexical and dense candidate sets. A fusion rule can aggregate ranks without assuming scores share the same scale. Compare with each component alone on a held-out query set and cap the candidate budget.


<a id="re-ranking"></a>
### 35.4 · Re Ranking

![A reranker scores a small retrieved shortlist using more query–passage interaction than the first stage. It can improve early precision but cannot recover omitted documents. Measure candidate recall first, then report quality gain versus added latency.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/016-re-ranking.png)

A reranker scores a small retrieved shortlist using more query–passage interaction than the first stage. It can improve early precision but cannot recover omitted documents. Measure candidate recall first, then report quality gain versus added latency.

If lexical retrieval returns a policy about renewal and another about refunds, a reranker can reorder them for a question about refund dates. Compare recall before reranking and precision among the few passages sent to the model. Check hard negatives that repeat the query words while referring to a different date or product.


<a id="chunking-strategies"></a>
## 36 · Chunking Strategies

![Source. The section heading defines which employees are eligible. Two lines below it describe one exception. Fixed character chunk. A boundary between heading and exception can produce a retrieved passage that says 'except in this case' with no subject. Structure-aware chunk. Carry the heading and effective date into relevant chunks. Check retrieval for the definition and the exception on a labeled question.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/017-chunking-strategies.png)

Split documents along semantic boundaries while keeping headings, definitions, and source references. Small chunks improve focus but may lose context, while large chunks eat the prompt budget. Try overlapping by a limited amount and measure retrieval on questions that cross a section boundary.

A leave policy has a definition in a heading and a two-line eligibility exception below it. Fixed character chunks can separate the exception from its subject. Compare heading-aware chunks that carry the title as metadata against fixed-size chunks. Measure whether both the definition and exception appear in retrieved context before comparing generated answers.


<a id="evaluation-of-rag"></a>
## 37 · Evaluation of RAG

![Verify ingestion → measure evidence retrieval → check claim-level support and citations → measure abstention and latency. A single answer-quality score cannot tell whether a poor answer arose from missing evidence or misuse of good evidence.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/018-evaluation-of-rag.png)

Verify ingestion → measure evidence retrieval → check claim-level support and citations → measure abstention and latency. A single answer-quality score cannot tell whether a poor answer arose from missing evidence or misuse of good evidence.


<a id="document-ingestion-parsing-and-metadata"></a>
## 38 · Document Ingestion Parsing and Metadata

![Keep stable source IDs, document versions, timestamps, headings, and access metadata from parsing through indexing. Extract tables and scanned text deliberately. Test reconstruction from retrieved IDs back to their source locations, including updates and deletes.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/019-document-ingestion-parsing-and-metadata.png)

Keep stable source IDs, document versions, timestamps, headings, and access metadata from parsing through indexing. Extract tables and scanned text deliberately. Test reconstruction from retrieved IDs back to their source locations, including updates and deletes.


<a id="corpus-freshness-deletes-and-access-control"></a>
## 39 · Corpus Freshness Deletes and Access Control

![Treat source changes and access changes as part of synchronization. Re-index new versions and remove obsolete postings and cached snippets. Authorize retrieval and final source presentation for the current user scope rather than relying on the generator to withhold restricted evidence.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/020-corpus-freshness-deletes-and-access-control.png)

Treat source changes and access changes as part of synchronization. Re-index new versions and remove obsolete postings and cached snippets. Authorize retrieval and final source presentation for the current user scope rather than relying on the generator to withhold restricted evidence.


<a id="query-rewriting-and-metadata-filtering"></a>
## 40 · Query Rewriting and Metadata Filtering

![A rewrite can resolve conversational references or expand abbreviations, but it may invent intent. Keep the original query and compare both on difficult cases. Use metadata filters only when the filter is supported by the request or policy and verify their effect on recall.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/021-query-rewriting-and-metadata-filtering.png)

A rewrite can resolve conversational references or expand abbreviations, but it may invent intent. Keep the original query and compare both on difficult cases. Use metadata filters only when the filter is supported by the request or policy and verify their effect on recall.


<a id="context-budget-citation-and-abstention"></a>
## 41 · Context Budget Citation and Abstention

![Reserve context for instructions, evidence, and the response. Deduplicate near-identical passages and preserve evidence locations. When available passages do not support the requested fact, explicitly abstain or ask for the missing constraint.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/022-context-budget-citation-and-abstention.png)

Reserve context for instructions, evidence, and the response. Deduplicate near-identical passages and preserve evidence locations. When available passages do not support the requested fact, explicitly abstain or ask for the missing constraint.

**Worked process — A context budget constrains how much retrieved evidence fits**

![A context budget constrains how much retrieved evidence fits. Context limit=4096 tokens; instructions=500, query=100, output reserve=700. Evidence budget=4096−500−100−700=2796. Four 800-token chunks require 3200 and exceed it by 404. Select, shorten, or re-chunk evidence while preserving its source association. The selected passages must still support the question.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/030-context-budget-citation-and-abstention-worked-calculation.png)

Context limit=4096 tokens; instructions=500, query=100, output reserve=700.

Account for every input component under the actual tokenizer, reserve the allowed output length, and pack eligible evidence within the remaining budget.

Evidence budget=4096−500−100−700=2796. Four 800-token chunks require 3200 and exceed it by 404.

Select, shorten, or re-chunk evidence while preserving its source association. The selected passages must still support the question.

**When this helps.** Use token accounting together with evidence coverage and citation checks.

**Check before applying.** Tokenizer counts and provider accounting can differ. Treat these as explicit hypothetical numbers and measure the actual serialized request.


<a id="evaluation-sets-and-hard-negatives"></a>
## 42 · Evaluation Sets and Hard Negatives

Include answerable, ambiguous, and unanswerable questions. Hard negatives should look plausible but differ in a meaningful detail, such as a policy from another edition or region. Keep evaluation cases isolated from prompt tuning and examples.


<a id="retrieval-recall-vs-answer-groundedness"></a>
### 42.1 · Retrieval Recall vs Answer Groundedness

![Retrieval recall asks whether the gold evidence appeared in the shortlist. Groundedness asks whether answer claims are supported by the supplied evidence. High retrieval recall with low groundedness suggests changing context assembly or verification before replacing the index.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/024-retrieval-recall-vs-answer-groundedness.png)

Retrieval recall asks whether the gold evidence appeared in the shortlist. Groundedness asks whether answer claims are supported by the supplied evidence. High retrieval recall with low groundedness suggests changing context assembly or verification before replacing the index.


<a id="citation-correctness-and-unanswerable-questions"></a>
### 42.2 · Citation Correctness and Unanswerable Questions

![Verify that each citation points to the exact passage that supports the claim. Test unanswerable cases separately and require a clear explanation of missing evidence. Do not grant credit merely for a citation formatted like a real reference.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/025-citation-correctness-and-unanswerable-questions.png)

Verify that each citation points to the exact passage that supports the claim. Test unanswerable cases separately and require a clear explanation of missing evidence. Do not grant credit merely for a citation formatted like a real reference.


<a id="regression-tests-and-human-rubrics"></a>
### 42.3 · Regression Tests and Human Rubrics

![Use a human rubric for correctness, evidence coverage, citation accuracy, and abstention. Save failures as regression cases and review evaluator drift. Report uncertainty where reviewers disagree instead of converting judgment into spurious precision.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/026-regression-tests-and-human-rubrics.png)

Use a human rubric for correctness, evidence coverage, citation accuracy, and abstention. Save failures as regression cases and review evaluator drift. Report uncertainty where reviewers disagree instead of converting judgment into spurious precision.


<a id="knowledge-base-rag-lab"></a>
## 43 · Knowledge Base RAG Lab

![Build a small policy corpus with versioned documents and one edited or removed page. Write a gold evidence list for each question, compare sparse and dense retrieval, and then score citation correctness and abstention. The most useful deliverable is a table of misses classified by component.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/027-knowledge-base-rag-lab.png)

Build a small policy corpus with versioned documents and one edited or removed page. Write a gold evidence list for each question, compare sparse and dense retrieval, and then score citation correctness and abstention. The most useful deliverable is a table of misses classified by component.


<a id="ai-diagnose-an-answer-quoted-from-last-years-policy"></a>
## 44 · Diagnose an answer quoted from last year's policy

![Situation. Index each document with title, effective date, source ID, and access metadata. For a dated policy question, filter eligible versions and then compare lexical and semantic retrieval on the same questions. Reason through it. If the current clause is missing at k, tune ingestion, filters, and retrieval before generation. If both clauses are retrieved and the reply still cites the older one, inspect reranking, date encoding, and citation validation. Verify. Measure retrieval recall, answer correctness, and citation support separately. Add unanswerable examples and check that responses stay grounded when a current source is unavailable.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/02-Retrieval-Augmented-Generation/028-practical-case.png)

Index each document with title, effective date, source ID, and access metadata. For a dated policy question, filter eligible versions and then compare lexical and semantic retrieval on the same questions.

If the current clause is missing at k, tune ingestion, filters, and retrieval before generation. If both clauses are retrieved and the reply still cites the older one, inspect reranking, date encoding, and citation validation.

Measure retrieval recall, answer correctness, and citation support separately. Add unanswerable examples and check that responses stay grounded when a current source is unavailable.


<a id="ai-rag-retrieval-augmented-generation"></a>
## 45 · RAG (Retrieval-Augmented Generation)

**💙 Knowledge-Enhanced LLM Systems**
Combining retrieval from knowledge bases with language model generation. Enable LLMs to access external knowledge and provide factual, up-to-date responses.

---


<a id="ai-key-concepts-2"></a>
## 46 · Key Concepts




<a id="ai-rag-architecturerag-architecture"></a>
### 46.1 · rag-architecture|RAG Architecture]]

**💙 Retrieval-Augmented Generation Pipeline**
Retrieve relevant information from knowledge base, then use it as context for LLM generation.

**RAG Flow:**
```mermaid
graph TD
    A[User Query] --> B[Query Embedding]
    B --> C[Vector Search]
    D[Knowledge Base<br/>Documents] --> E[Chunk + Embed]
    E --> F[Vector Database]
    F --> C
    C --> G[Top-K Relevant Chunks]
    G --> H[Prompt Construction]
    A --> H
    H --> I[LLM Generation]
    I --> J[Final Answer]
```

**Why RAG?**
- **Factual accuracy:** Ground answers in retrieved documents
- **Up-to-date:** Add new knowledge without retraining
- **Source attribution:** Cite where information came from
- **Domain-specific:** Works with private/specialized knowledge

**✅ RAG vs Fine-Tuning**
- **RAG:** External knowledge, dynamic, no training needed
- **Fine-tuning:** Internalized knowledge, static, requires training
- **Best:** Combine both for optimal performance

---


<a id="ai-vector-embeddingsvector-embeddings"></a>
### 46.2 · vector-embeddings|Vector Embeddings]]

**💙 Semantic Vector Representations**
Converting text into dense vectors that capture semantic meaning. Similar texts have similar vectors.

**Embedding Models:**
```mermaid
graph LR
    A[Text] --> B[Embedding Model]
    B --> C[Dense Vector<br/>384-1536 dims]
    C --> D[Vector Database]
```

**Popular Embedding Models:**
- **sentence-transformers:** all-MiniLM-L6-v2 (384d), all-mpnet-base-v2 (768d)
- **OpenAI:** text-embedding-3-small (1536d), text-embedding-3-large (3072d)
- **Cohere:** embed-english-v3.0, embed-multilingual-v3.0
- **Voyage AI:** voyage-2 (1024d)

**Key Properties:**
- **Dimensionality:** Typically 384-1536 dimensions
- **Semantic similarity:** Cosine similarity measures closeness
- **Domain-specific:** Better to use domain-tuned embeddings

**💡 Choosing Embedding Model**
- **General purpose:** OpenAI text-embedding-3-small
- **Open source:** sentence-transformers (all-mpnet-base-v2)
- **Multilingual:** Cohere embed-multilingual
- **Code:** OpenAI text-embedding-3-large, CodeBERT

---


<a id="ai-chunking-strategieschunking-strategies"></a>
### 46.3 · chunking-strategies|Chunking Strategies]]

**💙 Breaking Documents into Retrievable Units**
Splitting large documents into smaller chunks for effective retrieval and context fitting.

**Chunking Methods:**
```mermaid
graph TD
    A[Document] --> B[Fixed-Size Chunking]
    A --> C[Semantic Chunking]
    A --> D[Sentence-Based]
    A --> E[Paragraph-Based]
    A --> F[Recursive Chunking]
```

**Chunking Approaches:**

1. **Fixed-Size Chunking**
   - Split every N tokens (e.g., 512 tokens)
   - Simple, predictable
   - May break semantic units

2. **Sentence-Based**
   - Keep sentences together
   - Semantic coherence
   - Variable chunk sizes

3. **Paragraph/Section-Based**
   - Split at natural boundaries
   - Preserve document structure
   - Better context

4. **Recursive Chunking**
   - Try paragraph → sentence → fixed-size
   - Best of both worlds

5. **Semantic Chunking**
   - Embed sentences, split where similarity drops
   - Most coherent chunks
   - More computation

**Overlap Strategy:**
- Add overlap between chunks (e.g., 50-100 tokens)
- Prevents losing context at boundaries
- Improves retrieval recall

**💡 Chunk Size Guidelines**
- **Typical size:** 256-512 tokens per chunk
- **Too small:** Lose context, many retrievals needed
- **Too large:** Irrelevant info, exceed LLM context
- **Rule of thumb:** Fit 3-5 chunks in LLM context window

---


<a id="ai-vector-databasesvector-databases"></a>
### 46.4 · vector-databases|Vector Databases]]

**💙 Efficient Similarity Search at Scale**
Specialized databases for storing vectors and performing fast similarity search (nearest neighbor).

**Vector DB Landscape:**
```mermaid
graph TD
    A[Vector Databases] --> B[Managed Cloud]
    A --> C[Self-Hosted]
    A --> D[Embedded]
    B --> E[Pinecone]
    B --> F[Weaviate Cloud]
    C --> G[Weaviate]
    C --> H[Milvus]
    D --> I[ChromaDB]
    D --> J[FAISS]
```

**Popular Options:**
- **Pinecone:** Managed, serverless, easy to use
- **Weaviate:** Open source, GraphQL API, hybrid search
- **ChromaDB:** Embedded, Python-native, simple
- **Qdrant:** High performance, Rust-based, filtering
- **FAISS:** Facebook's library, in-memory, fast

**Key Features:**
- **Similarity search:** Find top-K nearest vectors
- **Metadata filtering:** Filter by attributes (date, category)
- **Hybrid search:** Combine vector + keyword search
- **Scalability:** Handle millions to billions of vectors

**💡 Choosing Vector Database**
- **Quick prototype:** ChromaDB (embedded)
- **Production, managed:** Pinecone, Weaviate Cloud
- **Self-hosted:** Weaviate, Qdrant, Milvus
- **Cost-sensitive:** FAISS (free, in-memory)

---


<a id="ai-retrieval-methodsretrieval-methods"></a>
### 46.5 · retrieval-methods|Retrieval Methods]]

**💙 Finding Relevant Information**
Techniques for retrieving the most relevant documents given a query.

**Retrieval Approaches:**
```mermaid
graph TD
    A[Retrieval Methods] --> B[Dense Retrieval<br/>Vector Search]
    A --> C[Sparse Retrieval<br/>BM25 Keywords]
    A --> D[Hybrid Search<br/>Combine Both]
    B --> E[Single-Stage]
    D --> F[Two-Stage<br/>Retrieve + Rerank]
```

**Dense Retrieval (Vector Search):**
- Embed query and documents
- Cosine similarity search
- Captures semantic meaning
- Best for conceptual queries

**Sparse Retrieval (BM25):**
- Traditional keyword matching
- Term frequency-based scoring
- Good for exact matches
- Fast, explainable

**Hybrid Search:**
- Combine dense + sparse scores
- Best of both worlds
- More robust

**Two-Stage Retrieval:**
1. **First stage:** Fast retrieval (get top 100)
2. **Second stage:** Re-rank with cross-encoder (get top 5)

**💡 Retrieval Strategy**
- **Semantic queries:** Dense retrieval
- **Keyword/exact match:** Sparse (BM25)
- **Best quality:** Hybrid + re-ranking
- **Speed critical:** Single-stage dense

---


<a id="ai-rag-evaluationrag-evaluation"></a>
### 46.6 · rag-evaluation|RAG Evaluation]]

**💙 Measuring RAG System Quality**
Evaluating both retrieval quality and generation quality separately and together.

**Evaluation Framework:**
```mermaid
graph TD
    A[RAG Evaluation] --> B[Retrieval Metrics]
    A --> C[Generation Metrics]
    B --> D[Recall@K]
    B --> E[Precision@K]
    B --> F[MRR]
    C --> G[Answer Relevance]
    C --> H[Faithfulness]
    C --> I[Groundedness]
```

**Retrieval Metrics:**
- **Recall@K:** Are relevant docs in top-K?
- **Precision@K:** What % of top-K are relevant?
- **MRR (Mean Reciprocal Rank):** Position of first relevant doc

**Generation Metrics:**
- **Answer Relevance:** Does answer address the question?
- **Faithfulness:** Is answer grounded in retrieved docs?
- **Groundedness:** No hallucinations beyond context
- **Context Precision:** Relevance of retrieved chunks

**Tools:**
- **RAGAS:** RAG evaluation framework
- **TruLens:** LLM observability and evaluation
- **LangSmith:** LangChain debugging and eval

---


<a id="ai-advanced-techniques"></a>
## 47 · Advanced Techniques

**🔮 Query Transformation**
Modify queries for better retrieval:
- **HyDE:** Generate hypothetical document, embed, retrieve
- **Multi-query:** Generate multiple query variations
- **Query expansion:** Add synonyms and related terms

**🔮 Advanced Chunking**
- **Contextual chunks:** Add document summary to each chunk
- **Hierarchical chunking:** Parent-child chunk relationships
- **Propositionization:** Split into atomic facts

**🔮 Re-ranking**
Two-stage retrieval for better quality:
- First: Fast retrieval (top 100)
- Second: Cross-encoder re-ranking (top 5)
- Models: Cohere rerank, bge-reranker

**🔮 Agentic RAG**
LLM decides when and what to retrieve:
- Query planning
- Iterative retrieval
- Multi-hop reasoning

---


<a id="ai-common-pitfalls-2"></a>
## 48 · Common Pitfalls

**⚠️ Poor Chunking**
- **Problem:** Chunks too large/small, lose context
- **Solution:** Experiment with size (256-512), add overlap, preserve structure

**⚠️ Embedding Mismatch**
- **Problem:** Different embeddings for indexing vs retrieval
- **Solution:** Use same embedding model consistently

**⚠️ Context Stuffing**
- **Problem:** Too many irrelevant chunks in context
- **Solution:** Use re-ranking, reduce top-K, filter by relevance score

**⚠️ No Evaluation**
- **Problem:** Don't know if system is working well
- **Solution:** Build evaluation set, track metrics, iterate

---


<a id="ai-best-practices-2"></a>
## 49 · Best Practices

**💡 Building RAG System**
1. **Start simple:** ChromaDB + OpenAI embeddings + GPT-4
2. **Chunk wisely:** 256-512 tokens with 50-token overlap
3. **Evaluate early:** Create test set of Q&A pairs
4. **Iterate:** Try different chunking, embeddings, retrieval
5. **Add re-ranking:** For production quality

**💡 Production Considerations**
- **Caching:** Cache embeddings and responses
- **Monitoring:** Track retrieval quality, latency, costs
- **Fallbacks:** Handle no-results, low-confidence scenarios
- **Citation:** Always include sources in response
- **Updates:** Plan for updating knowledge base

**💡 Optimization Tips**
- **Batch embedding:** Embed multiple docs at once
- **Index optimization:** Use HNSW, IVF for large scale
- **Metadata filtering:** Pre-filter by date, category
- **Compression:** Quantization for vector storage

---


<a id="ai-ai-agents"></a>
## 50 · AI Agents

**💙 Autonomous AI Systems**
Building LLM-powered agents that can reason, plan, use tools, and take actions autonomously. Learn agent architectures, tool use, memory systems, and multi-agent patterns.

---


<a id="practice-make-a-tool-workflow-observable-and-bounded"></a>
## 51 · Make a tool workflow observable and bounded

An agent is like a service-desk clerk with a checklist and limited access. Tools add responsibility as well as capability.


**Define states** → **Validate actions** → **Trace outcomes**

A support workflow looks up an authorized record, drafts a message, and pauses for approval before sending. Trace decisions and retries, and verify that the system cannot resend an approved action twice.


| Situation | What to try |
| --- | --- |
| Steps are known and predictable | Start with a deterministic workflow. |
| Actions depend on dynamic context | Allow bounded selection among scoped tools. |
| An action has consequences | Require explicit checks and approval. |


<a id="single-agent-systems"></a>
## 52 · Single Agent Systems

A single agent owns the task and selects bounded functions. Start with a planner plus a deterministic executor or a short tool loop. This keeps oversight and costs manageable. Escalate uncertain or unavailable cases rather than adding another agent to repeat the same reasoning.


<a id="react-agents"></a>
### 52.1 · ReAct Agents

![ReAct-style systems interleave action selection and tool observations. A safe example retrieves a policy, verifies the edition, and cites the available clause. Use typed tool choices and an explicit stopping rule. Evaluate the observable trace and final result.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/005-react-agents.png)

ReAct-style systems interleave action selection and tool observations. A safe example retrieves a policy, verifies the edition, and cites the available clause. Use typed tool choices and an explicit stopping rule. Evaluate the observable trace and final result.


<a id="tool-use"></a>
### 52.2 · Tool Use

![Expose task-specific tools with tight arguments, such as looking up one public catalog item by ID. Validate the requested operation against the user's permissions before calling it. Check results and distinguish absence, invalid arguments, and temporary unavailability so the model can recover correctly.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/006-tool-use.png)

Expose task-specific tools with tight arguments, such as looking up one public catalog item by ID. Validate the requested operation against the user's permissions before calling it. Check results and distinguish absence, invalid arguments, and temporary unavailability so the model can recover correctly.

For a shipment status request, the model proposes lookup with a parcel ID. The runtime checks the shape, authorizes that ID for the current user, and executes the call. Treat the returned status as data. Test a malformed ID, a missing record, and an expired timeout so the workflow never invents a status.


<a id="planning-agents"></a>
### 52.3 · Planning Agents

![Planning separates a goal into dependent actions. Include constraints, time and step budgets, and success conditions. For complex document review, plan retrieval by section and validate each required finding. Use a fixed routine when the order and inputs are already known.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/007-planning-agents.png)

Planning separates a goal into dependent actions. Include constraints, time and step budgets, and success conditions. For complex document review, plan retrieval by section and validate each required finding. Use a fixed routine when the order and inputs are already known.


<a id="multi-agent-systems"></a>
## 53 · Multi Agent Systems

Multiple agents can separate genuinely distinct responsibilities, such as extraction and evidence checking. Each handoff adds latency and the risk of copying a mistake. Compare the system with a single model and only keep roles that improve measured outcomes.


<a id="agent-communication"></a>
### 53.1 · Agent Communication

![Pass typed objects, references, and evidence instead of unrestricted chat transcripts. Include provenance and distinguish verified facts from suggestions. Use narrow permissions at each receiving service, because another agent's message is not authorization.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/009-agent-communication.png)

Pass typed objects, references, and evidence instead of unrestricted chat transcripts. Include provenance and distinguish verified facts from suggestions. Use narrow permissions at each receiving service, because another agent's message is not authorization.


<a id="coordination"></a>
### 53.2 · Coordination

![An orchestrator can assign tasks, combine outputs, resolve contradictions, and enforce a maximum number of rounds. Define one owner for any side effect to prevent duplicate execution. Measure end-to-end success and observe contention when independent tasks use a shared resource.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/010-coordination.png)

An orchestrator can assign tasks, combine outputs, resolve contradictions, and enforce a maximum number of rounds. Define one owner for any side effect to prevent duplicate execution. Measure end-to-end success and observe contention when independent tasks use a shared resource.


<a id="autogen"></a>
### 53.3 · AutoGen

![AutoGen provides building blocks for agent conversations and coordination. Use a small typed handoff and compare role separation with a single bounded workflow. Keep authorization and acceptance checks in deterministic application code so agent agreement cannot approve an operation.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/011-autogen.png)

AutoGen provides building blocks for agent conversations and coordination. Use a small typed handoff and compare role separation with a single bounded workflow. Keep authorization and acceptance checks in deterministic application code so agent agreement cannot approve an operation.


<a id="agent-memory"></a>
## 54 · Agent Memory

![Keep task state, conversation history, and durable knowledge separate. Persist only what future operations need, associate it with an authorized scope, and define deletion and retention. Long transcripts can preserve earlier errors and sensitive details, so use typed state and source references where possible.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/012-agent-memory.png)

Keep task state, conversation history, and durable knowledge separate. Persist only what future operations need, associate it with an authorized scope, and define deletion and retention. Long transcripts can preserve earlier errors and sensitive details, so use typed state and source references where possible.


<a id="agent-frameworks"></a>
## 55 · Agent Frameworks

Compare frameworks on tool calling, state, observability, failure recovery, and how easily core logic can be tested. A feature checklist is less useful than implementing the same small workflow and comparing complexity and reliability.


<a id="langchain"></a>
### 55.1 · LangChain

![LangChain offers model and tool integration abstractions useful for a bounded agent or retrieval chain. Start with a minimal workflow and keep data access and argument validation explicit. Framework abstractions should not hide permissions or make a failure trace uninterpretable.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/014-langchain.png)

LangChain offers model and tool integration abstractions useful for a bounded agent or retrieval chain. Start with a minimal workflow and keep data access and argument validation explicit. Framework abstractions should not hide permissions or make a failure trace uninterpretable.


<a id="langgraph"></a>
### 55.2 · LangGraph

![LangGraph models workflow control as nodes and transitions over typed state. Use checkpoints when a workflow must resume after faults or wait for human approval. Persist thread state by scope and ensure side effects have idempotency protection before retries. LangGraph persistence](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/015-langgraph.png)

LangGraph models workflow control as nodes and transitions over typed state. Use checkpoints when a workflow must resume after faults or wait for human approval. Persist thread state by scope and ensure side effects have idempotency protection before retries. [LangGraph persistence](https://langchain-ai.github.io/langgraph/cloud/concepts/threads/)

Stateful workflows: state, routing, checkpointing, and human review.


<a id="llamaindex"></a>
### 55.3 · LlamaIndex

![LlamaIndex focuses on document ingestion, indexing, and retrieval components that can supply evidence to an agent. Use it when source structure and citation requirements dominate. Compare retrieval quality on your corpus before adding an orchestration layer.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/016-llamaindex.png)

LlamaIndex focuses on document ingestion, indexing, and retrieval components that can supply evidence to an agent. Use it when source structure and citation requirements dominate. Compare retrieval quality on your corpus before adding an orchestration layer.


<a id="autogpt"></a>
### 55.4 · AutoGPT

![AutoGPT illustrates autonomous task decomposition and iterative action loops. Treat an unconstrained loop as an experiment rather than a default production design. A narrow task with an explicit stop, read-only tools, and verified results makes failure much easier to diagnose.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/017-autogpt.png)

AutoGPT illustrates autonomous task decomposition and iterative action loops. Treat an unconstrained loop as an experiment rather than a default production design. A narrow task with an explicit stop, read-only tools, and verified results makes failure much easier to diagnose.


<a id="babyagi"></a>
### 55.5 · BabyAGI

![BabyAGI exemplifies queue-based task creation and prioritization. A queue only helps if priority and completion rules are measurable. Use deterministic deduplication and limits so task generation cannot continually create work without producing a valid result.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/018-babyagi.png)

BabyAGI exemplifies queue-based task creation and prioritization. A queue only helps if priority and completion rules are measurable. Use deterministic deduplication and limits so task generation cannot continually create work without producing a valid result.


<a id="agent-evaluation"></a>
## 56 · Agent Evaluation

![Build an evaluation set containing routine requests, missing records, ambiguous instructions, timeouts, and attempted out-of-scope requests. Rate outcomes and trace decisions separately. Track success, unnecessary tool calls, budget, requests sent to a human, and accidental actions.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/019-agent-evaluation.png)

Build an evaluation set containing routine requests, missing records, ambiguous instructions, timeouts, and attempted out-of-scope requests. Rate outcomes and trace decisions separately. Track success, unnecessary tool calls, budget, requests sent to a human, and accidental actions.


<a id="workflows-vs-dynamic-planning"></a>
## 57 · Workflows vs Dynamic Planning

![A workflow encodes known transitions in application logic. Dynamic planning lets a model select the next step when task structure depends on intermediate evidence. Start with a workflow, then permit bounded variation at the points where deterministic routing fails measured examples.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/020-workflows-vs-dynamic-planning.png)

A workflow encodes known transitions in application logic. Dynamic planning lets a model select the next step when task structure depends on intermediate evidence. Start with a workflow, then permit bounded variation at the points where deterministic routing fails measured examples.


<a id="tool-schemas-arguments-and-result-validation"></a>
## 58 · Tool Schemas Arguments and Result Validation

![Validate the function name, required fields, types, identifiers, allowed ranges, and user scope server-side. Validate and normalize the result before passing it on. A well-formed argument set may still be semantically wrong, such as asking about the wrong catalog item.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/021-tool-schemas-arguments-and-result-validation.png)

Validate the function name, required fields, types, identifiers, allowed ranges, and user scope server-side. Validate and normalize the result before passing it on. A well-formed argument set may still be semantically wrong, such as asking about the wrong catalog item.


<a id="state-checkpointing-and-idempotent-actions"></a>
## 59 · State Checkpointing and Idempotent Actions

![Save the task state and effects already attempted before resumable boundaries. An idempotency key associates a logical action with one outcome even if delivery repeats. Check the result of a previous attempt before resubmitting a side effect after an ambiguous timeout.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/022-state-checkpointing-and-idempotent-actions.png)

Save the task state and effects already attempted before resumable boundaries. An idempotency key associates a logical action with one outcome even if delivery repeats. Check the result of a previous attempt before resubmitting a side effect after an ambiguous timeout.


<a id="retry-timeout-and-recovery-policies"></a>
## 60 · Retry Timeout and Recovery Policies

![Give external calls a timeout and overall deadline. Retry transient failure only when retrying is safe, using capped backoff and a retry budget. Stop and surface an actionable error when the arguments are invalid or the operation requires human judgment.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/023-retry-timeout-and-recovery-policies.png)

Give external calls a timeout and overall deadline. Retry transient failure only when retrying is safe, using capped backoff and a retry budget. Stop and surface an actionable error when the arguments are invalid or the operation requires human judgment.

**Worked process — A tool workflow spends a bounded time and call budget**

![A tool workflow spends a bounded time and call budget. Total deadline=1000 ms; lookup takes 350 ms; first policy call times out at 400 ms. Elapsed=350+400=750 ms. Remaining=250 ms. A new 400 ms policy attempt cannot finish within the deadline. Use the declared partial-result or escalation path, preserving the trace and the known lookup result.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/030-retry-timeout-and-recovery-policies-worked-calculation.png)

Total deadline=1000 ms; lookup takes 350 ms; first policy call times out at 400 ms.

Track remaining time after each step, classify retryability, and retry only if the remaining budget can support the next allowed attempt.

Elapsed=350+400=750 ms. Remaining=250 ms. A new 400 ms policy attempt cannot finish within the deadline.

Use the declared partial-result or escalation path, preserving the trace and the known lookup result.

**When this helps.** Make retries conditional on the operation’s semantics and remaining budget. Use stable keys for retried writes.

**Check before applying.** A timeout does not prove that an external write failed. Repeating an action without idempotency can create a duplicate side effect.


<a id="permissions-and-human-approval"></a>
## 61 · Permissions and Human Approval

![Grant tools only the permissions needed for their specific purpose and scope. Separate ordinary read operations from actions requiring approval. Present the human with the exact proposed action, scope, and consequences. Enforce the decision on execution rather than leaving approval to prompt interpretation.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/024-permissions-and-human-approval.png)

Grant tools only the permissions needed for their specific purpose and scope. Separate ordinary read operations from actions requiring approval. Present the human with the exact proposed action, scope, and consequences. Enforce the decision on execution rather than leaving approval to prompt interpretation.


<a id="trace-based-evaluation"></a>
## 62 · Trace Based Evaluation

Trace each accepted tool invocation, state transition, validation result, and sanitized failure cause. Use stable task identifiers and redact secrets or unnecessary personal data. A trace can explain which system boundary failed even when the final answer is fluent.


<a id="task-success-tool-correctness-and-cost"></a>
### 62.1 · Task Success Tool Correctness and Cost

![Define task success from a verifiable result, then measure correct tool choice and arguments independently. Add latency and token or tool cost per successful run. A workflow that eventually succeeds after ten redundant lookups may be less suitable than a slightly stronger single-step baseline.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/026-task-success-tool-correctness-and-cost.png)

Define task success from a verifiable result, then measure correct tool choice and arguments independently. Add latency and token or tool cost per successful run. A workflow that eventually succeeds after ten redundant lookups may be less suitable than a slightly stronger single-step baseline.


<a id="failure-replay-and-regression-cases"></a>
### 62.2 · Failure Replay and Regression Cases

![Save representative failures as sanitized fixtures and replay the relevant tool responses deterministically. Add tests for invalid results, unavailable tools, duplicate events, and permission errors. Evaluate the corrected condition and ensure the workflow remains able to complete valid requests.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/027-failure-replay-and-regression-cases.png)

Save representative failures as sanitized fixtures and replay the relevant tool responses deterministically. Add tests for invalid results, unavailable tools, duplicate events, and permission errors. Evaluate the corrected condition and ensure the workflow remains able to complete valid requests.


<a id="bounded-tool-workflow-lab"></a>
## 63 · Bounded Tool Workflow Lab

![Build a read-only catalog assistant with search, item lookup, and a final citation. Bound it to two tool calls for simple questions and include absent or duplicate product IDs in the test set. Check the source record, compare with deterministic search, and assert that no tool exists for editing records.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/028-bounded-tool-workflow-lab.png)

Build a read-only catalog assistant with search, item lookup, and a final citation. Bound it to two tool calls for simple questions and include absent or duplicate product IDs in the test set. Check the source record, compare with deterministic search, and assert that no tool exists for editing records.


<a id="ai-make-a-parcel-investigation-repeatable"></a>
## 64 · Make a parcel investigation repeatable

![Situation. Give the workflow two read-only tools: parcel lookup and policy lookup. Resolve the parcel ID, fetch versioned facts, then choose between answering with evidence and transferring to a human. Reason through it. Use typed parameters, bounded retries, and a correlation ID. If a lookup times out, retry only within the deadline. If the returned customer identifier does not match the request, stop the workflow and investigate the input binding. Verify. Replay a successful run, a missing parcel, a tool timeout, and a contradictory policy. A polished response that used a mismatched record should fail trace-based evaluation.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/03-AI-Agents/029-practical-case.png)

Give the workflow two read-only tools: parcel lookup and policy lookup. Resolve the parcel ID, fetch versioned facts, then choose between answering with evidence and transferring to a human.

Use typed parameters, bounded retries, and a correlation ID. If a lookup times out, retry only within the deadline. If the returned customer identifier does not match the request, stop the workflow and investigate the input binding.

Replay a successful run, a missing parcel, a tool timeout, and a contradictory policy. A polished response that used a mismatched record should fail trace-based evaluation.


<a id="ai-key-concepts-3"></a>
## 65 · Key Concepts




<a id="ai-agent-architectureagent-architecture"></a>
### 65.1 · agent-architecture|Agent Architecture]]

**💙 Core Agent Components**
An AI agent consists of perception, reasoning, action, and memory components working together to achieve goals.

**Agent Loop:**
```mermaid
graph TD
    A[User Goal] --> B[Agent]
    B --> C{Reasoning:<br/>What to do?}
    C --> D[Planning]
    D --> E{Action:<br/>Use Tool?}
    E -->|Yes| F[Tool Execution]
    E -->|No| G[Generate Response]
    F --> H[Observation]
    H --> I{Goal<br/>Achieved?}
    I -->|No| C
    I -->|Yes| J[Final Answer]
    K[Memory] -.-> C
    C -.-> K
```

**Key Components:**
1. **Perception:** Understand user input and environment
2. **Reasoning:** Decide what action to take
3. **Action:** Execute tools or generate response
4. **Memory:** Remember past interactions and learnings
5. **Observation:** Process tool outputs and feedback

---


<a id="ai-agent-patternsagent-patterns"></a>
### 65.2 · agent-patterns|Agent Patterns]]

**💙 Common Agent Architectures**
Different patterns for building agents, each with tradeoffs.

**ReAct (Reasoning + Acting):**
```mermaid
graph LR
    A[Thought: Reason] --> B[Action: Use Tool]
    B --> C[Observation: Result]
    C --> D[Thought: Next Step]
    D --> E[Action/Answer]
```

- Interleave reasoning and acting
- LLM generates thought → action → observe loop
- Most popular pattern

**Plan-and-Execute:**
```mermaid
graph TD
    A[Goal] --> B[Planning Phase]
    B --> C[Task 1]
    B --> D[Task 2]
    B --> E[Task 3]
    C --> F[Execute All]
    D --> F
    E --> F
```

- Plan all steps upfront
- Execute plan sequentially
- Re-plan if execution fails

**ReWOO (Reasoning WithOut Observation):**
- Generate full plan without tool execution
- Execute all tools in parallel
- Solve with all observations
- More efficient, less flexible

**💡 Pattern Selection**
- **ReAct:** General purpose, good for exploration
- **Plan-and-Execute:** Complex goals, multi-step tasks
- **ReWOO:** When tools can run in parallel

---


<a id="ai-tool-usetool-use--function-calling"></a>
### 65.3 · tool-use|Tool Use & Function Calling]]

**💙 Extending Agent Capabilities**
Enable agents to use external tools (APIs, calculators, databases) to accomplish tasks beyond pure generation.

**Tool Use Flow:**
```mermaid
graph TD
    A[Agent] --> B{Needs Tool?}
    B -->|Yes| C[Select Tool]
    C --> D[Generate Arguments]
    D --> E[Execute Tool]
    E --> F[Parse Result]
    F --> G[Continue Reasoning]
    B -->|No| H[Final Answer]
```

**Common Tools:**
- **Search:** Web search (Google, Bing), Wikipedia
- **Calculators:** Math operations, unit conversion
- **Databases:** SQL queries, vector search
- **APIs:** Weather, stock prices, calendar
- **Code Execution:** Run Python, shell commands
- **File Operations:** Read, write, search files

**Function Calling:**
- LLM outputs structured tool call
- Format: `{"tool": "calculator", "input": "25 * 4"}`
- Execute tool, return result to LLM
- LLM continues with observation

**✅ Tool Design Best Practices**
- **Clear descriptions:** LLM needs to know when to use each tool
- **Typed parameters:** Use JSON schema for tool inputs
- **Error handling:** Return informative errors to agent
- **Idempotent:** Safe to retry failed tool calls

---


<a id="ai-agent-memoryagent-memory-systems"></a>
### 65.4 · agent-memory|Agent Memory Systems]]

**💙 Remembering Past Interactions**
Memory enables agents to learn from experience, maintain context, and personalize interactions.

**Memory Types:**
```mermaid
graph TD
    A[Agent Memory] --> B[Short-term<br/>Conversation History]
    A --> C[Long-term<br/>Semantic Memory]
    A --> D[Episodic<br/>Past Experiences]
    A --> E[Procedural<br/>Learned Skills]
```

**Memory Hierarchy:**

1. **Short-term Memory**
   - Current conversation context
   - Last N messages in prompt
   - Limited by context window

2. **Long-term Memory**
   - Vector database of past interactions
   - Semantic search to retrieve relevant memories
   - Unlimited storage

3. **Episodic Memory**
   - Specific past events
   - "Remember when user asked about X?"
   - Timestamped experiences

4. **Procedural Memory**
   - Learned procedures and workflows
   - "How did I solve similar problems?"
   - Reusable strategies

**Implementation:**
- Short-term: In-context messages
- Long-term: Vector DB (ChromaDB, Pinecone)
- Retrieval: Semantic search on query relevance

**💡 Memory Strategy**
- Always use short-term for current conversation
- Add long-term for personalization, learning
- Retrieve selectively (don't overload context)
- Summarize old conversations periodically

---


<a id="ai-multi-agent-systemsmulti-agent-systems"></a>
### 65.5 · multi-agent-systems|Multi-Agent Systems]]

**💙 Agent Collaboration**
Multiple specialized agents working together, each with different roles and capabilities.

**Multi-Agent Patterns:**
```mermaid
graph TD
    A[User Query] --> B[Coordinator Agent]
    B --> C[Research Agent]
    B --> D[Code Agent]
    B --> E[Writer Agent]
    C --> F[Synthesizer Agent]
    D --> F
    E --> F
    F --> G[Final Output]
```

**Collaboration Patterns:**

1. **Hierarchical**
   - Manager agent delegates to worker agents
   - Clear roles and responsibilities
   - Efficient coordination

2. **Sequential**
   - Agents form a pipeline
   - Output of one → input of next
   - Specialized processing

3. **Debate/Consensus**
   - Agents discuss and critique
   - Better quality through multiple perspectives
   - Slower but more robust

**Use Cases:**
- **Software development:** PM + Developer + QA agents
- **Research:** Researcher + Fact-checker + Writer
- **Customer support:** Classifier + Specialist + Escalation

**⚠️ Multi-Agent Challenges**
- Coordination overhead
- Communication clarity between agents
> - Cost multiplies with agent count
> - Debugging is harder

---


<a id="ai-agent-planningplanning--reasoning"></a>
### 65.6 · agent-planning|Planning & Reasoning]]

**💙 Goal Decomposition and Strategy**
Breaking down complex goals into executable steps through reasoning and planning.

**Planning Approaches:**

**Chain-of-Thought (CoT):**
- Step-by-step reasoning
- "Let's think through this..."
- Improves complex reasoning

**Tree of Thoughts (ToT):**
```mermaid
graph TD
    A[Problem] --> B[Approach 1]
    A --> C[Approach 2]
    A --> D[Approach 3]
    B --> E[Step 1a]
    B --> F[Step 1b]
    C --> G[Step 2a]
```

- Explore multiple reasoning paths
- Backtrack if path fails
- More robust, more expensive

**Goal Decomposition:**
1. Break high-level goal into sub-goals
2. Order sub-goals by dependencies
3. Execute each sub-goal
4. Combine results

**💡 When to Plan**
- **Simple tasks:** Direct ReAct, no planning
- **Multi-step:** Plan-and-Execute
- **Complex/Ambiguous:** Tree of Thoughts
- **Research tasks:** Iterative planning

---


<a id="ai-advanced-topics-2"></a>
## 66 · Advanced Topics

**🔮 Self-Reflection**
Agent critiques its own outputs:
- Generate answer
- Critique quality, identify issues
- Regenerate if needed
- Improves reliability

**🔮 Human-in-the-Loop**
Agent requests human input when uncertain:
- Confidence scoring
- Escalation to human
- Learn from human feedback
- Critical for high-stakes tasks

**🔮 Agent Training**
Improving agents through learning:
- **Prompt engineering:** Refine system prompts
- **Few-shot examples:** Add successful trajectories
- **Fine-tuning:** Train on agent traces
- **RLHF:** Reward good agent behavior

**🔮 Agentic RAG**
Agent decides when and what to retrieve:
- Query planning
- Multi-hop retrieval
- Information synthesis
- Better than static RAG

---


<a id="ai-common-pitfalls-3"></a>
## 67 · Common Pitfalls

**⚠️ Infinite Loops**
- **Problem:** Agent repeats same action indefinitely
- **Solution:** Max iterations limit, loop detection, varied prompts

**⚠️ Hallucinated Tool Calls**
- **Problem:** Agent invents non-existent tools or parameters
- **Solution:** Strict tool schemas, validation, few-shot examples

**⚠️ Context Window Overflow**
- **Problem:** Long conversations exceed token limit
- **Solution:** Summarization, memory management, truncation strategy

**⚠️ Cost Explosion**
- **Problem:** Complex agents make many LLM calls
- **Solution:** Budget limits, caching, smaller models for simple steps

---


<a id="ai-best-practices-3"></a>
## 68 · Best Practices

**💡 Agent Development**
- **Start simple:** Single agent, few tools
- **Add tools incrementally:** Test each addition
- **Clear tool descriptions:** Critical for correct usage
- **Logging:** Log all agent actions and reasoning
- **Human oversight:** Review agent decisions initially

**💡 Safety & Reliability**
- **Confirmation for destructive actions:** Delete, send, pay
- **Rate limiting:** Prevent runaway agents
- **Sandboxing:** Isolate tool execution
- **Monitoring:** Track success rates, failures
- **Fallbacks:** Graceful degradation on errors

**💡 Performance Optimization**
- **Caching:** Cache tool results, avoid redundant calls
- **Parallel execution:** Run independent tools together
- **Smaller models:** Use GPT-3.5 for simple steps
- **Early termination:** Stop when goal achieved

---


<a id="ai-llm-applications"></a>
## 69 · LLM Applications




<a id="practice-evaluate-a-real-task-rather-than-fluency"></a>
## 70 · Evaluate a real task rather than fluency

A polished letter can still contain the wrong address. Judge the result against what the user needs done.


**Define the task** → **Choose inputs and output** → **Check the result**

Compare a support summary against a checklist of issue, prior attempts, and next step. Measure omitted facts and unnecessary personal data separately from readability.


| Situation | What to try |
| --- | --- |
| A deterministic rule is sufficient | Use it and keep language presentation optional. |
| Writing quality varies widely | Use representative reviewed examples. |
| Failure is consequential | Route uncertain results to a human or safer path. |


<a id="code-generation"></a>
## 71 · Code Generation

![Give the model the expected behavior, relevant code, constraints, and a small reproducible test. Review generated changes for correctness, privacy, and unexpected dependencies, then run focused tests. For example, test an invoice total against an exact known fixture including empty and boundary cases.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/04-LLM-Applications/003-code-generation.png)

Give the model the expected behavior, relevant code, constraints, and a small reproducible test. Review generated changes for correctness, privacy, and unexpected dependencies, then run focused tests. For example, test an invoice total against an exact known fixture including empty and boundary cases.


<a id="content-generation"></a>
## 72 · Content Generation

![Separate drafting from fact approval. Give the model an audience, house style, source notes, and claim constraints, then review numbers, names, and quotations before publication. For a product summary, a concise source table is safer than asking a model to invent missing specifications.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/04-LLM-Applications/004-content-generation.png)

Separate drafting from fact approval. Give the model an audience, house style, source notes, and claim constraints, then review numbers, names, and quotations before publication. For a product summary, a concise source table is safer than asking a model to invent missing specifications.


<a id="data-analysis"></a>
## 73 · Data Analysis

![Use the model to suggest analyses and explain verified results while SQL or Python performs the calculation. Check that joins and filters preserve the intended grain, such as one row per order rather than one per item. Treat any result without reproducible inputs and calculation steps as a hypothesis.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/04-LLM-Applications/005-data-analysis.png)

Use the model to suggest analyses and explain verified results while SQL or Python performs the calculation. Check that joins and filters preserve the intended grain, such as one row per order rather than one per item. Treat any result without reproducible inputs and calculation steps as a hypothesis.


<a id="customer-support"></a>
## 74 · Customer Support

![Map intent to a workflow: direct FAQ answer, policy retrieval, account lookup where authorized, or handoff. Show citations and admit uncertainty on ambiguous policy. Ask for confirmation before irreversible account actions and protect sensitive customer fields in logs.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/04-LLM-Applications/006-customer-support.png)

Map intent to a workflow: direct FAQ answer, policy retrieval, account lookup where authorized, or handoff. Show citations and admit uncertainty on ambiguous policy. Ask for confirmation before irreversible account actions and protect sensitive customer fields in logs.

**Worked process — A support draft needs supported claims and measured corrections**

![A support draft needs supported claims and measured corrections. Ten drafts contain 30 factual claims; reviewers find 24 supported and 6 unsupported. Supported-claim share=24/30=.8. If 4 of 10 drafts need an important factual correction, draft-level correction rate=.4. These denominators answer different questions. Compare both against the existing support workflow.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/04-LLM-Applications/009-customer-support-worked-calculation.png)

Ten drafts contain 30 factual claims; reviewers find 24 supported and 6 unsupported.

Retrieve evidence, create the draft, map claims to sources, and evaluate correctness plus the operator editing effort.

Supported-claim share=24/30=.8. If 4 of 10 drafts need an important factual correction, draft-level correction rate=.4.

These denominators answer different questions. Compare both against the existing support workflow.

**When this helps.** Use task-specific acceptance criteria for dates, amounts, and policy statements, with operator-visible evidence.

**Check before applying.** A fluent draft can still contain a costly error. Sampling must represent the difficult tickets and source conditions.


<a id="research-assistance"></a>
## 75 · Research Assistance

![Use a model to formulate searches, compare passages, and draft a synthesis with source references. Independently verify that each source exists, supports the claim, and is current enough for the question. Record disagreements and population differences so a tidy summary does not flatten genuine uncertainty.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/04-LLM-Applications/007-research-assistance.png)

Use a model to formulate searches, compare passages, and draft a synthesis with source references. Independently verify that each source exists, supports the claim, and is current enough for the question. Record disagreements and population differences so a tidy summary does not flatten genuine uncertainty.


<a id="ai-build-a-support-draft-that-operators-can-verify"></a>
## 76 · Build a support draft that operators can verify

![Situation. Generate a reply only after retrieving the ticket and eligible policy sources. Return a structured draft with an evidence list separated from reader-facing text. Reason through it. Sample simple and difficult tickets. Measure corrected fields, groundedness, edit time, cost, and p95 latency. Offer an editor or template fallback if a model provider is slow or the source is unavailable. Verify. Compare against the operator's current workflow before launch. A more fluent draft can cost more time to fact-check. Track modifications to dates, prices, and policy claims.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/04-LLM-Applications/008-practical-case.png)

Generate a reply only after retrieving the ticket and eligible policy sources. Return a structured draft with an evidence list separated from reader-facing text.

Sample simple and difficult tickets. Measure corrected fields, groundedness, edit time, cost, and p95 latency. Offer an editor or template fallback if a model provider is slow or the source is unavailable.

Compare against the operator's current workflow before launch. A more fluent draft can cost more time to fact-check. Track modifications to dates, prices, and policy claims.


<a id="ai-search-ranking-and-recommendations"></a>
## 77 · Search Ranking and Recommendations

One Markdown document for search, ranking, and recommendation systems.


<a id="practice-find-whether-retrieval-or-ranking-failed"></a>
## 78 · Find whether retrieval or ranking failed

Candidate retrieval is choosing the books to put on the desk. Ranking is putting the most useful one on top.


**Retrieve candidates** → **Rank** → **Evaluate**

A relevant listing is absent from 100 candidates. Reranking cannot recover it. If retrieval finds it but places it 25th, then investigate the ranker and the product's visible list length.


| Situation | What to try |
| --- | --- |
| Relevant items never arrive | Improve retrieval or filtering first. |
| Relevant items arrive below the fold | Improve ordering and test the visible cutoff. |
| Cold-start users lack history | Use content or popularity with sensible constraints. |


<a id="search-and-ranking"></a>
## 79 · Search and Ranking

Search ranking turns a query and collection into an ordered list. Exact matching, semantic similarity, freshness, and availability can all contribute. Start with a lexical baseline and inspect queries where it misses relevant results before replacing it.


<a id="information-retrieval"></a>
### 79.1 · Information Retrieval

![Information retrieval optimizes access to relevant items under a latency budget. Relevance can be graded rather than binary. Measure behavior for broad discovery, exact identifiers, and rare intent separately, because one aggregate can hide systematic gaps.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/007-information-retrieval.png)

Information retrieval optimizes access to relevant items under a latency budget. Relevance can be graded rather than binary. Measure behavior for broad discovery, exact identifiers, and rare intent separately, because one aggregate can hide systematic gaps.


<a id="search-engines"></a>
### 79.2 · Search Engines

![A search engine ingests documents, builds an index, retrieves candidates, and sorts results. It must also support updates, deletions, and access restrictions. Measure query latency end to end, including filters and payload fetch, rather than measuring an isolated similarity kernel.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/008-search-engines.png)

A search engine ingests documents, builds an index, retrieves candidates, and sorts results. It must also support updates, deletions, and access restrictions. Measure query latency end to end, including filters and payload fetch, rather than measuring an isolated similarity kernel.


<a id="learning-to-rank"></a>
### 79.3 · Learning to Rank

![Learning to rank fits a scoring model from preferences or graded labels. Pointwise methods evaluate one item at a time, pairwise methods learn preferred order, and listwise methods optimize list properties. Separate training queries and test queries, and account for bias in click labels.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/009-learning-to-rank.png)

Learning to rank fits a scoring model from preferences or graded labels. Pointwise methods evaluate one item at a time, pairwise methods learn preferred order, and listwise methods optimize list properties. Separate training queries and test queries, and account for bias in click labels.


<a id="neural-ranking-models"></a>
### 79.4 · Neural Ranking Models

![A bi-encoder embeds query and candidate separately for scalable retrieval. A cross-encoder jointly reads the pair, often improving ranking on a shortlist at higher cost. Compare early-precision improvement against latency and candidate omissions.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/010-neural-ranking-models.png)

A bi-encoder embeds query and candidate separately for scalable retrieval. A cross-encoder jointly reads the pair, often improving ranking on a shortlist at higher cost. Compare early-precision improvement against latency and candidate omissions.


<a id="indexing-inverted-indexes-and-bm25"></a>
### 79.5 · Indexing Inverted Indexes and BM25

![An inverted index maps a term to documents that contain it. BM25 rewards distinctive matches, saturates repeated terms, and adjusts for document length. It is a strong baseline for specific names and codes. It can miss matches that use different wording.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/011-indexing-inverted-indexes-and-bm25.png)

An inverted index maps a term to documents that contain it. BM25 rewards distinctive matches, saturates repeated terms, and adjusts for document length. It is a strong baseline for specific names and codes. It can miss matches that use different wording.


<a id="vector-similarity-and-approximate-nearest-neighbors"></a>
### 79.6 · Vector Similarity and Approximate Nearest Neighbors

![Vector retrieval ranks candidates by a similarity such as cosine. Approximate nearest-neighbor search trades some recall for speed or memory. Use exact search on a representative subset to measure what is lost and verify how filters affect the approximate index.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/012-vector-similarity-and-approximate-nearest-neighbors.png)

Vector retrieval ranks candidates by a similarity such as cosine. Approximate nearest-neighbor search trades some recall for speed or memory. Use exact search on a representative subset to measure what is lost and verify how filters affect the approximate index.


<a id="candidate-generation-reranking-and-rank-fusion"></a>
### 79.7 · Candidate Generation Reranking and Rank Fusion

![Merge candidates from several signals, then rerank with a richer model. Rank fusion combines orderings when raw score scales differ. Track candidate overlap and recall before spending computation on reranking, and reserve the more expensive scorer for plausible items.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/013-candidate-generation-reranking-and-rank-fusion.png)

Merge candidates from several signals, then rerank with a richer model. Rank fusion combines orderings when raw score scales differ. Track candidate overlap and recall before spending computation on reranking, and reserve the more expensive scorer for plausible items.


<a id="relevance-judgments-recall-at-k-mrr-and-ndcg"></a>
### 79.8 · Relevance Judgments Recall at K MRR and NDCG

![The actual ranking has DCG 8.50, the ideal has 8.89, and normalized DCG is about 0.96.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/014-relevance-judgments-recall-at-k-mrr-and-ndcg.png)

Recall@K asks what share of relevant items appear in the first K. MRR averages the reciprocal rank of the first hit. NDCG gives higher-weight credit for relevant items near the top and normalizes by ideal order. Pick the metric that matches the decision, such as finding any support passage versus showing several distinct options.

With graded relevance [3, 0, 2] at ranks 1–3 and gain 2^rel−1, DCG is 7 + 0 + 3/log2(4) = 8.5. The ideal order [3, 2, 0] gives about 8.89 and NDCG is about 0.96. Specify cutoff and gain convention, and handle queries with no relevant judgments explicitly.

**Worked process — Ranked relevance discounts a useful result by its position**

![Ranked relevance discounts a useful result by its position. Relevance at ranks 1–3=(3,0,2); gain=2^rel−1. Actual DCG=7/log2(2)+0+3/log2(4)=8.5. Ideal=(3,2,0): DCG=7+3/log2(3)≈8.892789. NDCG=8.5/8.892789≈.955831. Evaluate per query before averaging under a declared weighting.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/034-relevance-judgments-recall-at-k-mrr-and-ndcg-worked-calculation.png)

Relevance at ranks 1–3=[3,0,2]; gain=2^rel−1.

Compute discounted gain in the actual order and divide by the gain of the ideal ordering at the same cutoff.

Actual DCG=7/log2(2)+0+3/log2(4)=8.5. Ideal=[3,2,0]: DCG=7+3/log2(3)≈8.892789.

NDCG=8.5/8.892789≈.955831. Evaluate per query before averaging under a declared weighting.

**When this helps.** Use judgments that match the intended query and result task, with explicit cutoff and unjudged-item handling.

**Check before applying.** Different gain definitions yield different scores. Position-biased clicks cannot automatically replace unbiased relevance judgments.


<a id="query-understanding-and-search-error-analysis"></a>
### 79.9 · Query Understanding and Search Error Analysis

![Identify whether failures come from spelling, scope, entity confusion, synonyms, or missing documents. Use representative slices and examine raw candidate lists. A query rewrite can fix a synonym gap but may alter meaning, so compare it with the original.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/015-query-understanding-and-search-error-analysis.png)

Identify whether failures come from spelling, scope, entity confusion, synonyms, or missing documents. Use representative slices and examine raw candidate lists. A query rewrite can fix a synonym gap but may alter meaning, so compare it with the original.


<a id="recommendation-systems"></a>
## 80 · Recommendation Systems

A recommender predicts useful future items based on observable user, item, and context signals. Distinguish voluntary engagement or satisfaction from exposure. A system can make popular things more popular while providing limited benefit to users.


<a id="collaborative-filtering"></a>
### 80.1 · Collaborative Filtering

Collaborative filtering uses patterns of interactions across users and items. Two people with similar histories can suggest useful items to each other. It weakens when interaction data are sparse or missing, so compare content and popularity for cold users and items.


<a id="user-based"></a>
#### 80.1.1 · User Based

![User-based filtering finds users who interacted with similar items and aggregates their preferences. It is interpretable in a small collection. On large data, users may have few shared items and neighbors can be expensive to maintain.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/018-user-based.png)

User-based filtering finds users who interacted with similar items and aggregates their preferences. It is interpretable in a small collection. On large data, users may have few shared items and neighbors can be expensive to maintain.


<a id="item-based"></a>
#### 80.1.2 · Item Based

![Item-based methods recommend items often co-consumed with the user's observed items. They work when item neighborhoods are relatively stable and can be precomputed. Raw co-occurrence can overfavor very popular items, so normalize and evaluate novelty.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/019-item-based.png)

Item-based methods recommend items often co-consumed with the user's observed items. They work when item neighborhoods are relatively stable and can be precomputed. Raw co-occurrence can overfavor very popular items, so normalize and evaluate novelty.


<a id="matrix-factorization"></a>
#### 80.1.3 · Matrix Factorization

![Matrix factorization approximates an interaction matrix by low-dimensional user and item factors. A dot product scores a pair. With implicit data, distinguish observations from sampled unknowns and test cold-start cases, because an item without interactions has no reliable learned factor.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/020-matrix-factorization.png)

Matrix factorization approximates an interaction matrix by low-dimensional user and item factors. A dot product scores a pair. With implicit data, distinguish observations from sampled unknowns and test cold-start cases, because an item without interactions has no reliable learned factor.

**Worked process — A latent-factor recommender scores an item with a dot product**

![A latent-factor recommender scores an item with a dot product. User vector=(1,.5); item A=(2,0), item B=(1,3); biases fixed at zero. Score A=1×2+.5×0=2. Score B=1×1+.5×3=2.5. Rank B before A among eligible items, then apply business constraints and serving policy.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/035-matrix-factorization-worked-calculation.png)

User vector=[1,.5]; item A=[2,0], item B=[1,3]; biases fixed at zero.

Fit user and item representations from the allowed interaction objective, with a declared treatment of unobserved pairs.

Score A=1×2+.5×0=2. Score B=1×1+.5×3=2.5.

Rank B before A among eligible items, then apply business constraints and serving policy.

**When this helps.** Useful when interaction structure supports collaborative patterns. Compare cold-start and popular-item baselines.

**Check before applying.** A missing interaction can mean unexposed, uninterested, or unobserved. Training labels and negative sampling change the learned score.


<a id="content-based-filtering"></a>
### 80.2 · Content Based Filtering

![Content-based filtering uses item attributes such as text, categories, or images and compares them with a profile or query. It can cover new items immediately if features are available. It may repeat familiar attributes without discovering useful surprises.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/021-content-based-filtering.png)

Content-based filtering uses item attributes such as text, categories, or images and compares them with a profile or query. It can cover new items immediately if features are available. It may repeat familiar attributes without discovering useful surprises.


<a id="hybrid-methods"></a>
### 80.3 · Hybrid Methods

![A hybrid can combine candidate sets, combine features in a learned scorer, or switch strategies by user state. For example, rank interesting content for a new user and incorporate collaborative scores when enough history exists. Evaluate the components independently to understand the contribution.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/022-hybrid-methods.png)

A hybrid can combine candidate sets, combine features in a learned scorer, or switch strategies by user state. For example, rank interesting content for a new user and incorporate collaborative scores when enough history exists. Evaluate the components independently to understand the contribution.


<a id="deep-learning-for-recsys"></a>
### 80.4 · Deep Learning for RecSys

Deep models can learn interactions among users, items, text, and sequence context. Compare with factorization and tree baselines before adding complexity. Verify that training and serving construct histories in the same way and that added compute improves a measured outcome.


<a id="neural-collaborative-filtering"></a>
#### 80.4.1 · Neural Collaborative Filtering

![Neural collaborative filtering learns a richer scoring function over user and item representations than a simple dot product. Use it when interactions are abundant and nonlinear patterns appear useful. Check whether the gain persists under time-aware testing rather than a favorable random split.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/024-neural-collaborative-filtering.png)

Neural collaborative filtering learns a richer scoring function over user and item representations than a simple dot product. Use it when interactions are abundant and nonlinear patterns appear useful. Check whether the gain persists under time-aware testing rather than a favorable random split.


<a id="graph-neural-networks"></a>
#### 80.4.2 · Graph Neural Networks

![A graph recommender follows relations among users, items, or attributes through graph aggregation. It can exploit multi-hop context. Avoid representing future interactions in the training graph, and compare against simpler item-neighbor models under the same candidate budget.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/025-graph-neural-networks.png)

A graph recommender follows relations among users, items, or attributes through graph aggregation. It can exploit multi-hop context. Avoid representing future interactions in the training graph, and compare against simpler item-neighbor models under the same candidate budget.


<a id="evaluation-metrics"></a>
### 80.5 · Evaluation Metrics

![Evaluate candidate recall, order quality, and satisfaction or repeat usage after release. Report metrics per active cohort and including unseen items, not only overall. An offline metric can reward imitating old exposures even if the new list is less useful.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/026-evaluation-metrics.png)

Evaluate candidate recall, order quality, and satisfaction or repeat usage after release. Report metrics per active cohort and including unseen items, not only overall. An offline metric can reward imitating old exposures even if the new list is less useful.


<a id="popularity-baselines-and-cold-start"></a>
### 80.6 · Popularity Baselines and Cold Start

![Recently popular items by context make a cheap baseline. For new users or items, use coarse preferences, metadata, or controlled exploration. Measure performance by history depth and avoid evaluating cold-start improvement only on established users.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/027-popularity-baselines-and-cold-start.png)

Recently popular items by context make a cheap baseline. For new users or items, use coarse preferences, metadata, or controlled exploration. Measure performance by history depth and avoid evaluating cold-start improvement only on established users.


<a id="implicit-feedback-negative-sampling-and-exposure-bias"></a>
### 80.7 · Implicit Feedback Negative Sampling and Exposure Bias

![Clicks and purchases show observed actions, while an unseen item may simply never have been shown. Treat sampled negatives as uncertain and match sampling to the intended objective. Logged exposure or randomized tests can reveal position effects that naive training would mistake for preference.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/028-implicit-feedback-negative-sampling-and-exposure-bias.png)

Clicks and purchases show observed actions, while an unseen item may simply never have been shown. Treat sampled negatives as uncertain and match sampling to the intended objective. Logged exposure or randomized tests can reveal position effects that naive training would mistake for preference.


<a id="candidate-generation-and-multi-stage-ranking"></a>
### 80.8 · Candidate Generation and Multi Stage Ranking

![Retrieve candidates from co-occurrence, text similarity, and popularity, then rank for relevance and apply explicit layout requirements. Monitor each stage separately. A late diversity rule cannot recover alternative items if the first stage returned duplicates or all popular inventory.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/029-candidate-generation-and-multi-stage-ranking.png)

Retrieve candidates from co-occurrence, text similarity, and popularity, then rank for relevance and apply explicit layout requirements. Monitor each stage separately. A late diversity rule cannot recover alternative items if the first stage returned duplicates or all popular inventory.


<a id="diversity-coverage-and-long-term-utility"></a>
### 80.9 · Diversity Coverage and Long Term Utility

![Track catalog coverage, item and category diversity, and longer-term user outcomes alongside clicks. A configurable reranker can trade a small relevance loss for more distinct suggestions. Check whether greater diversity actually improves the intended experience within a cohort.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/030-diversity-coverage-and-long-term-utility.png)

Track catalog coverage, item and category diversity, and longer-term user outcomes alongside clicks. A configurable reranker can trade a small relevance loss for more distinct suggestions. Check whether greater diversity actually improves the intended experience within a cohort.


<a id="time-based-offline-evaluation-and-online-experiments"></a>
### 80.10 · Time Based Offline Evaluation and Online Experiments

![Split interactions chronologically and build every user's input from events available at the recommendation time. Compare policies online under a randomized design when appropriate, with a predefined guardrail and a user-level analysis. Detect novelty effects before claiming lasting impact.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/031-time-based-offline-evaluation-and-online-experiments.png)

Split interactions chronologically and build every user's input from events available at the recommendation time. Compare policies online under a randomized design when appropriate, with a predefined guardrail and a user-level analysis. Detect novelty effects before claiming lasting impact.


<a id="recommendation-system-lab"></a>
### 80.11 · Recommendation System Lab

![Use a small book history table. Reserve the most recent purchases as test targets, compare popularity, item co-occurrence, and content similarity, and report recall and coverage by known or new reader. Inspect three misses to determine whether retrieval or ranking failed.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/032-recommendation-system-lab.png)

Use a small book history table. Reserve the most recent purchases as test targets, compare popularity, item co-occurrence, and content similarity, and report recall and coverage by known or new reader. Inspect three misses to determine whether retrieval or ranking failed.


<a id="ai-find-where-a-relevant-item-disappears"></a>
## 81 · Find where a relevant item disappears

![Situation. For a query seeking a wheelchair-accessible flat, stage 1 retrieves 100 candidates and stage 2 reranks the best 20. If curated relevant items never reach the first list, reranking cannot recover them. Reason through it. Measure recall at 100 and then compute NDCG at 10 from graded relevance. Compare a lexical baseline with a hybrid retrieval system, and keep structured accessibility requirements before reranking. Verify. Track new listings and broad queries separately. Offline relevance labels may not reflect position bias in clicks. Measure online saves and complaints without relaxing eligibility constraints.](../images/curriculum/03-Artificial-Intelligence/02-Applied-AI/04-Search-Ranking-and-Recommendations/033-practical-case.png)

For a query seeking a wheelchair-accessible flat, stage 1 retrieves 100 candidates and stage 2 reranks the best 20. If curated relevant items never reach the first list, reranking cannot recover them.

Measure recall at 100 and then compute NDCG at 10 from graded relevance. Compare a lexical baseline with a hybrid retrieval system, and keep structured accessibility requirements before reranking.

Track new listings and broad queries separately. Offline relevance labels may not reflect position bias in clicks. Measure online saves and complaints without relaxing eligibility constraints.


<a id="when-to-use-prompting-retrieval-or-a-tool-workflow"></a>
## 82 · When to use prompting, retrieval, or a tool workflow

![Choose the simplest system that passes a held-out task set. Fluent wording is weak evidence that the result is correct.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/004-when-to-use-prompting-retrieval-or-a-tool-workflow.png)

| Need | Start with | Failure to check |
| --- | --- | --- |
| Explain or transform supplied text | Clear prompt and output schema | Fabricated fields or unsupported claims |
| Answer from a changing policy corpus | Retrieval plus cited generation | Missing or stale evidence |
| Perform a permitted lookup or action | Typed tool with deterministic validation | Wrong arguments, authorization, or repeated effects |

Choose the simplest system that passes a held-out task set. Fluent wording is weak evidence that the result is correct.

**Worked process — A system choice follows the source of the required answer**

![A system choice follows the source of the required answer. Ticket asks for current parcel status and a policy deadline. Parcel lookup returns delivered_at=day 2; policy allows 7 days after delivery. Deadline=day 2+7=day 9. A draft can report day 9 with the lookup and versioned policy evidence. The arithmetic should be checked by deterministic logic.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/007-when-to-use-prompting-retrieval-or-a-tool-workflow-worked-calculation.png)

Ticket asks for current parcel status and a policy deadline.

Identify which fields come from structured state, which require source retrieval, and which require language generation. Fetch and validate before drafting.

Parcel lookup returns delivered_at=day 2; policy allows 7 days after delivery. Deadline=day 2+7=day 9.

A draft can report day 9 with the lookup and versioned policy evidence. The arithmetic should be checked by deterministic logic.

**When this helps.** Use a workflow that makes source versions and derived fields visible to the operator.

**Check before applying.** Missing or conflicting dates need a defined resolution path. The example uses abstract days and a supplied policy rule.


<a id="ai-route-a-document-assistant-through-evidence-and-actions"></a>
## 83 · Route a document assistant through evidence and actions

![Situation. A user asks when a policy renews. Route lookup questions to versioned documents and return cited passages. For changes to a policy, use a separate action workflow with validated inputs. Reason through it. Record query, document versions, ranking, and a structured result. Test missing, conflicting, and outdated sources. A generated answer can be fluent even when the relevant version was never retrieved. Verify. Choose a deterministic action path when the steps are fixed. Add an agent only when the task genuinely requires choosing between paths, and evaluate each tool decision separately.](../images/curriculum/03-Artificial-Intelligence/03-AI-Systems-and-Applications/006-practical-case.png)

A user asks when a policy renews. Route lookup questions to versioned documents and return cited passages. For changes to a policy, use a separate action workflow with validated inputs.

Record query, document versions, ranking, and a structured result. Test missing, conflicting, and outdated sources. A generated answer can be fluent even when the relevant version was never retrieved.

Choose a deterministic action path when the steps are fixed. Add an agent only when the task genuinely requires choosing between paths, and evaluate each tool decision separately.

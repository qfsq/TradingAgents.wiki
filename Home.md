Welcome to the TradingAgents wiki!
# TradingAgents-Pro 功能与技术规范白皮书 (v1.0)

**文档状态**：✅ 已定稿 (Ready for Development)  
**架构核心**：All-in-One PostgreSQL 极简高可用架构  
**更新日期**：2026-08-26  

---

## 一、 项目概述与架构愿景

**TradingAgents-Pro** 是一个基于大语言模型（LLM）的企业级多智能体金融投研与交易决策平台。系统通过模拟顶级投研机构的协作闭环，提供从数据获取、多维分析、红蓝对抗辩论到最终风控决策的全流程自动化服务。

### 1.1 架构愿景：All-in-One 极简数据底座
本项目确立 **“单一 PostgreSQL 16+ 集群”** 为系统**唯一的数据存储与处理引擎**。通过深度挖掘 PostgreSQL 的原生高级特性（JSONB、UNLOGGED 表、SKIP LOCKED 并发控制、pg_cron 调度），全面承载结构化行情、非结构化研报、高频会话缓存及分布式任务队列。
*   **极简运维**：消除多数据库组件带来的运维复杂度、数据同步延迟与一致性风险。
*   **极致降本**：大幅降低服务器资源占用与云数据库实例账单。
*   **强一致性**：确保跨模块（如：用户扣费、任务下发、研报生成）的 ACID 事务保障。

---

## 二、 核心业务功能规范

### 2.1 意图驱动的自然语言交互 (NLP Intent)
*   **规范**：摒弃传统表单，用户直接输入自然语言（如：“深度分析茅台近期短线资金面，并对比五粮液”）。
*   **处理流**：系统通过 LLM 提取实体（标的、周期、维度），自动路由至对应的 Agent 工作流，支持多标的并发分析。

### 2.2 全市场与多资产覆盖
*   **规范**：原生支持 A股（含特色数据）、港股、美股及中国商品期货市场。
*   **数据适配**：针对不同市场自动切换交易规则、交易时间及特色数据源（如 A股龙虎榜/解禁、期货持仓/基差）。

### 2.3 辩论过程 Token 级流式可视化
*   **规范**：前端提供“辩论对战看板”。Agent 进行多空对抗或风控博弈时，前端以侧边栏或时间轴形式，**Token 级实时流式展示**每位 Agent 的思考过程（Thought）和发言（Action）。
*   **交互**：支持暂停、回放，或查看特定 Agent 的历史发言高亮。

### 2.4 业务闭环：持仓追踪与定时调度
*   **持仓看板**：支持导入持仓，系统自动关联标的，计算实时盈亏，并将持仓标的自动加入“定时分析队列”。
*   **定时调度**：支持配置 Cron 表达式或固定周期，系统自动触发分析任务，生成研报并推送。

### 2.5 SaaS 商业化与多租户计费
*   **规范**：内置用户中心与计费网关。
*   **计费模型**：支持“基础订阅制 + 高级分析点数扣费”。批量分析、深度辩论扣除相应点数。
*   **API 开放**：为付费用户提供 RESTful API 接口，支持集成到自有量化系统。

---

## 三、 唯一数据底座规范：PostgreSQL

系统所有数据持久化、缓存、队列需求均由 **PostgreSQL 16+** 承载，通过 **PgBouncer** 提供连接池，确保高并发下的稳定性。

### 3.1 核心表结构与存储规范

#### A. 时序与关系数据 (核心行情/财务)
*   **规范**：使用标准关系表，启用 `TimescaleDB` 扩展以优化海量时序数据（K线、Tick）的查询与压缩。
*   **核心表**：`symbols` (标的元数据), `market_data_daily` (K线), `financial_metrics` (财务指标)。

#### B. 非结构化数据 (JSONB + GIN 索引)
*   **规范**：使用 `JSONB` 类型存储动态 Schema 数据（如对话树、研报结构），必须建立 `GIN` 索引以支持内部字段的高效检索。
*   **核心表**：
    *   `agent_conversations`：存储多智能体完整对话树、思考链路。
    *   `research_reports`：存储最终研报结构、多维度评分、图表引用。
    *   `system_logs`：统一系统运行日志，支持按级别和模块查询。

#### C. 高频缓存与会话状态 (UNLOGGED 表)
*   **规范**：对于追求极致读写速度、允许崩溃后重建的数据（如 JWT Session、API 限流计数器、LLM 临时上下文），使用 **`UNLOGGED` 表**（不写 WAL 日志，性能媲美纯内存数据库）。
*   **核心表**：`user_sessions`, `api_rate_limits`。配合 `pg_cron` 定时清理过期数据。

#### D. 任务队列 (SKIP LOCKED 机制)
*   **规范**：使用关系表 + `FOR UPDATE SKIP LOCKED` 实现高并发、无锁冲突的分布式任务队列。
*   **核心表**：`data_sync_tasks`, `analysis_jobs`。多个 Worker 并发拉取任务时自动跳过已被锁定的行，保证任务不重复、不丢失。

### 3.2 数据库扩展与中间件规范
*   **必装扩展**：`pg_cron` (数据库内定时调度), `uuid-ossp` (主键生成), `pgvector` (未来 RAG 语义检索备用), `TimescaleDB` (时序优化)。
*   **连接池**：应用层与 PG 之间必须部署 **PgBouncer** (配置为 Transaction 池化模式)，支撑数千并发 Agent 调用。

---

## 四、 智能数据路由与同步机制 (Smart Data Router)

为解决外部 API 费用高昂及 Rate Limit 限制，所有 Agent 获取数据必须经过统一的“智能数据路由服务”，数据最终沉淀于本地 PG。

### 4.1 智能路由 Fallback 策略
当 Agent 请求某标的 `[start_date, end_date]` 的数据时，执行以下原子逻辑：
1.  **Local Hit (本地命中)**：查询 PG `market_data_daily`。若数据存在且 `last_updated >= 当前日期 - 1`（保证新鲜度），直接返回。**（成本 0，延迟 <10ms）**
2.  **External Fetch (外部获取)**：若数据缺失或过期，路由服务调用外部 Provider (yfinance/AkShare/Tushare)。
3.  **Upsert (回填)**：将获取的数据清洗后，通过 `INSERT ... ON CONFLICT DO UPDATE` 写入 PG。
4.  **Return**：返回完整数据给 Agent，并记录 `data_sync_logs`。

### 4.2 数据同步调度规范
*   **自动增量同步**：利用 `pg_cron`，根据各市场收盘时间（如 A股 16:00, 美股 05:00 EST）自动触发活跃标的（`is_active=true`）的增量拉取。
*   **人工触发同步**：提供管理后台 API `POST /api/v1/admin/sync-data`，支持强制绕过新鲜度校验，全量或指定标的紧急更新。

---

## 五、 多智能体协作网络规范 (14+ Agents)

系统采用分层状态机驱动 Agent 协作，所有状态均持久化于 PG。

### 5.1 角色定义与职责
*   **分析层 (Analysts - 6名)**：基本面、情绪、新闻、技术、宏观、主力资金/期货持仓。负责从数据中枢提取事实并输出初步观点。
*   **研究层 (Researchers - 3名)**：多头研究员、空头研究员、研究总监。
    *   *规范*：必须基于 Analyst 的输出进行 **Claim 驱动的结构化辩论**（至少 2 轮红蓝对抗），总监负责裁决并生成投资计划。
*   **决策与风控层 (Decision & Risk - 5名)**：交易员、激进风控、稳健风控、中性风控、组合经理。
    *   *规范*：交易员生成具体交易方案；三方风控基于不同风险偏好进行博弈审查；组合经理拥有一票否决权或最终审批权。

### 5.2 状态与上下文管理
*   所有 Agent 的中间状态（State）必须序列化后存入 PG 的 `agent_conversations` 表。
*   支持从任意 Checkpoint 恢复执行，防止长耗时分析因 LLM 超时或网络波动导致的全量重跑。

---

## 六、 系统接口与生态集成规范

### 6.1 内部 RESTful API 规范
*   **认证**：所有 API 必须通过 JWT (存储于 PG `user_sessions`) 或 API Key 认证。
*   **核心端点**：
    *   `POST /v1/analyze`：提交分析意图，返回 `job_id`。
    *   `GET /v1/jobs/{id}/stream`：SSE (Server-Sent Events) 流式返回辩论过程与最终结果。
    *   `GET /v1/reports`：分页查询历史结构化研报。
    *   `POST /v1/portfolio/import`：导入持仓数据。

### 6.2 外部生态集成 (MCP & Skills)
*   **MCP (Model Context Protocol) 支持**：系统内置 MCP Server，将“查询本地行情”、“触发分析”、“获取研报”封装为标准 MCP Tools，允许外部 AI 助手安全调用。
*   **Skill 发布**：将核心分析能力打包为 OpenClaw / Claude Code 的官方 Skill，允许外部 AI 编程助手直接调用本系统的投研能力。

---

## 七、 部署、运维与安全规范

### 7.1 容器化与 CI/CD
*   **规范**：提供基于 Docker 的多架构（amd64/arm64）镜像。
*   **编排**：提供 `docker-compose.yml` (单机 All-in-One 部署，包含 PG、PgBouncer、API、Scheduler) 和 `docker-compose.split.yml` (分布式部署)。
*   **流水线**：GitHub Actions 自动构建、测试、推送镜像。

### 7.2 日志与监控
*   **日志规范**：所有应用日志、错误堆栈、Agent 思考链路统一写入 PG 的 `system_logs` 和 `agent_conversations` 表。前端提供统一的“日志与审计看板”。
*   **监控**：暴露 Prometheus metrics 端点，监控 PG 连接池状态、任务队列深度、LLM API 调用成功率及延迟。

### 7.3 安全与合规
*   **数据安全**：用户的 LLM API Key 必须使用 AES-256 加密后存储于 PG。
*   **限流保护**：基于 PG `UNLOGGED` 表实现 API 级别的 IP/用户限流，防止恶意刷量。
*   **合规声明**：系统所有 UI 界面、生成的研报 PDF/Word 中，**必须强制包含**“仅供学习研究，不构成投资建议，实盘风险自担”的免责声明。
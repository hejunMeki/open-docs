# open-docs# OpenClaw 多租户平台 — 分层架构图

> 图示风格：**分层架构**（系统怎么拆），展示系统内部模块组成与层次关系。
> 配合 `multi-tenant-platform-design.md` 中的数据流图（系统怎么连）互补阅读。

---

## 总览：分层架构

```mermaid
graph TB
  %% ============================================================
  %% Layer 1: 用户接入层
  %% ============================================================
  subgraph L1 ["🔷 用户接入层"]
    direction LR
    L1_User["终端用户<br/>(Web App)"]
    L1_TenantAdmin["租户管理员<br/>(管理控制台)"]
    L1_SuperAdmin["平台超管<br/>(平台管理后台)"]
  end

  %% ============================================================
  %% Layer 2: Platform 服务层
  %% ============================================================
  subgraph L2 ["🔷 Platform 服务层 (platform-api · Fastify)"]
    direction LR

    subgraph L2_Auth ["认证鉴权"]
      L2_Login["登录/注册"]
      L2_JWT["JWT 签发<br/>userId · tenantId<br/>tenantSlug · role"]
      L2_Refresh["Token 刷新"]
    end

    subgraph L2_TenantMgmt ["租户管理"]
      L2_TenantCRUD["租户 CRUD"]
      L2_TenantCfg["租户配置<br/>(SOUL.md · Skills<br/>模型选择)"]
      L2_UserMgmt["用户管理<br/>(邀请·角色·禁用)"]
    end

    subgraph L2_UserAPI ["用户 API"]
      L2_Sessions["会话列表/详情"]
      L2_Memory["记忆查看"]
      L2_Prefs["个人偏好"]
    end

    subgraph L2_WSProxy ["WebSocket 代理"]
      L2_ChatProxy["chat-proxy<br/>JWT → multiUserToken<br/>+ agentId 注入"]
    end

    subgraph L2_PlatformMgmt ["平台管理"]
      L2_PlatformCfg["全局配置"]
      L2_ModelMgmt["模型 Provider 管理"]
      L2_TenantList["租户编排"]
    end
  end

  %% ============================================================
  %% Layer 3: OpenClaw Gateway (多租户扩展)
  %% ============================================================
  subgraph L3 ["🔷 OpenClaw Gateway (单进程 · 多租户扩展)"]
    direction TB

    subgraph L3_Gateway ["消息网关"]
      direction LR
      L3_WS["WebSocket Server"]
      L3_Router["Agent 路由<br/>(ConnectParams.agentId)"]
      L3_JWTVerify["JWT 验证<br/>multiUserToken 解析"]
      L3_Bindings["Bindings<br/>(原生路由·备用)"]
    end

    subgraph L3_MultiTenant ["多租户扩展层 (src/multi-tenant/)"]
      direction LR

      subgraph L3_Permissions ["权限控制"]
        L3_ToolGuard["tool-guard<br/>工具权限拦截"]
        L3_FileClassifier["file-classifier<br/>用户级 vs 租户级"]
        L3_RoleCheck["角色检查<br/>user · admin · owner"]
      end

      subgraph L3_Intercept ["文件拦截"]
        L3_WSIntercept["workspace-interceptor<br/>MEMORY.md · USER.md"]
        L3_SessIntercept["session-interceptor<br/>sessions.json · JSONL"]
        L3_BootIntercept["bootstrap-interceptor<br/>会话启动时拦截"]
      end
    end

    subgraph L3_Runtime ["Agent Runtime (per-tenant)"]
      direction LR

      subgraph L3_AgentA ["Agent: tenant-a"]
        L3_SoulA["SOUL.md<br/>(人设)"]
        L3_SkillsA["Skills<br/>(工作区)"]
        L3_ModelA["Model<br/>(openai/gpt-4o)"]
      end

      subgraph L3_AgentB ["Agent: tenant-b"]
        L3_SoulB["SOUL.md<br/>(不同人设)"]
        L3_SkillsB["Skills<br/>(不同能力)"]
        L3_ModelB["Model<br/>(claude-3)"]
      end

      L3_AgentN["Agent: tenant-N<br/>..."]
    end

    subgraph L3_Core ["Agent 核心模块 (OpenClaw 原生)"]
      direction LR

      subgraph L3_Session ["Session Manager"]
        L3_SessCreate["会话创建"]
        L3_SessLoad["会话加载"]
        L3_SessScope["dmScope 隔离<br/>(per-channel-peer)"]
      end

      subgraph L3_MemoryMod ["Memory"]
        L3_LongMem["长期记忆<br/>(MEMORY.md)"]
        L3_DailyLog["每日日志<br/>(memory/YYYY-MM-DD.md)"]
        L3_MemMgmt["记忆管理<br/>(压缩·归档)"]
      end

      subgraph L3_AgentCore ["Agent Core"]
        L3_Bootstrap["Bootstrap<br/>(上下文组装)"]
        L3_RunLoop["Run Loop<br/>(tool-call循环)"]
        L3_LLMInvoke["LLM Invoke<br/>(流式输出)"]
      end

      subgraph L3_Sandbox ["Sandbox & Tools"]
        L3_FileTools["文件读写工具"]
        L3_ExecTool["Shell 执行"]
        L3_WebTools["Web 搜索/抓取"]
        L3_SkillsTool["Skills 安装"]
      end
    end

    subgraph L3_Adapter ["存储适配器 (src/multi-tenant/adapter/)"]
      direction LR
      L3_AdapterIF["IUserDataAdapter<br/>(接口定义)"]
      L3_PGAdapter["pg-adapter<br/>(PostgreSQL 实现)"]
      L3_PGClient["pg-client<br/>(连接池管理)"]
    end
  end

  %% ============================================================
  %% Layer 4: 数据与外部服务
  %% ============================================================
  subgraph L4 ["🔷 数据与外部服务"]
    direction LR

    subgraph L4_DB ["PostgreSQL"]
      direction TB
      subgraph L4_PlatformDB ["平台元数据"]
        L4_Tenants["oc_tenants"]
        L4_Users["oc_users"]
        L4_TenantUsers["oc_tenant_users"]
        L4_TenantCfg["oc_tenant_config"]
      end

      subgraph L4_UserDB ["用户数据 (存储适配器写入)"]
        L4_UserSessions["oc_user_sessions"]
        L4_Transcripts["oc_user_transcripts"]
        L4_UserMemory["oc_user_memory"]
        L4_DailyLogs["oc_user_daily_logs"]
        L4_UserCtx["oc_user_context"]
      end
    end

    subgraph L4_Disk ["磁盘 (stateDir)"]
      L4_OCJson["openclaw.json<br/>(agents.list · models)"]
      L4_Workspaces["workspaces/<br/>(per-tenant 目录)"]
      L4_SharedSkills["skills/<br/>(受管 Skills)"]
    end

    subgraph L4_External ["外部服务"]
      L4_LLM["LLM Providers<br/>(OpenAI · Anthropic<br/>共享 Provider 池)"]
    end
  end

  %% ============================================================
  %% 层间连接 (关键数据流)
  %% ============================================================
  L1_User -->|"REST / WS"| L2
  L1_TenantAdmin -->|"REST"| L2
  L1_SuperAdmin -->|"REST"| L2

  L2_ChatProxy -->|"WebSocket<br/>multiUserToken + agentId"| L3_Gateway

  L3_Gateway --> L3_MultiTenant
  L3_MultiTenant --> L3_Runtime
  L3_Runtime --> L3_Core
  L3_Core --> L3_Adapter

  L3_Adapter -->|"SQL"| L4_UserDB
  L3_Runtime -->|"读取 workspace 文件"| L4_Disk
  L3_AgentCore -->|"HTTPS"| L4_LLM
  L2_TenantMgmt -->|"SQL"| L4_PlatformDB
  L2_TenantCfg -->|"读写文件"| L4_Disk
  L2_UserAPI -->|"SQL"| L4_UserDB
```

---

## 模块详解：OpenClaw Gateway 内部结构

```mermaid
graph TB
  subgraph GW ["OpenClaw Gateway 进程"]
    direction TB

    subgraph Entrypoint ["入口 (server.impl.ts)"]
      Init["进程启动"]
      LoadConfig["加载 openclaw.json"]
      InitAdapter["初始化存储适配器<br/>(DB 连接池)"]
      InitAgents["加载 agents.list<br/>(创建 Agent 实例)"]
    end

    subgraph Connection ["连接处理 (message-handler.ts)"]
      direction LR
      WSAccept["WebSocket 握手"]
      AuthGW["验证 Gateway Auth Token"]
      ParseJWT["解析 multiUserToken<br/>(JWT → userId · tenantSlug · role)"]
      MatchAgent["agentId 路由<br/>(验证 agentId === tenantSlug)"]
      InjectCtx["注入 client.multiUser 上下文"]
    end

    subgraph Processing ["请求处理"]
      direction LR

      subgraph Bootstrap ["会话 Bootstrap"]
        ReadSoul["① 读 SOUL.md<br/>→ 租户磁盘 ✅"]
        ReadAgentsMD["② 读 AGENTS.md<br/>→ 租户磁盘 ✅"]
        ReadMemory["③ 读 MEMORY.md<br/>→ 存储适配器 → DB"]
        ReadUser["④ 读 USER.md<br/>→ 存储适配器 → DB"]
        ReadDaily["⑤ 读 daily log<br/>→ 存储适配器 → DB"]
        Assemble["⑥ 组装上下文"]
      end

      subgraph ToolExec ["工具执行 (带权限拦截)"]
        ToolCall["Agent 请求工具调用"]
        L1Check["第一层: 原生 tools.deny<br/>(静态 per-agent)"]
        L2Check["第二层: tool-guard<br/>(动态 per-role)"]
        FileRoute{"文件分类器"}
        UserWrite["用户级写入<br/>→ 存储适配器"]
        TenantWrite["租户级写入<br/>→ 角色检查"]
        Reject["拒绝<br/>(权限不足)"]
      end
    end

    subgraph Adapter ["存储适配器"]
      direction LR
      AdapterDispatch["路由分发"]
      SessAdapter["Session 适配器<br/>listSessions · appendTranscript"]
      MemAdapter["Memory 适配器<br/>readMemory · writeMemory"]
      CtxAdapter["Context 适配器<br/>readUserContext · writeUserContext"]
      LogAdapter["DailyLog 适配器<br/>readDailyLog · writeDailyLog"]
    end
  end

  Init --> LoadConfig --> InitAdapter --> InitAgents
  WSAccept --> AuthGW --> ParseJWT --> MatchAgent --> InjectCtx
  InjectCtx --> Bootstrap
  ReadSoul --> Assemble
  ReadAgentsMD --> Assemble
  ReadMemory --> Assemble
  ReadUser --> Assemble
  ReadDaily --> Assemble

  ToolCall --> L1Check --> L2Check --> FileRoute
  FileRoute -->|"MEMORY.md · USER.md · memory/*"| UserWrite
  FileRoute -->|"SOUL.md · AGENTS.md · skills/"| TenantWrite
  TenantWrite -->|"role = user"| Reject

  UserWrite --> AdapterDispatch
  AdapterDispatch --> SessAdapter
  AdapterDispatch --> MemAdapter
  AdapterDispatch --> CtxAdapter
  AdapterDispatch --> LogAdapter
```

---

## 数据隔离三层模型

```mermaid
graph LR
  subgraph Platform ["平台层 (全局共享)"]
    direction TB
    P1["openclaw.json"]
    P2["models.providers<br/>(API Key 池)"]
    P3["stateDir/skills/<br/>(受管 Skills)"]
    P4["gateway 配置<br/>(端口 · 认证)"]
  end

  subgraph Tenant ["租户层 (per-Agent 隔离)"]
    direction TB
    T1["SOUL.md<br/>(Agent 人设)"]
    T2["AGENTS.md<br/>(Agent 指令)"]
    T3["workspace/skills/<br/>(工作区 Skills)"]
    T4["agents.list[].model<br/>(模型选择)"]
    T5["agents.list[].tools<br/>(工具白/黑名单)"]
  end

  subgraph User ["用户层 (per-user 隔离 → DB)"]
    direction TB
    U1["MEMORY.md<br/>(长期记忆)"]
    U2["USER.md<br/>(用户上下文)"]
    U3["sessions/<br/>(会话 + 对话记录)"]
    U4["memory/YYYY-MM-DD.md<br/>(每日日志)"]
    U5["preferences<br/>(个人偏好)"]
  end

  Platform ---|"所有 Agent 共享"| Tenant
  Tenant ---|"每个用户独立"| User

  Platform -.-|"磁盘"| P_Storage["📁 磁盘存储"]
  Tenant -.-|"磁盘"| T_Storage["📁 per-agent workspace"]
  User -.-|"数据库"| U_Storage["🗄️ PostgreSQL<br/>(agent_id, user_id)"]
```

---

## 角色与权限拦截

```mermaid
graph TB
  subgraph Roles ["角色层级"]
    direction LR
    SuperAdmin["平台超管<br/>(superadmin)"]
    Owner["租户所有者<br/>(owner)"]
    Admin["租户管理员<br/>(admin)"]
    User["租户用户<br/>(user)"]
  end

  subgraph Perms ["权限控制点"]
    direction TB

    subgraph PlatformPerms ["平台操作"]
      PP1["创建/删除租户"]
      PP2["全局模型配置"]
    end

    subgraph TenantPerms ["租户操作"]
      TP1["编辑 SOUL.md"]
      TP2["管理 Skills"]
      TP3["管理用户"]
      TP4["选择模型"]
      TP5["执行 Shell"]
    end

    subgraph UserPerms ["用户操作"]
      UP1["聊天 (使用 Agent)"]
      UP2["查看/删除会话"]
      UP3["管理个人偏好"]
    end

    subgraph InterceptLayer ["Gateway 内拦截 (两层策略)"]
      IL1["第一层: agents.list[].tools.deny<br/>(原生静态 · per-agent)"]
      IL2["第二层: tool-guard.ts<br/>(自定义动态 · per-role)"]
    end
  end

  SuperAdmin --> PP1 & PP2
  Owner --> TP1 & TP2 & TP3 & TP4 & TP5
  Admin --> TP1 & TP2 & TP4
  User --> UP1 & UP2 & UP3
  User -.->|"被拦截"| IL1
  IL1 --> IL2
```

---

## 部署架构

```mermaid
graph TB
  subgraph Client ["客户端"]
    Browser["浏览器"]
  end

  subgraph Infra ["基础设施"]
    LB["Load Balancer / Nginx"]

    subgraph AppLayer ["应用层"]
      direction LR
      FE["Platform 前端<br/>(Next.js · CDN)"]
      API1["Platform API #1"]
      API2["Platform API #2"]
    end

    subgraph GWLayer ["Gateway 层"]
      direction LR
      GW1["OpenClaw Gateway #1<br/>(Agent A · B · C ...)"]
      GW2["OpenClaw Gateway #2<br/>(同配置 · 水平扩展)"]
    end

    subgraph Storage ["存储层"]
      direction LR
      PG_Primary[("PostgreSQL Primary")]
      PG_Replica[("PostgreSQL Replica")]
      SharedDisk[("共享磁盘 / NFS<br/>openclaw.json<br/>workspaces/")]
    end
  end

  subgraph External ["外部"]
    LLM["LLM API Providers"]
  end

  Browser --> LB
  LB --> FE
  LB -->|"REST"| API1 & API2
  LB -->|"WS (sticky)"| GW1 & GW2

  API1 & API2 --> PG_Primary
  API1 & API2 -->|"文件管理"| SharedDisk
  GW1 & GW2 -->|"存储适配器"| PG_Primary
  GW1 & GW2 -->|"配置 + workspace"| SharedDisk
  GW1 & GW2 -->|"HTTPS"| LLM
  PG_Primary --> PG_Replica
```

---

## 图例说明

| 层级 | 核心关注点 | 关键模块 |
|------|-----------|---------|
| **用户接入层** | 三类用户入口 | Web App · 管理控制台 · 平台后台 |
| **Platform 服务层** | 业务逻辑 + 认证 | 认证鉴权 · 租户管理 · 用户 API · WS 代理 |
| **OpenClaw Gateway** | Agent 运行时 + 多租户扩展 | 消息网关 · 权限控制 · 存储适配器 · Agent Runtime |
| **数据与外部服务** | 持久化 + 外部调用 | PostgreSQL · 磁盘 · LLM Providers |

### OpenClaw Gateway 内部关键模块

| 模块 | 来源 | 职责 |
|------|------|------|
| 消息网关 | 原生 + 改造 | WebSocket 连接管理、Agent 路由（新增 agentId） |
| 多租户扩展层 | **新增** | 权限拦截、文件分类、存储适配器（9 处内核改动的核心） |
| Agent Runtime | 原生 | per-tenant Agent 实例，各自独立 workspace |
| Agent Core | 原生 | Bootstrap · Run Loop · LLM 调用 · 工具执行 |
| Session Manager | 原生 + 拦截 | 会话管理（dmScope 隔离 + 存储适配器重定向） |
| Memory | 原生 + 拦截 | 记忆读写（存储适配器重定向到 DB） |
| 存储适配器 | **新增** | IUserDataAdapter 接口 · PostgreSQL 实现 · 连接池 |

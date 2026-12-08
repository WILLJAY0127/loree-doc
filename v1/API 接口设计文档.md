# 知鹿 — 个人学习执行力与知识沉淀系统 — API 接口设计文档

> **文档定位**：本文件定义系统全部 RESTful API 接口，按限界上下文分组，Command（写）/ Query（读）分离，每个接口标注角色鉴权要求。  
> 供前端开发、后端开发、接口联调统一对齐。生产环境通过 SpringDoc OpenAPI 自动生成 Swagger UI。

---

## 目录

1. [全局约定](#s1-全局约定)
2. [TaskManagement API](#s2-taskmanagement-api)
3. [KnowledgeNetwork API](#s3-knowledgenetwork-api)
4. [ReviewScheduling API](#s4-reviewscheduling-api)
5. [跨模块 API](#s5-跨模块-api)
6. [P1 模块 API](#s6-p1-模块-api)
7. [错误码定义](#s7-错误码定义)

---

## S1. 全局约定

### S1.1 基础规范

| 项目 | 约定 |
|------|------|
| Base URL | `/api/v1` |
| 数据格式 | JSON（`Content-Type: application/json`） |
| 字符编码 | UTF-8 |
| 时间格式 | ISO 8601（`2026-04-14T10:30:00Z`），统一 UTC |
| ID 格式 | UUID v7（时间有序） |
| 分页 | Query 接口支持 `?page=0&size=20`，返回 `totalElements` + `totalPages` |
| 排序 | `?sort=createdAt,desc` |

### S1.2 角色鉴权

请求 Header 必须携带当前角色：

```
X-Current-Role: MIND    # 精神
X-Current-Role: BODY    # 身体
```

每个接口标注所需角色：
- `@MIND` — 仅精神可调用
- `@BODY` — 仅身体可调用
- `@ALL` — 精神和身体均可调用

未携带角色或角色不匹配时返回 `403 Forbidden`。

### S1.3 统一响应格式

**成功响应**：

```json
{
  "code": 200,
  "data": { ... },
  "timestamp": "2026-04-14T10:30:00Z"
}
```

**错误响应**：

```json
{
  "code": 40301,
  "message": "角色 BODY 无权执行此操作",
  "timestamp": "2026-04-14T10:30:00Z"
}
```

**分页响应**：

```json
{
  "code": 200,
  "data": {
    "content": [ ... ],
    "page": 0,
    "size": 20,
    "totalElements": 42,
    "totalPages": 3
  },
  "timestamp": "2026-04-14T10:30:00Z"
}
```

### S1.4 nullable 字段的序列化约定

后端 Jackson 全局配置 `serializationInclusion(NON_NULL)`：**字段值为 `null` 时，该字段会被整体省略，不会出现在响应 JSON 中**。

这影响所有标记为 nullable 的字段（如 `rejectReason`、`subModule`、`dueAt`、`mastery`、`completedAt`、`lastInspectionAt`、`priorityBefore`、`note` 等）：

- ✅ 字段值非 null：正常出现，例如 `"rejectReason": "理由"`
- ❌ 字段值为 null：**整个字段被省略**，前端拿到的对象上无此 key

前端类型契约推荐写法：

```typescript
interface TaskBoardRow {
  // ...
  rejectReason?: string | null  // 既兼容字段被省略（undefined）也兼容显式 null
}
```

代码层用 `value ? ... : ...` 或 `value ?? '—'` 模式安全访问。

---

## S2. TaskManagement API

### S2.1 Project — Command

#### POST /api/v1/projects — 创建项目

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 创建新学习项目，上限 5 个 |

**Request Body**：

```json
{
  "name": "CS61A 编程",
  "goal": "掌握递归、高阶函数、数据抽象",
  "period": "12 周"
}
```

| 字段 | 类型 | 必填 | 校验规则 |
|------|------|:----:|----------|
| name | string | Y | 非空，≤ 200 字符 |
| goal | string | N | ≤ 500 字符 |
| period | string | N | ≤ 100 字符 |

**Response 201**：

```json
{
  "code": 201,
  "data": {
    "projectId": "b0000001-0000-0000-0000-000000000001"
  }
}
```

**Error**：
- `40901` — 项目数量已达上限（5 个）

---

#### PUT /api/v1/projects/{projectId} — 编辑项目

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 修改项目名称、目标、周期 |

**Request Body**：

```json
{
  "name": "CS61A 编程（更新）",
  "goal": "新目标描述",
  "period": "16 周"
}
```

**Response 200**：`{ "code": 200 }`

**Error**：
- `40401` — 项目不存在

---

#### DELETE /api/v1/projects/{projectId} — 删除项目

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 删除项目（仅无关联任务时允许） |

**Response 204**：No Content

**Error**：
- `40902` — 项目下存在关联任务，不可删除

---

### S2.2 Project — Query

#### GET /api/v1/projects — 查询项目列表

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL` |
| 说明 | 返回所有项目（≤ 5 个），含任务统计 |

**Response 200**：

```json
{
  "code": 200,
  "data": [
    {
      "projectId": "b0000001-...",
      "name": "CS61A 编程",
      "goal": "掌握递归、高阶函数...",
      "period": "12 周",
      "taskCount": 8,
      "doneCount": 3,
      "createdAt": "2026-04-14T00:00:00Z"
    }
  ]
}
```

---

### S2.3 Task — Command

> **角色策略说明**：本节所有 Task 状态机操作（创建/编辑/start/submit/approve/reject/restart）都为 `@ALL`（MIND + BODY 双开放）。
> 这是产品有意识的取舍：单人使用场景下角色切换成本高于「严格分工」收益，故不强制 MIND 决策 / BODY 执行的二元约束。
> 若产品后续转向真严格分工，再回收为 `@MIND` / `@BODY`，并补 `RoleEnforcementTest`。

#### POST /api/v1/tasks — 创建任务

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL` |
| 说明 | 在指定项目下创建任务 |

**Request Body**：

```json
{
  "projectId": "b0000001-...",
  "title": "完成 Lab2 递归练习",
  "estimatedMinutes": 90,
  "acceptanceCriteria": "完成 3 道函数题，运行无报错",
  "subModule": "递归与高阶函数",
  "dueAt": "2026-04-15T18:00:00Z"
}
```

| 字段 | 类型 | 必填 | 校验规则 |
|------|------|:----:|----------|
| projectId | UUID | Y | 必须存在 |
| title | string | Y | 非空，「动作 + 内容」格式，≤ 500 字符 |
| estimatedMinutes | int | Y | 1 ≤ x ≤ 120 |
| acceptanceCriteria | string | Y | 非空，≤ 1000 字符 |
| subModule | string | N | ≤ 200 字符 |
| dueAt | datetime | N | ISO 8601，须为未来时间 |

**Response 201**：

```json
{
  "code": 201,
  "data": {
    "taskId": "c0000001-..."
  }
}
```

**Error**：
- `40001` — 标题格式不符合要求
- `40002` — 预估时长超过 120 分钟
- `40003` — 验收标准不可为空
- `40402` — 项目不存在

---

#### PUT /api/v1/tasks/{taskId} — 编辑任务

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL` |
| 说明 | 编辑任务信息（仅 TODO 状态允许编辑） |

**Request Body**：同创建，字段可选更新。

**Error**：
- `40904` — 任务非 TODO 状态，不可编辑

---

#### POST /api/v1/tasks/{taskId}/start — 开始执行

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL` |
| 说明 | 开始执行任务，TODO → IN_PROGRESS |

**Response 200**：`{ "code": 200 }`

**Error**：
- `40905` — 非法状态流转（当前状态不是 TODO）

---

#### POST /api/v1/tasks/{taskId}/submit — 提交验收

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL` |
| 说明 | 提交验收，IN_PROGRESS → PENDING_REVIEW |

**Response 200**：`{ "code": 200 }`

**Error**：
- `40905` — 非法状态流转

---

#### POST /api/v1/tasks/{taskId}/approve — 验收通过

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL` |
| 说明 | 验收通过，PENDING_REVIEW → PASSED_PENDING_KNOWLEDGE。触发 `TaskApprovedEvent`，M2 开放沉淀入口 |

**Response 200**：`{ "code": 200 }`

**Error**：
- `40905` — 非法状态流转

---

#### POST /api/v1/tasks/{taskId}/reject — 驳回

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL` |
| 说明 | 驳回任务，PENDING_REVIEW → REJECTED |

**Request Body**：

```json
{
  "reason": "递归函数没有处理边界条件，请补充测试"
}
```

| 字段 | 类型 | 必填 | 校验规则 |
|------|------|:----:|----------|
| reason | string | Y | 非空，≤ 500 字符 |

**Response 200**：`{ "code": 200 }`

**Error**：
- `40004` — 驳回原因不可为空
- `40905` — 非法状态流转

---

#### POST /api/v1/tasks/{taskId}/restart — 重新执行

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL` |
| 说明 | 重新执行被驳回的任务，REJECTED → IN_PROGRESS |

**Response 200**：`{ "code": 200 }`

**Error**：
- `40905` — 非法状态流转

---

### S2.4 Task — Query

#### GET /api/v1/tasks — 查询任务列表

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL` |
| 说明 | 按条件筛选任务列表。身体视图下顺延/驳回任务优先展示 |

**Query Parameters**：

| 参数 | 类型 | 说明 |
|------|------|------|
| projectId | UUID | 按项目筛选 |
| status | string | 按状态筛选，支持逗号分隔多值：`TODO,IN_PROGRESS` |
| isCarriedOver | boolean | 是否仅显示顺延任务 |
| page | int | 页码（默认 0） |
| size | int | 每页大小（默认 20） |
| sort | string | 排序字段（默认 `createdAt,desc`） |

**Response 200**：

```json
{
  "code": 200,
  "data": {
    "content": [
      {
        "taskId": "c0000001-...",
        "projectId": "b0000001-...",
        "projectName": "CS61A 编程",
        "title": "完成 Lab2 递归练习",
        "status": "REJECTED",
        "estimatedMinutes": 90,
        "acceptanceCriteria": "完成 3 道函数题，运行无报错",
        "rejectReason": "递归函数没有处理边界条件",
        "isCarriedOver": true,
        "createdAt": "2026-04-13T10:00:00Z",
        "updatedAt": "2026-04-13T16:00:00Z"
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 1,
    "totalPages": 1
  }
}
```

---

#### GET /api/v1/tasks/{taskId} — 查询任务详情

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL` |
| 说明 | 任务完整信息，含关联知识点数量 |

**Response 200**：

```json
{
  "code": 200,
  "data": {
    "taskId": "c0000001-...",
    "projectId": "b0000001-...",
    "projectName": "CS61A 编程",
    "title": "完成 Lab2 递归练习",
    "status": "DONE",
    "estimatedMinutes": 90,
    "acceptanceCriteria": "完成 3 道函数题，运行无报错",
    "rejectReason": null,
    "subModule": "递归与高阶函数",
    "dueAt": null,
    "knowledgeCount": 2,
    "createdAt": "2026-04-13T10:00:00Z",
    "updatedAt": "2026-04-14T09:00:00Z"
  }
}
```

---

## S3. KnowledgeNetwork API

### S3.1 Knowledge — Command

#### POST /api/v1/tasks/{taskId}/deposit/knowledge — 沉淀单条知识点（流式）

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 为已通过验收的任务沉淀**单条**知识点。每次调用持久化一条；前端按需调用 N 次 |

**沉淀架构说明（streaming 模式）**

任务沉淀采用「流式增量」语义而非「批量 batch」：
1. 任务到达 `PASSED_PENDING_KNOWLEDGE` 状态后开启 `DepositSession`
2. 用户输入一条就调一次本端点持久化一条
3. 全部完成后调 `POST /api/v1/tasks/{taskId}/deposit/complete` 关闭会话并触发
   `DepositCompletedEvent`、任务状态推到 `DONE`

> **历史**：早期 spec 设计为 batch 模式（`POST /api/v1/knowledge/deposit` 一次提交
> items[] 数组）。实现演进为 streaming 模式以支持渐进保存、断点恢复和"零知识点
> 任务"显式声明，spec 已对齐。如需「零知识点完成」直接调 `/deposit/complete` 即可，
> 无需提交 items。

**Request Body**：

```json
{
  "projectId": "b0000001-...",
  "content": "递归函数必须有 base case，否则无限递归导致栈溢出",
  "tags": ["递归", "函数式"],
  "priority": "P1"
}
```

| 字段 | 类型 | 必填 | 校验规则 |
|------|------|:----:|----------|
| projectId | UUID | Y | 与任务所属项目一致；用于知识点回填 project 维度索引 |
| content | string | Y | 非空，≤ 10000 字符（与 `KnowledgeContent.MAX_LENGTH` 对齐） |
| tags | string[] | Y | 1 ≤ length ≤ 3，每个 ≤ 100 字符 |
| priority | enum | Y | P1 / P2 / P3 |

**Response 201**：

```json
{
  "code": 201,
  "data": {
    "knowledgeId": "d0000001-..."
  }
}
```

**Error**：
- `40906` — 任务非 PASSED_PENDING_KNOWLEDGE 状态
- `40006` — 标签数量不在 1～3 范围
- `40901` — DepositSession 已关闭（重复调用或在 complete 之后）

---

#### POST /api/v1/tasks/{taskId}/deposit/complete — 关闭沉淀会话

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 显式关闭 DepositSession。触发 `DepositCompletedEvent`，任务状态从 `PASSED_PENDING_KNOWLEDGE` 推到 `DONE`。允许零次 `deposit/knowledge` 调用后直接 complete（即"零知识点任务"） |

**Request Body**：空（`{}`）

**Response 200**：

```json
{
  "code": 200
}
```

**Error**：
- `40906` — 任务非 PASSED_PENDING_KNOWLEDGE 状态
- `40901` — DepositSession 已关闭

**幂等性**：本端点不幂等。重复调用第二次返回 `40901`。前端应保证只调一次。

---

#### POST /api/v1/knowledge — 独立创建知识点

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 不关联任务，独立创建知识点 |

**Request Body**：

```json
{
  "projectId": "b0000001-...",
  "content": "尾递归优化可以避免栈溢出，Python 不支持但 Scheme 支持",
  "tags": ["递归", "Scheme"],
  "priority": "P2"
}
```

| 字段 | 类型 | 必填 | 校验规则 |
|------|------|:----:|----------|
| projectId | UUID | Y | 必须存在 |
| content | string | Y | 非空，≤ 2000 字符 |
| tags | string[] | Y | 1 ≤ length ≤ 3 |
| priority | enum | Y | P1 / P2 / P3 |

**Response 201**：

```json
{
  "code": 201,
  "data": {
    "knowledgeId": "d0000003-..."
  }
}
```

---

#### POST /api/v1/knowledge/append — 为已完成任务追加知识点（**P2 暂缓**）

> **状态**：⏸ **未实现，暂缓**。原 spec 设想为 DONE 任务补一条沉淀，但实际产品流程
> 中用户可直接走"独立创建知识点"（`POST /api/v1/knowledge`，传同一个 projectId）
> 实现等价效果。后端注释亦明确标注 `/append` 属于 M3 范畴。
>
> **替代方案**：直接用 `POST /api/v1/knowledge` 独立创建，前端可在任务详情页提供"补
> 录知识点"入口，预填 projectId。
>
> **重启该端点的触发条件**：当独立创建无法满足"任务-知识点"溯源链路（如统计需
> 要按 taskId 反查"事后追加"知识点）时，再实现专门的 append 命令 + `taskId`
> 关联字段。

---

#### PUT /api/v1/knowledge/{knowledgeId}/content — 编辑知识点内容

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 修改知识点内容摘要 |

**Request Body**：

```json
{
  "content": "更新后的内容摘要"
}
```

**Response 200**：`{ "code": 200 }`

---

#### PUT /api/v1/knowledge/{knowledgeId}/tags — 修改标签

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 替换知识点标签列表 |

**Request Body**：

```json
{
  "tags": ["递归", "函数式", "Python"]
}
```

**Response 200**：`{ "code": 200 }`

**Error**：
- `40006` — 标签数量不在 1～3 范围

---

#### PUT /api/v1/knowledge/{knowledgeId}/priority — 调整优先级

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 手动调整优先级，触发 `KnowledgePriorityChangedEvent` |

**Request Body**：

```json
{
  "priority": "P1"
}
```

**Response 200**：`{ "code": 200 }`

---

#### POST /api/v1/knowledge/{knowledgeId}/archive — 归档知识点

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 软删除知识点，退出复习队列，自动断开所有关联 |

**Response 200**：`{ "code": 200 }`

**Error**：
- `40908` — 知识点已归档

---

#### POST /api/v1/knowledge/{knowledgeId}/restore — 恢复知识点

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 恢复归档的知识点，重新进入复习队列（不自动重建关联） |

**Response 200**：`{ "code": 200 }`

**Error**：
- `40909` — 知识点未归档

---

### S3.2 KnowledgeLink — Command

#### POST /api/v1/knowledge-links — 创建知识关联

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 在两个活跃知识点之间建立无向关联 |

**Request Body**：

```json
{
  "fromId": "d0000001-...",
  "toId": "d0000002-..."
}
```

**Response 201**：

```json
{
  "code": 201,
  "data": {
    "linkId": "e0000001-..."
  }
}
```

**Error**：
- `40910` — 关联已存在
- `40911` — 不可关联已归档的知识点
- `40912` — 不可自关联

---

#### DELETE /api/v1/knowledge-links/{linkId} — 删除知识关联

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 删除两个知识点之间的关联 |

**Response 204**：No Content

---

### S3.3 Knowledge — Query

#### GET /api/v1/knowledge — 查询知识点列表

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL` |
| 说明 | 按项目、标签、优先级、归档状态筛选 |

**Query Parameters**：

| 参数 | 类型 | 说明 |
|------|------|------|
| projectId | UUID | 按项目筛选 |
| tag | string | 按标签筛选（精确匹配） |
| priority | enum | 按优先级筛选 |
| isArchived | boolean | 归档状态筛选（默认 false） |
| taskId | UUID | 按关联任务筛选 |
| page | int | 页码 |
| size | int | 每页大小（默认 20） |

**Response 200**：

```json
{
  "code": 200,
  "data": {
    "content": [
      {
        "knowledgeId": "d0000001-...",
        "taskId": "c0000001-...",
        "projectId": "b0000001-...",
        "projectName": "CS61A 编程",
        "content": "递归函数必须有 base case...",
        "tags": ["递归", "函数式"],
        "priority": "P1",
        "linkCount": 3,
        "isArchived": false,
        "createdAt": "2026-04-14T09:00:00Z",
        "updatedAt": "2026-04-14T09:00:00Z"
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 15,
    "totalPages": 1
  }
}
```

---

#### GET /api/v1/knowledge/{knowledgeId} — 查询知识点详情

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL` |
| 说明 | 含关联知识点列表、复习笔记历史 |

**Response 200**：

```json
{
  "code": 200,
  "data": {
    "knowledgeId": "d0000001-...",
    "taskId": "c0000001-...",
    "projectId": "b0000001-...",
    "projectName": "CS61A 编程",
    "content": "递归函数必须有 base case，否则无限递归导致栈溢出",
    "tags": ["递归", "函数式"],
    "priority": "P1",
    "isArchived": false,
    "linkedKnowledge": [
      {
        "knowledgeId": "d0000002-...",
        "content": "Python 中函数是一等公民...",
        "tags": ["高阶函数", "Python"],
        "linkId": "e0000001-..."
      }
    ],
    "reviewNotes": [
      {
        "date": "2026-04-15",
        "mastery": "模糊",
        "note": "base case 的选择还需要多练习，容易忘记考虑空列表"
      }
    ],
    "createdAt": "2026-04-14T09:00:00Z",
    "updatedAt": "2026-04-14T09:00:00Z"
  }
}
```

---

#### GET /api/v1/knowledge/{knowledgeId}/recommendations — 关联推荐

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 系统推荐可能相关的知识点（共同标签 > 同项目 > 同任务） |

**Response 200**：

```json
{
  "code": 200,
  "data": [
    {
      "knowledgeId": "d0000005-...",
      "content": "Scheme 中的 map 和 filter 是典型的高阶函数",
      "tags": ["高阶函数", "Scheme"],
      "matchReason": "COMMON_TAG",
      "commonTags": ["高阶函数"]
    }
  ]
}
```

---

#### GET /api/v1/tags — 查询标签列表

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL` |
| 说明 | 全局标签列表，按使用频次降序，用于标签输入推荐 |

**Query Parameters**：

| 参数 | 类型 | 说明 |
|------|------|------|
| keyword | string | 前缀模糊匹配 |
| limit | int | 返回条数（默认 20） |

**Response 200**：

```json
{
  "code": 200,
  "data": [
    { "tagName": "递归", "usageCount": 8 },
    { "tagName": "函数式", "usageCount": 5 },
    { "tagName": "Python", "usageCount": 4 }
  ]
}
```

---

### S3.4 Knowledge Inspection — 知识巡检 API

#### GET /api/v1/inspections/current — 获取当前巡检状态

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 获取本周巡检是否已完成，以及巡检数据 |

**Response 200**：

```json
{
  "code": 200,
  "data": {
    "weekOf": "2026-04-13",
    "isCompleted": false,
    "lastInspectionAt": "2026-04-06T15:00:00Z"
  }
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| weekOf | date | 当前 ISO 周一日期（UTC） |
| isCompleted | bool | 本周是否已完成巡检 |
| lastInspectionAt | datetime / null | 最近一次巡检完成时刻；从未巡检过则为 `null`，且 Jackson 默认配置下该字段会被省略，前端按 nullable 字段处理 |

---

#### GET /api/v1/inspections/step1 — Step 1: 本周新增知识点（标签确认）

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 返回本周新增的知识点列表，供精神确认/补充标签 |

**Response 200**：

```json
{
  "code": 200,
  "data": [
    {
      "knowledgeId": "d0000010-...",
      "content": "尾递归优化...",
      "tags": ["递归"],
      "priority": "P2",
      "createdAt": "2026-04-14T09:00:00Z"
    }
  ]
}
```

---

#### GET /api/v1/inspections/step2 — Step 2: 关联推荐

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 系统根据共同标签推荐本周可能存在关联的知识点对 |

**Response 200**：

```json
{
  "code": 200,
  "data": [
    {
      "fromId": "d0000001-...",
      "fromContent": "递归函数必须有 base case...",
      "toId": "d0000010-...",
      "toContent": "尾递归优化...",
      "commonTags": ["递归"],
      "alreadyLinked": false
    }
  ]
}
```

---

#### GET /api/v1/inspections/step3 — Step 3: 孤岛知识点

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 返回无关联的活跃知识点（孤岛） |

**Response 200**：

```json
{
  "code": 200,
  "data": [
    {
      "knowledgeId": "d0000020-...",
      "content": "民法总则第一章...",
      "tags": ["民法"],
      "priority": "P3",
      "linkCount": 0,
      "reason": "NO_LINKS"
    }
  ]
}
```

| reason 枚举 | 含义 |
|-------------|------|
| NO_LINKS | 无任何关联 |
| NO_TAGS | 无标签（理论上不应出现，因标签必填） |

---

#### GET /api/v1/inspections/step4 — Step 4: 健康摘要

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 知识网络统计数据 |

**Response 200**：

```json
{
  "code": 200,
  "data": {
    "activeCount": 42,
    "archivedCount": 3,
    "linkCount": 28,
    "orphanCount": 5,
    "weekNewCount": 8,
    "weekNewLinkCount": 4
  }
}
```

---

#### POST /api/v1/inspections/complete — 完成本周巡检

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |
| 说明 | 标记本周巡检已完成；同一周重复 POST 幂等，不产生额外事件 |

**Response 200**：`{ "code": 200, "data": null }`（统一 envelope，与全局响应格式一致）

---

## S4. ReviewScheduling API

### S4.1 Review — Command

#### POST /api/v1/reviews/{scheduleId}/complete — 完成复习

| 属性 | 值 |
|------|-----|
| 角色 | `@BODY` |
| 说明 | 身体标记掌握度，可选填写复习笔记。触发掌握度联动规则 |

**Request Body**：

```json
{
  "mastery": "模糊",
  "note": "base case 的选择还需要多练习"
}
```

| 字段 | 类型 | 必填 | 校验规则 |
|------|------|:----:|----------|
| mastery | enum | Y | 会 / 模糊 / 不会 |
| note | string | N | ≤ 200 字符 |

**Response 200**：

```json
{
  "code": 200,
  "data": {
    "priorityChanged": true,
    "oldPriority": "P2",
    "newPriority": "P1",
    "nextReviewDate": "2026-04-15"
  }
}
```

---

### S4.2 Review — Query

#### GET /api/v1/reviews/today — 今日复习列表

| 属性 | 值 |
|------|-----|
| 角色 | `@BODY` |
| 说明 | 返回今日待复习知识点，按 P1 → P2 → P3 排序，≤ 10 条 |

**Response 200**：

```json
{
  "code": 200,
  "data": {
    "date": "2026-04-14",
    "totalCount": 7,
    "completedCount": 2,
    "items": [
      {
        "scheduleId": "f0000001-...",
        "knowledgeId": "d0000001-...",
        "projectName": "CS61A 编程",
        "content": "递归函数必须有 base case...",
        "tags": ["递归", "函数式"],
        "priority": "P1",
        "round": 2,
        "isCompleted": false
      },
      {
        "scheduleId": "f0000002-...",
        "knowledgeId": "d0000002-...",
        "projectName": "CS61A 编程",
        "content": "Python 中函数是一等公民...",
        "tags": ["高阶函数", "Python"],
        "priority": "P2",
        "round": 1,
        "isCompleted": true,
        "mastery": "会",
        "completedAt": "2026-04-14T08:30:00Z"
      }
    ]
  }
}
```

---

#### GET /api/v1/reviews/history — 复习历史

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL` |
| 说明 | 查询复习历史记录 |

**Query Parameters**：

| 参数 | 类型 | 说明 |
|------|------|------|
| knowledgeId | UUID | 按知识点筛选 |
| startDate | date | 起始日期 |
| endDate | date | 结束日期 |
| page | int | 页码 |
| size | int | 每页大小 |

**Response 200**：

```json
{
  "code": 200,
  "data": {
    "content": [
      {
        "recordId": "g0000001-...",
        "knowledgeId": "d0000001-...",
        "scheduledDate": "2026-04-14",
        "completedAt": "2026-04-14T08:15:00Z",
        "mastery": "模糊",
        "note": "base case 的选择还需要多练习",
        "round": 2,
        "priorityBefore": "P2",
        "priorityAfter": "P1"
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 12,
    "totalPages": 1
  }
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| recordId | UUID | 历史记录 ID |
| knowledgeId | UUID | 关联知识点 |
| scheduledDate | date | 该次复习的应复习日 |
| completedAt | datetime | 完成时刻（UTC） |
| mastery | enum | 会 / 模糊 / 不会 |
| note | string / null | 复习备注 |
| round | int | 该知识点累计第几次完成（与 `total_completions` 对齐） |
| priorityBefore | enum / null | 本次复习开始前的复习优先级；**首次复习无前序记录时为 `null`**（由 SQL 窗口函数 `LAG()` 推算） |
| priorityAfter | enum | 本次复习作答后的复习优先级 |
| totalPages | int | `ceil(totalElements / size)`；`size = 0` 时为 0 |

---

## S5. 跨模块 API

### S5.1 角色切换

#### POST /api/v1/role/switch — 切换角色

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL` |
| 说明 | 切换当前角色身份 |

**Request Body**：

```json
{
  "role": "BODY"
}
```

**Response 200**：

```json
{
  "code": 200,
  "data": {
    "currentRole": "BODY"
  }
}
```

> 一期实现：角色状态由客户端维护（LocalStorage），每次请求通过 Header 传递。此接口可选实现，主要服务于后续服务端会话管理。

---

### S5.2 用户设置

#### GET /api/v1/settings — 获取用户设置

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL` |

**Response 200**：

```json
{
  "code": 200,
  "data": {
    "retroEnabled": false,
    "statsEnabled": false,
    "inspectionDay": "SUNDAY"
  }
}
```

---

#### PUT /api/v1/settings — 更新用户设置

| 属性 | 值 |
|------|-----|
| 角色 | `@MIND` |

**Request Body**：

```json
{
  "retroEnabled": true,
  "statsEnabled": true,
  "inspectionDay": "SATURDAY"
}
```

**Response 200**：`{ "code": 200 }`

---

## S6. P1 模块 API

> 以下接口在 P1 模块开关关闭时返回 `40301` 错误。

### S6.1 Retrospection（复盘）

#### POST /api/v1/retros — 填写复盘

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL`（身体填执行记录，精神填总结） |

**Request Body**：

```json
{
  "date": "2026-04-14",
  "content": "今天完成了 Lab2 的 3 道递归题，第 2 题卡了 30 分钟"
}
```

> role 由系统根据当前角色自动填充。

**Response 201**：`{ "code": 201, "data": { "retroId": "h0000001-..." } }`

---

#### GET /api/v1/retros — 查询复盘记录

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL` |

**Query Parameters**：

| 参数 | 类型 | 说明 |
|------|------|------|
| date | date | 按日期筛选 |
| role | enum | MIND / BODY |
| page | int | 页码 |
| size | int | 每页大小 |

---

### S6.2 Analytics（统计）

#### GET /api/v1/stats/overview — 数据统计概览

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL`（只读） |

**Response 200**：

```json
{
  "code": 200,
  "data": {
    "task": {
      "total": 20,
      "done": 12,
      "completionRate": 0.60,
      "inProgress": 3,
      "rejected": 1
    },
    "review": {
      "totalReviews": 85,
      "completionRate": 0.92,
      "masteryDistribution": {
        "会": 55,
        "模糊": 22,
        "不会": 8
      }
    },
    "knowledge": {
      "activeCount": 42,
      "linkCount": 28,
      "orphanCount": 5,
      "weeklyGrowth": [
        { "week": "2026-W14", "newKnowledge": 6, "newLinks": 3 },
        { "week": "2026-W15", "newKnowledge": 8, "newLinks": 4 }
      ]
    }
  }
}
```

---

#### GET /api/v1/stats/weekly-report — 周报

| 属性 | 值 |
|------|-----|
| 角色 | `@ALL`（只读） |

**Query Parameters**：

| 参数 | 类型 | 说明 |
|------|------|------|
| week | string | 周标识（ISO 格式，如 `2026-W15`），默认当周 |
| format | enum | `json`（默认）或 `text`（纯文本导出） |

---

## S7. 错误码定义

### S7.1 错误码规范

错误码为 5 位整数，格式：`{HTTP状态码前缀}{模块}{序号}`

| 前缀 | HTTP 状态码 |
|------|-------------|
| 400xx | 400 Bad Request（参数校验错误） |
| 403xx | 403 Forbidden（权限不足） |
| 404xx | 404 Not Found（资源不存在） |
| 409xx | 409 Conflict（业务冲突） |

### S7.2 完整错误码表

| 错误码 | HTTP | 说明 |
|--------|------|------|
| **通用** | | |
| 40001 | 400 | 任务标题格式不符合「动作 + 内容」要求 |
| 40002 | 400 | 预估时长超过 120 分钟 |
| 40003 | 400 | 验收标准不可为空 |
| 40004 | 400 | 驳回原因不可为空 |
| 40005 | 400 | 沉淀 0 条时未确认「无新知识」 |
| 40006 | 400 | 标签数量不在 1～3 范围 |
| 40007 | 400 | 复习笔记超过 200 字 |
| 40008 | 400 | 掌握度值无效 |
| **权限** | | |
| 40301 | 403 | 角色无权执行此操作 |
| 40302 | 403 | 未携带角色 Header |
| 40303 | 403 | P1 模块未启用 |
| **资源不存在** | | |
| 40401 | 404 | 项目不存在 |
| 40402 | 404 | 任务不存在 |
| 40403 | 404 | 知识点不存在 |
| 40404 | 404 | 复习调度不存在 |
| 40405 | 404 | 知识关联不存在 |
| **业务冲突** | | |
| 40901 | 409 | 项目数量已达上限（5 个） |
| 40902 | 409 | 项目下存在关联任务，不可删除 |
| 40903 | 409 | 乐观锁冲突（聚合版本不匹配） |
| 40904 | 409 | 任务非 TODO 状态，不可编辑 |
| 40905 | 409 | 非法状态流转 |
| 40906 | 409 | 任务非 PASSED_PENDING_KNOWLEDGE 状态 |
| 40907 | 409 | 任务非 DONE 状态，不可追加知识点 |
| 40908 | 409 | 知识点已归档 |
| 40909 | 409 | 知识点未归档 |
| 40910 | 409 | 知识关联已存在 |
| 40911 | 409 | 不可关联已归档的知识点 |
| 40912 | 409 | 不可自关联 |

### S7.3 错误响应示例

```json
{
  "code": 40905,
  "message": "非法状态流转：当前状态 TODO 不允许执行 approve 操作",
  "detail": {
    "currentStatus": "TODO",
    "attemptedAction": "approve",
    "allowedActions": ["start"]
  },
  "timestamp": "2026-04-14T10:30:00Z"
}
```

---

## API 总览表

| # | Method | Path | 角色 | 类型 | BC | 说明 |
|---|--------|------|------|------|----|------|
| 1 | POST | /api/v1/projects | MIND | Command | M1 | 创建项目 |
| 2 | PUT | /api/v1/projects/{id} | MIND | Command | M1 | 编辑项目 |
| 3 | DELETE | /api/v1/projects/{id} | MIND | Command | M1 | 删除项目 |
| 4 | GET | /api/v1/projects | ALL | Query | M1 | 项目列表 |
| 5 | POST | /api/v1/tasks | MIND | Command | M1 | 创建任务 |
| 6 | PUT | /api/v1/tasks/{id} | MIND | Command | M1 | 编辑任务 |
| 7 | POST | /api/v1/tasks/{id}/start | BODY | Command | M1 | 开始执行 |
| 8 | POST | /api/v1/tasks/{id}/submit | BODY | Command | M1 | 提交验收 |
| 9 | POST | /api/v1/tasks/{id}/approve | MIND | Command | M1 | 验收通过 |
| 10 | POST | /api/v1/tasks/{id}/reject | MIND | Command | M1 | 驳回 |
| 11 | POST | /api/v1/tasks/{id}/restart | BODY | Command | M1 | 重新执行 |
| 12 | GET | /api/v1/tasks | ALL | Query | M1 | 任务列表 |
| 13 | GET | /api/v1/tasks/{id} | ALL | Query | M1 | 任务详情 |
| 14 | POST | /api/v1/knowledge/deposit | MIND | Command | M2 | 任务沉淀 |
| 15 | POST | /api/v1/knowledge | MIND | Command | M2 | 独立创建 |
| 16 | POST | /api/v1/knowledge/append | MIND | Command | M2 | 追加沉淀 |
| 17 | PUT | /api/v1/knowledge/{id}/content | MIND | Command | M2 | 编辑内容 |
| 18 | PUT | /api/v1/knowledge/{id}/tags | MIND | Command | M2 | 修改标签 |
| 19 | PUT | /api/v1/knowledge/{id}/priority | MIND | Command | M2 | 调优先级 |
| 20 | POST | /api/v1/knowledge/{id}/archive | MIND | Command | M2 | 归档 |
| 21 | POST | /api/v1/knowledge/{id}/restore | MIND | Command | M2 | 恢复 |
| 22 | POST | /api/v1/knowledge-links | MIND | Command | M2 | 创建关联 |
| 23 | DELETE | /api/v1/knowledge-links/{id} | MIND | Command | M2 | 删除关联 |
| 24 | GET | /api/v1/knowledge | ALL | Query | M2 | 知识点列表 |
| 25 | GET | /api/v1/knowledge/{id} | ALL | Query | M2 | 知识点详情 |
| 26 | GET | /api/v1/knowledge/{id}/recommendations | MIND | Query | M2 | 关联推荐 |
| 27 | GET | /api/v1/tags | ALL | Query | M2 | 标签列表 |
| 28 | GET | /api/v1/inspections/current | MIND | Query | M2 | 巡检状态 |
| 29 | GET | /api/v1/inspections/step1 | MIND | Query | M2 | 巡检 Step1 |
| 30 | GET | /api/v1/inspections/step2 | MIND | Query | M2 | 巡检 Step2 |
| 31 | GET | /api/v1/inspections/step3 | MIND | Query | M2 | 巡检 Step3 |
| 32 | GET | /api/v1/inspections/step4 | MIND | Query | M2 | 巡检 Step4 |
| 33 | POST | /api/v1/inspections/complete | MIND | Command | M2 | 完成巡检 |
| 34 | POST | /api/v1/reviews/{id}/complete | BODY | Command | M3 | 完成复习 |
| 35 | GET | /api/v1/reviews/today | BODY | Query | M3 | 今日复习 |
| 36 | GET | /api/v1/reviews/history | ALL | Query | M3 | 复习历史 |
| 37 | POST | /api/v1/role/switch | ALL | Command | 全局 | 切换角色 |
| 38 | GET | /api/v1/settings | ALL | Query | 全局 | 获取设置 |
| 39 | PUT | /api/v1/settings | MIND | Command | 全局 | 更新设置 |
| 40 | POST | /api/v1/retros | ALL | Command | M4(P1) | 填写复盘 |
| 41 | GET | /api/v1/retros | ALL | Query | M4(P1) | 复盘记录 |
| 42 | GET | /api/v1/stats/overview | ALL | Query | M5(P1) | 统计概览 |
| 43 | GET | /api/v1/stats/weekly-report | ALL | Query | M5(P1) | 周报 |

**总计：43 个接口**（P0: 36 个 | P1: 4 个 | 全局: 3 个）

---

*本文档为 API 接口的唯一参考基准。字段校验规则以本文档为准，业务逻辑以 PRD 为准，技术实现以架构设计文档为准。*

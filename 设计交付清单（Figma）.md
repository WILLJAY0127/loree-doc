# 设计交付清单（Figma）

> **读者**：UI/UX 设计师  
> **依据**：[PRD（终版推荐稿）](./个人学习执行力与知识沉淀系统%20PRD（终版推荐稿）.md) · [前端界面规格说明](./前端界面规格说明（含原型图位）.md)  
> **版本**：V1.0 | 与 PRD V2.0 对齐

本文档用于指导在 **Figma** 中搭建设计文件：包括 Page 结构、Frame 命名规范、组件变体与状态定义，并与 `prototypes/` 导出文件名保持一一对应，方便前端对照还原。

---

## 1. Figma 文件结构

| Figma Page 名 | 用途说明 |
| --- | --- |
| `00 · Cover` | 封面页：产品名、版本号、日期、负责人、本仓库 PRD 链接 |
| `01 · Tokens` | 设计 Token：颜色 / 文字 / 间距 / 圆角 / 阴影（Variables 或样式定义） |
| `02 · Components` | 本地组件库（可进一步拆分为 `02a · Atoms` / `02b · Molecules`） |
| `03 · Flows · P0` | 一期核心界面：身份切换、项目概览、任务管理、知识沉淀、复习模块 |
| `04 · Flows · P1` | 二期界面：复盘、数据统计（可后续补充） |
| `99 · Archive` | 废弃的探索稿与历史版本 |

**文件命名建议**：`学习执行力系统 · UI · v0.x`

---

## 2. Frame 命名规范

**格式**：`[优先级] / [模块] / [界面] · [角色] · [变体]`

| 命名组成 | 可选值 |
| --- | --- |
| 优先级 | `P0` / `P1` |
| 角色 | `Body`（身体）/ `Mind`（精神）/ `All`（共用） |
| 变体 | `Default` / `Empty` / `Error` / `Mobile` / `Desktop` 等 |

**命名示例**

- `P0 / Shell / App · Desktop · Default`
- `P0 / Task / List · Body · Default`
- `P0 / Task / List · Body · Priority-RolledOver`（顺延标红列表变体）
- `P0 / Task / Detail · Mind · PendingReview`
- `P0 / Review / Today · Body · Empty`

---

## 3. 画板尺寸

至少覆盖一种主画板尺寸。如仅做一套，建议采用**移动优先**方案。

| 用途 | 尺寸（宽 × 高） | 说明 |
| --- | --- | --- |
| Mobile | 390 × 844 | iPhone 14 量级，安全区自行处理 |
| Desktop | 1440 × 900 | 内容区 max-width 建议 1200，居中布局 |
| 导出标注页 | 与上同 | 与《前端规格》`prototypes/*.png` 对应时，确保导出尺寸一致 |

---

## 4. 设计 Token（在 `01 · Tokens` 中定义）

以下为**语义级命名建议**，具体色值由设计确定。统一命名有助于 Dev Mode 标注与前端 Token 映射。

### 4.1 颜色 Token

| Token 名 | 用途 |
| --- | --- |
| `color/bg/default` | 主背景色 |
| `color/bg/subtle` | 卡片 / 分区背景色 |
| `color/text/primary` | 主文案色 |
| `color/text/secondary` | 次要文案色 |
| `color/border/default` | 分割线 / 描边色 |
| `color/accent/primary` | 主按钮、链接色 |
| `color/state/danger` | 错误状态、**顺延 / 驳回强调**（PRD「醒目标识」） |
| `color/state/success` | 成功状态、已入库标识 |
| `color/state/warning` | 待验收、待办提醒（可选） |
| `color/badge/p1` | P1 优先级标签色 |
| `color/badge/p2` | P2 优先级标签色 |
| `color/badge/p3` | P3 优先级标签色 |

### 4.2 文字阶梯

| Token | 用途 |
| --- | --- |
| `text/title/lg` | 页面标题 |
| `text/title/md` | 卡片标题 |
| `text/body/md` | 正文内容 |
| `text/caption` | 辅助说明、角标文字 |

### 4.3 间距与圆角

| Token | 建议值 |
| --- | --- |
| `space/xs` – `space/xl` | 按 4px 倍数递增 |
| `radius/sm` – `radius/lg` | 按钮、卡片、输入框统一引用 |

---

## 5. 组件清单（在 `02 · Components` 中定义）

### 5.1 基础组件（Atoms）

| 组件名 | Figma 组件名 | 变体 / 属性建议 |
| --- | --- | --- |
| 按钮 | `Button` | `variant`: Primary / Secondary / Ghost / Danger；`size`: sm / md / lg；`state`: Default / Hover / Pressed / Disabled |
| 单行输入 | `Input / TextField` | `state`: Default / Focus / Error / Disabled |
| 多行输入 | `Input / TextArea` | 同上；复盘场景（≤ 50 字）可增加 `hint` 字数提示 |
| 单选组 | `Radio / Group` | 用于 P1/P2/P3 选择、会/模糊/不会 评估 |
| 状态标签 | `Badge / Status` | 对应任务状态 6 种枚举（文案见 §5.3） |
| 优先级标签 | `Badge / Priority` | P1 / P2 / P3 |
| 任务列表行 | `ListRow / Task` | 详见 §5.3 |
| 顶栏 | `TopBar` | `role` 属性控制显示 Body / Mind，含身份切换入口 |
| 导航 | `Nav / Side` 或 `Nav / Bottom` | `role` 变体控制导航项可见性 |

### 5.2 复合组件（Molecules）

| 组件名 | 说明 |
| --- | --- |
| `Card / Project` | 项目卡片：项目名、目标摘要、周期、编辑按钮（仅 Mind 可见） |
| `Modal / RejectReason` | 驳回原因输入弹窗：文本输入 + 确认 / 取消 |
| `Section / ReviewItem` | 复习条目：知识点摘要 + 优先级标签 + 点击进入作答 |
| `Toolbar / TaskFilter` | 任务筛选工具栏：项目 Tab + 状态 Chips |

### 5.3 任务列表行 `ListRow / Task`

**组件属性**

| 属性 | 取值 | 说明 |
| --- | --- | --- |
| `status` | TODO / IN_PROGRESS / PENDING_REVIEW / REJECTED / PASSED_PENDING_KNOWLEDGE / DONE | 6 种任务状态 |
| `emphasis` | Default / **RolledOver** | 顺延 / 需优先处理的任务使用 `danger` 语义色 |
| `showRejectReason` | Boolean | 待办且曾被驳回时为 `true`，行内展示驳回原因 |

**行内信息布局**：主行（标题）、副行（截止时间 + 所属项目）、右侧（状态 Badge）。

---

## 6. 按界面拆分 Frame（与导出文件名对齐）

在 `03 · Flows · P0` 中创建以下 Frame。完成后按 [prototypes/README](./prototypes/README.md) 要求导出 PNG。

### P0 一期

| 序号 | Figma Frame 全名 | 导出文件名 | 角色 |
| --- | --- | --- | --- |
| 1 | `P0 / Role / Switch · All · Default` | `01-role-switch.png` | 共用 |
| 2 | `P0 / Project / Overview · All · Default` | `02-projects.png` | Mind + Body（可做两状态变体或单帧内标注） |
| 3a | `P0 / Task / List · Body · Default` | `03-task-list-body.png` | 身体 |
| 3b | `P0 / Task / List · Mind · Default` | `03-task-list-mind.png` | 精神 |
| 4a | `P0 / Task / Detail · Body · InProgress` | `04-task-detail-body.png` | 身体（可选追加 TODO / PendingReview 变体） |
| 4b | `P0 / Task / Detail · Mind · PendingReview` | `04-task-detail-mind.png` | 精神 |
| 5 | `P0 / Knowledge / Form · Mind · TwoSlots` | `05-knowledge-form.png` | 精神 |
| 6 | `P0 / Review / Today · Body · Default` | `06-review-today.png` | 身体 |
| 7 | `P0 / Review / Session · Body · Default` | `07-review-session.png` | 身体 |

### P1 二期（在 `04 · Flows · P1` 中创建）

| 序号 | Figma Frame 全名 | 导出文件名 |
| --- | --- | --- |
| 8 | `P1 / Retro / Daily · All · Split` | `08-review-p1.png` |
| 9 | `P1 / Stats / Dashboard · All · Default` | `09-stats-p1.png` |

---

## 7. 状态矩阵（必须覆盖的交互状态）

### 7.1 任务详情 · 身体视图

同一任务 ID 在不同状态下的按钮区变化（可通过 Frame 变体或 Variant 实现）：

| 任务状态 | 主按钮区（身体可见） |
| --- | --- |
| TODO | `开始执行` |
| IN_PROGRESS | `暂停`（可选）、`提交验收` |
| PENDING_REVIEW | 只读等待。可展示弱提示「已提交，等待精神验收」 |
| PASSED_PENDING_KNOWLEDGE | 只读。提示「等待精神完成知识沉淀」 |
| DONE | 只读。可选链接至关联知识点列表 |
| REJECTED → 回到 TODO | 展示驳回原因 + `开始执行` |

### 7.2 任务详情 · 精神视图

| 任务状态 | 主按钮区（精神可见） |
| --- | --- |
| PENDING_REVIEW | `验收通过`、`驳回`（触发 Modal） |
| PASSED_PENDING_KNOWLEDGE | `去沉淀` |
| 其他状态 | 新建 / 编辑任务入口（若列表未提供） |

### 7.3 复习作答流程

| 步骤 | 界面内容 |
| --- | --- |
| 列表 | 今日 ≤ 10 条，按 P1 优先排序 |
| 作答 | 知识点正文 + 三按钮：`会` / `模糊` / `不会` |
| 结束 | 可选完成页：「今日复习已完成」 |

### 7.4 空状态（各场景至少一个 Frame 或组件变体）

| 界面 | Empty 变体内容 |
| --- | --- |
| 今日复习 | 无条目时的空状态文案与说明 |
| 任务列表（特定筛选） | 无任务提示 + 精神侧 CTA「新建任务」 |
| 统计（P1） | 数据不足提示（可选） |

---

## 8. Auto Layout 与组件化建议

- **页面级**：顶栏固定高度；主内容区 `Fill container`；侧栏固定宽度。
- **列表**：`ListRow / Task` 采用横向 Auto Layout，间距固定；Badge 右对齐。
- **表单**：标签 + 输入框纵向排列，表单项间距引用统一 Token。
- **按钮组**：主按钮靠右（LTR 布局）；危险操作如「驳回」建议使用 Secondary 样式 + 确认 Modal。
- **可变内容**：任务标题、验收标准等长文本支持**多行截断 + 展开**，设计稿中需标注截断规则。

---

## 9. 交付物自检清单

- [ ] `01 · Tokens`：语义色包含 **danger（顺延 / 驳回）**、P1 / P2 / P3 优先级色
- [ ] `ListRow / Task`：覆盖 **6 种状态 Badge**，文案与 PRD 一致
- [ ] `P0` 各 Frame 与 **§6 导出表**一一对应，并已导出至 `prototypes/`
- [ ] **Mind / Body** 同一页面的按钮显示 / 隐藏规则与 [前端规格说明](./前端界面规格说明（含原型图位）.md) 一致
- [ ] 驳回流程：**Modal + 原因输入** + 列表 **RolledOver** 样式
- [ ] 沉淀页：**1～2 条**知识点区块（第三条添加按钮禁用）
- [ ] Dev Mode：Frame 标注中写明路由名（如 `/tasks/:id`），位于 Figma 描述或独立 Spec 页
- [ ] P1 页面：开关关闭时导航无入口（可用 Note 标注说明）

---

## 10. 与前端协作规范

| 事项 | 说明 |
| --- | --- |
| 命名一致性 | Frame 名称尽量与本文档 §6 保持一致，便于前端快速定位设计稿 |
| 导出规格 | `1x` PNG 即可。如需 Retina 分辨率可选 `2x`，由前端按项目约定决定 |
| 文件链接 | Figma 文件链接需贴入 `00 · Cover` 页及仓库 README（如适用） |

---

## 11. 修订记录

| 版本 | 修订内容 |
| --- | --- |
| V1.0 | 初版，对齐 PRD V2.0 与《前端界面规格说明》V1.0 |

---

*如后续需与 Storybook story ID 对齐，可在下一版本中增加 Frame → Story 映射表。*

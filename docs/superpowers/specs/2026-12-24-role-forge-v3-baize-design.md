# 「岗位智造 V3.0」系统功能与技术架构设计文档（基于白泽底座）

> **文档日期**：2026-12-24  
> **工程底座**：直接复用本地「白泽平台」(`F:\dmProject\baize`) 的前后端底座（登录鉴权、白泽 UI 壳层、统一菜单 RBAC 权限、系统连接器、统一大模型网关与审计留痕）。  
> **终端形态**：纯 PC 桌面端 Web 应用（取消顶部“领导端/员工端”双端切换开关，统一由白泽 RBAC 菜单权限控制不同角色可见功能）。

---

## 一、产品定位与核心问题闭环

### 1.1 一句话定位

面向国有企业的 **AI 组织过程改进与岗位智造平台**——以「公司战略拆解 → 跨岗位协同工作流 → 节点交付物自动拉取与 AI 质检 → 过程空转识别 & 3D 岗位负荷分析 → OKR 岗位达标评定 → MBTI/能力雷达/靶向培养」为完整闭环，把个体 AI 提效真正转化为组织全流程效能提升与员工能力成长。

### 1.2 解决的核心痛点（兼顾实战痛点与报名题目 100% 切题）

1. **解决“系统太多、员工不愿重复填报”**：复用白泽**系统连接器（`sys_connector_config`）**自动对接 OA / 飞书 / 研发平台 / ERP / 财务等业务系统，自动抓取员工在对应工作流节点的交付物与时间戳；无外部系统的场景则支持节点轻量上传。
2. **解决“单节点 AI 提效但组织流程不提效”**：通过自然语言构建可视化岗位协同工作流，AI 识别单节点处理快但节点间等人、排队、空转的流程瓶颈，并通过 **3D 岗位关系图** 识别负荷过重的岗位。
3. **100% 紧扣报名题目硬要求**：
   - 利用 **AI Agent** 辅助拆解战略并构建**岗位说明书和能力模型**；
   - 结合 **MBTI 性格测试、能力评估（融合交付物 AI 质检 + 并发修正滞留时间 + OKR 评定）及培训记录**，以**能力雷达图**直观展示能力情况；
   - 根据**企业发展方向（战略规划）**生成个性化**培养建议**，并**跟踪培训计划与完成情况**，形成岗位职责、能力要求、人员发展与培训记录全衔接的管理工具。

---

## 二、复用「白泽」底座精确清单（对照 `F:\dmProject\baize` 源码）

### 2.1 后端直接复用（Spring Boot 3.3.5 + Java 17 + MyBatis-Plus + Flyway 10 + PostgreSQL 16）

| 白泽已有模块 (`F:\dmProject\baize\baize-backend`) | 复用方式 | 在「岗位智造 V3.0」中的作用 |
| :--- | :--- | :--- |
| `com.baize.security.*`（`AuthController`, `JwtAuthFilter`, `JwtTokenService`, `SecurityConfig`, `UserContext`, `FourDimPermissionGuard`） | **直接复用** | 统一账号密码登录、JWT 无状态鉴权、接口与数据行级权限拦截 |
| `com.baize.iam.*`（`Department*`, `User*`, `Role*`, `PermissionCatalogController`） | **直接复用并扩展菜单码** | 组织架构树、员工账号、角色管理、基于 `allowedMenus` 的 RBAC 菜单权限控制 |
| `com.baize.ontology.ConnectorConfigService` + `com.baize.adapter.WorkspaceConnector` + `sys_connector_config` 表 | **直接复用并扩展拉取适配器** | 外部系统连接器配置（REST API / Webhook / Bearer Token / 字段映射 / 脱敏），扩展支持**按岗位节点拉取交付物与流转时间戳** |
| `com.baize.agent.*`（`LlmController`, `ModelRegistry`, `OpenAiCompatibleLlmClient`, `LlmProperties`） | **直接复用** | 统一多模型网关与 SSE 流式能力，驱动战略拆解、工作流生成、交付物质检、培养建议 Agent |
| `com.baize.audit.AuditLogService` | **直接复用** | 全链路操作审计（战略采用、工作流变更、AI 质检、OKR 评定留痕） |

### 2.2 前端直接复用（Vue 3.5 + TypeScript + Vite 6 + Pinia + Vue Router 4 + Tailwind CSS 3 + Element Plus 2.9）

| 白泽已有资产 (`F:\dmProject\baize\baize-frontend`) | 复用方式 | 在「岗位智造 V3.0」中的作用 |
| :--- | :--- | :--- |
| `src/views/LoginView.vue` + `src/api/http.ts` + `src/stores/auth.ts` | **直接复用** | 统一企业登录页、Token 续期、401 自动跳转、修改密码与退出登录 |
| `src/App.vue` + `src/style.css` + `src/router/index.ts` | **复用壳层并替换业务菜单** | 保留白泽顶栏（`glass-bar` + 右上账号下拉与权限查看）、左侧权限菜单（`glass-panel` + `visibleMenuItems`）、白泽极简视觉体系（`--bz-bg-canvas: #f7f8fa`、`--bz-accent: #1d4ed8`、`.bz-surface`、`.bz-card`），**移除移动端底部条，锁定纯 PC 桌面端** |
| `src/views/IamView.vue` + `src/components/OrgTree*.vue` | **直接复用** | 组织架构、人员、角色与菜单权限管理 |
| `src/components/ModelPicker.vue` + `ModelSettings.vue` + `ThinkingProcessPanel.vue` | **直接复用** | 模型切换、AI 推理过程可视化展示 |
| 新增可视化依赖 | **增量引入** | `echarts`（能力雷达图/效能图表）、`three` 或 `echarts-gl`（3D 岗位关系图谱）、`@vue-flow/core` 或轻量 SVG DAG 画布（飞书式岗位工作流） |

---

## 三、统一菜单体系与 RBAC 角色权限矩阵

沿用白泽 `router/index.ts` 的 `meta.menuCode` + `auth.hasMenu(menuCode)` 机制，共规划 **9 个一级菜单**（含参考 Vizor 视觉打造的全息人力问答空间、7 个核心业务菜单与复用白泽 `iam` 组织权限管理），取消任何双端切换开关：

| 菜单编码 (`menuCode`) | 路由路径 | 菜单名称 | 集团/部门领导 (`ROLE_LEADER`) | 普通员工 (`ROLE_EMPLOYEE`) | 系统/HR 管理员 (`ROLE_ADMIN`) |
| :--- | :--- | :--- | :---: | :---: | :---: |
| `hr_qa` | `/hr-qa` | **人力问答** | ✅ 组织/岗位/效能智能问答 | ✅ 本人考核/雷达/培养问答 | ✅ 全局智能问答 |
| `strategy` | `/strategy` | **战略拆解** | ✅ 录入/拆解/采用 | ❌ | ✅ |
| `workflow` | `/workflow` | **岗位工作流** | ✅ 生成/编排/空转诊断 | ✅ 查看本人节点/上传交付物 | ✅ |
| `roles` | `/roles` | **岗位与 3D 图谱** | ✅ 全岗位 JD + 3D 负荷分析 | ✅ 仅查看本岗位说明书与关联 | ✅ |
| `deliverables` | `/deliverables` | **交付物与质检** | ✅ 配置质检规则/抽检全员 | ✅ 查看本人交付与 AI 质检分 | ✅ |
| `okr` | `/okr` | **OKR 与能力评定** | ✅ 团队 OKR 评定与校准 | ✅ 填报本人 OKR / 查看评定 | ✅ |
| `growth` | `/growth` | **能力雷达与培养** | ✅ 团队雷达盘点与培训追踪 | ✅ 本人 MBTI/雷达/培养/记录 | ✅ |
| `connector` | `/connector` | **系统连接器** | ❌ | ❌ | ✅ 配置与同步外部系统 |
| `iam` | `/iam` | **系统管理** | ❌ | ❌ | ✅ 复用白泽组织/账号/RBAC |

> 默认登录首页路由：按当前登录用户 `allowedMenus` 的第一个有权限菜单自动跳转（领导默认进入 `/workflow` 或 `/strategy`，员工默认进入 `/okr` 或 `/growth`）。

---

## 四、7 大核心业务模块详细功能设计

### 模块 1：战略拆解（`/strategy`）
- **输入方式**：支持领导粘贴文本或上传公司组织战略规划文档（Word/PDF/Markdown）。
- **AI 自动拆解（流式展示 `ThinkingProcessPanel`）**：
  1. 提炼本周期核心战略目标与关键里程碑；
  2. 生成**建议岗位清单**（新设/升级岗位名称、人机协同岗位说明书、6 维能力模型、关键 OKR 建议）；
  3. 生成**配套跨岗位协同工作流草案**（节点序列、各节点负责岗位与预期交付物）。
- **人工决策采纳机制（HITL）**：每条拆解出的岗位和工作流均提供独立的**「采用 / 不采用 / 编辑后采用」**开关；点击**「确认应用已选方案」**后，仅将勾选“采用”的项落库至岗位库与工作流引擎，未采用项保留为历史方案备查。

### 模块 2：岗位工作流（`/workflow` · 参考飞书项目可视化流程引擎）
- **自然语言生成工作流**：领导输入自然语言描述（例如：“新建一个采购合同合规评审流程，由业务发起，AI 先做条款初筛，再由合规专员审查、法务与财务并行复核，最后部门负责人审批归档”），AI 自动生成**横向可视化多节点 DAG 流程图**（支持串行与并行分支）。
- **岗位色标与节点配置**：
  - 画布顶部展示涉及的**岗位色标胶囊**（点击可高亮该岗位承担的全部节点）；
  - 点击任意节点展开右侧配置抽屉：绑定**负责岗位**、是否 **AI 自动/辅助节点**、标准工时、**所需交付物定义**、**绑定系统连接器（自动抓取）**、以及**组织 AI 质检规则**。
- **AI 过程空转诊断**：
  - 系统基于各节点真实时间戳（手工提交或连接器同步），计算每个节点的**实际作业时长** $T_{\text{work},i}$ 与节点间**等待/排队空转时长** $T_{\text{wait},i}$；
  - 当单节点处理很快（AI 已提效），但整条工作流的**空转占比** $\frac{\sum T_{\text{wait}}}{T_{\text{total}}} > 40\%$ 时，流程图上自动用告警色高亮阻塞连线与等待耗时，输出**过程改进建议**（如串行改并行、前置 AI 质检节点、合并冗余复核）。

### 模块 3：岗位与 3D 图谱（`/roles`）
- **岗位说明书与能力模型**：由战略拆解 + 关联的所有工作流节点自动聚合生成，明确岗位职责、关联工作流清单、交付物标准、以及 6 维胜任力锚定分值，彻底消除手工维护滞后问题。
- **交互式 3D 岗位关系图谱**：
  - 选择任意一个岗位作为三维空间中心球体，分层立体呈现：
    - 第 1 层：**关联的工作流**；
    - 第 2 层：**该岗位负责的具体工作节点与交付物**；
    - 第 3 层：**上下游协同岗位 & 挂载的外部业务系统**；
  - 支持 3D 鼠标拖拽旋转、滚轮缩放、点击任意节点聚焦查看详情。
- **AI 岗位负荷评定**：
  - 综合该岗位关联的工作流数量、月均并发节点数、节点平均处理时长与并发滞留压力，计算**岗位负荷指数 $L_{\text{role}}$**：
    $$L_{\text{role}} = \frac{\sum_{j} (\text{月频次}_j \times \text{单次标准工时}_j)}{\text{岗位月标准有效工时}} \times (1 + 0.15 \times \text{平均并发流程数})$$
  - 自动判定等级：`过载（>1.25）`、`饱和（0.95~1.25）`、`均衡（0.65~0.95）`、`富余（<0.65）`，对过载岗位由 AI 给出节点拆分、AI 自动化接管或跨岗分流建议。

### 模块 4：交付物与 AI 质检（`/deliverables` · 参考飞书 AI 需求质检）
- **双源交付物汇聚**：
  - **手动上传**：员工在工作流节点直接上传文档/表格/链接；
  - **连接器自动拉取**：由白泽系统连接器定时或 Webhook 从 OA / Git / ERP / 飞书等系统自动同步，标注来源系统徽标（如 `来自 OA 连接器`、`来自 GitLab 连接器`）。
- **组织质检规则配置**：领导/管理员按岗位或节点配置结构化规则（例如：`内容完整度 35%`、`合规红线零遗漏 40%`、`数据口径一致性 25%` + 强制校验条目）。
- **AI 自动质检评分卡**：每当交付物入库即刻触发 AI 质检，生成可视化评分卡（综合得分如 `8.5 / 10`、各评估维度通过/不通过标签与得分、具体缺陷原文定位与修改建议），自动沉淀为个人 OKR 与能力评估的客观依据。

### 模块 5：OKR 与能力评定（`/okr` · 参考飞书 People 绩效 360° 与上级评估）
- **左右分栏评定工作台**，用于客观评定员工是否达到该岗位应有的能力与业绩水平：
  - **左侧 · 客观实绩与复盘聚合（4 个页签）**：
    1. `OKR 复盘`：本周期 O → KR 目标、进度条、关键产出与员工自评；
    2. `交付物 AI 质检`：自动汇总本周期该员工所有节点交付物的 AI 质检均分、一次通过率与低分项明细；
    3. `滞留效率（并发修正）`：自动计算各节点原始滞留时长，并**结合员工同一时间窗内同时承担的并行任务数 $N$ 进行并发感知修正**，清晰展示：
       $$D_{\text{adj}} = \frac{D_{\text{raw}}}{1 + 0.35 \times (N - 1)}$$
       页面同时呈现「原始滞留时长」、「同期并发任务数 $N$」与「并发修正后有效滞留时长」，防止多线作战骨干被误判为效率低；
    4. `历史评估与日志`：往期评定轨迹。
  - **右侧 · 领导综合评定**：
    - 业绩/成果评分（`D / C / B / A / S` 档位单选）；
    - 岗位能力达标结论（`超越岗位要求 / 达到岗位要求 / 基本胜任需提升 / 暂未达标`）；
    - 评估尺度校准提示（参考飞书绩效的 `严格 / 适中 / 宽松` 尺度条，避免部门间手松手紧偏差）；
    - 领导评语与下周期能力改进建议，提交后自动同步回写至员工个人能力评估模型。

### 模块 6：能力雷达与培养（`/growth` · 100% 紧扣报名题目）
- **MBTI 性格测试与工作风格解码**：内置在线 MBTI 测评问卷（支持完整版/快速版），沉淀员工性格类型（如 `INTJ`）与 4 维倾向，用于个性化定制培养形式与团队角色互补建议。
- **6 维能力评估与雷达图**：
  - 统一 6 维能力坐标（或按岗位动态绑定）：`AI 工具协同`、`专业核心深度`、`风险合规把关`、`流程优化思维`、`跨部门协同`、`战略目标理解`；
  - 个人当前分值由 **交付物 AI 质检分（40%）+ 并发修正滞留效率（20%）+ OKR 领导评定（30%）+ 培训验收增益（10%）** 客观合成，并与岗位能力模型叠加绘制**多维能力雷达图**。
- **结合企业发展方向生成培养建议**：AI 读取当前生效的**公司战略规划（模块 1）+ 能力雷达短板 + MBTI 偏好**，自动生成针对性培养建议（课程、AI 实战练兵、导师带教）。
- **培训计划与完成情况跟踪**：员工查看与打卡个人培训计划、上传结业证明或完成验收；领导查看团队培训完成率与能力成长趋势；**每次培训结业自动记录至培训档案并实时回写能力雷达图**。

### 模块 7：系统连接器（`/connector` · 复用白泽 `ConnectorConfigService`）
- 完整继承白泽双模数据接入理念：
  - **模式一（外部系统连接器）**：配置 OA、飞书、GitLab、ERP、财务共享等系统的 Base URL、认证方式（Bearer Token / OAuth2）、拉取端点、Webhook 回调、以及**外部字段 →「工作流节点 + 员工 + 交付物 + 开始/完成时间戳」映射规则**；支持一键连通性测试与同步日志查看。
  - **模式二（无系统轻托管）**：针对暂未建设信息化系统的岗位节点，自动开启工作流节点原生文件/表单上传入口。

---

## 五、核心数据库扩展设计（基于白泽 Flyway 增量迁移）

完全保留白泽现有用户、部门、角色、菜单权限、连接器、模型配置与审计表，仅在 PostgreSQL 16 中通过 Flyway 增量新增 **9 张「岗位智造」业务核心表**（表前缀 `rf_` 以清晰隔离白泽底座表）：

| 新增表名 | 归属模块 | 关键字段 |
| :--- | :--- | :--- |
| `rf_strategy_plan` | 战略拆解 | `id, title, period, raw_content, ai_decomposed_json(JSONB), status(DRAFT/APPLIED), created_by, created_at` |
| `rf_role_definition` | 岗位智造与 3D | `id, role_code, role_name, job_family, dept_code, jd_json(JSONB), capability_model(JSONB), workload_index, workload_level, source_strategy_id, status` |
| `rf_workflow_def` | 岗位工作流 | `id, wf_code, wf_name, description, natural_prompt, graph_json(JSONB), idle_ratio, ai_diagnosis_json(JSONB), status(DRAFT/ACTIVE)` |
| `rf_workflow_node` | 工作流节点 | `id, workflow_id, node_key, node_name, node_type(HUMAN/AI/HYBRID), role_id, std_hours, deliverable_spec(JSONB), qc_rule_id, connector_code` |
| `rf_qc_rule` | AI 质检规则 | `id, rule_code, rule_name, role_id, dimensions_json(JSONB), pass_score, prompt_template, status` |
| `rf_deliverable_record` | 交付物与质检 | `id, workflow_id, node_id, instance_id, emp_user_code, source_type(UPLOAD/CONNECTOR), connector_code, external_ref, file_name, content_summary, started_at, submitted_at, concurrency_count, raw_dwell_hours, adj_dwell_hours, ai_qc_score, ai_qc_detail(JSONB)` |
| `rf_okr_review` | OKR 与能力评定 | `id, emp_user_code, role_id, period, okr_json(JSONB), self_summary, avg_qc_score, avg_adj_dwell_hours, leader_grade(D/C/B/A/S), competency_verdict, leader_comment, evaluator_bias, reviewer_code, reviewed_at` |
| `rf_emp_capability_mbti` | 能力与 MBTI | `id, emp_user_code, role_id, mbti_type, mbti_scores(JSONB), radar_scores(JSONB), match_rate, updated_at` |
| `rf_training_plan` | 培养与培训跟踪 | `id, emp_user_code, strategy_id, title, delivery_style, reason, skill_deltas(JSONB), credit_hours, status(PENDING/IN_PROGRESS/COMPLETED), completed_at` |

---

## 六、分阶段工程落地路线

| 阶段 | 交付内容 | 验收标准 |
| :--- | :--- | :--- |
| **Phase 1：复用白泽底座初始化 `role-forge` 全栈骨架** | 从 `F:\dmProject\baize` 复用登录/JWT/IAM/连接器/LLM 网关/白泽 UI 壳层，精简移除水务/公交专属本体业务，注入岗位智造 8 菜单 RBAC 权限与 9 张 `rf_*` Flyway 迁移表及高仿真种子数据 | 账号密码正常登录；领导/员工/管理员三种账号登录后左侧菜单按权限精准隔离 |
| **Phase 2：战略拆解 + 飞书式岗位工作流 + 交付物 AI 质检 + 连接器** | 落地 `/strategy`（战略拆解可选采用）、`/workflow`（自然语言生成 DAG 工作流 + 空转高亮诊断）、`/deliverables`（手工上传 & 连接器模拟/真实拉取 + AI 规则质检评分卡）、`/connector` | 输入战略可拆解岗位与流程并选择采用；自然语言生成流程图并识别空转节点；上传或拉取交付物自动出 AI 质检分 |
| **Phase 3：3D 岗位负荷图谱 + 飞书式 OKR 评定 + MBTI 能力雷达与培养闭环** | 落地 `/roles`（交互式 3D 岗位关系图与负荷过重评定）、`/okr`（左证据含并发修正滞留时间 + 右领导定档）、`/growth`（MBTI 在线测评 + 6 维雷达图 + 战略培养建议 + 培训记录与回写） | 3D 图谱可旋转点选并输出岗位负荷等级；并发任务数变化准确修正滞留时长；培训结业实时拉升能力雷达图 |

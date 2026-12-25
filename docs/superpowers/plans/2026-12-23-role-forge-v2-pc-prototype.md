# 「岗位智造 2.0」纯 PC 端高保真原型重构实施计划

> **For agentic workers:** Execute tasks cleanly in order. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 按照 V2.0 设计文档重构 `prototype/rolecraft-pc-prototype.html`，交付一套纯 PC 桌面端、零外部 CDN 依赖、严格遵循 `DESIGN.md` Token 的 4+4 双端实时联动高保真可交互原型，完整跑通“电机 → 福特流水线（索洛悖论）→ TOC 四步闭环 → 杨三角人企共赢”4 分钟演示剧本。

**Architecture:** 单页纯 PC 原型 (`prototype/rolecraft-pc-prototype.html`)，引用 `../docs/design-tokens.css` 并内置安全回退 Token，内部以单一响应式状态树（严格对齐 V2.0 8 张核心表结构）驱动领导端 4 板块（M1–M4）、员工端 4 板块（E1–E4）、顶部 TOC 四步导览、双端一键切换胶囊与右侧滑出式 AI Agent 智造副驾；所有图表（电机 vs 流水线对比图、6 维三层雷达图、MBTI 四象限矩阵、三段培养转化漏斗、杨三角等边仪表盘）使用纯原生 SVG + CSS 动画实现，确保离线答辩 0ms 加载与零翻车。

**Tech Stack:** HTML5 + CSS3（DESIGN.md CSS Variables）+ Vanilla ES6 JavaScript + 原生交互 SVG 可视化。

**Spec:** [2026-12-23-role-forge-v2-design.md](../specs/2026-12-23-role-forge-v2-design.md)

## Global Constraints
- 纯 PC 桌面端 Web 界面，严禁出现任何手机端/H5/Vant 入口或预览模式。
- 严格遵循 `DESIGN.md` 与 `docs/design-tokens.css` 中的色板、字体、圆角与间距 Token，避免硬编码杂色。
- 100% 覆盖报名表硬指标：AI Agent 岗位说明书与能力模型、MBTI 性格测试与风格解码、能力评估、6 维三层雷达图、企业方向培养建议、培训计划与完成记录跟踪、双端连续衔接。
- 4 个 Live Sync 联动点（Sync-1 至 Sync-4）必须实时互通状态，并支持顶部一键 `Reset Demo` 重置。

---

### Task 1: 设计系统样式壳层与顶部 TOC/双端导航

**Files:**
- Modify: `prototype/rolecraft-pc-prototype.html`

- [ ] **Step 1**: 引入 `../docs/design-tokens.css` 并补充语义状态色、暗色杨三角聚光主题（复用 `DESIGN.md` Harness 色板）与布局基础样式。
- [ ] **Step 2**: 构建 56px 固定顶栏：复用 `.brand-dot` / `.brand-name` 标识 + TOC 四步演示导览条（`① 诊断瓶颈` / `② 重构岗位` / `③ 能力升级` / `④ 组织进化`）+ 双端一键切换胶囊（带跨端未读同步角标）+ AI Agent 副驾按钮 + 一键重置按钮。
- [ ] **Step 3**: 构建左侧 216px 导航栏（领导端 M1–M4 / 员工端 E1–E4 + 底部当前角色与实时同步状态卡）与右侧 400px 滑出式 AI Agent 智造副驾抽屉。

### Task 2: 8 表映射的单一响应式状态树与确定性计算引擎

**Files:**
- Modify: `prototype/rolecraft-pc-prototype.html`

- [ ] **Step 1**: 初始化对齐 8 张核心表的初始基线工厂 `createInitialState()`（涵盖 3 个企业战略方向、4 个通用国企典型岗位、林致远等 5 名仿真团队成员、完整 MBTI 16 型四群映射表与 4 题快速重测题库）。
- [ ] **Step 2**: 实现确定性计算函数：`calcBottlenecks()`、`calcTeamRadarAvg()`、`calcPredictedKpiRate()`、`calcYangTriangleMetrics()`、`adaptTrainingByMbti()`，确保雷达图、转化漏斗、杨三角 3 个顶点全部由真实状态动态算出。

### Task 3: 领导端 4 板块（M1–M4）与原生 SVG 可视化

**Files:**
- Modify: `prototype/rolecraft-pc-prototype.html`

- [ ] **Step 1**: 实现 **M1 战略方向与效能瓶颈诊断**：战略切换条、4 项核心效能卡片、「电机 vs 流水线」分组对比条形图、TOC 核心瓶颈告警与员工堵点聚合队列。
- [ ] **Step 2**: 实现 **M2 AI 岗位智造与指标下发**：4 岗位切换、AI Agent 4 步流式推演重构、人机双栏 JD 左右对比、新版 KPI 权重可调（自动校验=100%）、6 维能力基准对比与「一键发布并同步至员工端（Sync-1）」。
- [ ] **Step 3**: 实现 **M3 团队能力雷达与培养追踪**：团队群体 6 维雷达 SVG、MBTI 四象限协作分布矩阵、三段培养转化漏斗、一键下发培养计划与人员追踪表。
- [ ] **Step 4**: 实现 **M4 组织进化与杨三角共赢屏**：TOC 组织改进提案卡（含「一键采纳落地」Sync-4）+ 动态等边三角形「杨三角·人企共赢仪表盘」+ 深色 Harness 风格「全屏演示模式」弹层。

### Task 4: 员工端 4 板块（E1–E4）与实时联动验收动效

**Files:**
- Modify: `prototype/rolecraft-pc-prototype.html`

- [ ] **Step 1**: 实现 **E1 我的考核与工作进展**：岗位升级同步横幅、考核指标仪表盘、内嵌「岗位 AI 提效助手」体验弹窗（Sync-2a 累计减负工时）与「上报一线流程堵点」表单（Sync-2b 直达领导端 M1/M4）。
- [ ] **Step 2**: 实现 **E2 我的岗位画像与能力雷达**：最新人机双栏 JD 速查卡、6 维三层能力雷达 SVG（灰虚线/蓝实线/主色填充 + 缺口高亮）、MBTI 解码卡与「4 题极速重测」动态联动切换。
- [ ] **Step 3**: 实现 **E3 自我提升与培训档案**：随 MBTI 动态适配的培养建议卡片、「完成训练并验收（Sync-3）」含前后对比动画迷你雷达弹窗、幂等防重复验收与完整培训记录台账。
- [ ] **Step 4**: 实现 **E4 我的共赢成长账本**：人企共赢双向对照卡、AI 提效经验卡提交（直通 M4 待推广池）与个人成长激励流水。

### Task 5: 静态语法检查与全链路交互验证

**Files:**
- Verify: `prototype/rolecraft-pc-prototype.html`

- [ ] **Step 1**: 提取 `<script>` 脚本做 Node.js 语法校验，确认 0 语法错误且无遗留手机端/H5 文案。
- [ ] **Step 2**: 用 headless/浏览器或脚本校验 4 个 Live Sync 核心函数与确定性指标计算逻辑完整无误。

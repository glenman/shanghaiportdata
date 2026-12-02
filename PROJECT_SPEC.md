# 项目规范文档（PROJECT_SPEC）

适用范围：上海海港足球俱乐部 AI 问答系统（shanghaiportdata）。本文档是项目的**权威口径与流程规范**，覆盖数据口径、架构设计、编码约定与变更工作流。所有代码改动与数据更新须遵循本文档。

---

## 1. 项目定位

基于 RAG + 确定性聚合的上海海港足球俱乐部队史问答系统：

- **数据资产**：`data/knowledge/` 下 7 个结构化 JSON 文件（约 2900 知识切片），覆盖 2006—2026 全队史
- **服务形态**：单进程 Express 服务（同进程托管 API 与前端静态资源），开发用 tsx 热跑，生产用 esbuild 打包出的 `dist/server.cjs`
- **部署目标**：Google AI Studio Apps → Cloud Run（从 GitHub `main` 分支拉取发布）

## 2. 数据口径规则（最高优先级）

以下口径是全项目统计与问答的**唯一标准**，代码聚合、数据文件、AI 提示词三者必须一致：

### 2.1 弃赛（walkover）口径
- 所有赛程类聚合（总场次、胜负平、交锋、教练战绩、裁判统计等）**必须先剔除 `walkover: true` 的记录**
- 当前基线：702 条总记录 − 2 场弃赛 = **700 场实际比赛**
- 队史总进球 1280 球对应 699 场实际比赛（含部分场次口径微调），场均约 1.83 球

### 2.2 教练口径（standin_coach 机制）
- `home_coach` / `away_coach` **始终填正牌主教练**（无论当轮是否实际到场执教）
- 有代理执教的场次，代理教练记录在 `standin_coach` 字段（谢晖/苏泽/菲利佩/何塞/阿洛伊西，共 11 场）
- 正牌战绩归 home/away_coach；代理教练同步计入"代理执教榜"（同场双计、两榜分开，答案需消歧说明双口径）

### 2.3 进球双口径（队史 vs 生涯）
- **队史口径（portGoals）**：仅统计海港比赛（`isPortTeam(home_team) || isPortTeam(away_team)` 过滤），当前 1280 球；构成：中超 825 / 中甲 170 / 亚冠+精英 113 / 足协杯 107 / 中乙 61 / 超级杯 4
- **球员生涯口径**：goal_details.json 中部分球员（目前仅武磊）含国家队（36 球）与留洋（16 球）明细，生涯 300 球 = 海港 248 + 国家队 36 + 留洋 16
- **严禁**将国家队/留洋进球计入队史统计（computeGoalScorerAggregation 的 instruction 明确禁止）
- 球员里程碑答案必须区分 `clubMilestones`（队史）与 `careerMilestones`（生涯），并明示口径

### 2.4 跨年赛季归属
- 跨年赛事使用斜杠赛季标识：`2024/25`、`2025/26`、`2026/27`（亚冠/亚冠精英）
- 2021 中超因疫情跨年完赛（至 2022-01-04），全部归属 `2021` 赛季
- 赛季归属以 `season` 字段为准，不以比赛日期自然年切割

### 2.5 数据文件职责边界
| 文件 | 职责 | 注意 |
|---|---|---|
| `history_schedule.json` | **比赛事实唯一来源**：教练、裁判、场地、上座、交锋、总场次 | snake_case 字段；含 `walkover`、`standin_coach` |
| `seasons.json` | 赛季排名与赛季级战绩 | 排名类问题优先用此文件 |
| `goal_details.json` | 进球明细（含武磊国家队/留洋，双口径见 2.3） | 队史过滤必须用 isPortTeam |
| `player_appearance_details.json` / `player_history_stats.json` | 球员出场/统计 | 球员类问题优先路由到这两个文件 |
| `current_stats.json` / `schedule.json` | 当前赛季统计/赛程 | schedule.json 是 camelCase（`homeTeam/status/type`），与 history 结构异构 |
| ~~`goal_history.json`~~ | 已删除（与 goal_details 矛盾） | 禁止重新引入汇总-明细双份数据 |

### 2.6 数据一致性守则
- **明细为准**：任何汇总数（summary 字段、README 数字）必须可用明细逐条反推（例：中乙 33 场比分反推 61 球 = goal_details 中乙条目数，差值必须为 0）
- 更新数据后必须跑交叉验证（脚本反推），差值不为 0 时以明细为准修数据
- `data/kb_manifest.json` 是运行时块统计缓存，允许随加载自动变化

## 3. 架构与关键模块

### 3.1 问答流水线（server/knowledgeBase.ts，核心 ~2900 行）
```
用户提问
 → classifyQueryTags()      意图标签：coach/player_appearance/goal/player_stats/
                            history_schedule/current_schedule/current_stats/past_seasons
 → tagsForDatasetFile()     文件 → 可服务标签映射（判断顺序：appearance→goal→player→history→schedule）
 → 标签交集决定选择性注入；无标签或 ≥4 标签走全量兜底
 → 权威聚合（确定性计算，注入 authoritativeness 块）：
    computeCoachAggregation / computeRefereeAggregation /
    computeGoalMilestonesAggregation / computeGoalScorerAggregation /
    computeScheduleMilestonesAggregation
 → LLM 生成（SiliconFlow 优先，Gemini 兜底）
```

关键门控：
- `isHistoryScheduleDataset = isScheduleDataset && items[0].home_team !== undefined && items[0].season !== undefined`
  — 教练/里程碑/交锋/赛季/最近一场聚合**只跑历史赛程数据集**（防止 camelCase 的 schedule.json 进入聚合导致崩溃）
- `itemsForAggregation` 统一剔除 walkover 后再聚合
- 榜单门槛：裁判榜 ≥3 场入榜、"胜率最高"以 ≥5 场为准

### 3.2 服务端（server.ts）
- 端口：`Number(process.env.PORT) || 3000`
- 生产模式自识别：`NODE_ENV === "production" || path.basename(__filename) === "server.cjs"`（Cloud Run 不注入 NODE_ENV）
- SIGTERM/SIGINT 优雅停机
- 管理鉴权：`ADMIN_PASSWORD` 未设置则管理端整体禁用（401），**无硬编码默认密码**

### 3.3 前端（src/）
- React 19 + Vite 6 SPA，Express 托管构建产物
- Firebase 仅用于前端会话记录与反馈（firestore.rules 限定 admin-only 读写，见 security_spec.md）
- ErrorBoundary 包裹根组件

### 3.4 密钥管理
- `.env` 本地开发（已 gitignore，禁止提交）
- AI Studio 侧通过 Secrets 面板注入（GEMINI_API_KEY 等）
- `.env.example` 保持与实际变量同步，但**不放真实密钥**

## 4. 编码约定

- TypeScript 严格模式；提交前 `npm run lint`（tsc --noEmit）必须零错误
- 构建验证 `npm run build`（Vite 前端 + esbuild server）必须通过后才允许提交
- 注释语言：中文；commit message 用英文小写前缀（`data: ...` / `feat: ...` / `fix: ...`）
- 数据聚合逻辑集中在 `server/knowledgeBase.ts` 的 `compute*Aggregation` 函数族，**不在提示词里让大模型做算术**
- 新增统计口径时：先在本文件 2.x 节登记口径 → 再写聚合代码 → 更新 instruction 提示词三处同步

## 5. 变更工作流

### 5.1 数据更新流（高频）
```
编辑 data/knowledge/*.json
 → 交叉验证（明细反推汇总，差值=0）
 → npm run build
 → git add data/knowledge/* → commit "data: ..." → push origin main
 → 用户在 AI Studio 侧拉取发布
```
- 本地 dev server 不会自动感知文件变化（除管理端手动重扫），验证新数据前需重启或点【重新扫描本地目录】

### 5.2 问答质量修复流
```
复现（POST /api/chat，PowerShell Invoke-RestMethod）
 → 定位根因：路由（classifyQueryTags/tagsForDatasetFile）/ 聚合 / 数据口径
 → 修 server/knowledgeBase.ts
 → npm run lint && npm run build
 → API 复测原问题 + 相邻口径问题（防回归）
 → commit（fix:/feat:）→ push
```

### 5.3 验证命令速查
```powershell
# 服务状态
Get-NetTCPConnection -LocalPort 3000 -State Listen
Invoke-RestMethod http://127.0.0.1:3000/api/kb/stats

# 提问验证（超时 180-300s）
$body = @{message="问题"; history=@()} | ConvertTo-Json
$r = Invoke-RestMethod -Uri "http://127.0.0.1:3000/api/chat" -Method Post `
  -ContentType "application/json; charset=utf-8" -Body $body -TimeoutSec 300
$r.answer
```

## 6. 已知历史坑（勿重复踩）

| 症状 | 根因 | 修复模式 |
|---|---|---|
| `Cannot read properties of undefined (reading 'coachName')` | camelCase schedule.json 混入教练聚合 | isHistoryScheduleDataset 门控 + 聚合空数据返回 null |
| 队史总量答不出 | 意图正则缺失队史总量词 | classifyQueryTags 扩充正则 |
| 球员出场汇总不准 | history 标签先于 player 判断抢占文件 | tagsForDatasetFile 判断顺序：appearance→goal→player→history |
| 裁判统计答不出 | 700 场全量注入超上下文 + 无聚合 | computeRefereeAggregation + 选择性注入 |
| 武磊里程碑口径混乱 | goal_details 含国家队/留洋污染队史口径 | 双口径聚合（club/career 分离） |
| git status 显示 M 但 diff 为空 | CRLF 行尾缓存假象 | `git checkout -- <file>` 清理 |
| push SSL 握手失败 | 网络抖动 | 直接重试 |

## 7. 当前基线（2026-11-27）

- 总记录 702 场（700 实际 + 2 弃赛）；最新一场：2026-11-24 亚冠精英联赛第 5 轮 上海海港 3-1 武里南联
- 队史 1280 球（6 赛事构成见 2.3）；武磊生涯 300 球（248+36+16）
- 中乙时期（2006-2007）射手榜：朱峥嵘 20 / 吕文君 17 / 曹赟定 12
- 知识切片约 2871 chunks（7 文件）
- 最新功能：Firebase 会话记录（commit c915e6a）

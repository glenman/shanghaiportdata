# 上海海港足球俱乐部 AI 问答系统（Shanghai Port FC Historical QA Expert）

基于 RAG（检索增强生成）的上海海港足球俱乐部队史智能问答系统。内置俱乐部 2006—2026 全队史结构化数据（702 场比赛记录、1335 条进球明细、球员出场与统计、赛季战绩），通过意图路由 + 权威数据聚合 + 大模型生成，回答赛程、战绩、进球、球员、教练、裁判、场地等队史问题。

## 功能特性

- **队史知识问答**：自然语言提问，答案附带引用来源（比赛日期、赛事、对手、比分、关键球员）
- **权威聚合统计**：教练执教战绩、主裁判执法胜率、进球里程碑（队史/生涯双口径）、射手榜、队史总场次（剔除弃赛口径）等由服务端确定性聚合直接生成，不依赖大模型算术
- **意图路由**：按问题意图（教练/球员出场/进球/球员统计/历史赛程/当前赛程/当前统计/历史赛季）选择性注入知识切片，避免上下文超载
- **多模型链路**：SiliconFlow（DeepSeek-V4.1-Flash，1M 上下文）优先，Gemini 兜底
- **管理端**：知识库文件上传/热重载（需 `ADMIN_PASSWORD`）、用户反馈收集、会话记录（Firebase）
- **前端**：React 19 + Vite + Tailwind CSS 4，聊天式 UI，Markdown 渲染，移动端适配

## 技术栈

| 层 | 技术 |
|---|---|
| 前端 | React 19、Vite 6、Tailwind CSS 4、react-markdown、lucide-react、motion |
| 后端 | Node.js ≥20、Express 4、TypeScript、tsx（开发）、esbuild（构建） |
| RAG | LangChain、Gemini embeddings、向量检索 + JSON 结构化检索 |
| AI | SiliconFlow DeepSeek-V4.1-Flash（优先）、Google Gemini（兜底） |
| 会话/反馈 | Firebase 13（Firestore，仅前端会话记录） |

## 快速开始

```bash
# 1. 安装依赖（Node.js ≥ 20）
npm install

# 2. 配置环境变量
cp .env.example .env
# 编辑 .env，填入 SILICONFLOW_API_KEY（或 GEMINI_API_KEY）、ADMIN_PASSWORD

# 3. 启动开发服务（端口 3000，自动加载 data/knowledge/*.json）
npm run dev

# 4. 生产构建与启动
npm run build
npm start
```

首次启动会扫描 `data/knowledge/` 下的 JSON 文件并构建向量索引（约几十秒），可通过 `GET /api/kb/stats` 查看 `totalChunks > 0` 确认加载完成。

## 环境变量

| 变量 | 说明 |
|---|---|
| `SILICONFLOW_API_KEY` | SiliconFlow API 密钥（DeepSeek-V4.1-Flash，主模型） |
| `SILICONFLOW_BASE_URL` | 默认 `https://api.siliconflow.cn/v1` |
| `SILICONFLOW_MODEL` | 默认 `deepseek-ai/DeepSeek-V4.1-Flash` |
| `GEMINI_API_KEY` | Gemini API 密钥（兜底模型与 embeddings） |
| `ADMIN_PASSWORD` | 管理端密码；**未配置则管理功能禁用**（无默认值） |
| `PORT` | 服务端口，默认 3000 |

## 部署

当前主部署路径为 **Google AI Studio Apps → Cloud Run**（直接从 GitHub 拉取发布）：

1. 推送代码到 `https://github.com/glenman/shanghaiportdata`（`main` 分支）
2. 在 AI Studio（https://aistudio.google.com/apps）应用中拉取并发布到 Cloud Run
3. `GEMINI_API_KEY` 等密钥通过 AI Studio 的 Secrets 面板注入；生产模式由 `server.cjs` 文件名自动识别（无需设置 `NODE_ENV`）

项目保留了早期的 `render.yaml`（Render.com 适配，已不再使用，无影响）。

## 项目结构

```
├── server.ts                  # Express 入口（路由、管理鉴权、静态资源托管）
├── server/                    # 服务端核心
│   ├── knowledgeBase.ts       # 知识库加载、意图路由、权威聚合、问答编排
│   ├── aliasRules.ts          # 俱乐部/对手/赛事别名词典与同一性规则
│   ├── langchainStore.ts      # 向量切分与向量存储
│   ├── geminiClient.ts        # SiliconFlow/Gemini 模型调用封装
│   └── feedbackStore.ts       # 用户反馈存储
├── src/                       # React 前端
│   ├── App.tsx                # 聊天主界面
│   ├── components/            # 聊天输入/消息、知识库管理、管理端、反馈等组件
│   ├── contexts/              # Firebase 上下文
│   ├── services/              # 会话历史服务（Firestore）
│   └── firebase.ts            # Firebase 初始化
├── data/knowledge/            # 知识库数据（核心资产，见 PROJECT_SPEC.md）
│   ├── history_schedule.json  # 队史全量比赛记录（702 场）
│   ├── goal_details.json      # 全量进球明细（1335 条）
│   ├── player_appearance_details.json  # 球员出场明细
│   ├── player_history_stats.json       # 球员历史统计
│   ├── current_stats.json     # 当前赛季统计
│   ├── schedule.json          # 当前赛季赛程（camelCase）
│   └── seasons.json           # 历史赛季排名与战绩
├── firestore.rules            # Firestore 安全规则（会话记录）
├── security_spec.md           # Firestore 安全规范与对抗测试清单
└── PROJECT_SPEC.md            # 项目规范文档（数据口径、架构、工作流）
```

## 常用 API

| 端点 | 方法 | 说明 |
|---|---|---|
| `/api/chat` | POST | 问答（body: `{message, history}`） |
| `/api/health` | GET | 健康检查 |
| `/api/kb/stats` | GET | 知识库加载统计（chunk 数、文件列表） |
| `/api/admin/verify` | POST | 管理密码校验 |
| `/api/admin/*` | 上传/管理 | 需 `x-admin-key` 头（`ADMIN_PASSWORD`） |

## 相关文档

- [PROJECT_SPEC.md](PROJECT_SPEC.md) — 项目规范文档：数据口径规则、架构设计、开发工作流、变更流程
- [security_spec.md](security_spec.md) — Firestore 安全规范
- [data/knowledge/README.md](data/knowledge/README.md) — 知识库数据目录说明

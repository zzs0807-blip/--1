# Lingma · 真正的命理术数智能体

> 紫微 · 八字 · 奇门，尽在 Lingma。  
> 一个面向"严肃命理用户"的全栈 Web 应用：基于传统术数排盘 + 现代大模型对话推演，让每一步推理透明可追溯。

---

## 1. 它是什么

Lingma 是一个独立部署的命理智能体：

- 用户输入出生信息（**阳历 / 农历 / 直接八字**三种录入方式，支持闰月、农历转阳历）；
- 系统自动完成 **子平八字四柱、起大运、紫微斗数十二宫、人生 K 线** 等排盘；
- 一位名为「**李仙师**」的 AI 命理顾问基于排盘结果与命主信息，输出一份不少于 800 字的初次推演报告（性格、十年大运、近三年关键节点、行动建议）；
- 用户可以基于这份报告与「李仙师」进行**多轮追问**（事业方向 / 流年 / 婚恋 / 健康 / 学业……），每条回答都基于该命主的命盘和已生成的报告摘要，保持上下文连贯。

它不是网上常见的"算命彩蛋"——而是一套可以为每位命主**长期沉淀对话历史、命理报告、流年笔记**的私域工作台。

## 2. 核心能力

### 2.1 三大术数体系，一站排盘

| 体系 | 技术实现 | 输出内容 |
|---|---|---|
| **子平八字（四柱）** | `lunar-javascript` | 年/月/日/时四柱、十神、藏干、地势、纳音、旬空、神煞、起大运（含 10 步大运）、五行分布、太元/命宫/身宫/胎息 |
| **紫微斗数** | `iztro` v2.4+ | 十二宫主辅煞吉、四化、身命宫、运限/流年宫位 |
| **人生 K 线** | 自研指标 | 把大运 + 流年量化为百岁运势曲线，配合分段色阶，一眼看清"哪一年是上行/下行" |

### 2.2 「李仙师」AI 命理顾问

- 通过 **OpenAI 兼容协议**接入任意大模型，当前默认接入 **dmxapi.cn → Gemini 3.1 Pro Preview**；
- 系统 Prompt 设计：沉稳、克制、不下绝对结论；输出"先一段总览，再分点拆解证据与建议"，命理术语必先解释再用；
- 上下文构造：每次对话都附带**该命主的命盘速览 + 已生成报告的浓缩摘要 + 最近 20 条对话历史**，避免 AI 失忆；
- **SSE 流式**输出，打字效果实时；网络抖动 / token 过期会自动登出回首页，不会卡死。

### 2.3 多命主工作台

- 一个账号可管理多张命盘（自己 / 家人 / 客户）；
- ChartPage 左侧"MY CHARTS"栏支持快速切换、悬停编辑/删除；
- 删除某命主时同时级联清掉报告与所有对话历史（外键 ON DELETE CASCADE）。

### 2.4 设计语言：暖米色 + 云纹 + 毛笔体

- 全站统一一套"Lingma 暖米色"主题（毛笔字 + 暖棕金 + 米白宣纸感）；
- 背景层使用云纹素材 + multiply 混合 + sepia 滤镜，做出"褪色暖宣"质感；
- 首页 Product 区块展示项目自身真实截图（不是设计稿）；
- 卡片用 `backdrop-filter: blur(12px)` 的磨砂玻璃质感，呼应中式器物的温润；
- 字体：标题用毛笔体（华文行楷类），正文用 Inter + Noto Sans SC。

## 3. 技术栈速览

### 前端

```
React 19 + TypeScript 5
Vite 8（SWC 编译，热更新 < 200ms）
Tailwind CSS 4（@tailwindcss/vite，无需 PostCSS 配置）
React Router 7（BrowserRouter，前后端同域 SPA）
Recharts 3（人生 K 线图渲染）
react-markdown + remark-gfm（AI 报告 Markdown 渲染）
axios（带 401 自动登出拦截器）
```

### 后端

```
Express 4 + TypeScript 5
better-sqlite3 11（同步、WAL、零外部依赖，单文件 /data/app.db）
bcryptjs（密码哈希）+ jsonwebtoken（JWT，30 天有效期）
openai 4（用作 OpenAI 兼容协议客户端，接 dmxapi）
iztro + lunar-javascript（排盘核心）
SSE 流式（无 socket.io，原生 res.write 写 event-stream）
```

### 部署形态

```
单容器 Docker 镜像（node:22-alpine 多阶段构建，最终 ~180 MB）
单端口 3001 同源服务 API + 静态资源
SQLite 文件挂载宿主机卷，升级镜像不丢数据
宿主机 Nginx 反代 + HTTPS（按需）
```

## 4. 系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                         浏览器                              │
│  React SPA · /, /app, /chart/:id · axios + fetch(SSE)       │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTPS
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    Nginx（宿主机）                          │
│  /api/chat/*/message → proxy_buffering off  (SSE 流式)      │
│  其余 → proxy_pass http://127.0.0.1:3001                    │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                Lingma App 容器（PORT 3001）                 │
│  Express                                                    │
│  ├─ GET  /api/health                                        │
│  ├─ POST /api/auth/{register,login}      (bcrypt + JWT)     │
│  ├─ CRUD /api/profiles                   (排盘 + 写 SQLite) │
│  └─ SSE  /api/chat/:reportId/message     (李仙师 流式)      │
│                                                             │
│  静态：/app/static  ← client/dist (vite build)              │
│  数据：/data/app.db ← /var/lib/lingma/data (volume)         │
└────┬──────────────────────────┬─────────────────────────────┘
     │                          │
     │ 调用                     │ 读写
     ▼                          ▼
┌────────────────┐      ┌──────────────────┐
│   dmxapi.cn    │      │  SQLite (WAL)    │
│  Gemini 3.1    │      │  users           │
│  Pro Preview   │      │  profiles        │
│ (OpenAI 兼容)  │      │  reports         │
└────────────────┘      │  messages        │
                        └──────────────────┘
```

## 5. 数据与隐私

- 所有数据**本地存储**在服务器宿主机 `/var/lib/lingma/data/app.db`，不上传任何第三方；
- 唯一对外的网络出口是大模型调用（默认走 dmxapi.cn），且只发送：
  - 该命主的命盘"速览"（年/月/日/时四柱、五行计数、日主、命宫——不含姓名、出生地、原始 IP）；
  - 已浓缩的 200 字报告摘要；
  - 当前用户输入的问题。
- 密码以 **bcryptjs cost=10** 哈希，原文不落库；
- JWT 30 天滚动有效，过期/无效会被前端自动清掉本地 token 并回首页；
- 推荐由宿主机 Nginx 做 HTTPS 终结（Let's Encrypt 自动签证）。

## 6. 当前部署

- **环境**：火山引擎云服务器，公网 IP `101.96.202.49`
- **架构**：Linux/amd64，Docker + docker compose v2
- **部署形态**：单容器，监听 `127.0.0.1:3001`，由宿主 Nginx 反代到 80/443
- **数据卷**：`/var/lib/lingma/data` → 容器 `/data`
- **大模型**：dmxapi.cn / `gemini-3.1-pro-preview`

部署快速指南：**`QUICKSTART.md`**  
完整运维（Nginx SSE 配置 / 备份 / 升级 / ARM64）：**`DEPLOY.md`**

## 7. 路线图（建议）

短期可加但目前未做的事：

- [ ] 命主"流年笔记"独立模块（按年沉淀手写记录，独立于 AI 对话）
- [ ] 命盘导出 PDF（已引入 `html2pdf.js`，缺一个排版精修的报告页）
- [ ] 用户密码重置 / 邮件验证
- [ ] Bugbot / 监控告警（Sentry 或自建 webhook）
- [ ] 接入更多模型（Claude / GPT 互证），让"李仙师"在不同模型间多轮交叉推演
- [ ] 移动端适配（目前桌面优先，<lg 断点是基础降级，未深度优化）

## 8. 文件目录速查

| 路径 | 作用 |
|---|---|
| `client/src/pages/LandingPage.tsx` | 首页：暖米色品牌页，含云纹背景 + Product 真实截图 |
| `client/src/pages/AppEntry.tsx` | 登录后入口，无命盘时弹建盘表单 |
| `client/src/pages/ChartPage.tsx` | 工作台：左 MY CHARTS / 中 李仙师追问 / 右 八字命盘 + 命理解盘 切换 |
| `client/src/components/chat/ChatPanel.tsx` | SSE 流式聊天面板（已收紧自身滚动，不抖动右栏） |
| `client/src/components/auth/LoginModal.tsx` | 主页登录弹窗（替代独立 /login 页） |
| `client/src/components/profile/ProfileFormModal.tsx` | 命盘创建/编辑表单（阳历/农历/八字三模式 + 闰月 + 城市级联） |
| `server/src/routes/auth.ts` | 注册 / 登录 / JWT 签发 |
| `server/src/routes/profiles.ts` | 排盘核心：iztro + lunar-javascript + 初次报告生成 |
| `server/src/routes/chat.ts` | SSE 流式聊天 + 报告摘要懒生成 |
| `server/src/services/claude.ts` | OpenAI 兼容客户端（命名兼容历史，实际接 dmxapi） |
| `server/src/config/db.ts` | SQLite 初始化 + 启动时 schema migration |

## 9. 联系 & 致谢

排盘核心算法依赖以下开源项目，致敬作者：

- [iztro](https://github.com/SylarLong/iztro) · 紫微斗数
- [lunar-javascript](https://github.com/6tail/lunar-javascript) · 阴阳历 + 八字 + 大运
- 设计语言部分元素灵感来自 [tianfu-ai.com](https://tianfu-ai.com)

---

*Lingma 不承诺命运，只把传统术数和现代大模型的推理过程，透明地摆在你面前。*

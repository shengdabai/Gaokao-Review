# 📚 高考冲刺智能复习助手 🎓

> 用 AI 把"刷题"变成"会学"——苏格拉底式 AI 导师 + 历年真题考点分析 + 拍照解题，一个网页端到手机端的高考复习系统。

<p>
  <img alt="最近提交" src="https://img.shields.io/github/last-commit/shengdabai/gaokao-review">
  <img alt="Star 数" src="https://img.shields.io/github/stars/shengdabai/gaokao-review?style=social">
  <img alt="关注作者" src="https://img.shields.io/github/followers/shengdabai?style=social">
</p>

仓库配置中的线上域名：<https://gaokao-fuxi.vercel.app>。这个链接不代表当前登录、模型或知识库已通过验收。先看下面的本地入口。

---

## 为什么做这个

市面上的题库 App 大多在"喂题"，而不是"教会"。这个项目反过来——AI 不直接给答案，而是先问你哪里卡住、引导你自己想明白，再用配置后可访问的历史资料帮助你整理复习重点。它是一名自由职业中文培训师（6000+ 学员）在一线教学中沉淀出来的复习思路，用 AI 工程化落地的成果。

## 做什么

- **不替你做题，而是带你学会**：AI 导师采用苏格拉底式对话，先问后教、循序渐进、随时验证理解。
- **按资料复习**：知识库可提供部分资料引用。缺少资料、检索失败或输出未标来源时，不能把模型说法当成真题统计。
- **拍照即问**：题目不会做，拍张照上传，AI 解答并讲解思路。
- **网页 + 手机双端**：浏览器即开即用，也可打包成安卓 App 揣进口袋。

## ✨ 功能特性

| 功能 | 说明 |
|------|------|
| 🎓 AI 导师 | 苏格拉底式对话教学，先问后教、个性化引导，不直接给答案 |
| 📊 试题分析 | 基于历年真题分析考点分布与命题趋势 |
| 🎯 考点预测 | 模型整理历史题目的复习方向，不预测当年命题 |
| 📷 AI 拍题 | 拍照上传，AI 解答并逐步讲解 |
| 📝 错题本 | 保存分析过的题目，沉淀个人薄弱点 |
| 📚 笔记搜索 | 接入 Get 笔记知识库，检索已导入的真题与笔记 |
| 📈 学习进度 | 跟踪各学科知识点掌握程度 |
| 🔐 用户系统 | 注册登录、JWT 鉴权，进度与错题跨设备保留 |

### 学科覆盖

| 学科 | 知识点数 | 重点方向 |
|------|---------|---------|
| 📐 数学 | 33 | 函数、导数、圆锥曲线 |
| ⚡ 物理 | 20 | 力学、电磁学 |
| 🧪 化学 | 20 | 反应原理、有机化学 |
| 📖 语文 | 12 | 阅读、作文、文言文 |
| 🔤 英语 | 14 | 语法、阅读、写作 |
| ⚖️ 政治 | 13 | 哲学、经济、政治生活 |

## 🧱 技术栈

- **前端**：React 19 + TypeScript + Vite + Tailwind CSS + Lucide 图标
- **后端**：Vercel Serverless Functions（Node.js 20.x）
- **数据库**：PostgreSQL（Vercel Postgres / Neon，基于 `pg`）
- **鉴权**：JWT + bcryptjs 密码哈希
- **AI**：Google Gemini（`@google/genai` / `@google/generative-ai`），用于图片识题与自然语言教学
- **知识库**：Get 笔记 API
- **移动端**：React Native + Expo

## 📁 目录结构

```text
Gaokao-Review/
├── index.html              # Web 端 Vite 页面入口
├── index.tsx               # React 应用挂载入口
├── components/             # 核心页面组件（AuthPage、TutorChat、PredictAnalysis、StudyProgress）
├── hooks/                  # 前端认证与状态 Hook（useAuth.ts）
├── services/               # API 客户端与按用户隔离的本地缓存（api.ts、userCache.ts）
├── constants/              # 高考六大学科知识点配置（subjects.ts）
├── api/                    # Vercel Serverless Functions（ai/、auth/、health/、lib/、mistakes/、notes/、progress/）
├── tests/                  # Node 离线测试（database、handlers、user-cache）
├── docs/                   # PDF 导入与安装使用说明
├── scripts/                # 本地辅助脚本（setup.sh）
├── 高考复习-mobile/          # Expo / React Native 移动端独立应用
│   ├── app/                # Expo Router 页面（(auth)/、(tabs)/、_layout.tsx、index.tsx）
│   ├── services/           # 移动端 API 请求与本地存储封装
│   ├── constants/          # 移动端接口地址配置
│   ├── assets/             # 应用图标与启动图资源
│   ├── app.json            # Expo 应用配置
│   ├── eas.json            # EAS 打包配置
│   └── package.json        # 移动端依赖与脚本
├── vercel.json             # Vercel 构建与 Serverless 路由配置
├── vite.config.ts          # Vite 构建配置
├── package.json            # Web 端依赖与脚本（锁定于 package-lock.json）
├── SECURITY.md             # 安全漏洞报告说明
└── LICENSE                 # MIT 开源许可证
```

## 🚀 快速开始

### 本机预览（不接外部服务）

用 Node.js 20.19+（20.x，与仓库运行时配置一致）和 npm：

```bash
git clone https://github.com/shengdabai/Gaokao-Review.git
cd Gaokao-Review
npm ci
npm run dev -- --host 127.0.0.1 --port 5173 --strictPort
```

打开 <http://127.0.0.1:5173/>。只开 Vite 时，可查看登录页和前端资源。Vite 不运行 `api/` 函数，不能注册、登录、查询错题或进行 AI 辅导。结束后按 Ctrl+C 停止服务。不要拿真实账号或题目做这个预览。

### API 与学员数据

网页入口是 [index.tsx](index.tsx)，[api/](api/) 包含认证、导师、错题、笔记、进度和健康接口。[Vercel 配置](vercel.json)描述仓库的构建和 API 入口，不证明线上服务已经配置。需要 API 调试时，在另行获准的测试环境使用 `npm run api:dev`。该脚本调用 Vercel CLI，CLI 不随仓库安装。

- 认证和存档依赖服务器环境中的 `JWT_SECRET` 及 PostgreSQL 连接配置。`POSTGRES_URL` 是 [数据库代码](api/lib/db.ts)接受的配置项之一。首次访问数据库可能创建表，只连接获准的测试库。
- Gemini 调用使用服务端 `GEMINI_API_KEY`。发送的提示和图片可能到达 Gemini。Get 笔记检索和笔记功能另需服务端 `GETNOTES_WEBHOOK_URL`、`GETNOTES_TOKEN`。未配置或未导入资料时，不保证得到资料支持的答案。
- 密钥不写进仓库、前端配置或截图。测试问题用合成文本，不发含个人信息的试卷截图。生成的解法和复习建议需对照可靠答案，不能作为提分或考试预测证据。

[Expo 移动版说明](高考复习-mobile/README.md)属于独立运行入口。网页预览不验收手机登录、APK 安装或远端构建。

### 离线验证

安装锁定依赖后，用仓库配置的 Node.js 构建网页。API 夹具测试需要 Node.js 24 的 TypeScript 类型擦除和文件匹配能力：

```bash
npm run build
node --test tests/*.test.mjs
```

[测试](tests/)使用模拟数据库、认证与模型响应，并检查用户缓存隔离。它们不连接真实 PostgreSQL 或 Gemini，不代表浏览器、手机、真实登录、资料导入或部署已验收。更多入口见 [快速说明](QUICK_START.md) 和 [资料导入指南](docs/PDF导入指南.md)，旧部署和环境步骤按当前配置复核。

## 📖 使用说明

1. **导入真题**：把历年高考试卷 PDF 导入 Get 笔记知识库，启用检索后，核对回复是否真的找到了对应原题（详见资料导入指南）。
2. **AI 导师**：选学科与模式（学习 / 复习 / 测验）→ 输入想学的知识点 → 对话学习，系统自动记录进度。
3. **试题分析**：选学科（可指定具体知识点）→ AI 基于真题给出高频考点、命题趋势与预测重点。
4. **拍题**：拍照上传不会的题，AI 解答并讲解。
5. **错题本**：把分析过的题一键保存，长期沉淀薄弱环节。

## 🗺️ 项目状态

个人实验性项目，由一线教学需求驱动，仍在持续迭代中。仓库包含 AI 导师、试题分析、拍题、错题本、学习进度与用户功能的实现。上线状态及真实可用性需要独立验证。欢迎提出可用合成数据复现的问题。

## 🤝 关于与连接

作者 **Tony（盛）** 是一名自由职业中文培训师，累计教过 6000+ 学员，专注用 AI 打造中文教学与备考工具——把课堂里反复验证有效的方法，做成人人可用的产品。

如果这个项目对你有帮助，欢迎 **⭐ Star** 一下，也欢迎关注 [@shengdabai](https://github.com/shengdabai) 看后续更新。

相关项目：

- [gaokao-600](https://github.com/shengdabai/gaokao-600) — 高考相关复习项目
- [gaokao-study-materials](https://github.com/shengdabai/gaokao-study-materials) — 高考备考学习资料
- [college-major-selector](https://github.com/shengdabai/college-major-selector) — 高考志愿 / 专业选择辅助工具

## 📄 许可证

MIT License — 详见 [LICENSE](LICENSE) 文件。

---

## Business Context

> This section is for collaborators, clients, and reviewers.

- **Category:** education product
- **Audience:** learners, teachers, parents, and education operators who need a clearer learning or exam-prep workflow.
- **Repository status:** Public repository. Keep examples, docs, and issues free of credentials, private data, and machine-specific paths.
- **Topics:** ai, education, exam-prep, gaokao, gemini, react, socratic-method, typescript, vercel, vite

### Operating Notes

- Keep real credentials out of the repository. Use local environment files, GitHub repository secrets, or the deployment platform secret manager.
- If a `.env.example` file exists, treat it as documentation only; never commit filled-in `.env` files.
- Before publishing screenshots, demos, or client examples, remove private names, internal paths, account IDs, and API endpoints.

### Delivery Checklist

- [ ] README describes the user, business outcome, and operating boundary.
- [ ] Setup or preview commands are current and do not rely on private machine state.
- [ ] No real secrets, private user data, or machine-local state are tracked.
- [ ] Screenshots, demos, or sample outputs are safe to share publicly when the repository is public.
- [ ] Product-specific tests or smoke checks are documented before production use.

---

**高考加油！** 🎯

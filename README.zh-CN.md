<div align="center">

# 💸 Barbie Cloud

**把钱管明白。**

收入、支出、预算、订阅一站式管理，支持多币种换算，
记账时给 Telegram 机器人发条消息就行。

[![在线使用](https://img.shields.io/badge/在线使用-barbie.nalanda.online-2563eb?style=for-the-badge)](https://barbie.nalanda.online)
[![预览版](https://img.shields.io/badge/预览版-%2Fpreview-7c3aed?style=for-the-badge)](https://barbie.nalanda.online/preview/)

![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite 7](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%209-47A248?logo=mongodb&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-机器人-26A5E4?logo=telegram&logoColor=white)
![Deploy](https://github.com/HuanZhang2006/Barbie/actions/workflows/deploy.yml/badge.svg)

[English](README.md) · **简体中文**

<img src="docs/images/landing.jpg" width="760" alt="Barbie Cloud 首页" />

</div>

---

## ✨ 功能

| | 模块 | 能做什么 |
| --- | --- | --- |
| 🔁 | **订阅管理** | 追踪 Netflix、Spotify 等订阅，自动算出下次续费日期。 |
| 🧾 | **支出记录** | 记录日常花销，按月份和类别统计。 |
| 🎯 | **预算规划** | 设置每月上限，实时看进度，超支会提醒。 |
| 💼 | **收入记录** | 管理多个收入来源，生成汇总。 |
| 💱 | **货币换算** | 实时汇率，可以保存常用货币对。 |
| 📊 | **数据分析** | 用图表展示整体财务状况的仪表盘。 |
| 🤖 | **Telegram 机器人** | 绑定你自己的机器人，发送 `/add` 再加一段文字或一张小票照片，AI 会帮你记成支出或订阅，也能修改和删除记录。 |
| 🛡️ | **管理后台** | 独立的管理员登录和全站数据面板。 |

## 🏗️ 架构

```mermaid
flowchart LR
    U[🧑 浏览器] -->|HTTPS| NG[Nginx<br/>barbie.nalanda.online]
    NG -->|/| FE[React 前端<br/>静态构建]
    NG -->|/api| BE[Express API<br/>pm2 · :4273]
    NG -->|/preview| PFE[预览版前端]
    NG -->|/preview/api| PBE[预览版 API<br/>pm2 · :4274]
    BE --> DB[(MongoDB Atlas)]
    BE --> RD[(Upstash Redis)]
    BE --> AJ[Arcjet<br/>限流 · 防机器人 · Shield]
    TG[📱 Telegram] <--> BE
    BE -->|解析文字 / 小票| AI[大模型网关]
    BE -->|重置密码邮件| MAIL[SMTP]
```

<details>
<summary><b>模块化后端</b>：每个模块分层一致</summary>

```text
apps/backend/src/modules/
├── auth/          注册、登录、重置密码
├── user/          用户资料
├── subscription/  订阅与续费
├── expenses/      支出记录
├── budgets/       预算与提醒
├── income/        收入来源
├── currency/      汇率服务
├── convertPair/   常用货币对
├── analytics/     仪表盘数据
├── telegramBot/   每个用户自己的机器人、AI 记账解析
└── admin/         管理员登录与后台
```

Controller → Service → Repository → Model，入口处用 Joi 校验。
</details>

<details>
<summary><b>前端智能缓存</b></summary>

内存缓存、相同请求去重、增删改后按前缀精准失效、缓存键按用户隔离、快速切换月份时防抖。
详见 [docs/cache_architecture.md](docs/cache_architecture.md)。
</details>

## 🛠️ 技术栈

| 层 | 技术 |
| --- | --- |
| **前端** | React 19 · Vite 7 · TanStack Query 5 · Zustand · Tailwind CSS 4 · Framer Motion · Recharts · Vitest |
| **后端** | Node.js · Express · MongoDB + Mongoose 9 · JWT · Joi · Arcjet · Upstash Redis · Nodemailer · node-telegram-bot-api · Jest |
| **运维** | Monorepo · ESLint · pm2 · Nginx · GitHub Actions 自动部署 |

## 🚀 快速开始

```bash
# 1. 安装依赖
cd apps/backend && npm install
cd ../frontend && npm install

# 2. 配置环境变量：新建 apps/backend/.env.development.local
#    （需要哪些变量见 apps/backend/README.md）

# 3. 启动（开两个终端）
cd apps/backend && npm run dev     # API 在 :5500
cd apps/frontend && npm run dev    # 前端在 :5173（/api 代理到 :5500）
```

| 服务 | 开发环境 | 生产 / 预览 |
| --- | --- | --- |
| 前端 (Vite) | `npm run dev` → :5173 | `npm run preview` → :4173 |
| 后端 | `npm run dev` → :5500 | `npm start` → :4273 |

## 🧪 测试

```bash
cd apps/backend && npm test        # Jest
cd apps/frontend && npm run test:run   # Vitest
```

## 🚢 部署

```mermaid
flowchart LR
    A[推送到 <code>preview</code>] -->|Deploy Preview| P[barbie.nalanda.online/preview]
    B[PR 合并进 <code>main</code>] -->|部署到服务器| L[barbie.nalanda.online]
```

两条流程都会 SSH 到服务器，把代码 `git reset --hard` 到对应分支，执行 `npm ci`、构建前端，
再重启 pm2 进程。部署用的密钥（`EC2_HOST`、`EC2_USERNAME`、`EC2_PASSWORD`、`EC2_PORT`）
存在仓库设置里，运行时的环境变量文件只放在服务器上。
详见 [docs/PREVIEW_DEPLOYMENT_GUIDE.md](docs/PREVIEW_DEPLOYMENT_GUIDE.md)。

## 📚 文档

- [系统架构](docs/ARCHITECTURE.md)
- [后端 API](docs/api/Backend-api.md) · [分析 API](docs/api/Analytics-API.md)
- [缓存架构](docs/cache_architecture.md)
- [前端设计规范](docs/FRONTEND_DESIGN_SYSTEM.md) · [后端设计规范](docs/backend_design_system.md)
- [后端](apps/backend/README.md) · [前端](apps/frontend/README.md)
- [PR 规范](docs/PR_GUIDELINES.md)

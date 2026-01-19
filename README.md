# AI-Pulse Service

AI-Pulse Service 是一款基于 Next.js 构建的 SaaS 化客工单系统。本项目旨在通过清晰的架构设计，提供高性能、可扩展且具备多租户能力的客服解决方案。

## 🚀 技术栈

- **框架**: [Next.js (App Router)](https://nextjs.org/)
- **语言**: [TypeScript](https://www.typescriptlang.org/)
- **样式**: [Tailwind CSS](https://tailwindcss.com/)
- **数据库**: [PostgreSQL](https://www.postgresql.org/)
- **ORM**: [Prisma](https://www.prisma.io/)
- **认证**: [Clerk](https://clerk.com/)
- **架构模式**: Service Layer (业务逻辑层) 架构

## 📂 目录结构说明

项目采用 `src` 目录结构，通过清晰的分层实现业务逻辑与展现层的解耦：

```text
ai-pulse-server/
├── prisma/                  # 数据库建模与迁移
│   └── schema.prisma        # 定义多租户模型、工单模型等核心数据结构
├── src/
│   ├── app/                 # 路由层 (Next.js App Router)
│   │   ├── (auth)/          # 认证相关路由组 (Clerk)
│   │   ├── (dashboard)/     # 核心业务后台路由组
│   │   └── api/             # API 接口入口 (仅负责协议解析与响应)
│   ├── components/          # UI 组件层
│   │   ├── ui/              # 基础原子组件 (Button, Input 等)
│   │   ├── shared/          # 跨页面共享的业务组件
│   │   └── tickets/         # 工单业务特定组件
│   ├── services/            # 核心业务逻辑层 (Service Layer)
│   │   │                    # 负责处理工单状态流转、多租户过滤等核心逻辑
│   │   ├── ticket.service.ts
│   │   └── tenant.service.ts
│   ├── lib/                 # 第三方库封装与工具类
│   │   ├── prisma.ts        # Prisma Client 单例封装 (防止连接数爆炸)
│   │   └── utils.ts         # 通用工具函数
│   ├── types/               # 全局 TypeScript 类型定义
│   └── hooks/               # 自定义 React Hooks
├── .env                     # 环境变量配置文件
├── tsconfig.json            # TypeScript 配置 (已配置 @/* 路径别名)
└── next.config.ts           # Next.js 项目配置
```

## 🏗️ 架构设计理念：为什么使用 Services 层？

为了应对 SaaS 系统复杂的业务场景，我们坚持将逻辑从 API 路由中剥离到 `services` 层：

1.  **逻辑复用**：业务逻辑不再绑定于 HTTP 请求，可被 API、Server Actions 或 Cron Jobs 同时调用。
2.  **多租户安全**：通过在 Service 层统一进行 `tenantId` 过滤，最大限度降低越权风险。
3.  **可测试性**：Service 函数作为纯粹的业务逻辑块，易于编写单元测试。
4.  **关注点分离**：App Router 仅负责 UI 渲染和请求分发，保持代码整洁。

## 🛠️ 开始开发

### 1. 安装依赖
```bash
npm install
```

### 2. 配置环境变量
复制 `.env.example` (如果有) 或创建 `.env`，并配置数据库连接：
```env
DATABASE_URL="postgresql://user:password@localhost:5432/ai_pulse"
```

### 3. 运行开发服务器
```bash
npm run dev
```

打开 [http://localhost:3000](http://localhost:3000) 查看结果。

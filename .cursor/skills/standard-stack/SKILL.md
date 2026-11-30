---
name: standard-stack
description: >-
  Scaffolds and extends apps on the default stack: pnpm workspace, React+Vite+Tailwind+TypeScript
  frontend, Node+Hono+TypeScript backend, Docker Compose deploy. Use when creating a new project,
  new web/API app, adding frontend/backend, writing Dockerfile/compose, or the user mentions
  新建项目、脚手架、Vite、Hono、Tailwind、pnpm、Docker.
---

# 标准全栈技术栈

用户已锁定技术栈。未明确指定其他方案时，不要重新选型。

| 层 | 标准 |
|---|---|
| 包管理 | pnpm workspace |
| 前端 | React + Vite + Tailwind CSS + TypeScript（`"type": "module"`） |
| 后端 | Node.js + Hono + TypeScript（`"type": "module"`） |
| 部署 | Docker：每服务 Dockerfile + 根目录 `compose.yaml` |

不要默认引入 Next.js、Remix、Express、Nest、Fastify、webpack、CRA、npm、yarn。

## 新建仓库布局

```text
/
  package.json          # private, packageManager pnpm, scripts: dev / dev:web / dev:server
  pnpm-workspace.yaml   # apps/*  packages/*
  compose.yaml
  apps/web/             # Vite + React
  apps/server/          # Hono
  packages/shared/      # 前后端共享类型，exports 指向 src
  .dockerignore
```

- 根 `dev`：`concurrently` 同时起 server 与 web。
- server 用 `@hono/node-server` 的 `serve`；本机开发听 `127.0.0.1`，容器内听 `0.0.0.0`。
- 前后端都用 ESM + `tsx`/`vite`，不要上 CommonJS。

## 端口

**默认**：web `5173`，server `8787`。用户指定或改环境变量时覆盖，不要把端口写死成不可改的常量。

每次新建：

1. 用户指定了端口 → 用用户的。
2. 未指定 → 默认 5173 / 8787，写入 `.env` 与 `.env.example`，代码读环境变量并在缺失时回落到该默认。

约定变量（集中在根 `.env`）：

| 变量 | 用途 | 默认 |
|---|---|---|
| `WEB_PORT` | Vite 开发端口 | `5173` |
| `PORT` | Hono 监听端口 | `8787` |
| `WEB_ORIGIN` | 前端 origin（CORS） | `http://127.0.0.1:5173`（随 `WEB_PORT` 变） |

实现要求：

- Vite `server.port` 读 `WEB_PORT`（缺省 5173）；`server.proxy["/api"]` 指向 `http://127.0.0.1:${PORT}`（缺省 8787）。
- Hono `serve` 的 `port` 读 `PORT`（缺省 8787）。
- CORS 允许 `WEB_ORIGIN`（以及 `localhost` / `127.0.0.1` 变体），origin 随 `WEB_PORT` 计算，不要只允许写死端口。
- `compose.yaml` 用 `${PORT:-8787}` / `${WEB_PORT:-5173}` 插值。
- README 或 `.env.example` 写明改端口只需改环境变量。

## 前端约定

- Vite 插件：`@vitejs/plugin-react`、`@tailwindcss/vite`（Tailwind v4，不要再配 PostCSS 旧链路，除非用户要求）。
- 功能组件 + TypeScript；样式用 Tailwind utility，全局 token 放 CSS 变量。
- API 客户端集中在 `apps/web/src/api.ts`（或同等单文件），不要在组件里散落 `fetch` 细节。

## 后端约定

- 单一 `createApp(): Hono`，路由挂 `/api/*`。
- 开发：`tsx watch src/index.ts`。
- 校验用 Zod。
- 环境变量从仓库根 `.env` 读取。

## Docker

每个可部署服务一个 Dockerfile；根 `compose.yaml` 编排。

- 构建：Node 官方镜像 + Corepack 启用 pnpm；**多阶段**：deps → build → 精简 runtime。
- web：构建静态资源后用 `nginx:alpine` 提供，`/api` 反代到 `server`。
- server：runtime 只拷编译结果或用 `tsx`/`node` 跑产物；监听端口来自 `PORT`；listen `0.0.0.0`。
- `.dockerignore`：排除 `node_modules`、`.git`、`data`、`.env`（密钥用 compose `env_file` 或运行时注入）。
- 本地开发仍用 `pnpm dev`，不要强迫每次都走 Docker。

`compose.yaml` 最小形态（缺省端口与开发一致）：

```yaml
services:
  server:
    build: { context: ., dockerfile: apps/server/Dockerfile }
    ports: ["${PORT:-8787}:${PORT:-8787}"]
    env_file: [.env]
    environment:
      PORT: ${PORT:-8787}
  web:
    build: { context: ., dockerfile: apps/web/Dockerfile }
    ports: ["${WEB_PORT:-5173}:80"]
    depends_on: [server]
```

## 已有项目

若仓库已是别的栈：不要擅自重写。只在用户要求迁移，或该仓本来就是空/新项目时采用本栈。

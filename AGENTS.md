# AGENTS.md

## 项目

txt2book：TXT 小说转电子书工具。Vue 3 前端负责解析、预览与生成文件；Node 服务端负责登录认证、封面抓取/转换、静态托管与 calibre-web 代理。

- 设计文档：`docs/superpowers/specs/2026-11-17-txt2book-design.md`
- 计划与进度：`docs/superpowers/plans/`

## 技术栈

- 前端：Vue 3（Composition API）+ Vite + TypeScript
- 后端：Node 22 + Fastify + TypeScript
- 图片：sharp
- EPUB：JSZip（浏览器端生成，文件不上传）
- 测试：Vitest
- 部署：Docker 多阶段构建 + docker compose

## 命令

```bash
npm run dev        # 前端 Vite 开发服务器
npm run dev:server # 后端 tsx 监听模式
npm run typecheck  # vue-tsc + tsc --noEmit
npm test           # Vitest 全量一次执行
npm run build      # 构建前端与后端
npm run hash-password  # 生成 AUTH_PASSWORD_HASH
```

## 目录约定

```
src/            前端源码
  core/         解析、章节操作、渲染、转换器（纯逻辑，不依赖 DOM 以外的东西）
    calibre/    calibre-web OPDS 解析
  components/   展示组件（含 AppDialog / CalibreSettingsDialog / CalibreLibraryDialog / CalibreBookRow）
server/         后端源码
  lib/calibre/  calibre-web 地址策略、HTTP 客户端、登录/上传与加密配置
  routes/       路由，只做参数校验与响应
tests/          测试与 fixtures
docs/           设计与计划文档
```

- 纯逻辑放 `src/core/`，组件只做展示与事件转发。
- 转换器实现放 `src/core/converters/<format>/`，通过 `converterRegistry` 注册，UI 不写死格式。
- 后端路由只做参数校验与响应，业务逻辑放 `server/lib/`。
- calibre-web 代理只允许已连接的单个 origin；凭据不得写入日志或响应；连接与推送限流必须有测试。
- 样式统一走 `src/styles/tokens.css` 的 CSS 变量，不在模板里堆内联样式。
- 所有用户可见文案用中文；代码、路径、API 字段保持英文。

## 构建与发布

### 本地启动

```bash
npm install
# 终端 1：后端 API，监听 3000，自动加载 .env
npm run dev:server
# 终端 2：前端 Vite 开发服务器，/api 代理到 3000
npm run dev
```

生产模式本地启动：

```bash
npm run build   # 生成 dist/ 与 server-dist/
npm start       # 生产模式，自动加载 .env
```

Docker 本地构建与启动（`docker-compose.yml`，宿主机 8080 → 容器 3000）：

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f txt2book
docker compose down
```

### 多架构镜像构建与推送

```bash
docker login -u liaochuanl

docker buildx build --platform linux/amd64,linux/arm64 `
  -t liaochuanl/txt2book:latest `
  -t liaochuanl/txt2book:0.5.0 `
  --provenance=false --push .
```

（上述为 Windows PowerShell 写法；bash 下反引号换成 `\`。多平台只能 `--push` 或 `--output type=oci,dest=...`，`--load` 仅支持单平台。）

推送后确认两个架构都在：

```bash
docker buildx imagetools inspect liaochuanl/txt2book:latest
```

### 版本记录（2026-12-14 核对）

| 项 | 版本 / 值 |
|---|---|
| 镜像仓库 | `liaochuanl/txt2book` |
| 当前发布镜像 tag | `latest` + `0.5.0` |
| `package.json` version | `0.5.0`（与镜像 tag 一致） |
| Node 要求 | `>=22`；本机 `v25.6.1` |
| 镜像基础镜像 | `node:22-alpine`（builder / runner 两阶段） |
| Docker | `29.4.1` |
| Docker Buildx | `v0.33.0-desktop.1` |
| 前端 | Vue `3.5.x` + Vite `5.4.x` |
| 后端 | Fastify `5.2.x` |
| sharp / JSZip / pdfkit | `0.33.x` / `3.10.x` / `0.20.x` |
| 容器端口 | 3000（compose 映射 8080:3000） |

## 约定

- 提交由用户发起，agent 不执行 commit / push。
- 新增依赖前先说明理由。
- 安全相关代码（SSRF、认证、限流）必须有对应测试。

---
name: c456-rails-startup
description: "Rails 全栈脚手架：从零搭建 Rails + Inertia + React + shadcn/ui + Tailwind v4 并验证 hello-world；当用户要新建 Rails 全栈项目时使用。"
version: 1.1.1
---

# Rails + Inertia + React + shadcn 从零搭建

从零到运行 hello-world 的分步指南。每步细节与完整配置见 `references/`。

## 检查清单

```text
- [ ] 0. 安装系统依赖、asdf、Ruby、Node
- [ ] 1. 创建项目目录
- [ ] 2. rails new
- [ ] 3. 安装 Inertia + Vite + React + TypeScript + Tailwind
- [ ] 4. 配置 @ 路径别名（shadcn 之前必须完成）
- [ ] 5. 初始化 shadcn/ui
- [ ] 6. 启动开发服务器并验证
- [ ] 7. Hello world 页面
```

## 步骤总览

### 0. 环境搭建

系统包、asdf、Ruby 4.0.5、Node 20+/22、foreman/overmind 的安装命令与 `.tool-versions` 见 `references/environment-setup.md` §0。

### 1. 创建项目目录

```bash
mkdir -p ~/projects/my-rails-app && cd ~/projects/my-rails-app && git init
```

### 2. 初始化 Rails

```bash
rails new . --database=sqlite3 --css=tailwind --skip-jbuilder --name=MyRailsApp
bundle install
```

**不要**在此手动安装 Inertia——交给下一步官方生成器。参数说明见 `references/inertia-vite-setup.md` §2。

### 3. 集成 Inertia + Vite + React + TypeScript + Tailwind

```bash
bundle add inertia_rails vite_rails
bin/rails generate inertia:install \
  --framework=react --typescript --vite --tailwind --no-interactive
```

生成器产物、`application.html.erb` 布局片段、`InertiaController` 示例见 `references/inertia-vite-setup.md` §3。

### 4. 路径别名（shadcn 之前必须完成）

需要同时配置 `tsconfig.app.json`、`tsconfig.json` 和 `vite.config.ts` 三处 `@` 别名，完整配置见 `references/inertia-vite-setup.md` §4。

### 5. 集成 shadcn/ui

```bash
npx shadcn@latest init       # 风格 New York/base-nova，基础色 neutral，CSS 变量 yes
npx shadcn@latest add button card
```

建议选项与成功标志见 `references/shadcn-verify-hello.md` §5。

### 6. 启动并验证

```bash
bin/setup      # 或 bundle install && npm install && bin/rails db:prepare
bin/dev
```

冒烟测试项（`/inertia-example`、控制台无致命错误、`/up` 200）与 HMR 主机名规则见 `references/shadcn-verify-hello.md` §6。

### 7. Hello world

路由/控制器 + `app/frontend/pages/Home.tsx` 示例见 `references/shadcn-verify-hello.md` §7；目录结构与全部步骤速查见同文件 §8、§10。

## 硬规则

- **顺序约束**：§4 的 `@` 路径别名必须早于 shadcn init，否则 init 失败
- **不要手动装 Inertia**，用 `bin/rails generate inertia:install`
- **主机名一致**：Vite HMR 统一用 `localhost`，不要 `127.0.0.1`
- **`bin/dev` 依赖进程管理器**：foreman / overmind / hivemind 至少装一个
- 排障表见 `references/shadcn-verify-hello.md` §9

## 参考文件

| 内容 | 文件 |
|---|---|
| 环境搭建（系统包 / asdf / Ruby / Node / 进程管理器） | `references/environment-setup.md` |
| Rails 初始化 / Inertia 生成器 / 路径别名完整配置 | `references/inertia-vite-setup.md` |
| shadcn / 启动验证 / Hello world / 目录结构 / 排障 / 速查 | `references/shadcn-verify-hello.md` |

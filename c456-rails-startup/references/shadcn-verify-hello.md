# shadcn/ui、启动验证、Hello world、目录结构与排障

## 5. 集成 shadcn/ui

### 5.1 初始化

```bash
npx shadcn@latest init
```

建议选项：

| 提示 | 选择 |
|------|------|
| 风格 | New York 或 base-nova |
| 基础色 | neutral |
| CSS 变量 | yes |
| Tailwind CSS 文件 | `app/frontend/entrypoints/application.css` |

成功标志：出现 `components.json`、`app/frontend/lib/utils.ts`，以及 `application.css` 中的 `@import "shadcn/tailwind.css"`。

### 5.2 添加组件

```bash
npx shadcn@latest add button card
```

组件存放在 `app/frontend/components/ui/`。

---

## 6. 启动并验证

### 6.1 安装依赖

```bash
bin/setup
# 或手动：
bundle install
npm install
bin/rails db:prepare
```

### 6.2 运行开发服务器

```bash
bin/dev
```

`Procfile.dev`：

```text
vite: bin/vite dev
web: bin/rails s
```

### 6.3 冒烟测试

| # | 检查项 | 预期结果 |
|---|--------|----------|
| S1 | 打开 `http://localhost:3000/inertia-example` | Inertia 演示页面正常渲染 |
| S2 | 浏览器控制台 | 无致命的 Vite / React 错误 |
| S3 | `GET /up` | 200 |

**localhost vs 127.0.0.1**：Vite HMR 需要一致的主机名。优先使用 `localhost`。可在 `config/routes.rb` 中将 `127.0.0.1` 重定向到 `localhost`。

---

## 7. Hello world

**路由和控制器：**

```ruby
# config/routes.rb
root "pages#home"

# app/controllers/pages_controller.rb
class PagesController < InertiaController
  def home
    render inertia: "Home", props: { message: "Hello, World!" }
  end
end
```

**Inertia 页面：**

```tsx
// app/frontend/pages/Home.tsx
import { Button } from "@/components/ui/button"

export default function Home({ message }: { message: string }) {
  return (
    <main className="flex min-h-screen flex-col items-center justify-center gap-4 p-8">
      <h1 className="text-3xl font-bold">{message}</h1>
      <Button>Get started</Button>
    </main>
  )
}
```

重启 `bin/dev`，打开 `http://localhost:3000/`——你应该能看到标题和带样式的按钮。

---

## 8. 推荐的前端目录结构

```text
app/frontend/
├── entrypoints/
│   ├── application.css
│   └── inertia.tsx
├── pages/              # Inertia 页面
├── components/
│   └── ui/             # shadcn 组件
├── layouts/
└── lib/
    └── utils.ts        # cn() 辅助函数
```

---

## 9. 故障排除

| 症状 | 修复方法 |
|------|----------|
| `No Tailwind CSS configuration found` | 确保 `application.css` 中有 `@import 'tailwindcss'`（v4）或 shadcn init 已完成 |
| `@/` 导入失败 | 检查 §4 中两个 tsconfig 和 `vite.config.ts` 的别名配置；重启 Vite |
| 空白页面 | 检查布局中是否有 `vite_javascript_tag "inertia.tsx"` 和 `yield` |
| HMR 失效 | 使用 `localhost`，不要用 `127.0.0.1` |
| `foreman: command not found` | 执行 `gem install foreman` 或安装 overmind |
| shadcn init 失败 | 先完成 §3（Inertia + Vite） |

---

## 10. 快速参考（全部步骤）

```bash
mkdir -p ~/projects/my-app && cd ~/projects/my-app
rails new . --database=sqlite3 --css=tailwind --skip-jbuilder
bundle add inertia_rails vite_rails
bin/rails generate inertia:install --framework=react --typescript --vite --tailwind --no-interactive
# 配置 §4 路径别名 + vite.config.ts
npx shadcn@latest init
npx shadcn@latest add button
bin/setup
bin/dev
```

---

## 参考资料

- [Inertia Rails · 服务端设置](https://inertia-rails.dev/guide/server-side-setup)
- [Inertia Rails · 集成 shadcn/ui](https://inertia-rails.dev/cookbook/integrating-shadcn-ui)
- [Inertia Rails Starter Kits](https://inertia-rails.dev/guide/starter-kits)
- [shadcn/ui](https://ui.shadcn.com)
- [Vite Ruby](https://vite-ruby.netlify.app/guide/rails)

# Rails 初始化 + Inertia/Vite/React/TS/Tailwind + 路径别名

## 2. 初始化 Rails

在空目录（或只有 README / `.git` 的目录）中运行：

```bash
cd ~/projects/my-rails-app

rails new . \
  --database=sqlite3 \
  --css=tailwind \
  --skip-jbuilder \
  --name=MyRailsApp

bundle install
```

| 参数 | 用途 |
|------|------|
| `--database=sqlite3` | 简单的本地开发默认值 |
| `--css=tailwind` | Rails Tailwind 入口（Inertia 后续接管前端 CSS） |
| `.` | 在当前目录初始化 |

**不要**在此手动安装 Inertia——使用下一步的官方生成器。

---

## 3. 集成 Inertia + Vite + React + TypeScript + Tailwind

```bash
bundle add inertia_rails
bundle add vite_rails

bin/rails generate inertia:install \
  --framework=react \
  --typescript \
  --vite \
  --tailwind \
  --no-interactive
```

生成器将会：

- 安装 `vite_rails`、`@inertiajs/react`、`@inertiajs/vite`、`react`、`@vitejs/plugin-react` 等。
- 创建 `app/frontend/entrypoints/inertia.tsx`
- 配置 `Procfile.dev`（`web` + `vite`）
- 添加 `config/initializers/inertia_rails.rb`
- 提供 `inertia_example` 演示页面

确认 `app/views/layouts/application.html.erb` 包含：

```erb
<%= vite_react_refresh_tag %>
<%= vite_client_tag %>
<%= vite_javascript_tag "inertia.tsx" %>
<%= inertia_ssr_head %>
```

Inertia 页面的控制器继承 `InertiaController`：

```ruby
class PagesController < InertiaController
  def home
    render inertia: "Home", props: { message: "Hello, World!" }
  end
end
```

---

## 4. 路径别名（shadcn 之前必须完成）

shadcn 需要**两个** tsconfig 条目。参见 [Inertia Rails Cookbook](https://inertia-rails.dev/cookbook/integrating-shadcn-ui)。

**`tsconfig.app.json`**（Vite 构建）：

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./app/frontend/*"]
    }
  },
  "include": ["app/frontend/**/*.ts", "app/frontend/**/*.tsx", "vite.config.ts"]
}
```

**`tsconfig.json`**（shadcn CLI）：

```json
{
  "compilerOptions": {
    "baseUrl": "./app/frontend",
    "paths": {
      "@/*": ["./*"]
    }
  },
  "references": [{ "path": "./tsconfig.app.json" }]
}
```

**`vite.config.ts`**（运行时解析）：

```typescript
import path from "path"
import react from "@vitejs/plugin-react"
import inertia from "@inertiajs/vite"
import tailwindcss from "@tailwindcss/vite"
import { defineConfig } from "vite"
import RubyPlugin from "vite-plugin-ruby"

export default defineConfig({
  plugins: [tailwindcss(), RubyPlugin(), inertia(), react()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./app/frontend"),
    },
  },
})
```

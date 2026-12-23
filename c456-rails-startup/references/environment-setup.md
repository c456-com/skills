# 环境搭建与项目目录

## 0. 环境搭建

### 0.1 系统包（Ubuntu/Debian）

```bash
sudo apt update
sudo apt install -y git curl build-essential libssl-dev libreadline-dev \
  zlib1g-dev libyaml-dev libffi-dev libgdbm-dev libncurses5-dev
```

### 0.2 安装 asdf

```bash
git clone https://github.com/asdf-vm/asdf.git ~/.asdf --branch v0.14.1
# bash: echo '. "$HOME/.asdf/asdf.sh"' >> ~/.bashrc
# zsh:
echo '. "$HOME/.asdf/asdf.sh"' >> ~/.zshrc
echo '. "$HOME/.asdf/completions/asdf.bash"' >> ~/.zshrc
source ~/.zshrc
```

### 0.3 通过 asdf 安装 Ruby

```bash
asdf plugin add ruby https://github.com/asdf-vm/asdf-ruby.git
asdf install ruby 4.0.5
asdf global ruby 4.0.5

ruby -v
gem install rails bundler
rails -v
```

项目 `.tool-versions`：

```text
ruby 4.0.5
```

### 0.4 Node.js（Vite 和 shadcn 需要）

使用 Node 20 或更新版本：

```bash
# 方式 A：asdf
asdf plugin add nodejs https://github.com/asdf-vm/asdf-nodejs.git
asdf install nodejs 22.14.0
asdf local nodejs 22.14.0

# 方式 B：系统 Node 或 nvm
node -v && npm -v
```

### 0.5 bin/dev 所需的进程管理器

`bin/dev` 需要 **foreman**、**overmind** 或 **hivemind**：

```bash
gem install foreman
# macOS: brew install overmind
```

---

## 1. 创建项目目录

```bash
mkdir -p ~/projects/my-rails-app
cd ~/projects/my-rails-app
git init
```

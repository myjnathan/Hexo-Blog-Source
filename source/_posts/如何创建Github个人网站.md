---
title: Hexo + GitHub 博客搭建全踩坑指南：从报错到成功访问的完整复盘

date: 2025-12-25 12:00:00

tags: [Hexo, GitHub, 博客搭建, 踩坑指南]

categories: 技术教程

comments: true
---

# Hexo + GitHub 博客搭建：从踩坑到成功的完整指南

---

参考了 [如何创建GitHub个人网站](https://canjisam.github.io/2025/03/09/%E5%A6%82%E4%BD%95%E5%88%9B%E5%BB%BAGitHub%E4%B8%AA%E4%BA%BA%E7%BD%91%E7%AB%99/) 这篇文章后，我选择了 Hexo + GitHub Pages 的组合搭建博客。

本文将详细介绍如何从零开始搭建一个基于GitHub Pages的个人网站，包括环境配置、仓库创建、Hexo框架安装以及主题配置等全过程。

## 准备工作

在开始之前，请确保你的电脑已经安装以下工具：

- [Node.js](https://nodejs.org/) (建议选择LTS版本)
- [Git](https://git-scm.com/)

## 1. 配置SSH密钥

1. 生成SSH密钥：

```
ssh-keygen -t rsa -C "你的邮箱地址"
```

1. 查看公钥内容：

```
cat ~/.ssh/id_rsa.pub  # Windows系统使用: type C:\Users\用户名\.ssh\id_rsa.pub
```

1. 复制公钥内容，前往GitHub设置页面：
   - 访问 [GitHub SSH设置](https://github.com/settings/keys)
   - 点击 “New SSH key”
   - 填写标题（如：My PC）
   - 粘贴公钥内容
   - 点击 “Add SSH key”
2. 测试SSH连接：

```
ssh -T git@github.com
```

## 2. 创建GitHub Pages仓库

1. 登录GitHub，点击右上角 “+” 号，选择 “New repository”
2. 仓库名称必须为：`你的用户名.github.io`
3. 选择 “Public”
4. 点击 “Create repository”

## 3. 安装Hexo框架

1. 全局安装Hexo-CLI：

```
npm install -g hexo-cli
```

1. 创建博客项目：

```
hexo init blog
cd blog
npm install
```

1. 安装必要插件：

```
npm install hexo-deployer-git --save
npm install hexo-renderer-pug hexo-renderer-stylus --save
```

## 4. 配置Hexo

1. 编辑根目录下的 `_config.yml`，修改以下配置：

```
# Site
title: 你的网站标题
subtitle: 副标题
description: 网站描述
keywords: 关键词
author: 作者名
language: zh-CN
timezone: Asia/Shanghai

# URL
url: https://你的用户名.github.io

# Deployment
deploy:
  type: git
  repo: git@github.com:你的用户名/你的用户名.github.io.git
  branch: main
```

## 5. 安装Butterfly主题

1. 下载主题：

```
git clone https://github.com/jerryc127/hexo-theme-butterfly.git themes/butterfly
```

1. 修改Hexo配置文件 `_config.yml`：

```
theme: butterfly
```

1. 创建主题配置文件：

```
# 在博客根目录创建文件：_config.butterfly.yml
# 从主题目录复制配置
cp themes/butterfly/_config.yml _config.butterfly.yml
```

## 6. 创建GitHub Actions自动部署

1. 在博客根目录创建 `.github/workflows/deploy.yml`：

```
name: Deploy

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: '16'
      - run: npm install
      - run: npm run build
      - name: Deploy
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./public
```

## 7. 本地预览与部署

1. 本地预览：

```
hexo clean   # 清除缓存
hexo server  # 启动本地服务器
```

访问 `http://localhost:4000` 预览效果

1. 部署到GitHub：

```
hexo clean   # 清除缓存
hexo deploy  # 部署到GitHub
```

## 8. 自定义域名（可选）

1. 在你的域名服务商处添加DNS记录：
   - 类型：CNAME
   - 主机记录：www 或 @
   - 记录值：你的用户名.github.io
2. 在博客的source目录下创建CNAME文件：

```
echo "你的域名" > source/CNAME
```

## 9.常见问题解决

1. 部署失败：
   - 检查SSH配置是否正确
   - 确认仓库名称格式是否正确
   - 验证GitHub Actions配置文件语法
2. 主题显示异常：
   - 检查主题依赖是否安装完整
   - 确认配置文件格式是否正确
   - 清除缓存后重新生成

## 10.搭建过程中遇到的 5 个核心坑及解决方案

### 坑 1：执行 `hexo d` 报错 “Deployer not found: git”

执行 `hexo clean && hexo d` 准备部署时，终端直接抛出 “Deployer not found: git” 错误，部署直接终止。

#### 原因分析

Hexo 本身不自带 Git 部署功能，必须依赖专门的部署插件。我虽然在 `_config.yml` 中配置了 deploy 相关参数，但忘记安装 `hexo-deployer-git` 插件，导致 Hexo 找不到 Git 部署器。

#### 解决方案

在博客根目录（我的路径是 `E:\Chaos\ChaosBlog`）下执行以下命令安装插件：

```Bash
npm install hexo-deployer-git --save
```

如果安装速度慢或失败，可以添加淘宝镜像加速：

```Bash
npm install hexo-deployer-git --save --registry=https://registry.npm.taobao.org
```

安装完成后，再次检查 `_config.yml` 中的 deploy 配置（关键是 `type: git` 不能错，且冒号后必须有空格）：

```YAML
deploy:
  type: git
  repository: https://github.com/Bigmartin121/mayujie.github.io.git
  branch: main
```

### 坑 2：部署时报错 “[git@github.com](mailto:git@github.com): Permission denied (publickey)”

解决了部署器问题后，再次执行 `hexo d`，又遇到了权限拒绝错误。终端显示 “Permission denied (publickey)”，无法读取远程仓库。

#### 原因分析

我最初配置的 repository 地址是 SSH 格式（`git@github.com:...`），但我的 Windows 电脑没有配置 SSH 密钥，也没有将密钥添加到 GitHub 账户中，导致 GitHub 拒绝了我的访问请求。

#### 解决方案（两种方案可选）

**方案 1：改用 HTTPS 地址（新手推荐，简单快捷）**

将 `_config.yml` 中 deploy 的 repository 地址改为 HTTPS 格式（可在 GitHub 仓库页面复制）：

```YAML
repository: https://github.com/myjathan/myjathan.github.io.git
```

重新执行部署命令后，会提示输入 GitHub 用户名和 **个人访问令牌（PAT）**（GitHub 2021 年后不再支持密码登录，PAT 生成路径：GitHub 头像 → Settings → Developer settings → Personal access tokens，勾选 `repo` 权限后生成）。

**方案 2：配置 SSH 密钥（一劳永逸）**

1. 检查本地是否有 SSH 密钥：`ls -al ~/.ssh`，若没有 `id_rsa`（私钥）和 `id_rsa.pub`（公钥），则执行下一步；

2. 生成 SSH 密钥（替换为你的 GitHub 绑定邮箱）：

   ```Bash
   ssh-keygen -t rsa -b 4096 -C "你的邮箱@xxx.com"
   ```

   按 3 次回车默认配置；

3. 复制公钥内容：`cat ~/.ssh/id_rsa.pub`，复制输出的全部内容；

4. 添加到 GitHub：GitHub 头像 → Settings → SSH and GPG keys → New SSH key，粘贴公钥并保存；

5. 验证连接：`ssh -T git@github.com`，出现 “Hi 用户名! You've successfully authenticated...” 说明配置成功。

### 坑 3：部署成功后访问 GitHub Pages 显示 404

终于解决了权限问题，部署日志显示成功，但访问 `myjathan.github.io` 时却出现 404 错误。

#### 原因分析

1. 仓库名称不符合规范：个人主页仓库名必须是 `用户名.github.io` 格式，我初期设为 `mayujie.github.io`（与用户名 `myjathan` 不匹配）；

2. 未配置 Pages 部署分支：虽然静态文件推到了 main 分支，但未在 GitHub 仓库设置中指定部署分支。

#### 解决方案

1. 修改仓库名：进入 GitHub 仓库 → Settings → Repository name，改为 `myjathan.github.io`（对应你的用户名），保存；

2. 配置 Pages 部署分支：仓库 Settings → Pages（左侧 Code and automation 分类下），选择 Source 为 “Deploy from a branch”，Branch 选择 main，目录选根目录 `/`，点击 Save；

3. 耐心等待：GitHub Pages 部署需要 1-5 分钟，等顶部出现绿色提示 “Your site is published at ...” 就说明生效了。

### 坑 4：本地预览显示 Pug 代码，而非正常页面

切换到 Butterfly 主题后，执行 `hexo s` 本地预览时，页面直接显示 `extends includes/layout.pug` 等 Pug 代码。

#### 原因分析

Butterfly 主题依赖 Pug 模板解析器和 Stylus 样式编译器，但 Hexo 默认没有安装这些依赖，无法将 Pug 模板渲染成 HTML 页面。

#### 解决方案

在博客根目录执行命令，安装主题必需的依赖：

```Bash
# 安装 Pug 解析器
npm install hexo-renderer-pug --save
# 安装 Stylus 编译器
npm install hexo-renderer-stylus --save
# 安装主题依赖的过滤器
npm install hexo-filter-inline-assets --save
```

安装完成后，清理缓存并重新预览：

```Bash
hexo clean && hexo s
```

建议将主题配置文件复制到根目录（后续修改更方便）：

```Bash
cp themes/butterfly/_config.yml _config.butterfly.yml
```

### 坑 5：GitHub Actions 配置与手动部署冲突

添加 GitHub Actions 配置后，部署出现混乱。

#### 原因分析

Actions 配置是“源码推 main → 云端构建 → 推 gh-pages 部署”，而我之前是“手动推静态文件到 main 部署”，两种方式逻辑冲突。

#### 解决方案（二选一）

**方案 1：继续手动部署（适合新手）**

删除根目录下的 `.github/workflows/deploy.yml` 文件，保持手动流程：`hexo clean && hexo d`。

**方案 2：切换到 Actions 自动部署（更规范）**

1. 将博客源码（而非静态文件）推到 main 分支；

2. 在 GitHub 仓库 Settings → Pages 中，将部署分支改为 gh-pages；

3. 保留 Actions 配置文件，后续推送源码到 main 分支时，Actions 会自动构建并部署。

## 三、总结：新手搭建博客的核心注意事项

经过这次踩坑之旅，我总结出几个新手必看的注意事项：

1. **插件和依赖是基础**：Hexo 的很多功能（如 Git 部署、主题渲染）都依赖额外插件，安装主题后一定要检查并安装对应的依赖；

2. **配置文件要细心**：YAML 格式对缩进和空格敏感，`_config.yml` 中的冒号后必须有空格，缩进用 2 个空格（不要用 Tab）；

3. **GitHub Pages 规范要记牢**：个人主页仓库名必须是 `用户名.github.io`，部署分支要在 Settings 中明确指定，部署后需等待几分钟生效；

4. **部署方式选一种即可**：手动部署和 Actions 自动部署不要混用，避免分支冲突；

5. **遇到问题先看日志**：终端报错和 GitHub Actions 日志是排查问题的关键，很多错误信息能直接指向原因。

虽然过程踩了很多坑，但当最终在浏览器中看到自己的博客正常访问时，那种成就感还是很强的。这篇文章作为我的第一篇博客，既是对自己搭建过程的复盘，也希望能给新手朋友提供一些帮助。后续我还会分享更多 Hexo 美化、插件使用的教程，欢迎大家关注～

---

作者：Nathan Ma（马宇杰）

博客地址：[https://myjathan.github.io](https://myjathan.github.io)

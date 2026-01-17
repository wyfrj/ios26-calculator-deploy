# GitHub Pages 部署指南

本指南将帮助你将iOS 26液态玻璃计算器部署到GitHub Pages。

## 📋 前提条件

1. **GitHub账号**：[注册GitHub账号](https://github.com/join)
2. **Git安装**（可选，用于命令行操作）：[下载Git](https://git-scm.com/downloads)

## 🚀 部署步骤

### 方法一：通过GitHub网页界面（推荐，无需Git）

#### 步骤1：创建新仓库
1. 登录 [GitHub](https://github.com)
2. 点击右上角 "+" 图标，选择 "New repository"
3. 填写仓库信息：
   - **Repository name**: `ios26-calculator`（或其他你喜欢的名字）
   - **Description**: `iOS 26液态玻璃特效计算器`
   - 选择 **Public**（公开）
   - 勾选 **Add a README file**（可选）
   - 点击 **Create repository**

#### 步骤2：上传文件
1. 进入刚创建的仓库页面
2. 点击 **Add file** → **Upload files**
3. 将本文件夹中的所有文件拖拽到上传区域：
   - `index.html`
   - `README.md`
   - `DEPLOY_GUIDE.md`
4. 点击 **Commit changes**

#### 步骤3：配置GitHub Pages
1. 进入仓库的 **Settings** 页面
2. 在左侧菜单中找到 **Pages**
3. 在 **Source** 部分：
   - 选择 **Deploy from a branch**
   - 分支选择 **main**（或 **master**）
   - 文件夹选择 **/(root)**
4. 点击 **Save**
5. 等待几分钟，GitHub会生成你的网站地址

#### 步骤4：访问网站
1. 回到 **Settings** → **Pages**
2. 你会看到类似这样的地址：`https://[你的用户名].github.io/ios26-calculator/`
3. 点击链接访问你的计算器网站

### 方法二：通过Git命令行（需要安装Git）

#### 步骤1：初始化本地仓库
```bash
# 进入项目文件夹
cd C:\Users\wyf\ios26-calculator-deploy

# 初始化Git仓库
git init

# 添加所有文件
git add .

# 提交更改
git commit -m "Initial commit: iOS 26液态玻璃计算器"
```

#### 步骤2：连接到GitHub仓库
```bash
# 添加远程仓库（替换[你的用户名]为你的GitHub用户名）
git remote add origin https://github.com/[你的用户名]/ios26-calculator.git

# 推送代码到GitHub
git branch -M main
git push -u origin main
```

#### 步骤3：配置GitHub Pages
按照方法一的步骤3配置GitHub Pages。

## ⚙️ 自定义配置

### 修改网站地址
默认地址为：`https://[用户名].github.io/ios26-calculator/`

如果你想使用自定义域名：
1. 在 **Settings** → **Pages** → **Custom domain**
2. 输入你的域名
3. 按照提示配置DNS记录

### 启用HTTPS
GitHub Pages默认启用HTTPS，无需额外配置。

## 🔧 故障排除

### 问题1：页面显示404错误
- **原因**：GitHub Pages尚未完成部署
- **解决**：等待5-10分钟，然后刷新页面

### 问题2：样式或功能不正常
- **原因**：浏览器缓存
- **解决**：
  1. 按 `Ctrl+F5` 强制刷新
  2. 清除浏览器缓存
  3. 尝试其他浏览器

### 问题3：粒子效果不显示
- **原因**：Canvas API被浏览器阻止
- **解决**：
  1. 确保浏览器支持Canvas
  2. 检查浏览器控制台是否有错误
  3. 尝试禁用广告拦截器

### 问题4：GitHub Pages未激活
- **原因**：仓库设置为私有
- **解决**：将仓库设置为 **Public**（公开）

## 📱 移动端适配

网站已完全响应式设计，支持：
- 手机（375px+）
- 平板（768px+）
- 桌面（1024px+）

## 🔄 更新网站

### 通过网页界面更新
1. 进入GitHub仓库
2. 点击文件，然后点击编辑图标
3. 修改后点击 **Commit changes**

### 通过Git命令行更新
```bash
# 修改文件后
git add .
git commit -m "更新描述"
git push
```

## 📊 网站统计

GitHub Pages提供基本访问统计：
1. 进入仓库 **Settings** → **Pages**
2. 查看 **GitHub Pages site** 部分

## 🛡️ 安全性

- GitHub Pages自动提供HTTPS
- 无服务器端代码，完全静态网站
- 所有依赖通过CDN加载

## 🌍 全球访问

GitHub Pages通过CDN全球分发，访问速度快。

## 📞 支持

如果遇到问题：
1. 查看本指南
2. 检查 [GitHub Pages文档](https://docs.github.com/en/pages)
3. 在GitHub仓库创建Issue

---

**部署完成时间**：约5-10分钟  
**网站有效期**：只要GitHub仓库存在，网站就一直可用  
**流量限制**：GitHub Pages有每月100GB流量限制，个人项目足够使用

🎉 **恭喜！你的iOS 26液态玻璃计算器现已上线！**
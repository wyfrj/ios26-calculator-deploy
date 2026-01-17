# GitHub 部署完整指南

## 📦 部署文件包已准备就绪

我已经为你准备好了完整的部署文件包，位于：
`C:\Users\wyf\ios26-calculator-deploy`

### 包含的文件：
1. **index.html** - 主页面文件（计算器）
2. **README.md** - 项目说明文档
3. **DEPLOY_GUIDE.md** - 详细部署指南
4. **LICENSE** - MIT许可证文件
5. **GITHUB_DEPLOYMENT.md** - 本指南

## 🎯 快速部署步骤（5分钟完成）

### 第一步：创建GitHub账号（如果还没有）
1. 访问 [https://github.com/join](https://github.com/join)
2. 填写注册信息
3. 验证邮箱

### 第二步：创建新仓库
1. 登录GitHub
2. 点击右上角 "+" → "New repository"
3. 填写信息：
   - **Repository name**: `ios26-calculator`
   - **Description**: `iOS 26液态玻璃特效计算器`
   - 选择 **Public**
   - 点击 **Create repository**

### 第三步：上传文件
1. 进入新建的仓库页面
2. 点击 **Add file** → **Upload files**
3. 打开文件夹 `C:\Users\wyf\ios26-calculator-deploy`
4. 选中所有4个文件，拖拽到GitHub上传区域
5. 点击 **Commit changes**

### 第四步：启用GitHub Pages
1. 进入仓库 **Settings** → **Pages**
2. 在 **Source** 部分：
   - 选择 **Deploy from a branch**
   - 分支：**main**
   - 文件夹：**/(root)**
3. 点击 **Save**

### 第五步：等待部署完成
1. 等待1-5分钟
2. 刷新 **Settings** → **Pages** 页面
3. 你会看到绿色提示和网站地址

## 🌐 你的网站地址

部署完成后，你的网站地址将是：
`https://[你的GitHub用户名].github.io/ios26-calculator/`

例如：如果用户名是 `johnsmith`，地址就是：
`https://johnsmith.github.io/ios26-calculator/`

## 📱 测试网站

1. 打开浏览器
2. 访问你的网站地址
3. 测试功能：
   - 计算器运算
   - 粒子连线效果
   - 主题切换
   - 响应式设计

## 🔧 常见问题解决

### Q: 页面显示404错误？
A: 等待5分钟再刷新，GitHub Pages需要时间部署。

### Q: 样式不显示？
A: 按 `Ctrl+F5` 强制刷新浏览器缓存。

### Q: 粒子效果不工作？
A: 确保浏览器支持Canvas API，尝试Chrome或Edge浏览器。

### Q: 如何更新网站？
A: 在GitHub仓库编辑文件并提交，自动重新部署。

## 💡 高级功能

### 自定义域名
如果你想使用自己的域名：
1. 在 **Settings** → **Pages** → **Custom domain**
2. 输入你的域名（如 `calculator.yourdomain.com`）
3. 在域名注册商处配置CNAME记录

### 启用分析
GitHub Pages提供基本访问统计，在 **Settings** → **Pages** 页面查看。

## 📞 技术支持

如果遇到问题：
1. 查看 `DEPLOY_GUIDE.md` 文件
2. 访问 [GitHub Pages文档](https://docs.github.com/en/pages)
3. 在GitHub仓库创建Issue

## 🎉 完成！

你的iOS 26液态玻璃计算器现在是一个正式的网站，可以：
- 分享给朋友使用
- 添加到浏览器书签
- 嵌入到其他网站
- 作为个人项目展示

**网站特点**：
- ✅ 完全免费（GitHub Pages免费托管）
- ✅ 全球CDN加速
- ✅ 自动HTTPS加密
- ✅ 无流量限制（个人使用足够）
- ✅ 永久在线（只要GitHub存在）

---

**部署文件夹位置**：`C:\Users\wyf\ios26-calculator-deploy`
**预计部署时间**：5-10分钟
**网站维护**：无需维护，自动运行

现在就去GitHub创建仓库并上传文件吧！ 🚀
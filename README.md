# Kenzie Luo - 个人主页

现代化的个人作品集网站，使用纯 HTML/CSS/JavaScript 构建。

## 功能特点

- 🎨 暗色主题，现代化设计
- 📱 完全响应式，适配手机/平板/桌面
- ✨ 滚动动画和交互效果
- 🚀 纯静态，无需构建工具
- 🌐 适合 GitHub Pages 部署

## 项目结构

```
portfolio/
├── index.html    # 主页 HTML
├── style.css     # 样式表
├── script.js     # 交互脚本
└── README.md     # 说明文档
```

## 本地预览

直接用浏览器打开 `index.html` 即可预览，或使用本地服务器：

```bash
# 使用 Python
python3 -m http.server 8000

# 或使用 Node.js (需安装 serve)
npx serve .
```

然后访问 http://localhost:8000

## 部署到 GitHub Pages

### 方式一：使用 `username.github.io` 仓库（推荐）

1. 在 GitHub 上创建一个名为 `kenzieluo.github.io` 的仓库
2. 推送代码：

```bash
cd portfolio
git init
git add .
git commit -m "初始化个人主页"
git branch -M main
git remote add origin https://github.com/kenzieluo/kenzieluo.github.io.git
git push -u origin main
```

3. 访问 `https://kenzieluo.github.io` 即可看到你的网站！

### 方式二：使用普通仓库

1. 在 GitHub 上创建一个仓库（如 `portfolio`）
2. 推送代码后，进入仓库 Settings → Pages
3. Source 选择 `main` 分支，目录选 `/ (root)`
4. 保存后访问 `https://kenzieluo.github.io/portfolio`

## 自定义指南

### 修改个人信息

编辑 `index.html` 中的以下内容：

- **姓名和职称**：修改 Hero 部分的文字
- **关于我**：修改 About 部分的描述
- **技能**：修改 Skills 部分的卡片
- **项目**：修改 Projects 部分，替换为你的真实项目
- **联系方式**：修改邮箱地址和社交链接

### 添加头像

将 `about-image-placeholder` 替换为真实图片：

```html
<!-- 替换前 -->
<div class="about-image-placeholder">...</div>

<!-- 替换后 -->
<img src="your-photo.jpg" alt="Kenzie Luo" style="width:300px; border-radius:20px;" />
```

### 修改颜色主题

编辑 `style.css` 顶部的 CSS 变量：

```css
:root {
  --color-primary: #6366f1;     /* 主色调 */
  --color-accent: #22d3ee;      /* 强调色 */
  --color-bg: #0a0a0b;          /* 背景色 */
}
```

### 添加表单服务

如需实际接收表单消息，可使用 [Formspree](https://formspree.io/)：

```html
<form action="https://formspree.io/f/your-form-id" method="POST">
```

## License

MIT

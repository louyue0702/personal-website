# 月亮的个人网站

一个现代化的个人网站，展示AI产品经理的专业背景和项目成果。

## 功能特性

- 响应式设计，支持移动端和桌面端
- 深色/浅色主题切换
- 平滑滚动和动画效果
- SEO优化
- 无需构建工具，可直接部署

## 文件结构

```
personal-website/
├── index.html      # 主页面
├── styles.css      # 样式文件
├── script.js       # 交互脚本
└── README.md       # 说明文档
```

## 本地预览

直接在浏览器中打开 `index.html` 文件即可预览。

或使用本地服务器：

```bash
# 使用 Python
python -m http.server 8000

# 使用 Node.js (需先安装 http-server)
npx http-server

# 使用 PHP
php -S localhost:8000
```

然后访问 http://localhost:8000

## 部署方式

### 方式一：GitHub Pages（推荐）

1. 创建 GitHub 仓库
2. 上传所有文件到仓库
3. 进入仓库 Settings → Pages
4. Source 选择 `main` 分支，文件夹选择 `/ (root)`
5. 点击 Save，等待部署完成
6. 访问 `https://你的用户名.github.io/仓库名/`

### 方式二：Vercel

1. 访问 [vercel.com](https://vercel.com)
2. 使用 GitHub 账号登录
3. 点击 "New Project"
4. 导入你的 GitHub 仓库
5. 点击 Deploy
6. 部署完成后获得免费域名

### 方式三：Netlify

1. 访问 [netlify.com](https://www.netlify.com)
2. 使用 GitHub 账号登录
3. 点击 "Add new site" → "Import an existing project"
4. 选择你的 GitHub 仓库
5. 点击 Deploy
6. 部署完成后获得免费域名

### 方式四：Cloudflare Pages

1. 访问 [pages.cloudflare.com](https://pages.cloudflare.com)
2. 连接 GitHub 账号
3. 选择仓库并点击 "Begin setup"
4. 构建设置留空（无需构建命令）
5. 点击 "Save and Deploy"

### 方式五：传统服务器

将所有文件上传到服务器的 Web 目录（如 `/var/www/html/` 或 `public_html/`）。

## 自定义修改

### 修改个人信息

编辑 `index.html` 文件中的以下内容：

- 导航栏名称：`.nav-logo`
- Hero 区域标题和副标题：`.hero-title` 和 `.hero-subtitle`
- 关于我内容：`.about` 区域
- 项目展示：`.projects` 区域
- 联系方式：`.contact` 区域

### 修改主题颜色

编辑 `styles.css` 文件中的 CSS 变量：

```css
:root {
    --color-primary: #6366f1;      /* 主色调 */
    --color-primary-hover: #4f46e5; /* 主色调悬停 */
    /* ... 其他颜色变量 */
}
```

### 添加新项目

在 `index.html` 的 `.projects-grid` 中添加新的 `.project-card`：

```html
<article class="project-card">
    <div class="project-header">
        <div class="project-icon">🎯</div>
        <div class="project-tags">
            <span class="tag">标签1</span>
            <span class="tag">标签2</span>
        </div>
    </div>
    <h3 class="project-title">项目名称</h3>
    <p class="project-description">项目描述...</p>
    <div class="project-features">
        <span>✓ 特性1</span>
        <span>✓ 特性2</span>
    </div>
    <div class="project-links">
        <a href="项目链接" target="_blank" class="project-link">查看项目 →</a>
    </div>
</article>
```

## SEO 优化

网站已包含基础的 SEO 优化：

- Meta 描述和关键词
- 语义化 HTML 标签
- 响应式视口设置
- 页面标题

如需进一步优化，可在 `index.html` 的 `<head>` 中添加：

```html
<!-- Open Graph -->
<meta property="og:title" content="月亮 | AI产品经理">
<meta property="og:description" content="专注于大模型应用、AI Agent、产品创新">
<meta property="og:type" content="website">
<meta property="og:url" content="你的网站URL">

<!-- Twitter Card -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="月亮 | AI产品经理">
<meta name="twitter:description" content="专注于大模型应用、AI Agent、产品创新">
```

## 浏览器支持

- Chrome (推荐)
- Firefox
- Safari
- Edge
- 移动端浏览器

## 许可证

MIT License

---

如有问题或建议，欢迎联系交流。

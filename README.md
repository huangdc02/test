# Hello World Web Page

一个零依赖、可直接部署到 GitHub Pages 的最小静态网页项目。当前页面只显示
`Hello, World!`，目录结构保留了后续添加样式、交互和自动部署所需的基础位置。

## 目录结构

```text
.
├── .github/workflows/deploy-pages.yml  # GitHub Pages 自动部署
├── assets/
│   ├── css/main.css                    # 全局样式入口
│   └── js/main.js                      # JavaScript 入口
├── .gitignore
├── .nojekyll                           # 关闭 GitHub Pages 的 Jekyll 处理
├── index.html                          # 页面入口
└── README.md
```

## 本地运行

项目没有依赖和构建步骤。可直接打开 `index.html`，也可以在项目根目录启动静态服务器：

```bash
python3 -m http.server 8000
```

然后访问 <http://localhost:8000>。

## 部署到 GitHub Pages

1. 将仓库推送到 GitHub 的 `main` 或 `master` 分支。
2. 在仓库的 **Settings → Pages → Build and deployment** 中，将 Source 设为
   **GitHub Actions**。
3. 工作流运行完成后，从 Pages 设置页或 Actions 日志中的部署地址访问网站。

## 后续扩展

- 在 `assets/css/main.css` 中添加或拆分页面样式。
- 在 `assets/js/main.js` 中导入新的功能模块。
- 增加新的 HTML 页面，并继续使用相对路径引用公共资源。
- 如果引入构建工具，将部署工作流的上传路径改为对应的构建输出目录。

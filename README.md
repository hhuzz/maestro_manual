# Maestro Flow 终端工作流手册

[Maestro Flow](https://github.com/catlog22/maestro-flow) 的中文交互式命令手册 —— 单文件 `index.html`，无需构建。

**内容**：8 个分区 Tab（概览 / 上手 / 常用 / 命令 / 工作流 / 案例 / 经验 / 进阶 / 配置·FAQ）、130+ 命令全量目录（搜索 + 类型/分类筛选 + 一键复制）、端到端案例、最佳实践、术语表。对应 maestro **v0.5.37**。

**特性**：4 套可切换配色（灰玫瑰 / 清新青 / 古铜金 / 极光蓝）× 亮暗双主题，记忆偏好。

## 本地预览

直接用浏览器打开 `index.html` 即可。

## 部署到 Cloudflare Pages（自动发布）

本项目是纯静态单文件，**推荐用 Cloudflare Pages 连接 Git 自动部署**：

1. Cloudflare 控制台 → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
2. 选择本仓库 `hhuzz/maestro_manual`
3. 构建设置：
   - **Framework preset**：`None`
   - **Build command**：留空
   - **Build output directory**：`/`（根目录）
4. 保存并部署。之后**每次 `git push` 都会自动重新发布**。

> 入口文件已命名为 `index.html`，Pages 会直接作为首页。

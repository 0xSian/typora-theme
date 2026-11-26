# Typora Themes

个人整理的 Typora 主题集合。

## 收录主题

### 1. Antigravity Light (`antigravity-light/`)

复刻 Google Antigravity 浅色模式 Markdown 渲染效果的 Typora 主题：

- **Mermaid 图表**：冷灰白节点（`#f9fafc`）、`1px` 细边框（`#d8dce2`）、微圆角、直角正交折线与白底细框分支标签，同时保留单节点自定义 `style` 样式。
- **排版与列表**：无衬线字体栈（macOS 优先 PingFang SC / SF Pro / Inter），字重 `600` 无下划线标题，清晰克制的列表层级。
- **代码与表格**：浅灰行内代码、圆角代码块与现代浅色语法高亮、圆角轻边框表格。
- **提示块**：完整适配 Typora 原生 GitHub Style Alerts（`[!NOTE]`、`[!TIP]`、`[!IMPORTANT]`、`[!WARNING]`、`[!CAUTION]`）。

包含文件：
- `antigravity-light/antigravity-light.css` — 主题样式文件
- `antigravity-light/preview.md` — 效果预览文档

### 2. Claude-Like Theme (`claude-like/`)

收录自 [Muyiiiii/Typora_Claude-Like_Theme](https://github.com/Muyiiiii/Typora_Claude-Like_Theme)（MIT License），提供 Claude 风格的浅色、灰色与深色三套主题：

- `claude-like/claude-like.css`（浅色）
- `claude-like/claude-like-grey.css`（灰色）
- `claude-like/claude-like-dark.css`（深色）

## 安装方式

1. 打开 Typora → **设置（Preferences）→ 外观（Appearance）→ 打开主题文件夹**。
2. 将需要的 `.css` 文件复制到主题文件夹中：
   - macOS 快速安装所有主题：
     ```bash
     cp antigravity-light/*.css claude-like/*.css "$HOME/Library/Application Support/abnerworks.Typora/themes/"
     ```
3. 重启 Typora，在顶部菜单 **主题（Themes）** 中切换即可。

### 推荐配置

在 **Typora → 设置 → Markdown** 中勾选：
- **图表**（Mermaid 流程图 / 时序图等）
- **GitHub Style Alerts**（`[!NOTE]` / `[!TIP]` / `[!WARNING]` 等提示卡片）

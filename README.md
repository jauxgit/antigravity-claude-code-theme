# Antigravity — Claude Code Theme (8-bit Pixel Studio Edition)

一款为 **Google Antigravity** 打造的 **Claude Code 桌面端风格主题插件**，同时支持 **Dark（深色）与 Light（浅色）双模式自动配对**，并融入了 **8-bit 暖陶土像素工作室** 与 **Clawd 像素小玩偶** 动态元素。

> Authentic Claude Code Desktop UI theme plugin for Google Antigravity, featuring paired Dark & Light palettes faithful to Anthropic's warm charcoal, ivory parchment, and terracotta design system — upgraded with an 8-bit pixel studio aesthetic and a patrolling Clawd mascot.

---

## 🖼️ 预览 / Preview

### 会话界面 / Chat View

| Dark（深色模式） | Light（浅色模式） |
| :---: | :---: |
| ![Claude Code Dark Chat Preview](./previews/chat-dark.png) | ![Claude Code Light Chat Preview](./previews/chat-light.png) |

### 首页界面 / Home View

| Dark（深色首页） | Light（浅色首页） |
| :---: | :---: |
| ![Claude Code Dark Home Preview](./previews/home-dark.png) | ![Claude Code Light Home Preview](./previews/home-light.png) |

---

## ✨ 特性亮点 / Features

- **官方级 Claude 桌面端配色体系（Dark + Light 双模式配对）**
  - **Dark 深色模式**：暖炭画布 `#262624`、深意式浓炭侧边栏 `#1C1B19`、陶土橙主色 `#D97757` 与陶土描边卡片 `#2D2C29`。
  - **Light 浅色模式**：象牙纸白 `#FAF9F5`、复古羊皮纸侧边栏 `#EFEAE0`、深陶土主色 `#BA5B38` 与暖墨褐硬朗描边卡片 `#FFFDF8`。
  - 所有正文、主按钮、链接、状态色及 18 项 Prism 代码高亮 Token 均通过 **WCAG AA** 对比度校验，并完整适配 **Strong 强对比模式**。
- **输入框顶栏巡逻的 Clawd 小玩偶（`wallpapers.chatColumn`）**
  - 还原 Claude Code 官方像素吉祥物 **Clawd（`▐▛███▜▌`）**，在消息输入框顶边的 8-bit 像素砖块跑道上往返奔跑、迈动 4 条小像素腿、踢起方块尘土、停步跳跃冒星芒并定时眨眼。
  - 对话阅读列左右外侧留白槽配有克制的像素折角边饰、左下角 `>_` 终端提示符与右上角闪烁像素光标，不遮挡任何正文与代码块。
- **8-bit 暖调像素工作室背景（`wallpapers.chat` & `wallpapers.home`）**
  - 原生低分辨率像素网格 + `rendering: "pixelated"` 邻近采样 + 2×2 Bayer 棋盘抖动过渡。
  - 正文阅读区保持纯净低干扰底色；左右外翼融入像素云、弯月星辰、像素书堆多肉、复古迷你终端与像素版 Claude 星芒。
  - 所有动态效果均支持 `@media (prefers-reduced-motion: reduce)`，遵循系统无障碍设置。

---

## 📦 安装方法 / Installation

将本仓库克隆到 Antigravity 的全局插件目录 `~/.gemini/config/plugins/claude-code-theme`：

### macOS / Linux

```bash
git clone https://github.com/jauxgit/antigravity-claude-code-theme.git ~/.gemini/config/plugins/claude-code-theme
```

### Windows (PowerShell)

```powershell
git clone https://github.com/jauxgit/antigravity-claude-code-theme.git "$env:USERPROFILE\.gemini\config\plugins\claude-code-theme"
```

### 启用主题 / Apply

1. 在 Antigravity 中打开 **Plugins / Customizations**，找到 **Claude Code Theme**（如未立即显示，刷新界面或重启一次客户端）。
2. 在插件页的 **Themes** 卡片中点击 **Apply**。
3. 之后可随时在 **Settings > Appearance > Preset** 中切换 `Claude Code`（深/浅模式自动配对）或恢复 `Default`。

---

## 🗂️ 目录结构 / Structure

```text
claude-code-theme/
├── plugin.json                  # 插件清单
├── themes/
│   ├── claude-code-dark.json    # 深色主题预设
│   └── claude-code-light.json   # 浅色主题预设
├── assets/
│   ├── logo.svg                 # 插件图标
│   ├── home-dark.svg            # 深色首页 8-bit 像素背景
│   ├── home-light.svg           # 浅色首页 8-bit 像素背景
│   ├── chat-bg-dark.svg         # 深色会话 8-bit 像素工作室背景
│   ├── chat-bg-light.svg        # 浅色会话 8-bit 像素工作室背景
│   ├── chat-mascots-dark.svg    # 深色对话列像素边框与顶栏奔跑 Clawd
│   └── chat-mascots-light.svg   # 浅色对话列像素边框与顶栏奔跑 Clawd
├── previews/                    # README 预览截图（Dark/Light 对话与首页）
├── LICENSE
└── README.md
```

---

## 📄 License

[MIT](./LICENSE) © JAUX

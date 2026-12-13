# Agent Skills

这里收集我平时用 AI 助手做事时整理的操作说明。每个 Skill 都放在独立目录里，可以单独安装，也可以直接打开 `SKILL.md` 看它会做什么。

## [kwin-desktop-check](skills/kwin-desktop-check/SKILL.md) · 给 AI 单独开个桌面

在 KDE Plasma 的 Wayland 会话里，你可以让助手另开一个桌面试软件，自己继续用电脑。比如让它导出一份 PDF，再打开文件，截一张带表格的页面回来，看看最右边一列有没有被截掉。

需要操作已经打开的软件时，Skill 会先要求你明确授权。连接当前桌面会占用鼠标。独立会话也可能共享文件和应用实例，建议先用测试文档练习。

### 安装

先按 [kwin-mcp 项目说明](https://github.com/isac322/kwin-mcp) 安装服务，并在你的 AI 客户端里启用它。这个仓库只提供 Skill，不包含 KWin MCP 服务。

使用支持 Skills CLI 的客户端，运行以下命令并选择安装目标。

```sh
npx skills add expoli/agent-skills --skill kwin-desktop-check
```

也可以手动安装。克隆仓库后，把 `skills/kwin-desktop-check` 整个目录复制到客户端的技能目录，保留里面的 `SKILL.md`。

```sh
git clone https://github.com/expoli/agent-skills.git
```

### 第一次试用

如果机器上装了 Kate，可以把这段话发给助手。

> 用 kwin-desktop-check 另开一个桌面，打开 Kate，在空白文档里输入「你好，这是我的第二个桌面。」把编辑区截图给我。不要动当前桌面，也不要保存文档。

确认截图里的中文显示正常，同时你正在用的桌面没有被接管。如果助手找不到 `session_start`，先检查客户端是否已经连接 kwin-mcp，再核对当前版本的工具名称。文中的工具名以 kwin-mcp 0.12.0 为例。

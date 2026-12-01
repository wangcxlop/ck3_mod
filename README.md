# Quick Levies · 快捷征兵

在 CK3 单人游戏的地图界面按 **Ctrl+Shift+K**，或点击左侧的 **征召 100,000 人**，即可在当前角色的首都部署一支由 100,000 名披甲步兵组成的特殊部队。每次触发生成一支新部队。部队消耗补给，伤亡后无自动补员，角色死亡后无继承。当前角色需要拥有领地和首都。

模组使用 CK3 原生的 Paradox Script 和 PdxGui，目标版本为 **1.21.0.3**。

## 本地安装

1. 将本仓库保存在本机。模组根目录为仓库中的 `quick_levies`。
2. 在 Windows 的「文档」目录下打开 `Paradox Interactive\Crusader Kings III\mod`。如果 `mod` 目录还没有建立，先创建它。
3. 将模组根目录中的 `descriptor.mod` 复制到上一步的目录，副本命名为 `quick_levies.mod`。在副本末尾添加下面这一行。仓库位置不同的话，按实际目录修改，保留正斜杠。

   ```text
   path="C:/Users/admin/mod/ck3/quick_levies"
   ```

4. 打开 Paradox Launcher，在要使用的游戏集（Playset）中启用 **Quick Levies**，再启动 CK3。

## 验证

1. 开一局有领地的单人测试游戏，暂停并打开地图。按 **Ctrl+Shift+K**，确认首都出现「披甲步兵援军」，部队由 100,000 名披甲步兵组成。
2. 点击 **征召 100,000 人**。确认首都出现第二支同样的部队。同一地点的部队可能堆叠显示，点击后可分别查看。
3. 在主菜单、多人游戏和无领地角色场景中检查快捷键。无领地时按钮应处于禁用状态。
4. 如需排查加载问题，在 CK3 用户目录的 `logs/error.log` 中搜索 `quick_levies`。

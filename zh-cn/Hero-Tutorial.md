# 英雄制作教程：Java 与 Bedrock

**语言：** [English](../Hero-Tutorial.md) · [Türkçe](../tr/Hero-Tutorial.md) · [Español](../es/Hero-Tutorial.md) · [Português (BR)](../pt-br/Hero-Tutorial.md) · [Deutsch](../de/Hero-Tutorial.md) · [Русский](../ru/Hero-Tutorial.md) · **简体中文**

[返回首页](../README.md)（wiki 其余页面为英文）

本页带你从全新安装一直到用自己的英雄游玩。第 1 部分是 Minecraft **Java 版**（Fabric、NeoForge 或 Forge；Minecraft 26.3、26.4、1.21.1 或 1.20.1），你只用鼠标就能在游戏内制作英雄。第 2 部分是 Minecraft **基岩版（Bedrock）**，通过附加包游玩英雄。

游戏内 Studio 的菜单是英文的，本教程用**粗体**写出相同的按钮名称。

| | Java 版（模组 2.1.1） | 基岩版（附加包 1.1.1） |
|---|---|---|
| 在游戏内制作新英雄 | 可以：MVHC Studio（F8） | 不支持：以文件形式制作基岩版 heropack（第 2 部分第 6 步） |
| 用英雄游玩 | 可以 | 可以：六个示例英雄 |
| 技能、HUD、技能树 | 可以 | 可以 |

> **基岩版附加包仍是早期版本。** 可能存在错误和不完善之处，发现任何问题请在 CurseForge 页面反馈。

---

## 第 1 部分：Java 版

### 1. 安装

1. 安装 **Minecraft 26.3 或 26.4**（Fabric Loader 0.20.1+ 搭配 Fabric API，或 NeoForge；Java 25）、**1.21.1**（Fabric 搭配 Fabric API、NeoForge 或 Forge；Java 21）或 **1.20.1**（Fabric 搭配 Fabric API，或 Forge；Java 17）。
2. 把 Multiverse Heroes Core 的 jar（Fabric 下还需要 Fabric API）放进 `.minecraft/mods/`。
3. 启动游戏并打开一个**单人世界**。

本模组不自带英雄，英雄由你自己制作。本部分剩余内容就是讲怎么做。

### 2. 打开简易模式

按 **F8**。Studio 会打开 **我的英雄**（My Hero，简易模式）：六张卡片，完成后会标记为 **完成**（Ready）。右侧的 3D 预览会随你的修改实时显示英雄。这里不需要写 JSON，也不需要碰节点。从 2.1.1 起，简易模式已有中文；括号里是旧版本的英文名称。

![简易模式：六张卡片和实时 3D 预览](../images/tutorial/java_simple_mode.jpg)

### 3. 卡片 1：名称与颜色（Name & Color）

输入英雄的名字并选择主色。

### 4. 卡片 2：外观（Appearance）

三种外观任选其一：

- **使用自己的皮肤：** 英雄使用你的 Minecraft 皮肤。
- **导入 PNG：** 一个 64×64 的皮肤文件。
- **自己画：** 打开像素编辑器。**Mirror** 可同时绘制两侧，**Guide** 显示贴图的哪一块对应身体的哪个部位，两个图层（底层和外层）可以用来加外套或面具。

![带镜像、身体部位指引、图层和 3D 预览的像素编辑器](../images/tutorial/java_pixel_editor.jpg)

### 5. 卡片 3：战衣与物品（Suit & Items）

添加套装部件：头盔、胸甲、护腿和靴子。**穿上套装才会让玩家变成你的英雄**，所以至少添加一件。每件部件都有自己的图标，也可以自己画。

### 6. 卡片 4：能力（Powers）

选择你想要的现成技能卡。要制作新技能，打开 **Power Recipe** 并选择四张卡：

1. **Comes from（来源）：** 手、手持物品、地面或眼睛。
2. **Shape（形状）：** 光束、环绕自身的环、投射物、锥形或前方爆发。
3. **Motion（运动）：** 瞬发、飞行、追踪或环绕。
4. **Effect（效果）：** 伤害、击退、眩晕、火焰或治疗自己。

点击卡片即可更换（右键返回上一项）。然后设置颜色、伤害、冷却和范围，按 **Apply recipe**。

![Power Recipe：四张卡组成一个可用的技能](../images/tutorial/java_power_recipe.jpg)

### 7. 卡片 5：创造标签页（Creative Tab）

选择套装和物品出现在哪个创造模式标签页中。把物品拖成你想要的顺序。你还可以添加更多标签页，并为每个标签页设置名称和图标。

![创造模式标签页编辑器](../images/tutorial/java_creative_tabs.jpg)

### 8. 卡片 6：试玩（Try It）

最后一张卡会检查是否一切就绪。按 **保存并穿上战衣**（Save & Wear Suit）：资源包保存到 `.minecraft/mvhc/<你的包>/`，立即加载进世界，并为你穿上套装。**仅保存**（Save Only） 只保存不穿上。

### 9. 用你的英雄游玩

英雄面板出现在左上角，显示生命、能量、技能卡及其按键，以及英雄自己的能量条。

![英雄 HUD 面板](../images/tutorial/java_hud.jpg)

| 按键 | 作用 |
|---|---|
| **R F C X V** | 技能 1–5 |
| **B** | 技能列表：选择哪个技能放在哪个键上 |
| **[** | 切换技能组 |
| **]** | 技能树 |
| **\\** | 英雄选择 |
| **F7** | HUD 设计器 |
| **F8** | MVHC Studio |
| **F9** | 拍照模式 |

所有按键都可以在 选项 → 控制 中修改。没有套装的英雄也可以在**英雄选择**（`\`）中选择。

![英雄选择](../images/tutorial/java_hero_select.jpg)

### 10. 更进一步

- **Hero Wizard**（F8 → **Wizard**）：从六种原型之一开始（飞行能量、速度、坦克、格斗、元素、科技），点几下就能得到一个可玩的英雄。

  ![Hero Wizard](../images/tutorial/java_wizard.jpg)

- **专家模式**（**专家**按钮，英文 Expert）：每个技能都是一个节点图。把 *Key pressed* → *Punch* → *Particles* → *Play sound* 连起来，一个招式就完成了。参见 [MVHC Studio](../MVHC-Studio.md) 和 [Node Reference](../Node-Reference.md)。

  ![节点编辑器](../images/tutorial/java_node_editor.jpg)

- **手动编写：** heropack 就是一个装着 JSON 文件的文件夹。[Your First Hero](../Your-First-Hero.md) 用文本编辑器制作同一个英雄。
- **分享：** 你的包是 `.minecraft/mvhc/` 里的普通文件夹。可以压缩成 zip，或导出加密的 `.mvhcpack`（见 [Sharing and Pack Protection](../Sharing-and-Protection.md)）。
- **出问题了？** 运行 `/mvhc issues`，它会指出文件和原因。手动修改文件后，使用 F8 → **Reload**（或 **Ctrl+R**，或 `/mvhc reload`）。

---

## 第 2 部分：基岩版

### 1. 安装附加包

1. 在 CurseForge 的 **Files** 标签页下载 **MultiverseHeroesCore-Bedrock-1.1.1.mcaddon**。需要 Minecraft 基岩版 **1.26.60 或更新版本**。
2. 打开该文件。Minecraft 会启动并导入行为包和资源包。
3. 新建一个世界（或编辑已有世界），打开**行为包**并启用 **Multiverse Heroes Core**。资源包会一同启用。
4. 如果要使用 `/give` 或管理员命令，请开启作弊。创造模式是获取套装最简单的方式。

进入世界时，**Controls** 界面会说明操作方式（详见第 4 步）。

### 2. 获取套装

基岩版附加包带有六个英雄：**Aegis Drone、Astral Weaver、Solar Sentinel、Storm Monk、Titan Vanguard** 和 **Volt Strider**。在创造物品栏中搜索英雄的名字即可找到其套装部件。

![创造物品栏搜索：Storm Monk 套装](../images/tutorial/bedrock_inventory.jpg)

### 3. 成为英雄

穿上英雄所需的套装部件，或者交给菜单来完成：

1. 运行 **`/mvhc:menu`**。**Hero Equipment** 界面会列出所有英雄。
2. 点击一个英雄。右侧显示其属性以及你拥有哪些套装部件（例如 *Equipped: 0 / 4 required*）。
3. 按 **Wear from inventory**。所有部件都穿上后，该英雄会标记为 **Current hero**。

![Hero Equipment：选择英雄](../images/tutorial/bedrock_menu.jpg)

![四件全部穿上：Storm Monk 成为当前英雄](../images/tutorial/bedrock_menu_worn.jpg)

### 4. 操作

附加包无法添加新按键，所以技能使用常规操作：

| 操作 | 作用 |
|---|---|
| 空手挥动（没有打到任何东西） | 使用当前选中的技能 |
| 潜行 + 挥动 | 选择下一个技能 |
| 连按两次潜行 | 使用当前选中的技能（持续型技能请按住第二次潜行） |
| 在空中跳跃 | 英雄的跳跃技能 |
| `/mvhc:act p1` … `/mvhc:act p9` | 使用技能 1–9 |
| `/mvhc:act next` | 选择下一个技能 |
| `/mvhc:menu` | 英雄菜单 |
| `/mvhc:skills` | 技能树 |

提示：在游戏的键盘设置中把 `/mvhc:act p1` … `p5` 绑定到宏按键上，就能像 Java 版一样用按键释放技能。

![游戏中的 Controls 界面](../images/tutorial/bedrock_controls.jpg)

### 5. 开始游玩

英雄面板显示你的生命、技能卡（选中的会高亮）和英雄的能量条，例如 Storm Monk 的 **Chi**。

![Storm Monk 使用 Palm Strike，以及英雄面板](../images/tutorial/bedrock_hud_power.jpg)

更多命令：`/mvhc:skills`（技能树）、`/mvhc:photo`（拍照模式）、`/mvhc:accessibility reduce_motion on`（更柔和的屏幕效果）。完整列表见 [Commands and Settings](../Commands-and-Settings.md)。

### 6. 在基岩版中使用自己的英雄

从附加包 1.0.4 起，你可以在基岩版中制作并加载自己的 heropack，无需 Java。基岩版 heropack 是独立的附加包（一个行为包和一个资源包），使用与 Java 版相同的英雄 JSON。从模板开始，按照 [Bedrock Heropacks](../Bedrock-Heropacks.md) 操作。基岩版支持哪些功能、与 Java 版还有哪些不同，请见 [Bedrock Parity](../Bedrock-Parity.md)。

### 反馈错误

基岩版附加包仍是早期版本。如果遇到问题，请在 CurseForge 页面反馈，写明你的基岩版版本、使用的英雄和技能以及发生了什么。附上截图会很有帮助。

> 配置日期：2026-12-29 ｜ 仓库：考研 ｜ 适用 Obsidian 1.16.2

## 一、已安装并启用的插件

| 插件 | 版本 | 做什么用 |
| --- | --- | --- |
| Excalidraw | 2.30.2 | 画草稿、思维导图、白板；把 PDF 页面贴进画布圈画批注；导出 PDF / PNG / SVG |
| PDF++ | 0.40.31 | 在 Obsidian 自带 PDF 阅读器里做多色高亮、摘录、框选、把 PDF 片段链接到笔记 |
| Marp Slides | 0.46.1 | 用 Markdown 写幻灯片，预览并导出 PPTX / PDF / HTML / PNG |
| Handwriting | 1.5.5 | 直接在 PDF 页面和 Markdown 笔记上手写、荧光笔、橡皮、套索；支持鼠标和数位笔 |

- 四个插件已写入 `.obsidian/community-plugins.json` 并启用；彩色文字用的 CSS 片段 `kaoyan-colors` 也已启用。
- 如果界面里没出现插件功能：按 `Ctrl+P` → 执行「重新加载应用（不保存）」（或直接重启 Obsidian）。
- 你的仓库隐藏了左侧功能区，所有功能都可以按 `Ctrl+P` 在命令面板里搜索插件名找到（例如搜 `Excalidraw`、`PDF++`、`Marp`、`Handwriting`）。

## 二、Excalidraw：草稿 / 思维导图 / 在 PDF 上圈画

- **新建绘图**：`Ctrl+P` → `Excalidraw: 新建绘图 - 于新窗格`（或“于新标签页”）。
- **画图写字**：顶部工具栏选形状、箭头、文字工具；图片可以直接拖进画布。
- **嵌入到笔记**：在绘图里 `Ctrl+P` → `Excalidraw: 复制绘图的 ![[drawing]] 链接`，粘贴到笔记即可；反过来也可以在当前笔记里执行 `Excalidraw: 嵌入最近编辑过的绘图 ![[drawing]] 到当前 Markdown 文档中`（新绘图默认保存为 `.excalidraw.md` 文件）。
- **在 PDF 上圈画**：先打开要批注的 PDF（停在目标页），再打开一个 Excalidraw 绘图，`Ctrl+P` → `Excalidraw: 以图像形式嵌入最后激活的 PDF 页面`。这一页会作为图片放进画布，可以在上面手写、画圈、加文字（不改原 PDF）。
- **导出 PDF / 图片**：`Ctrl+P` → `Excalidraw: 导出为图片`，在弹窗里选 PNG / SVG / PDF。想“一页一张”，就先给每块内容画一个画框（Frame），导出 PDF 时会按画框分页。

> [!tip] 在 PDF 上手写
> 直接用 **Handwriting** 插件在 PDF 页面上写就行（见下一节）。Excalidraw 贴页更适合做草图、思维导图，或需要把内容导出成图片/PDF 的场景。

## 三、PDF++：PDF 高亮、摘录、回链

- 用 Obsidian 直接打开 PDF，**选中文字**会出现悬浮工具条和配色按钮，点颜色即可高亮（默认配色：黄、红、蓝、紫，可在插件设置里改）。
- 高亮不会修改原 PDF，而是以 Markdown 链接的形式保存在笔记里；在 PDF 上点击高亮可以跳回对应笔记。
- 常用命令（`Ctrl+P`）：
  - `PDF++: Copy link to selection or annotation`：复制所选文字的高亮链接（粘贴到笔记里就带上高亮片段）
  - `PDF++: Start rectangular selection`：框选公式、图、表格区域并嵌入笔记
  - `PDF++: Extract & copy annotations in this PDF`：提取这份 PDF 的全部批注
  - `PDF++: Show outline` / `PDF++: Toggle PDF sidebar`：大纲 / 侧边栏
- 适合在教材、讲义里划重点，把重点摘录进自己的复习笔记。

## 四、Handwriting：直接在 PDF 和笔记上手写（鼠标 / 数位笔）

- **普通编辑 ⇄ 鼠标书写（重要）**：平时鼠标书写是**关**的，Markdown 正常打字、选字、点链接都不受影响。想用鼠标手写时，按 **`Ctrl+M`**（已绑定的快捷键，等同于 `Ctrl+P` → `Handwriting: Mouse on / off`）打开：PDF / 笔记视图右上角会出现手写工具栏；**这时鼠标会变成“笔”，点击和拖动都是落笔，没法打字、也没法拖选文字**。写完再按一次 `Ctrl+M` 关掉，就恢复正常编辑。如果 `Ctrl+M` 没反应，用命令面板执行 `Handwriting: Mouse on / off`（快捷键可在 设置 → 快捷键 里修改）。
- **工具栏**：笔、荧光笔、橡皮、套索等；再点一次笔 / 荧光笔 / 橡皮可以调颜色和粗细。
- **用数位板 / 数位笔时**：数位笔默认就能直接写，鼠标仍然可以正常打字、选字、点链接，不需要按 `Ctrl+M` 切换（`Mouse on / off` 只影响鼠标）。
- **保存位置**：墨迹自动存到仓库根目录的 `.handwriting/` 文件夹（每份 PDF / 笔记一个 JSON 文件），**不会改动原 PDF**；关掉插件后墨迹不显示，但不会丢。
- **常用操作**：
  - 撤销 / 重做：`Ctrl+Z` / `Ctrl+Y`（或工具栏上的箭头按钮）
  - 把墨迹合进 PDF 副本：`Ctrl+P` → `Handwriting: Flatten ink into a copy of this PDF`
  - 只导出墨迹：`Handwriting: Export ink as a PDF (handwriting only)` / `Handwriting: Export ink as an SVG (handwriting only)`
  - 清空整份：`Handwriting: Delete all ink on this PDF` / `Handwriting: Delete all ink on this note`
- Markdown 笔记也可以手写批注：按 `Ctrl+M` 打开鼠标书写后，笔记右上角会出现工具栏（此时不能打字）；再按 `Ctrl+M` 关掉即可继续编辑，笔记原有文字不会被改写。

## 五、Marp Slides：用 Markdown 做 PPT

在笔记最前面加上 Marp 头信息，用 `---` 分隔每一页：

````markdown
---
marp: true
theme: default
---

# 第一页标题

- 要点一
- 要点二

---

# 第二页标题

公式也可以：$E = mc^2$
````

- **预览**：`Ctrl+P` → `Marp Slides: Slide Preview`
- **导出**：`Ctrl+P` → `Marp Slides: Export PPTX` / `Export PDF` / `Export HTML` / `Export PNG`
- 导出需要本机有 Edge 或 Chrome（Windows 11 自带 Edge，无需额外配置）；默认导出到这篇笔记所在的文件夹。
- 支持标准 Markdown、代码块、LaTeX 公式、图片；不支持 Obsidian 的 `[[双链]]` 写法。
- 做好的 PPTX 可以用 PowerPoint 打开继续改，也可以在 PowerPoint 的“绘图”选项卡里用手写笔继续批注。

## 六、彩色文字：让我在 Markdown 里直接标颜色

Obsidian 原生 Markdown 没有文字颜色语法，但可以直接在笔记里写 HTML 的 `<span>`，配合我已经装好的 CSS 片段 `kaoyan-colors` 显示颜色。**以后你只要说“把某某标红/高亮”，我直接写成下面对应的标签就行。**

### 文字颜色（会同时加粗一点，更醒目）

| 颜色 | 类名 | 效果 |
| --- | --- | --- |
| 红色 | `kt-red` | <span class="kt-red">必考重点 / 易错</span> |
| 橙色 | `kt-orange` | <span class="kt-orange">需要注意</span> |
| 黄色（暗金） | `kt-yellow` | <span class="kt-yellow">提醒</span> |
| 绿色 | `kt-green` | <span class="kt-green">已掌握 / 正确</span> |
| 蓝色 | `kt-blue` | <span class="kt-blue">定义 / 结论</span> |
| 紫色 | `kt-purple` | <span class="kt-purple">补充 / 拓展</span> |
| 粉色 | `kt-pink` | <span class="kt-pink">记忆点</span> |
| 灰色 | `kt-gray` | <span class="kt-gray">次要 / 可跳过</span> |

### 背景高亮（荧光笔效果）

| 类名 | 效果 |
| --- | --- |
| `kt-hl-yellow` | <span class="kt-hl-yellow">黄色高亮：最重要的句子</span> |
| `kt-hl-red` | <span class="kt-hl-red">红色高亮：易错点</span> |
| `kt-hl-orange` | <span class="kt-hl-orange">橙色高亮</span> |
| `kt-hl-green` | <span class="kt-hl-green">绿色高亮：做对的 / 已会</span> |
| `kt-hl-blue` | <span class="kt-hl-blue">蓝色高亮：定义、公式</span> |
| `kt-hl-purple` | <span class="kt-hl-purple">紫色高亮：补充</span> |
| `kt-hl-gray` | <span class="kt-hl-gray">灰色高亮</span> |

### 写法示例

```markdown
<span class="kt-red">这是红字</span>
<span class="kt-hl-yellow">这是黄色荧光笔</span>
<span class="kt-red kt-hl-yellow">红字 + 黄色底，可以叠加</span>
```

- 显示效果：**阅读视图**正常显示；**实时预览**下光标离开那一行后显示为彩色（光标放上去会看到 `<span>` 源码）；**源码模式**只显示源码。
- 导出 PDF、导出 HTML 时颜色保留。
- 临时想用别的颜色也可以直接写行内样式：`<span style="color:#e03131;font-weight:600">文字</span>`。
- 整段提示还能用 Obsidian 自带的 Callout（不用写 span）：`> [!warning] 易错点`（橙）、`> [!danger]`（红）、`> [!tip]`（青绿）、`> [!info]`（蓝）、`> [!question]`（紫）。

## 七、手写设备怎么选（参考）

- **只是偶尔圈画、写几个字**：不用买任何板子。已装好的 **Handwriting** 插件可以直接用鼠标在 PDF 和笔记上手写，Excalidraw 用鼠标 + 键盘画框图也够用。
- **想大量手写批注 PDF / PPT、想要压感和笔锋**：买一块**无屏幕数位板（手绘板）**，USB / 蓝牙连到这台台式机，笔在板子上写、屏幕显示笔迹，支持压感：
  - 入门够用：高漫 M6、绘王 HC16、XP-Pen Deco 640 等，约 120–200 元；
  - 稳妥省心：Wacom CTL-472（小号，约 250–350 元）；Wacom CTL-672（中号，约 400–700 元，板面大，写 PDF 批注更从容）；
  - 避坑：不要买“汉王 / 蒙恬手写输入板”，那是把字识别成文本的输入设备，不支持压感绘画和 PDF 批注。
- **想要纸感、便携，或想在平板上看 PDF**：iPad + Apple Pencil（好用的笔记软件最多）或安卓平板 + 手写笔（华为 MatePad、三星 Tab S 系列等，更便宜）；Windows 二合一（Surface 等）则能在同一台机器上用 PowerPoint 的“绘图”选项卡直接手写。
- **PPT 手写**：直接装 Microsoft PowerPoint（本机已有），连上数位板后用“绘图”选项卡的笔在幻灯片上写，保存进 PPTX 即可。
- 参考价会随促销波动，以电商实际价格为准。

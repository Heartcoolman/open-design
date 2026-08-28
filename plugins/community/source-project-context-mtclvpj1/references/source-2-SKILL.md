---
name: teacher-workspace-design-system
description: 教师工作台设计系统。用于生成与该产品视觉语言一致的界面、原型与设计稿：靛蓝主色、明度分层的中性面、44px 恒定行高的密集表格、等宽数值、六种页面骨架、26 个界面原语与 3 个动效原语。包含基础令牌与角色令牌两层、组件指导、11 张审阅预览卡与一套 React 界面套件。
user-invocable: true
---

# 教师工作台设计系统 · Teacher Workspace Design System

## What's inside

包内含 tokens（`colors_and_type.css` 色彩与排印、`tokens.css` 度量与动效，各分基础层与角色层）、完整设计文档 `DESIGN.md`、组件指导 `component-guide.md`、机读品牌数据 `brand.json`、图标全集 `icons.svg`（21 枚符号）、11 张聚焦 preview 卡、一套 ui kit（`ui_kits/app/` 的 React components）、保留的 assets（15 屏概念稿原图）与 build 目录（五端运行时应用图标）、以及 `source_examples/` 中 36 个源实现文件。本包不含 fonts 目录：产品端不引入运行时联网取字体的依赖，字体栈全部指向系统字库。

## Source Context

全部取值来自「教师工作台」源 repository 的实际实现，不含重新调色。主要 evidence：本地 local 仓库 `client/lib/design/` 的 Dart 常量（colors.dart / tokens.dart / typography.dart / ink.dart / layouts.dart）、26 个组件实现与 3 个动效实现、1604 行的 V1 规格页 `design-system.html`、品牌规格 `brand-spec.md`、15 屏概念稿，以及产品简报与需求文档。逐文件出处见 `context/provenance.md`。

## When to use

需要产出与该产品一致的 interfaces、prototypes、mockups 或 design 稿时使用：班级管理类的密集数据界面（表格、录入、筛选）、离线优先应用的四态设计（骨架 / 空 / 错误 / 刷新）、长流程向导与流式输出界面、多端断点自适应的导航结构。也适用于为该产品新增页面时校验令牌一致性。不适用于需要品牌标识的场景——产品目前无自定义 logo。

## How to use

1. 读 `README.md` 了解包结构与审阅顺序。
2. 读 `DESIGN.md` 获取带实测数值的完整约束，尤其是禁例章节的六条已验证失败项。
3. 引入 `colors_and_type.css` 与 `tokens.css`，深色主题用 `<html data-theme="dark">` 触发（写在任意元素上则只切换该子树）；色彩、投影、密度、限宽、动效、状态六族设了角色层，组件样式绑定角色令牌（`--text-primary` / `--surface-raised` / `--action-primary-bg`），不直接引用这六族的基础令牌；间距、圆角、描边、字号、图标尺寸没有角色层，直接取阶梯值。
4. 打开 `preview/index.html` 逐张核对令牌实样；`preview/brand-assets.html` 直接加载 `assets/` 与 `build/` 中保留的真实文件。
5. 从 `ui_kits/app/index.html` 与 `ui_kits/app/components/*.jsx` 复用已装配好的界面结构。
6. 需要逐组件的槽位、状态与收敛依据时读 `component-guide.md`；需要机读的令牌、主色预设与文案语气规则时读 `brand.json`。
7. 需要对照源实现时查 `source_examples/`。

## Highlights

**colors**：六枚基础令牌 + 五级中性面阶梯（色度恒 C ≤ 0.028，靠明度分层）+ 五档语义状态色（info 取青避开靛蓝主色，原色只用于图标与大字，13px 以下用墨色）+ 六色图表序列 + 七枚可切换主色预设。单屏主色预算上限 2 处。

**typography**：15 级字阶，字距恒 0（Material 3 默认字距按拉丁文调校，套中文会撑散），数值一律 tabular-nums，行高 leadingDistribution 均分。三套字体栈全部指向系统字库并附完整 CJK 回退链。

**spacing** 与 **layout**：4pt 栅格无中间值；六种页面骨架（仪表盘 / 表格工作区 / 画布 / 卡片库 / 向导 / 表单）；三档断点决定导航形态；表格行高恒 44px，冻结列宽 132 或 168，冻结列与滚动区必须由同一常量驱动行高。

**radius** 与 **shadows**：圆角十级单调递增（4→999），按容器体量选取，嵌套内角同心推算；浅色用两层柔和影，深色恒为无影，分层改由面明度差加 0.5px 描边表达。

**icons** 全集在 `icons.svg`：21 枚符号，24 网格、keyline 内缩 2、纯描边、线宽 1.5、直角构件恒 `rx="2"`、取色 `currentColor`。尺寸由相邻文字级别决定（12/16/18/20/24/32）并以槽位宽高设定，不独立选取，不由 `font-size` 推导。禁用文字字符与 emoji 充当功能图标。**interaction**：进场时长恒长于退场，位移幅度 6–24px，逐项延迟最多 8 项，后台同步不打断（常驻状态胶囊而非 Toast），流式输出保持滚动锚定，降低动效偏好时全部时长归零。

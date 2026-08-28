# 应用界面套件 · Applied UI Kit

按「教师工作台」实际视觉语言装配的可运行界面。全部取值绑定包根的 `../../colors_and_type.css` 与 `../../tokens.css`，本套件内不写死任何色值、字号或度量常量。

## Structure · 结构

| 文件 | 角色 |
| --- | --- |
| `index.html` | 入口页。加载令牌样式与 React 运行时，逐个加载 `components/` 下的组件，装配并挂载 `AppShell`。 |
| `components/kit.css` | 布局层。只负责结构与排布，全部视觉值取自令牌变量。 |
| `components/Icon.jsx` | 图标读取层：`<Icon name size className />` 渲染 `<svg class="icon icon--*"><use href="#i-NAME"/></svg>`，几何在包根 `icons.svg`。 |
| `components/AppShell.jsx` | 应用外壳：侧栏 208 + 顶栏 56 + 内容区（最大宽 1200）。顶栏右侧常驻同步状态胶囊。 |
| `components/ClassSidebar.jsx` | 班级内六分区导航，选中项用主色着色底 + 墨色文字。 |
| `components/OverviewDashboard.jsx` | 骨架 A：指标带 + 面板网格。 |
| `components/GradeTable.jsx` | 骨架 B：筛选栏 + 冻结表 + 吸底汇总行，含空态分支。 |
| `components/SeatingBoard.jsx` | 骨架 C：座位画布，含抬起、落点、已占用三种拖拽状态。 |
| `components/ResourceLibrary.jsx` | 骨架 D：筛选栏 + 卡片网格，含抽取失败的重试路径。 |
| `components/LessonWizard.jsx` | 骨架 E：步骤指示 + 进度环 + 流式输出 + 底部动作条。 |
| `components/FeedbackSurfaces.jsx` | 反馈与状态面：提示条、图标底座、筛选胶囊、实体行、空态、错误态、向导底栏。 |

每个 `.jsx` 文件在末尾以 `Object.assign(window, { X })` 暴露全局，供入口脚本跨 Babel 作用域装配。

## Usage · 使用

**查看**：直接用浏览器打开 `index.html` 可见静态回退结构。交互版需要浏览器能取回 `components/*.jsx`，在本目录起一个本地静态服务器后再打开：

```
python3 -m http.server 8000
```

**复用**：copy 需要的组件文件到目标工程，compose 出新界面。组件之间只通过 props 通信，没有共享状态容器，可以单独取用。例如只需要密集表格时，取 `components/GradeTable.jsx` 与 `components/kit.css` 中 `.kit-table*` 一组规则即可；只需要反馈类原语时，取 `components/FeedbackSurfaces.jsx` 与 `.kit-banner*` / `.kit-iconchip*` / `.kit-row*` / `.kit-state*` 四组规则。凡取用带图标的组件，一并取 `components/Icon.jsx`、`.icon` 一组规则，并把 `index.html` 中 `<body>` 后的图标精灵内嵌到目标页面。

**绑定角色令牌**：色彩、投影、密度、限宽、动效、状态六族设了角色层，组件样式一律引用角色层（`--text-primary`、`--surface-raised`、`--action-primary-bg`、`--border-subtle`、`--density-row`），不直接引用 `--surface-2` 这类基础值。框架容器（侧栏、表头、工具条、座位格）取 `--surface-chrome` 与 `--surface-chrome-hover`，与内容面的 `--surface-raised` / `--surface-hover` 分走两条链。间距、圆角、描边、字号、图标尺寸没有角色层，直接取阶梯值。角色与基础值的对应关系见 `../../preview/token-roles.html`。

**换色**：切换主色只需替换 `--accent` 一组变量，七枚预设值列在 `../../colors_and_type.css`。中性面阶梯与语义状态色不随之变化，无需改动组件。

**深色**：在 `<html>` 上设 `data-theme="dark"`；写在任意元素上则只切换该子树，可在同一页并置两套主题。顶栏的「切换主题」按钮会写入 `localStorage` 键 `ds-theme`，与 `../../preview/` 各审阅卡共用同一个键；未做过选择时跟随系统 `prefers-color-scheme`，并在系统偏好变化时同步。

## Design Notes · 设计依据

本套件的 layout 与 tokens 均 based on 源仓库 `client/lib/design/`，源实现保留在 `../../source_examples/`。concept 原图保留在 `../../assets/`，可在 `../../preview/applied-surfaces.html` 中与本套件并置对照。

三条在实现中必须守住的约束：

- **表格行高恒 44**。冻结列与滚动区是两棵独立的渲染树，行高由 `--table-row-height` 单一来源驱动。两者相差 4px 时，滚动到第 10 行会错开 40px。
- **单屏主色预算 2 处**。侧栏选中项占一处，页面主按钮占一处。第三处强调改用 `--surface-sunken` 底或字重区分。不可点的主色填充走 `--indicator-bg`，同样计入这 2 处预算。
- **着色底只有三个出口**。状态徽标、文件类型片、着色块之外的组件不使用 12% 着色底，防止弱饱和色块沿组件树扩散。

typography 方面：全站字距恒 0，数值一律 `tabular-nums` 并右对齐；指标数值为 28 / w500 / 等宽。colors 方面：13px 以下文本一律使用墨色变量而非状态原色。

交互状态方面：可交互组件至少实现 default / hover / focus-visible / active / disabled 五态，焦点环恒为 `--focus-ring-width`（1.5px）主色描边加 2px 偏移；取数据的容器至少实现骨架 / 空 / 错误 / 数据四态。逐组件的槽位与状态清单见 `../../component-guide.md`。

完整约束与实测数值见 `../../DESIGN.md`。

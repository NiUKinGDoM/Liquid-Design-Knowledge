# 来源映射 / Source Map

**每个知识点 → 源码文件**，双向可追。这是本库"可溯源"的核心。

来源项目：徒步小记 Android 原生版，仓库 `NiUKinGDoM/xixi-hiking-note`，路径前缀 `app/src/main/java/com/xixi/hiking/nativeapp/`。

## 按源码文件反查

| 源码文件 | 行数 | 产出本库哪些文档 |
|---|---|---|
| `ui/theme/Design.kt` | 129 | `01-Foundations/shape-system.md`、`05-Design-Tokens/{shapes,typography}.json`、色彩语义部分 |
| `ui/theme/Theme.kt` | 261 | `01-Foundations/color-system.md`、`typography.md`、`05-Design-Tokens/colors.json` |
| `ui/liquid/LiquidGlass.kt` | 1600+ | `02-Glass-Materials/*`、`06-Compose-Implementation/*`、`05-Design-Tokens/glass.json`、`07-Development-Rules/*` |
| **`ui/liquid/GlassShaders.kt`** | 120 | ★新增：自写 AGSL（彩边/颗粒）→ `glass-implementations.md`、`core-parameters.md`、`glass.json` |
| **`ui/liquid/GlassPressSweep.kt`** | 78 | ★新增：按下扫光 → `core-parameters.md`、`motion.md`、`glass.json` |
| **`ui/liquid/GlassChipFace.kt`** | 124 | ★新增：玻璃面皮纯绘制 → `core-parameters.md`、`buttons.md` |
| `ui/Glass.kt` | 122 | `glass-implementations.md`（glassPanel）、`03-Components/cards.md` |
| `ui/GlassOverlay.kt` | 739 | `03-Components/dialogs.md` |
| `ui/GlassWidgets.kt` | 402 | `03-Components/buttons.md`、`dialogs.md`、`04-Interaction/haptics.md` |
| `ui/GlassPickers.kt` | 514 | 选择器（本库未单独成篇） |
| `ui/AppChrome.kt` | 943 | `03-Components/{top-bar,bottom-bar}.md`、`04-Interaction/bottom-bar-motion.md`、`01-Foundations/motion.md` |
| `ui/Aurora.kt` | 204 | `02-Glass-Materials/aurora-background.md`、`01-Foundations/motion.md` |
| `ui/SafeTap.kt` | 146 | `04-Interaction/safe-tap.md`、`haptics.md` |
| `ui/Toast.kt` | 187 | `03-Components/toast.md` |
| `app.css` / `app-modal.css`（Web 版） | — | `.glass-panel` / `.glass-btn` / `.aurora-bg` 的 1:1 对照基准 |

## 按主题正查

| 知识点 | 源码位置 | 标注 |
|---|---|---|
| 圆角 6 档 | `Design.kt:29` `object Radii` | 2026-11-02 建立 |
| 字号 9 档 | `Design.kt:56` `object Type` | 无半号 |
| 语义色板 | `Design.kt:76` `object Palette` | 固定色不随主题 |
| 弹窗 3 档 | `Design.kt:123` `object DialogSize` | 对齐 Web |
| 液态玻璃铁律 | `LiquidGlass.kt:3-12` 文件头 | 用户 2026-11-02 亲定 |
| 四特征（厚度/色散/折射/弹性） | `Glass.kt:34-47` | v1→v2 的说明 |
| 玻璃四实现 | `LiquidGlass.kt` 各函数 | 成本分层 |
| 三层 backdrop | `LiquidGlass.kt` CompositionLocal 定义 | bg/content/dialog |
| 核心参数 | `LiquidGlass.kt` `liquidGlassSurface` 签名 | 默认值 + 注释 |
| 效果链数值 | `LiquidGlass.kt` lens/blur/highlight + `GlassShaders.kt` | 硬编码，2.0 含自写 shader |
| ★边缘彩边 AGSL | `GlassShaders.kt:61` `GLASS_RIM_CHROMA_AGSL` | 仅按下挂，smoothstep(0.78,1.0) |
| ★磨砂颗粒 AGSL | `GlassShaders.kt:95` `GLASS_GRAIN_AGSL` | ±2%，胶囊关 |
| ★按下扫光 | `GlassPressSweep.kt:32` `rememberPressSweep` | onDrawFront，300/140ms |
| ★glassBar 面皮 | `GlassChipFace.kt:24` `drawChipFace` | 从 LiquidGlass 抽出 |
| ★layerBlock 缩放 | `LiquidGlass.kt:305` + `AppChrome.kt:747` | 玻璃连采样内容一起缩放 |
| ★五重降级标记 | `LiquidGlass.kt` object | lens/rim/grain/progressiveBlur/forceStatic |
| ★自采样兜底 | `LiquidGlass.kt:360-373` | 计划页/记录页闪退根因 |
| 文字黑白 | `Theme.kt` | 用户原话 |
| 强调色随主题 | `Theme.kt:36-80` | AccentIndigo / OnAccent |
| ★底栏选中蓝 | `Theme.kt:54-63` `NavActiveBlue` | 2026-12-03，用户禁紫红线 |
| 宋体内嵌 | `Theme.kt` | 实测 Serif 中文仍黑体 |
| 字号缩放保护 | `Theme.kt` `AppTextScale` | 防内容显示不全 |
| Aurora 三光斑 | `Aurora.kt:24-144` | 1:1 搬 Web |
| 胶囊形变 | `AppChrome.kt:145-160` `pillScale` | ★满压 1.5417，stretch ±0.12 / squash ±0.05 |
| ★底栏尺寸/图标 | `AppChrome.kt:299-314,419` | 60dp / 19dp 图标 / 9sp 字 |
| ★顶栏实测尺寸 | `AppChrome.kt:799-811` `TopBarRowHeight=42` / `TopBarFeather=14` | 注释留着旧值 50/22/68，以常量为准 |
| ★顶栏白膜峰值 | `AppChrome.kt:939` `peak = 0.34/0.26` | 旧文档 0.30/0.16 已过期 |
| ★玻璃实参三处 | `AppChrome.kt:455`（钮 12）/ `501`（底栏 22, veil 0）/ `736`（胶囊 14, layerBlock） | 唯一在用的玻璃实现 |
| ★glassBar 零调用点 | `LiquidGlass.kt:570` 定义 + `AppChrome.kt:73` import | 函数/注释过期，实际没人调 |
| 顶栏羽化 | `AppChrome.kt:779+` | 用户嫌丑后重做 |
| 点击兜底 | `SafeTap.kt:11-30` | 防闪退 |
| Toast Popup | `Toast.kt:91-96` | 盖在弹窗之上 |

## 覆盖缺口

- [ ] `ui/GlassPickers.kt`（选择器，514 行）未单独成篇——其设计规则散落在其他组件里。
- [ ] 各业务页面（`ui/overview/`、`ui/records/`、`ui/plans/` 等）的具体布局未纳入——本库只覆盖通用设计语言，不覆盖业务页实现。
- [ ] `Premium.kt` / `PremiumDialog.kt` / `RevokedDialog.kt`（2026-12 新增，尚未提交 git）的视觉规范待评估。
- [ ] `progressiveBlurBroken` 对应的 progressive blur 具体用在哪个组件——已见标记，效果定义未逐处追踪。
- [ ] 源码注释里未在本次提取中读到的 ★ 标记——定期 grep 补漏。

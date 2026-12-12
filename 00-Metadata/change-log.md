# 变更记录 / Change Log

按 MD3 库的纪律：每次更新记录**核验日期、来源、变化摘要**。

格式：
```
## YYYY-MM-DD
- 变更主题
  - 来源：文件/URL
  - 变化：摘要
  - 影响：哪些文档
```

---

## 2026-12-13（复查纠错）

- **二次复查：修正"照注释抄"导致的两类错误**
  - 来源：源码实参复核（`AppChrome.kt:455/501/736`、`TopBarRowHeight/TopBarFeather`、`peak`）
  - 变化：
    - **底栏本体不是自绘**：`glassBar` 已零调用点（只剩 import + 过期注释），底栏本体/胶囊/悬浮钮全部走 `liquidGlassSurface`。底栏实参 refract 22 / depth / veilAlpha 0 / frost 0.06~0.08；悬浮钮 refract 12
    - **顶栏实测**：实体 42 + 羽化 14 = 56dp（非 50+22=68）、标题 20sp（非 22）、白膜峰值 0.26/0.34（非 0.30）
    - 新增铁律 10b：注释会过期，查数值以实参/调用点为准
  - 影响：02 两篇、03 bottom-bar/top-bar、01 quick-reference/shape-system、05 三个 JSON、07 铁律/排查、README、落地页

## 2026-12-13

- **按来源项目现架构全面更新（vc143 → vc160 / v1.1.3.5）**
  - 来源：徒步小记原生版源码实读（`git log` 6232048 / bfe5305 / 7dfb143 / b4f69c9 等）
  - 变化：
    - backdrop 1.x → **2.0.2**；新增 `runtimeShaderEffect` / `onDrawFront` / `layerBlock` 三条挂载点；清除 haze
    - 玻璃实现拆出 3 个新文件：`GlassShaders.kt`（边缘彩边 + 磨砂颗粒）、`GlassPressSweep.kt`（按下扫光）、`GlassChipFace.kt`（面皮）
    - 新增三重永久降级标记：`rimShaderBroken` / `grainShaderBroken` / `progressiveBlurBroken`
    - 胶囊：缩放移进 `layerBlock`、去白描边、磨砂关、色散关、`frost=0`、`refractAmount` 用官方 0.71 比例
    - 底栏：尺寸回退 60dp / 40dp 横向留白；图标 22→19dp、文字 10→9sp
    - 新增模块（未提交）：`Premium.kt` / `PremiumDialog.kt` / `RevokedDialog.kt`
  - 影响：00 元数据全部、02 玻璃材质全部、03 底栏/按钮、04 形变、05 glass/shapes 令牌、README、落地页、示例 App、来源映射

## 2026-11-18

- **知识库初建**
  - 来源：徒步小记原生版 vc143 / v1.1.1.10 源码实读
  - 变化：建立 9 个目录、约 30 篇文档，从单一生产项目沉淀整套 Liquid 设计语言
  - 影响：全部
- **设计语言基准日期**：2026-11-02（`Design.kt` 文件头注释）——本库所有档位值追溯至此
- **液态玻璃 v2**：2026-11-01~11-02（`Glass.kt` 注释）——四特征齐全的起点
- **底栏形变定稿**：2026-11-06~11-07（`AppChrome.kt` 注释）——四次校准后收敛

---

## 待办（来自 `00-Metadata/version-tracking.md` 待确认清单）

- [ ] 核对 Kyant0/backdrop 当前版本与 lens API 实验性状态
- [ ] 核对 Web 版最新 CSS 数值与原生版注释记录是否一致
- [ ] `GlassPickers.kt` 单独成篇
- [ ] 补录源码中未提取到的 ★ 标记

> ⚠️ 更新纪律：不从博客日期推断 API 状态；能读源码就读源码，读不到标"待确认"；用户决策（标"用户原话"）不可擅自"优化"掉。

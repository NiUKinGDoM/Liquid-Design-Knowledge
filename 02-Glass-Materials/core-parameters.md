# 核心参数 / Core Parameters

> 来源：`ui/liquid/LiquidGlass.kt`（`liquidGlassSurface` 签名与实现）、`GlassShaders.kt`、`GlassPressSweep.kt`、`GlassChipFace.kt`（2026-12-07 拆分后）。
> backdrop **2.0.2**。每个数值都有出处。改参数前先读 `07-Development-Rules/liquid-rules.md`。

## `liquidGlassSurface` 参数表（2.0.2）

| 参数 | 默认 | 含义 / 取值经验 |
|---|---|---|
| `refract` | 10f | 折射高度 dp。8~12 是 iOS 26 量级；>16 边缘像鱼眼。**实际调用**：底栏本体 22f、悬浮钮 12f、胶囊 14f |
| `frost` | 0.62 | 白雾浓度 0~1，**唯一控制"背后能不能看穿"的旋钮**。★`frost <= 0` 时完全不调 blur。**实际调用**：底栏本体 0.06/0.08（浅/深，只留毛感）、胶囊 0（不糊字）——旧文档"底栏 0.55~0.65"已失效 |
| `veilAlpha` | -1f | 实心膜厚度 0~1。内容容器（卡片）必须 ≥0.5，否则正文压玻璃上读不清；不传则按 `0.04 + frost×0.22` 算 |
| `depth` | false | 体积弯折：中间也跟着弯。细长底栏必须开 |
| `tint` / `tintAlpha` | `#BFD4FF` / 0.10 | 冷调浸润，薄薄一层 |
| `showShadow` | true | **底栏/胶囊一律 false**。24dp 阴影在细长条上叠成方块 |
| `edgeWidth` | 0.7f | 边缘高光宽度 dp。底栏胶囊 0.42f（发丝线），弹窗卡片 0.7f。传 0 关掉 |
| `topHighlight` | true | 长条玻璃可关，免得像塑料膜 |
| `exported` | null | 把"自己下面的合成结果"导出，供弹窗内子玻璃采样 |
| `pressed` | false | 按下提亮 |
| **`layerBlock`** | null | ★2.0 新增：库自己的绘制层，**玻璃连采样内容一起缩放**。外层的 graphicsLayer 只放大外壳、坐标不跟 → 内容被裁。★只能传恒定非 null 的 lambda，链长度变化会留残影 |
| **`grain`** | true | ★2.0 新增：磨砂颗粒（自写 shader）。**底栏胶囊传 false**（用户："去掉底栏磨砂"） |
| **`refractAmount`** | -1f（自动） | ★2.0 新增：折射位移 dp。不传按 `band × 1.1/1.5` 算；**胶囊传 3.5dp**（官方 lens 的 0.71 比例，自动值会 >11dp 把底栏高光拽进胶囊） |
| **`chromatic`** | true | ★胶囊传 **false**：11sp 字 + 24dp 图标上色散会镶彩边，像坏印刷品 |

## 效果链硬编码数值（2.0.2）

```
lens:
  band = depth ? max(refractPx, size.height * 0.5f) : refractPx
  amount = refractAmount >= 0 ? refractAmountPx : band * (depth ? 1.1f : 1.5f)
  chromaticAberration = chromatic
  ★lens 包 try，失败 markLensBroken()
blur:
  radius = (1f + frost * 13f).coerceAtMost(10f) dp   ← frost<=0 完全不调
  ★blur 包 try，失败只是少点毛感
grain（★2.0 自写 AGSL，常驻）:
  runtimeShaderEffect("GlassGrain", GLASS_GRAIN_AGSL, "content")
  intensity = 0.045f  ← ±2% 亮度扰动，再高显脏
  噪点坐标 = floor(xy) 屏幕像素 → 颗粒长在玻璃上，不随内容滚
rimChroma（★2.0，仅按下挂）:
  runtimeShaderEffect(..., GLASS_RIM_CHROMA_AGSL, ...)
  smoothstep(0.78, 1.0, e)  ← 只有贴边那圈起效，中心全清
  shift = rim 位移；RGB 分离 + 内侧 lift
highlight:
  width = 0.7dp, intensity = 0.48f, angle = 45f, falloff = 0.95f
  ★2026-12-07 边缘白线整体压暗：顶 0.30→更低、贴边 0.52→0.06（挡彩边）
```

**顺序：先 lens 再 blur，自写 shader 挂效果链，最后 onDrawFront 扫光。** lens 把 padding 设成折射高度（多取一圈采样），blur 只在这个外扩范围内生效，边缘不会糊出锯齿。

## 按下扫光（★2.0 `onDrawFront`）

`rememberPressSweep(pressed, isDark)`（`GlassPressSweep.kt`）：
- 按下 300ms 扫过（FastOutSlowIn），松手 140ms 淡掉。
- 亮带宽度 `w × 0.34`，从左外侧扫到右外侧。
- 峰值亮度：浅色 **0.30** / 深色 **0.16**——再高会在胶囊上扫出白杠。
- `if (p > 0.004f && p < 0.996f)` 才画，静止零开销、不污染截图基线。
- ★lambda 用 `remember(isDark)` 固定、进度在 draw 阶段读——否则每帧换实例 → invalidateDrawCache → 重建 RenderEffect。

## 底栏本体 / 胶囊 / 悬浮钮配方（★全部走 `liquidGlassSurface`）

### 底栏本体（`AppChrome.kt:501`，库实现，不是自绘）

| 参数 | 实际值 |
|---|---|
| corner / refract | 26 / **22f** |
| depth | **true**（体积弯折，中间也跟着弯） |
| refractAmount | -1（走自动公式 band×1.1） |
| frost | **0.06 / 0.08**（浅/深，只留毛感；糊涂重了折射细节被抹平） |
| veilAlpha | **0**（白膜归零——上一版 0.30 把玻璃变成磨砂亚克力，方向反了） |
| tint / tintAlpha | `#DCE6FF`（深 `#9FB4E8`）/ 0.015 |
| chromatic | true（底栏招牌，打开） |
| edgeWidth / showShadow | 0.42 / false |
| exported | `barBd`（导出给胶囊采样） |

### 悬浮添加钮（`AppChrome.kt:455`）

refract 12 / depth true / frost 0.06 / veilAlpha 0.24（深 0.30）/ corner 26 / edgeWidth 0.4 / showShadow false。

### 胶囊（`AppChrome.kt:736`，库实现 + layerBlock）

| 参数 | 实际值 |
|---|---|
| 缩放 | **1.5417** via `layerBlock`（见 `bottom-bar-motion.md`） |
| refract / refractAmount / depth | 14f / 3.5f / **false** |
| frost / chromatic / grain | 0 / false / false |
| veilAlpha / tint / tintAlpha | 0.10 / 浅 `#E3EBFF` 深 `#8FA6DC` / 0.05 |
| corner / edgeWidth / showShadow | 24 / 0.42dp / false |
| onDrawFront | rememberPressSweep |
| 彩边 | 仅按下挂 GLASS_RIM_CHROMA_AGSL |

历史自绘 `glassBar` / 胶囊（`clipPath`、0.5px 尺寸保护、填充亮带）已全部废弃，见 `glass-implementations.md` 第六节。

## 平面按钮配方（`glassStatic(flat=true)`）

| 状态 | 白膜不透明度 |
|---|---|
| 禁用 | 0.06 |
| 默认 | 0.10 |
| 主操作 strong | 0.16 |
| 按下 | 0.20 |

描边（两次加深后）：普通按钮 `#0F172A × 0.30`（浅）/ `White × 0.34`（深），1dp。

语义三态：

| 态 | 底 | 边 |
|---|---|---|
| 危险 danger | `#FEE2E2 × 0.45`（深 `#460F14 × 0.20`） | `#DC2626 × 0.9` |
| 实心危险 | `#EF4444 × 0.85` | 红 0.95 + 白字 |
| 正向 positive | `#16A34A × 0.16` | 绿 0.5 |

## `glassPanel`（分组框，1:1 搬 Web `.glass-panel`）

```css
background: rgba(255,255,255,0.05);
border: 1px solid rgba(255,255,255,0.11);
border-radius: 20px;
box-shadow: 0 4px 24px rgba(0,0,0,0.02);
```
深色：`rgba(15,23,42,0.06)` + border `rgba(255,255,255,0.04)`。靠边框和极轻阴影成形，"若隐若现的框"。

## 顶栏参数（★2026-12-13 实测，注释里的旧值已过期）

- 真模糊 **22dp**（8dp 还能看出字影）
- 白膜峰值 **0.26 浅 / 0.34 深**（源码 `peak = if (dark) 0.34f else 0.26f`）——旧注释写 0.30/0.16 已过期
- 玻璃铺到屏幕最顶（含状态栏），不留接缝
- 总高 **56dp = 实体 42 + 羽化 14**（源码常量 `TopBarRowHeight=42.dp` / `TopBarFeather=14.dp`）——旧注释留着"50+22=68"和"标题 22sp/行高46"都是历史值；实际标题 20sp
- ★本项目注释常留多个历史版本，**以实际常量/实参为准**

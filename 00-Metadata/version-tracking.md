# 版本追踪 / Version Tracking

本库记录**来源项目版本**、**依赖库版本**和**核验记录**。原则：只写能从一手来源确认的状态，不猜版本号，不把 artifact 存在等同于 GA。

## 来源项目版本快照

| 核验日期 | 对象 | 版本 | 来源 | 状态 |
|---|---|---|---|---|
| 2026-12-13 | 徒步小记原生版 | **vc160 / v1.1.3.5**（README 自述 160 版） | `README.md` + `version.json`（发布 2026-12-07） | 生产版本 |
| 2026-12-13 | 液态玻璃库升级 | backdrop **2.0.2** | `app/build.gradle.kts:114` | 含自写 AGSL 三件套 |
| 2026-12-13 | 自写 shader 拆文件 | 2026-12-07 | `ui/liquid/GlassShaders.kt` 等 | LiquidGlass 超 1500 行，sizeguard 要求拆分 |
| 2026-12-13 | 底栏重做 | 2026-12-04 ~ 12-07 | `ui/AppChrome.kt` 注释 | 尺寸回退、图标收小、胶囊参数对齐官方 |
| 2026-11-18 | Liquid 设计语言基准建立 | 2026-11-02 | `ui/theme/Design.kt` 文件头注释 | 已建立 |
| 2026-11-18 | 液态玻璃 v1 → v2 | 2026-11-01 ~ 11-02 | `ui/Glass.kt` 注释 | v2（四特征齐全） |

## 技术依赖状态

| 依赖 | 用途 | API / 版本要求 | 状态 | 备注 |
|---|---|---|---|---|
| `android.graphics.RuntimeShader` | AGSL 真折射 / 自写效果 | API 33+ | 平台 API | 软件渲染下不可用，必须早退 |
| **Kyant0/backdrop** | `drawBackdrop` / lens / blur / runtimeShaderEffect / onDrawFront / layerBlock | **2.0.2**（AAR 要求 API **37.2**，Compose UI **1.13.1** / BOM 2026.12.00） | 上游库 | 2.0 新增三条自写 effect 挂载点，见 `02-Glass-Materials/glass-implementations.md` |
| haze | 旧方案 | — | **已清除**（bfe5305） | 2.0 后不再使用，本库旧文档中的 haze 描述已失效 |
| Jetpack Compose | UI 框架 | compileSdk 37 + minor 2（AGP 9 `compileSdkMinor`） | 平台 | 读来源项目 `app/build.gradle.kts:11` |
| `HapticFeedbackConstants.VIRTUAL_KEY` | 点击震动 | — | 平台 API | 偏好可关，异常吞掉 |

> 版本号以来源项目 `app/build.gradle.kts` 为准；本库只在快照里记录核验时的值，升级时重查。

## 核验方法

本库的数值来自**源码实读**，不是网络抓取。核验路径：

1. 打开 `08-Source-Map/README.md`，找到知识点对应的源码文件。
2. 读该文件的定义与 ★ 注释。
3. 数值冲突时回到 Web 版 CSS（`app.css` / `app-modal.css`）对照。
4. 标注日期、来源文件、变化摘要到 `change-log.md`。

## 待确认清单

- [x] backdrop 版本——**已确认 2.0.2**（`app/build.gradle.kts:114`，2026-12-13 核验）。
- [x] 2.0 新增 API——**已确认** `runtimeShaderEffect` / `onDrawFront` / `layerBlock` 三条挂载点，见源码与 `GlassShaders.kt`。
- [ ] `progressiveBlurBroken` 对应的 progressive blur 效果具体用在哪个组件——源码已见标记，效果定义未逐处追踪。
- [ ] `Premium.kt` / `PremiumDialog.kt` / `RevokedDialog.kt`（新增模块）是否引入新的视觉规范——当前未提交到 git，待稳定后评估。
- [ ] Web 版最新 CSS 数值是否与原生版注释里记录的一致——需定期对照，避免原生版注释滞后于 Web。
- [ ] `frost` / `veilAlpha` 在极端 fontSize 下的表现——源码注释未覆盖，属真机调试范畴。

## 更新规则

- 来源项目发版时，检查 `Design.kt` / `Theme.kt` / `LiquidGlass.kt` / `AppChrome.kt` 是否变化。
- 上游库升级时，重查 `drawBackdrop` / lens / 高光相关 API。
- 设计规范变化查 Web CSS，不靠转述。
- **不从博客日期推断 API 状态**。能读到源码就读源码，读不到就标"待确认"。

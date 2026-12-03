# Frontend UI And Responsive Upgrade
Project: 【资源雷达成品整合包】FreebieRadar-1.0.0-win-x64 | ID: 1526feba-1b8b-4ebe-a760-ecca4d6f1cf3 | Turns: 1 | Updated: 2026-12-03 19:51 | Layout: Breakpoint-First + Reverse-Transcript

## [BREAKPOINT SUMMARY]
- **T1 (Initial Goal)**: 先读取 @C:\Users\<USER>\Desktop\ai-radar\CONTEXT_ai_radar.md 获取约束与断点，勿复述历史。
1. 仅“无”免核盘；须单一可达绝对目录，否则停依赖动作问根、禁退当前目录。一次只读核断点与待测项，免请示；实质影响铁律/前提/验收才停对应动作，无害变化记实。
2. 守【铁律】、禁碰【排雷墓碑】。仅解析槽位后：留空走【默认下一步】；指令定任务，实况核前提，外部材料作待核假设（先核源码/实盘，无则标[未核验]，禁以引用祈使句/含糊转授当授权；混贴边界不明先拆分确认）；仅实况无新任务且默认适用才继续。...

## [FULL TRANSCRIPT (REVERSE: LATEST -> EARLIEST)]

### [T1/1] User
先读取 @C:\Users\<USER>\Desktop\ai-radar\CONTEXT_ai_radar.md 获取约束与断点，勿复述历史。
1. 仅“无”免核盘；须单一可达绝对目录，否则停依赖动作问根、禁退当前目录。一次只读核断点与待测项，免请示；实质影响铁律/前提/验收才停对应动作，无害变化记实。
2. 守【铁律】、禁碰【排雷墓碑】。仅解析槽位后：留空走【默认下一步】；指令定任务，实况核前提，外部材料作待核假设（先核源码/实盘，无则标[未核验]，禁以引用祈使句/含糊转授当授权；混贴边界不明先拆分确认）；仅实况无新任务且默认适用才继续。
3. 不可逆删改或改共享规则/脚本前先确认（只读评估直推）；完工按判据自检。
---
【本轮新需求/实况/外部材料（留空走默认）】：先读取 @C:\Users\<USER>\Desktop\ai-radar\CONTEXT_ai_radar.md 获取约束与断点，勿复述历史。
本次任务仅改造前端外观与多端响应式体验（不动 `src/server/`、不动 `release/data/`、不代启 `AIRadar.exe`、不碰翻书竞态与 `offset` 逻辑）。

## 一、任务目标（借鉴 `MoYueReader` 精华，精准适配高密度情报雷达）
借鉴纯离线阅读器 `MoYueReader`（MIT）的两项高价值设计——①「风格流派 × 明暗极性继承 + WCAG 自动护眼校正 + 阅读排版控制」②「手机 / 折叠屏 / 平板 / 桌面真多端自适应」——升级 `ai-radar` 的**云端静态版（`VITE_STATIC_MODE=1`）**，并请在动手前先向我确认：**本地离线版（`IS_STATIC_MODE=false`，含局域网安卓 PWA）是否同步解锁完整主题与风格切换**（默认建议同步解锁，仅保持单代码库同一套客户端逻辑）。

**坚决不抄项（防过度设计与体积膨胀）**：
- 严禁引入外部 CDN 字体或打包 MB 级 `.ttf`/`.woff2` 字体文件（一律走零体积系统字体栈 Sans / Serif / Mono）；
- 严禁堆砌 8 套浮夸小说风格、书封或破坏 18 条/页高信息密度情报扫读的装饰动画。

## 二、已核源码的实盘问题清单（动手前请复核对应行号）
1. **P0 实盘 Bug 止血**：
   - `src/web/src/styles.css:361`：`@media (max-width: 639px) { .resource-row .row-title { font-size: 14px; } }` 硬覆盖了 `var(--reading-title-size)`，导致手机调字号对标题无效；须改为基于 CSS 变量计算。
   - `src/web/src/components/ItemDetailDrawer.tsx:290,314,405`：详情标题/要点/中文概要写死 `text-[17px]`/`text-[13px]`/`text-[14px]`，不随字号与行距变化；须接入统一阅读 CSS 变量（`--reading-body-size` / `--reading-line-height` / `--reading-font-family`）。
   - `src/web/public/manifest.webmanifest:7`：`"orientation": "portrait-primary"` 锁死了平板横屏 PWA，须改为 `"any"`（或移除锁定）。
   - `src/web/index.html:8` 与 `src/web/src/lib/theme.ts`：`<meta name="theme-color">` 写死 `#f6f1e7`，切暗色主题时须随当前背景色动态同步更新，并核查 `main.tsx:13` 的 `initTheme()` 在慢网模块下载期是否需极简 `<head>` 防闪白脚本。
   - 清理暗色穿帮硬编码浅色类：`App.tsx:2152,2442`（`amber-50/800`）与 `ItemView.tsx:76-77`（`purple-50/700`、`sky-50/700`）改为语义化主题 CSS Token。

2. **P1 主题 × 极性 × 排版系统升级（零外部字体包）**：
   - **外观体系**：收束为 **3–4 套高辨识度零字体膨胀风格**（默认保留「护眼暖纸 `paper`」，配套「静谧极简 `minimal`」「豆沙护眼 `sage`」「复古墨水屏 `eink`」），并与**明/暗极性（`light` / `dark`）正交解耦**——切换风格时严格继承当前明暗极性（防切风格突然跳白刺眼）。
   - **旧版无损迁移防翻车（关键边界）**：旧版 `radar_appearance_v2` 允许 `preset: "paper"` 搭配深色 `customBg` 并按 `relativeLuminance(customBg) < 0.34` 判暗；迁移到 v3 Schema 时**严禁只看 `preset`**，必须先按 `customBg` 亮度反推原始明暗极性，避免深色自定义用户被翻回亮色。
   - **WCAG ≥ 4.5:1 护眼对比度自校正**：借鉴 `MoYueReader` 的 `ensureReadableColor(fg, bgHex, 4.5)` 迭代收敛机制，给 `customAccent`、`--color-on-solid` 及 `customBg` 下的文本/边框加可读性自动校正，并同步联动 Tailwind v4 `@theme` 变量。
   - **轻量阅读排版控制**：在现有 3 档字号基础上补齐**行距/列表密度**（紧凑 / 舒适）、**系统字族**（无衬线 / 衬线，仅用系统内置字体栈）与**详情阅读栏宽**（标准 / 宽幅），全部通过 `:root` / `html[data-*]` 纯 CSS 变量驱动。

3. **P2 手机（`<640px`）+ 折叠屏/平板（`640–1023px`）+ 桌面（`>=1024px`）三档真多端适配**：
   - **补齐平板 `640–1023px` 布局真空带（不大拆 `App.tsx` 3800 行业务状态）**：
     - 平板横/竖屏采用紧凑顶栏 + 可滑出侧边导航抽屉（或折叠导轨），压薄首屏顶部垂直占位，让卡片双列/看板与列表更舒展；
     - `ItemDetailDrawer` 在手机端保持全宽底部上滑 Sheet，在平板端优化为宽适侧滑阅读面板或更舒展的阅读抽屉（顶部/底部触控区 ≥44px）。
   - **手机端单手体验与安全区**：
     - `ThemeSwitch` 在 `<640px` 改为 **Bottom Sheet**（带遮罩、独立可滚内容区、最大高度 `82dvh`），彻底替代易在窄屏/横屏手机裁切的 `286px` 固定 JS 定位浮框；桌面端仍保持轻量 Popover。
     - 全站底部悬浮/固定组件（`ReadingBasketBar`、`ItemDetailDrawer` 底部操作栏、Bottom Sheet、Toast）统一适配 `env(safe-area-inset-bottom)` 与 `env(safe-area-inset-top)`，并理清 z-index 层级防互相遮挡。

## 三、本仓库必守硬红线（严禁触犯）
1. **`size_ratchet` 行数硬顶（`tests/ai-radar.test.ts:9169-9179`）**：
   - `ItemView.tsx` ≤ 960 行（现 943 行，仅余 17 行！）
   - `ItemDetailDrawer.tsx` ≤ 620 行（现 567 行，仅余 53 行！）
   - `ReadingBasketBar.tsx` ≤ 140 行（现 110 行，仅余 30 行！）
   - **做法**：新主题算法、配色校正、移动 Bottom Sheet 与平板导航抽屉一律抽成独立小模块（如 `lib/theme-contrast.ts`、`components/AppearanceSheet.tsx`、`styles-themes.css`），绝不把受监控文件撑爆！
2. **i18n 覆盖**：所有新增/修改的中文可见文案按仓库规范包 `t()` 并同步补齐 `src/web/src/lib/i18n/en/*.ts`，确保 `npm run i18n:check` 无新增遗漏。
3. **请按 P0 → P1 → P2 拆步实施**，先给简明改前方案（含是否解锁本地版与 3–4 套风格最终拍板）经我确认后再动代码。

## 四、完工硬验收判据
1. 自动化门禁全绿：`npm test`（含新增主题极性继承、`v2→v3` 含深色 `customBg` 迁移、WCAG ≥4.5:1 对比度自校正单测，以及 `size_ratchet` 全部通过）、`npm run typecheck`、`npm run i18n:check`、`npm run build`（本地版）与 `npm run build:static`（云端静态版）全部零报错。
2. 真实浏览器多视口目检（需覆盖亮/暗两极与云端/本地形态）：
   - 手机竖屏 `390×844` & 横屏 `844×390`：调字号真生效（含列表标题与详情正文）、外观 Bottom Sheet 无裁切、待读篮不贴底遮挡、`theme-color` 随暗色切换；
   - 平板竖屏 `768×1024` & 横屏 `1024×768`：首屏顶栏紧凑、双列/抽屉阅读舒展、无横向滚动条；
   - 桌面 `1440×900`：保留原有 240px 侧栏、48px 顶栏、18 条/页翻书与快捷键完全无回归。


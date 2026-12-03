# Frontend UI And Responsive Upgrade
Project: 【资源雷达成品整合包】FreebieRadar-1.0.0-win-x64 | ID: 1526feba-1b8b-4ebe-a760-ecca4d6f1cf3 | Turns: 6 | Updated: 2026-12-03 20:17 | Layout: Breakpoint-First + Reverse-Transcript

## [BREAKPOINT SUMMARY]
- **T1 (Initial Goal)**: 先读取 @C:\Users\<USER>\Desktop\ai-radar\CONTEXT_ai_radar.md 获取约束与断点，勿复述历史。
1. 仅“无”免核盘；须单一可达绝对目录，否则停依赖动作问根、禁退当前目录。一次只读核断点与待测项，免请示；实质影响铁律/前提/验收才停对应动作，无害变化记实。
2. 守【铁律】、禁碰【排雷墓碑】。仅解析槽位后：留空走【默认下一步】；指令定任务，实况核前提，外部材料作待核假设（先核源码/实盘，无则标[未核验]，禁以引用祈使句/含糊转授当授权；混贴边界不明先拆分确认）；仅实况无新任务且默认适用才继续。...
- **T3 (Latest User)**: 都按照你的来把
- **T4-T6 (Latest Breakpoint Tail)**:
自动化门禁已全绿（`npm test` 86/86、`tsc --noEmit` 0 错、新增/改动文件 i18n 100% 覆盖、双形态 Vite 构建零报错），正在通过真实浏览器对手机/平板/桌面 5 组视口及亮/暗双极性做实机目检。

实机目检在手机竖/横屏与平板竖屏全部通过，同时拦截出桌面端（`>=1024px`）侧栏遗漏 `lg:w-[240px]` 的回归；已即时修复并补入回归断言，正在完成双形态重编后复测 `1024×768` 与 `1440×900`。

已发起 `1024×768`、`1440×900` 及本地版手机端复测，等待浏览器回传实测结果。

## [FULL TRANSCRIPT (REVERSE: LATEST -> EARLIEST)]

### [T6/6] Antigravity Assistant
已发起 `1024×768`、`1440×900` 及本地版手机端复测，等待浏览器回传实测结果。

### [T5/6] Antigravity Assistant
实机目检在手机竖/横屏与平板竖屏全部通过，同时拦截出桌面端（`>=1024px`）侧栏遗漏 `lg:w-[240px]` 的回归；已即时修复并补入回归断言，正在完成双形态重编后复测 `1024×768` 与 `1440×900`。

### [T4/6] Antigravity Assistant
自动化门禁已全绿（`npm test` 86/86、`tsc --noEmit` 0 错、新增/改动文件 i18n 100% 覆盖、双形态 Vite 构建零报错），正在通过真实浏览器对手机/平板/桌面 5 组视口及亮/暗双极性做实机目检。

### [T3/6] User
都按照你的来把

### [T2/6] Antigravity Assistant
已完成 `CONTEXT_ai_radar.md` 与前端目标源码的只读核盘（不动 `src/server/`、`release/data/`、不代启 `AIRadar.exe`、不碰翻书竞态与 `offset` 逻辑）。先汇报**实测复核差异**与**改前方案**，确认后按 `P0 → P1 → P2` 推进。

---

### 一、实盘复核结果（含顺带扫出的 5 处遗漏点）

你清单中的问题均已核实，同时补充发现几处行号修正与暗色/排版漏网点：

| 文件与实测位置 | 实测现状 | 顺带补修内容 |
| :--- | :--- | :--- |
| `manifest.webmanifest` | `"orientation": "portrait-primary"` 在**第 8 行**（非第 7 行） | 改为 `"any"` 解除平板横屏锁 |
| `styles.css` | 手机 `@media (max-width: 639px)` 硬写 `font-size: 14px` | 改为基于 `var(--reading-title-size)` 计算 |
| `ItemView.tsx`（943/960 行） | 除 `L76-77` 外，还有 `L84-85`（`text-purple-700`/`text-sky-700`）、`L385` 与 `L719`（破格推荐 `amber-50/800`）、`L780` 与 `L815`（卡片视图标题/摘要硬写 `14px`/`13px`，未随字号变） | 原地替换语义类与 CSS 变量，**净增 0 行**守住 `960` 红线 |
| `ItemDetailDrawer.tsx`（567/620 行） | 除 `L290`/`314`/`405` 外，`L446`（摘要）与 `L457`（正文快照）也写死 `text-[13px]` | 全部改用统一 `.reader-*` CSS 类接入字号/行距/系统字族变量，几乎不增行 |
| `App.tsx` / `#L2442-L2447` | 除 `L2152`/`L2442` 外，`L2447` 还有 `text-amber-600`；另在 `1024px` 宽度下桌面顶栏右侧按钮略挤 | 统一改为语义告警 Token（`code` 或新增 `--color-warn-*`），`1024–1279px` 顶栏次要按钮紧凑防挤 |
| `MobileSyncCard.tsx` / `PublicShareCard.tsx` | 二维码区为保证扫码率保留 `bg-white`，但下方提示字用 `text-ink-600`，暗色下会变成浅灰字贴白底导致看不清 | 保留二维码白底，将白底内小字固定深墨色（或移出白框） |
| `scripts/i18n-check.mjs` | 实测当前仓库全量基线已有 **524 条历史未覆盖中文**（覆盖率 57.3%，全量退出码为 1） | 保证本轮所有**新增及改动文件** 100% 包 `t()` 并补全英文词典，确保 `i18n:check` 未覆盖总数**只降不升**（零新增遗漏） |

---

### 二、分步实施规划（`P0 → P1 → P2`）

#### 模块拆分（严守 `size_ratchet`，绝不撑爆受监控文件）
- **新增纯算法模块** `src/web/src/lib/theme-contrast.ts`：WCAG 2.1 亮度/对比度计算、`ensureReadableColor(fg, bg, minRatio)`（HSL 明度单调二分 ≤14 步，无解时黑白兜底，杜绝死循环与低对比），以及 `v2 → v3` 无损迁移纯函数（可在 Node 单测中直接跑断言，不依赖浏览器 DOM）。
- **新增样式层** `src/web/src/styles-themes.css`（由 `styles.css` `@import`）：集中放 4 套风格 × 亮/暗 8 组色板、阅读字号/行距/系统字族/栏宽变量、`.reader-*` 样式与三端响应式规则。
- **新增组件**：
  - `src/web/src/components/AppearanceSheet.tsx`：手机 `<640px` 为带遮罩与安全区的 Bottom Sheet（`max-h-[82dvh]`、内部独立滚动）；`>=640px` 仍为轻量浮动 Popover。`ThemeSwitch.tsx` 瘦身为触发按钮与壳层。
  - `src/web/src/components/TabletNavDrawer.tsx`：平板 `640–1023px` 从左侧滑出的导航抽屉（承载完整纵列导航、快捷视图与 `SourcePanel`），支持遮罩点击与 `Esc` 关闭，**无需大拆 `App.tsx` 状态**。

#### P0：止血修复 + 防闪白
1. 修复 `styles.css`、`ItemView.tsx`、`ItemDetailDrawer.tsx` 写死字号问题；`manifest.webmanifest` 改为 `"any"`。
2. 清理全部暗色穿帮硬编码色（`App.tsx`、`ItemView.tsx`、`MobileSyncCard.tsx`/`PublicShareCard.tsx` 二维码提示字）。
3. `index.html` `<head>` 加入约 25 行极简零依赖防闪白脚本（读取 `v3`，兼容回退 `v2` 并按 `customBg` 亮度 `< 0.34` 判暗），首帧前同步 `data-style`/`data-polarity`、底色与 `<meta name="theme-color">`，React 挂载后再由 `initTheme()` 接管完整 WCAG 校正。

#### P1：主题 × 极性 × WCAG 自动校正 × 零字体包排版
1. **风格与明暗极性正交（`radar_appearance_v3`）**：
   - `style`: `"paper" | "minimal" | "sage" | "eink"`；`polarity`: `"light" | "dark"`。
   - **极性继承**：切换风格严格保留当前 `polarity`（暗色下换风格不会突然跳白）；手动切 `light ↔ dark` 时清掉与新极性冲突的 `customBg`。
   - **旧版 `v2 → v3` 无损迁移**：**先判 `customBg`**（若合法且 `relativeLuminance < 0.34` → `dark`，否则 `light`），无 `customBg` 时再看 `preset`（`slate → minimal + dark`，`paper/sage → 同名 + light`）。
2. **WCAG ≥ 4.5:1 自动校正**（为何拆分校验：文字强调色和按钮底色诉求不同——例如选亮黄做强调色，文字直接用亮黄会看不清，按钮底色配白字也看不清）：
   - `--color-accent`（文字/链接）：对当前背景底色执行 `ensureReadableColor(rawAccent, surfaceBg, 4.5)`；
   - `--color-solid` / `--color-on-solid`（实心按钮）：保留用户所选主色作底色，自动选高对比前景色（黑/白），若中灰/中亮色两边都不足 4.5:1 则微调按钮底色明度直至达标；
   - `customBg` 下同步校验 `--color-ink-950/900/700/600/500`（≥ 4.5:1）与边界线 `--color-ink-300`（≥ 3:1）。
3. **轻排版控制（纯系统字体，0 外部字体文件）**：
   - 保留 3 档字号（紧凑 / 舒适 / 大字）；
   - 新增**行距与列表密度**（紧凑 / 舒适）、**系统字族**（无衬线 / 衬线，调用本地 `PingFang / Songti / Noto Serif / Georgia` 栈）、**详情栏宽**（标准 `740px` / 宽幅 `900px`）。
   - 同步更新 `CommandPalette` 主题切换与明暗切换快捷指令。

#### P2：手机 / 平板 / 桌面三档真适配 + 安全区与层级理顺
1. **平板 `640–1023px`（消灭顶部 ~380px 堆叠浪费）**：
   - 将原移动端多层堆叠顶区在 `640–1023px` 收敛为**单行紧凑 sticky 顶栏（~50px）**：`[☰ 导航抽屉]` + 品牌 + 内联紧凑搜索 + 快捷跳转 + 抓新/快照 + 外观 + 刷新，首屏立刻多让出 ~100px+ 内容高度。
   - `ItemDetailDrawer`：手机 `<640px` 全宽底部上滑 Sheet；平板 `640–1023px` 贴右侧滑出宽阅读面板（`min(var(--reading-drawer-width), 92vw)`，顶/底触控区 ≥44px）；桌面 `>=1024px` 保持居中大弹窗并支持标准/宽幅切换。
   - 放弃的方案：直接在 `640–1023px` 强塞常驻 200px 侧栏——竖屏 `768px` 会把正文区压成 `568px`，反而不如单行顶栏 + 侧滑抽屉让双列卡片/看板舒展。
2. **手机 `<640px` 单手与全面屏安全区**：
   - `ThemeSwitch` 改为 Bottom Sheet（`max-h-[82dvh]`、可滚内容区、底部安全区留白）。
   - `ReadingBasketBar`、`ItemDetailDrawer` 底栏、`AppearanceSheet`、`Toast` 统一适配 `env(safe-area-inset-bottom)`；顶栏与侧滑抽屉适配 `env(safe-area-inset-top)`。
3. **统一 `z-index` 层级表（零互遮）**：
   `FeedToolbar(15)` < 侧栏/平板顶栏`(30)` < 桌面顶栏/下拉菜单/`ReadingBasketBar(40)` < `TabletNavDrawer`/`ItemDetailDrawer`/业务弹窗`(50)` < `AppearanceSheet(60)` < `CommandPalette(70)` < `Toast(80)`（且待读篮出现时 Toast 自动上移避让）。
4. **桌面 `>=1024px` 零回归**：保留 240px 侧栏、48px 顶栏、18 条/页翻书与全部快捷键；`1024–1279px` 压缩顶栏次要按钮文案防止横屏平板挤压溢出。

---

### 三、动工前需你拍板的 2 个核心决策（外加 1 个布局偏好确认）

1. **本地离线版（`IS_STATIC_MODE=false`，含局域网安卓 PWA）是否同步解锁完整主题、明暗极性与排版切换？**
   - **推荐**：同步解锁（保持单代码库零分叉；默认仍是「护眼暖纸 · 亮色」不打扰原习惯，手机局域网 PWA 夜间也能切暗色和调排版）。
   - 备选：仅云端静态版解锁，本地版锁定暖纸亮色只开放排版。
2. **4 套零字体膨胀风格是否按以下方案拍板，还是删减为 3 套？**
   - `paper` 护眼暖纸（默认，暖米黄 / 暗色暖炭褐）
   - `minimal` 静谧极简（亮色柔雾冷灰白 / 暗色继承原 `slate` 护眼深灰，无缝承接老用户）
   - `sage` 豆沙护眼（亮色淡松绿 / 暗色深松夜读）
   - `eink` 复古墨水屏（亮色高对比冷纸墨黑 / 暗色反相纯墨高对比，低彩度专注扫读）
3. **（边界细节确认）平板 `640–1023px` 的 `ItemDetailDrawer`** 采用「右侧贴边滑出宽阅读面板」（像原生平板阅读器）还是沿用「居中弹窗」？

回复确认后（或直接回“按推荐开始”），我即按 `P0 → P1 → P2` 依次落盘，并完成全套单测、双形态构建与多视口真实浏览器目检。

### [T1/6] User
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


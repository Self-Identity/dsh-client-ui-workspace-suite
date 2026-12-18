# 变更记录

本项目遵循语义化版本；每个版本对应 `package.json` 的 `version`。

## 1.3.0 — 2026-12-19

适配 DSH `0.3.0-rc.4`（客户端升级后整包曾因 `engines.dsh` 只允许 `<0.3.0-0` 被跳过）。

### 适配

- **兼容声明**：`engines.dsh` 改为 `^0.3.0-rc.4`。0.2.x 客户端请继续用 1.2.6。
- **目录选择器后端**：0.2.3-alpha.3 / 0.3.0 起浏览器两套 surface 改为 web-app 组合里常驻注册的 Component Factory，自适应行只挂载它选中的 Host 后端。插件仍禁用 `directory-picker` 自适应行（桌面回环宿主会选 native，不能列目录），但 host 半区现在**只挂载** `@deepseek-ai/dsh-host-directory-picker-browse` 这一个 Host 后端，不再重复挂载 `@deepseek-ai/dsh-client-ui-directory-picker-browse`（0.3.0 已常驻注册它的 factories，重复挂载会重复注册）。
- **新增弹窗位**：占用 0.3.0 新增的 `workspace.picker.directoryFlow`（可复用工作区选择器 factory 的「添加工作区」流程），priority `-1`；另外两个 directoryFlow（侧边栏、会话首页）照旧。
- **已核对升级指南**（v0.2.2-rc.5 → v0.3.0-rc.4）：React 19、`useTheme` / responsive 标准 props、list / hoc / factory 行根、通用设置分组 slot、bundle 行包解析、`sessionPanelActivities` 等；本插件只使用 `react`、`dsh-client-store`、`dsh-client-ui-primitives` 与自有 slot / locale 注入，未使用 React 19 移除的 API，实测无报错。
- **测试**：`test-host` 只期望挂载 browse 后端；`test-manifest` 守护「不再挂 surface 包」；`smoke` 期望 8 个席位（含 `workspace.picker.directoryFlow`）。

### 验证

在 DSH `0.3.0-rc.4` 的隔离环境中加载真实 profile 与数据副本：浏览器半区 `apply-ok`，8 个席位注册、0 拒绝；「添加工作区」弹窗列出 C:–G: 驱动器，输入 `F:/plugins-for-dsh` 成功选中；工作区行「更多」菜单正常打开并锚定在按钮；工作区总览面板正常渲染；无控制台错误；host 半区无挂载告警。

## 1.2.6 — 2026-12-14

修复误把整个磁盘分区加为工作区、导致该盘下所有工作区被折叠成子项的问题，并从源头禁止磁盘根目录作为工作区。

### 修复

- **误加磁盘根目录的自动修复**：插件启动时扫描已注册工作区，若某个工作区的路径是磁盘分区根目录（如 `F:\`）且没有任何会话，就自动移除该条记录；原先折叠在它下面的工作区不再嵌套，恢复为各自独立的工作区。带会话的根目录工作区不会自动删除（避免丢失会话），留待手动处理。移除后侧边栏会提示移除了哪个路径。
- **添加工作区时禁止选择磁盘根目录**：选择弹窗中磁盘根目录的复选框禁用，单击只展开该盘；双击、回车、空格都不再选中它；路径输入框直接输入 `F:\` 会行内报错；提交前还有一道防御性校验。新增 `picker.boundaryHint` / `picker.error.root` 文案、`selectionStep` 的 `boundary` 规则以及 `boundaryWorkspaces` 纯函数与单测。

## 1.2.5 — 2026-12-11

修复工作区列表滚不动、大量工作区/会话不显示的问题。

### 修复

- **允许滚动链接**：0.2.2 起侧边栏把插槽内容整体放进宿主的滚动区（网格行 `max-content`），列表只是其中一段；插件自己的 `.dws-scroll` 仍带 `overscroll-behavior:contain`，鼠标滚轮在列表内滚完自身约 31px 的余量后被 `contain` 拦下，宿主滚动区收不到滚轮事件，后面的工作区/会话永远滚不出来。现在改为 `overscroll-behavior:auto`，列表滚到自身边界后把滚轮交给宿主滚动区，整棵工作区树都能滚到。
- **回归测试**：`tools/test-styles.mjs` 断言 `.dws-scroll` 不得使用 `overscroll-behavior:contain`。

## 1.2.4 — 2026-12-11

修复工作区列表最下方最后一条工作区/会话紧贴侧边栏底边、难以点击的问题。

### 修复

- **列表底部留白**：官方工作区列表的内容容器带 `padding-bottom:16px`，让最后一行能滚出侧边栏底边与 24px 渐隐区；本插件漏了这段留白，最后一行滚到底时正好贴住宿主滚动区的裁剪边。现在 `.dws-treeBody` 补上同样的 16px 底部留白，最后一行滚到底时停在底边上方，不再被裁切。
- **回归测试**：`tools/test-styles.mjs` 增加「树内容底部必须有 16px 留白」的规则守卫。

## 1.2.3 — 2026-11-27

修复「更多」菜单在鼠标移入菜单或点击菜单项时跳到窗口右下角的问题（1.2.2 的锚点迁移是必要但不充分的）。

### 修复

- **根因**：DSH 0.2.2 起宿主 `Menu` 用 CSS 锚点定位（`anchorRef`），列表跟随锚点元素。插件的「更多」按钮位于 `.dws-rowActions` 中，而该操作条只在行 `:hover` 时显示（`display:none` 于其他时刻）。鼠标从行移入弹层菜单时行失去 hover，锚点元素被隐藏 → `anchor()` 失效 → portal 列表按 CSS 回退到 `bottom:12px; right:12px`，即窗口右下角；此时点击会落空，菜单保持打开，看起来就是「瞬移」。
- **修复**：`RowMenu` 打开期间用 effect 把所在 `.dws-rowActions` 内联设为 `inline-flex`（并把行内时间隐藏，保持 hover 布局），关闭/卸载时恢复原值；另加 CSS 兜底 `.dws-rowActions:has(button[aria-expanded="true"]){display:inline-flex}` 与对应 `.dws-time` 隐藏规则。回退菜单路径同样受益（锚点在同一操作条内）。
- **回归测试**：`tools/test-styles.mjs` 新增「菜单打开时操作条必须保持渲染」的规则守卫；在完整 desktop 组合（23 个工作区、真实会话数据）的隔离环境中实测：模拟 hover 丢失后菜单保持锚定（228,399），强制隐藏锚点时可复现右下角回退（1284,744），恢复后回到锚点，点击菜单项可正常关闭。

## 1.2.2 — 2026-11-27

适配 `@deepseek-ai/dsh-desktop-runtime 0.2.2-rc.5` 的 Client UI 原语变更，修复「更多」菜单定位漂移。

### 修复

- **点击行菜单里的功能后，菜单异常跳到窗口右下角**：DSH 0.2.2 起 `@deepseek-ai/dsh-client-ui-primitives` 的 `Menu` 移除了 `getAnchorRect` 定位回调，改为 CSS 锚点定位（外部触发元素用 `anchorRef`，按坐标打开用 `anchorPoint`）。旧回调被静默忽略，portal 菜单失去锚点后按 CSS 回退到窗口右下角（`bottom:12px; right:12px`）。
  工作区行、会话行与总览页行的「更多」菜单现在把触发按钮的 ref 作为 `anchorRef` 传给宿主 `Menu`（与官方「复制 JSON」菜单同一写法：内联 `anchor` 元素 + `anchorRef`）；会话窗口的工作区菜单把 slot owner 提供的 `anchorRef` 直接传给 `Menu`（owner 缺失时退回空 ref，菜单保持隐藏，而不是跑到窗口角落）。插件自带的回退菜单仍用点击时测得的 rect 自行定位。
- **回归测试**：`tools/smoke.mjs` 的菜单定位断言从「每个 host Menu 都带 `getAnchorRect`」改为「每个 host Menu 都带 `anchorRef`」，并新增「不得再传已移除的 `getAnchorRect`」检查（当前 43 个 host Menu 全部通过）。

### 文档

- README（中/英）：兼容基线更新到 `0.2.2-rc.5`，补充 `Menu` 的 CSS 锚点契约与「菜单跑到右下角」的排查说明；安装示例版本更新到 1.2.2。

## 1.2.1 — 2026-11-07

适配 `@deepseek-ai/dsh-desktop-runtime 0.2.2-rc.1`：修复在运行中的客户端里启用本组合包时报
`(@deepseek-ai/dsh-host-directory-picker-browse): Error: service "directoryPicker" has been registered at <NativeDirectoryPicker>` 的问题。

### 修复

- **热启用失败（0.2.2 起）**：0.2.2 的 `directory-picker` 行改为自适应选择器（`dsh-host-directory-picker-auto`），它把 native 后端与表面作为**动态 Loader 条目**挂载，卸载是异步的。原实现把 browse 后端、browse 表面作为静态组合行插入；热启用时加载器同时创建新行并停用选择器行，browse 行抢在 native 卸载完成前注册同名 `ctx.directoryPicker`，于是启用被记为失败。
  现在 `cordis.patch.yml` 只保留「禁用 `directory-picker` + 插入本包一行」，browse 后端与 browse 表面改由本包 host 半区（`lib/index.js`）在 `ctx.directoryPicker` 服务空闲后用 `ctx.loader.create` 挂载——与出厂选择器挂载后端是同一机制。冷启动与热启用都不再撞车；挂载顺序为「后端 → 表面」，失败时回滚并降级（插件仍启用，列目录能力不可用）。
- **禁用/卸载时宿主崩溃**：0.2.2 在 effect 清理阶段读取已失效注入上下文里的 `loader` 服务会抛 `cannot get required service "loader" in inactive context`（实测会让 `dsh` 整体 fatal load failure）。现在挂载前先捕获服务引用与清理函数，禁用组合包可干净卸载，并恢复出厂的自适应选择器（系统目录对话框回归）。
- **兼容性声明**：README 的兼容表由 0.2.1-rc.2 更新为 0.2.2-rc.1，并补充目录选择 seam 在 0.2.2 的「后端子类 + 动态挂载」机制说明；排查章节补上旧版热启用失败的状态清理步骤。

### 工程

- `tools/test-host.mjs`：假上下文支持 `loader` 注入，并断言 browse 对按「`dsh-host-directory-picker-browse` → `dsh-client-ui-directory-picker-browse`」顺序挂载。
- `tools/test-manifest.mjs`：改为校验 host 半区确实通过 `loader.create` 挂载 browse 对，并禁止把 browse 后端重新写成静态组合行。
- 全量测试通过：manifest / styles / host / util / i18n / smoke；0.2.2-rc.1 真实运行时上验证了「带包冷启动」「无包启动后热启用」「启用后热禁用」三条路径的客户端模块名单。
- `tools/release.mjs`：构建产物新鲜度校验只比较 `src/*.js` 构建输入，`src/assets` 下的截图等非构建文件不再触发「`lib/client.js` 比 src 旧」的误报。

### 文档

- README（中/英）新增「效果展示 / Screenshots」：多级工作区列表、工作区选择窗口、工作区总览页三张实机截图（`src/assets/`，使用 GitHub raw 绝对地址，npm 页面同样可显示）。

## 1.2.0 — 2026-10-19

首个对外发布版本。功能内容如下；本版同时补齐了发布所需的工程与清单字段。

### 发布工程

- `package.json`：新增 `engines.dsh`（`>=0.2.1-rc.2 <0.3.0`）、版本 1.1.0 → **1.2.0**、`repository` / `homepage` / `bugs` / `author`；新增 `release:check` / `release:index` 脚本。
- `tools/release.mjs`：发布前校验（包名/SemVer/`private`/`engines.dsh`/`bundle.patch` 存在/构建产物是否比 `src/` 旧/`files` 含 `lib`/README+LICENSE/图标 ≤24 KiB）+ 生成「插件市场索引 format 1」条目（git 精确 commit 与 npm 两种来源）。
- `market/plugin-market.json`：可直接托管的索引（format 1），由 `--write` 合并维护旧版本条目。
- `docs/PUBLISH.md`：发版流程、索引托管、客户端添加索引、npm 发布与检查清单。

这一版把「工作区」从平铺列表整理成可浏览、可总览、可选对入口的四件套，并修掉一批长期存在的交互缺陷。

### 新增

- **选择弹窗 · 全新交互**：逐级浏览（单击展开、双击/复选框勾选）、**悬停行尾「＋」新建子文件夹**（就地命名，`Enter` 或点击别处即创建，空名不创建，同级重名行内提示）、**输入路径**（回车校验、默认全选、逐层展开并聚焦叶节点、只展开到该级）、**提交后「进入哪个工作区」**（只列刚确认的结构、完全展开、默认选根节点、可跳过）。
- **会话窗口工作区菜单（影子接管）**：只列**根级**工作区；选中含子工作区的项时先问用哪一个开始会话；「添加工作区」置顶并做强调样式。可在设置里关闭，恢复出厂菜单。
- **总览页 · 「依赖与环境」卡**：只读顶层（一次目录列举 + `package.json` / `tsconfig.json` / `Dockerfile` / `.nvmrc` 定点探测），展示包名与版本、包管理器、脚本/依赖数量、`engines`、工程配置是否存在。
- **设置页按模块分组**：功能模块（4 个开关）→ 选择弹窗 / 工作区列表 / 总览页 / 外观，并为每个选项补上说明。
- **滚动条宽度配置**：新增「外观 → 滚动条宽度」（4–20px，默认 **8px**），只作用于本插件的滚动区；取值链 `--suite-scrollbar-width` → 全局 `--dsh-scrollbar-width`（`dsh-client-ui-scrollbar-tuner`）→ 8px。
- **发布工程**：`LICENSE`、`.gitignore`、本变更记录；版本号 1.0.0 → 1.1.0。

### 变更

- **「未分组」改为独立分区**：列表末尾的未分组会话上方加一条主题**细分割线** + 小号小节标题（含数量徽标），不再画成一个像工作区、实际点不动、且蓝线易被读成选中态的行。
- **总览页顺序与文案**：「依赖与环境」卡移到「工作区与会话」**下方**（页序变为 会话树 → 依赖与环境 → README）；右上角按钮「刷新统计」改为「**刷新**」；探测标签去掉括号说明（「顶层文件探测」）；**检测不到 `package.json` 时不再显示说明行**（整行隐藏，卡里只留目录与探测）。
- **README 渲染改为插件自带的轻量 Markdown**（标题/列表/代码/表格/引用/分隔线/行内样式/链接；不注入 HTML、`javascript:` 链接不可点）。目标客户端版本没有出厂 `MarkdownText` 原语，之前退化成纯文本；设置页文案同步去掉「并按 GitHub 风格渲染」。
- **配置页开关按出厂规范重写**：36×20、2px 内缩、off 态用 `--dsw-alias-border-l3` 轨道 + `--dsw-alias-switch-thumb` 滑块、on 态 `--dsw-alias-brand-primary`、补 `:focus-visible` 焦点环——原来 off 态是近白轨道 + 白色滑块，在白卡上等于"消失"。
- **总览页自己承担滚动，滚动条与左侧列表同宽**：`.dws-page` 同时给 `flex:1 1 auto` 与 `height:100%`——插槽外框是 auto basis 的 flex 列时 `height:100%` 会退化成 auto，整页被宿主面板滚走，显示的是宿主那条（默认 ~15px）；现在页面始终填满面板、`overflow:hidden`，滚动条由 `.dws-pageBody` 绘制并使用同一个 `--suite-scrollbar-width`（默认 8px）。
- **README 卡底部留白**：渲染内容底部补 14px，最后一行不再贴住卡片下沿。
- **置顶后行的位移动画**：新增 FLIP 式动画——置顶/取消置顶（以及排序变化导致的移动）时，会话行从旧位置平滑滑到新位置（180ms，`cubic-bezier(.2,.7,.3,1)`），并尊重系统「减少动态效果」；只在实际顺序变化时测量，滚动过程中不会误触发。
- **总览页移除 Token 消耗趋势图**及其容器、7/30 天切换、`usageRange` 设置项与 `.dws-chart*` 样式；Token 仍以总量、按模型悬浮明细与每行徽标呈现。
- **移除工作区行「更多 → 工作区选择」入口**：原计划的「工作区重定位」放弃——宿主没有把已有会话移交给另一个工作区的 API（会话归属由创建时的 `cwd` 决定，`dsh-api-workspace-controller` 只提供工作区注册表、归档/置顶集合与会话排序）。选择弹窗因此**只剩「添加工作区」一个用途**，不再有"选择模式"。
- 选择弹窗**默认不预勾选**（两个「添加工作区」入口空白开始）。
- 缩进改为**三级相对关系**：工作区行每级 +22px（图标 16 + 间距 6，子级图标左沿对齐父级标题左沿）；会话行在自己的工作区基础上 +3px（根级会话保持 11px 不变）；轮次/更多行再 +6px。修掉了深层嵌套时会话跑到所属工作区左侧的问题。
- 选择弹窗的「系统选择框…」入口**暂时移除**（`browse` 后端没有 `pick`，两者在同一个服务位互斥）。

### 修复

- **总览页跳转渲染失败**：真实原因是 React #300——把内部持有 hook 的 `RowMenu` 当普通函数调用，导致 hook 数量随行数变化。改为 `E(RowMenu, {...})`，并加静态守卫（自动识别 hook 组件并禁止函数式调用）。
- **选择约束混乱**：兄弟文件夹被误判成「另一棵树」（弹窗确认还会清空已有选择），且盘符根下选两个文件夹会拉入整个盘符。规则抽成纯函数 `selectionStep` 并补单元测试；兄弟计入可比、共同父节点不越盘符边界、冲突弹窗按空集判定。
- **侧边栏「添加工作区」缺少进入窗口**：`isAddFlow` 改以显式 `mode` 判定（内联实例永远带 `ownCreate`，原判据把它误判成非添加流程）。
- **冷启动弹窗报 `directory listing unavailable`**：服务面在 apply 时可能尚未就绪且被永久缓存；现在服务面在首次使用时自愈（含实时 getter）。
- **归档 / 还原会话不生效**：列表调用的是 `services.archiveSession` / `unarchiveSession`，而服务面暴露的是 `archive` / `unarchive`，所以每次点击在被宿主看到之前就被拒了。已改用正确的方法名；另外宿主对**仍在运行**的会话会以 `workspace/session-active` 拒绝归档，现在会弹确认并在确认后带 `{ stopActivity: true }` 重试（与出厂行为一致）。
- **新会话入口「选择工作区」的子工作区列表倒序**（根 - 4 - 3 - 2 - 1）：原来直接沿用宿主投影顺序；改为**自然路径序**（根在前，子级按路径段数字比较，`1,2,3,10` 不会错位），并抽出纯函数 `subtreeOfPath` / `comparePathNatural` 加单测。
- **删除工作区只删掉最深层一级**：改为多轮「重新读实时列表 → 由深到浅删除」直到干净，残留时提示。
- **悬停爬动标题只显示部分**：爬动时改用 `text-overflow: clip` + 右侧渐隐，并解除内层省略号。
- 弹窗内容区可滚动、底部按钮留白、路径输入框默认全选、失焦即创建子文件夹等交互收口。

### 后续迭代（未实施）

- **新会话入口的输入与预设模式记忆**：已核实宿主草稿是**按会话 id** 持久化（`localStorage["dsh.conversation.<sessionId>"] = { draft, view }`），新会话页没有 sessionId，所以离开即清空、预设模式同理。当前**暂不实施**：要么等宿主给新会话草稿一个稳定键，要么插件侧做 DOM 观察（依赖宿主结构，预设模式恢复需合成事件）。细节与取舍见 README「后续迭代考虑」。

### 工程

- 九项校验新增：hook 放置守卫、（选择规则）单元断言、缩进阶梯断言、选择弹窗 add 流程断言。
- 对齐宿主 **`@deepseek-ai/dsh-desktop-runtime 0.2.1-rc.1`**：重新解包 `app.asar` 核对种子词、插槽 id、组合行、原语、服务方法，未发现需要改代码的破坏性变更。

## 1.0.0 — 2026-10

- 首个可用版本：资源管理器式选择弹窗、多级工作区树与折叠、工作区总览页（Token 趋势图、会话树、轮次跳转、README）。

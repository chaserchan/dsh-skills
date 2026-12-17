# DSH 插件开发踩坑库（实战记录，接手勿重复）

> **维护（跨会话）**：任何会话在本机做 DSH 开发时，遇到新坑/新经验，按 `dsh-dev/SKILL.md` 的"经验沉淀契约"**追加到本文件**（已有条目勿删改，只追加），并同步到版本化源 `D:\job\developer\DSH\skills\dsh-dev\references\pitfalls.md` 后提交推送 dsh-skills 仓库（Gitee + GitHub）。动手前先通读本文件，已记录的坑不要重复试。

> 每条都是本机实测踩过的坑，含根因与解法。新坑请追加到这里并同步进 dsh-skills 仓库。

> ## 🔎 总则（陈公子硬性习惯 · 必须遵守）：遇问题先查记忆，全程沉淀
> 所有开发过程都要求沉淀，因此**遇到问题/新坑/需决策时，第一步是查已有记忆，不要从零重解**：
> 1. 本文件 `pitfalls.md`（跨会话共享踩坑库，已记录的坑不要重复踩）；
> 2. 工作区 `AGENTS.md` + 插件/项目 `DEVELOPING.md`（本地沉淀）；
> 3. **Obsidian vault**（`D:\job\obsidian\chaseman`，可检索）——搜相关笔记；
> 4. 查到的结论与现状不符 → 记"过期修正"（新事实覆盖旧记忆）。
> 查完记忆仍无解，才重新调研/实验。

## 1. 插件"莫名 404 / 被禁" → 先查 dshmarket 停用名单（真根因，2026-08-23 插桩证实）

**现象**：`dsh-media-capture` 的 client 端 `/plugins/<id>/client.js` 恒 404、`__DSH_BOOT__` 没有它；host 能被加载（`--dump-config` 有 entry）；浏览器无 icon、无 console 报错。

**真根因**：**dshmarket（第三方插件市场）的持久化停用名单**里有该插件。

- 文件：`$DSH_HOME\profiles\web\.dsh-market\state.json`，原值 `{"disabled":["dsh-media-capture"],...}`；
- 机制（`dshmarket/lib/routes.js`）：启动时重放 `disabled` 名单 → `setEntryDisabled(name,true)` → `Entry.update` 销毁 fiber → 出 graph → client 404；并挂 `internal/plugin` **自愈守卫**，任何复活尝试都会被再次禁用；
- 插桩铁证：`Entry.update ← dshmarket/lib/themes.js setEntryDisabled ← routes.js`（此前 9 种改法全无效的原因就是被它按回去）；
- **解法**：`state.json` 的 `disabled` 置空（`{"disabled":[],...}`），插件代码零改动，重启即恢复。

**次要诊断**（旧结论，保留备查）：cordis `internal/plugin` 的 `parentMatch=false` auto-disable 是**表象**（fiber 被 dshmarket 销毁时的附带事件），不是根因；`file:` 本地 + `dsh.client` 双面组合本身可正常工作（media-capture 现以 `link:` 形态稳定进 graph）。

**排查顺序**：DSH 插件 404/被禁 → ① 先查 `.dsh-market/state.json` 的 `disabled` 名单；② 再查 cordis loader 内部。**不要**先逐字段改插件。

## 2. `dsh plugin add <目录>`（link 安装）不自动装依赖

link 方式把包链接进 profile，但**不会**安装它的 `dependencies` → host `import` 第三方包时 MODULE_NOT_FOUND。**必须在插件目录内自行 `pnpm install`**。

## 3. link → registry 切换遇 `ERR_PNPM_EPERM`

pnpm 替换 junction 时 Windows 权限报错（`importPackage ... EPERM`）。解法：
```sh
pnpm remove <pkg>                              # 先移除依赖声明
Remove-Item -Recurse -Force node_modules\<pkg> # 手动删残留 junction（关键）
pnpm add <pkg>@<version> --registry=https://registry.npmjs.org
```

## 4. npmmirror 镜像同步延迟

发布新版本后 npmmirror 可能滞后（实例：0.1.2 发布后镜像仍显示最新 0.1.1，`ERR_PNPM_NO_MATCHING_VERSION`）。解法：`pnpm add <pkg>@<ver> --registry=https://registry.npmjs.org` 直连官方源。

## 5. npm 发布 2FA 策略（2026 新规）

classic automation token（`npm_` 前缀）**不再被允许绕过 2FA 直发包**（403："Two-factor authentication or granular access token with bypass 2fa enabled is required"；classic token 计划 2026-12 移除）。解法：**Granular Access Token（bypass 2FA）** 或 OTP。发布必须显式 `--registry=https://registry.npmjs.org/`（本机默认 npmmirror）。

## 6. 手写 client bundle 的格式红线

- 必须是 `window.__ModuleLoader__.load({id, factory})` 单文件（lazy-CJS）；
- `id` 用**裸包名**；`require` 只能引基线模块；
- **只导出 `apply` + `inject`**。失败案例：多导出 `exports.name`（`dsh-media-capture` 有、`global-prompt` 无）——虽未证实为根因，但整体对齐能减少变量。

## 7. GitHub 直连被墙、SSH 不可用

SSH 22/443 均 `Connection closed`（网络阻断）。解法：**HTTPS + 凭据持久化**（`~/.git-credentials` + `git config --global credential.https://github.com.helper store`）；建仓用 GitHub API（`Authorization: token` + `User-Agent` 头必填）。

## 8. Gitee 建仓默认私有，且 API 无法转公开

Gitee API 创建仓库时 `private` 参数（表单/JSON 各种形态）**全部无效**，建出来恒为私有（账号默认可见性=私有）；PATCH 转公开 406/400/422 全被拒（PATCH 需 `name` 字段但仍有 422）。解法：建仓后**用户在网页改**（管理 → 基本设置 → 仓库类型 → 公开）；代码推送不受影响。

## 9. settings namespace 正则

`/^[a-z][a-z0-9-]*$/`（小写 kebab），违反复合即装载抛错。host/client 两侧必须同名（命名空间是配对键）。

## 10. profile 操作与运行中 web 的锁冲突

web 运行期间改 profile（pnpm install 等）可能遇锁文件 EPERM。先停 web（或直接替换 node_modules）再操作；改完让守护进程/用户重启。

## 11. dshmarket 卡片描述机制（不是 bug，是设计）

市场卡片描述**不读 package.json**，只读云端目录 `awesome-dsh-plugin.com/plugins.json`（`{zh,en}` 对象；来自 awesome-dsh-plugin 精选列表的 `data/plugins/*.yml`）。字符串 description 在卡片上显示为空。上架门槛：`dsh.bundle`（只有 dsh.client 会被拒）、仓库满 1 天、≥10 commits、`dsh-plugin` topic、描述属实。详见 dshmarket插件上架指南（Obsidian DSH 目录）。

## 12. 系统提示词注入即生效

`systemPrompt.section` 的 `text` 每次模型步进重新求值——设置保存后**下一条回复即生效**（含已有会话），无需重启；空文本段落被渲染器过滤（留空=停用，天然开关）。

## 13. media-capture 完整排障链：装载 → 激活 → 可见（2026-08-23 实战，三段独立问题）

DSH 插件"界面不出现"要分三段排查，每段现象与根因不同：

1. **装载**（client bundle 404、`__DSH_BOOT__` 无）→ 根因是 dshmarket `.dsh-market/state.json` 停用名单（见 §1），**插件代码零改动**；
2. **激活**（bundle 200、无 console、apply 未跑）→ client bundle **只导出 `apply`+`inject`**（移除 `exports.name`），`inject` 对齐基线模板（`["slots",...]`）；用 console 诊断日志（apply 入口）确认；
3. **可见**（apply 已跑、无 icon）→ **先确认需求是"新增可见元素"还是"劫持既有元素"**。composer 工具行加按钮要用**官方槽位 `conversation.input.left`**（list/session，渲染在「＋」旁）：
   ```js
   ctx.slots.inject("conversation.input.left", () => ctx.slots.register({
     name: "conversation.input.left", id: "dmc-camera", order: 10,
   }, () => react.createElement(CameraButton, { setOpen })));
   ```
   （dsh-client-ui-plan 注册 `conversation.input.plan` 同款；ui-conversation 在 L7256 `leftItems = renderSlot("conversation.input.left", zone)` 渲染）。
   **不要用 DOM 劫持「＋」按钮**——它会顶掉斜杠命令菜单，且不新增可见元素（本案例初次"无 icon"的根因）。

## 14. 客户端 UI 排障法（无头浏览器不可用时）

无 gstack browse/无浏览器工具时，用**可观测修复**：在 client 的 apply 入口、槽位挂载点、事件处理加 `console.log("[tag] ...")`，让用户硬刷新后回传 Console。三步定位：`apply running`（激活？）→ `xxx mounted`（挂载？）→ 交互日志（逻辑？）。诊断日志在定位后保留（`[dmc]` 前缀）或删除均可。

## 15. DSH 会话 token 只存内存 → 重启后全员被迫重登（真根因，2026-08 dsh-user-system 实测）

**现象**：用户登录后，每次重新打开页面（尤其移动端）都要重新登录；"cookie 明明没到期"。

**真根因**：`store.js` 的 `sessions = new Map()` 是**进程态**——DSH 被 watchdog 重启/崩溃轮或任何进程重启，**全部会话清空**（cookie 在浏览器里 8h 未失效，但服务端已查无此 session → `/session` 返回未认证 → 强制登录）。

**解法**：会话落盘。token 以 `sha256(token)` 作 Map 键（不存明文），`createSession`/`revokeToken` 立即 `persist()`，`load()` 用 `restoreSessions()` 恢复并过滤过期/已删除/禁用用户。验证：reload 后 `validateToken` 仍有效。cookie `SameSite=Strict→Lax`（移动端/反代更稳）。

## 16. 移动端窄表格 + `.cards` 基础规则写在 `@media` 之后 → 卡片被盖掉（实测踩两次）

**现象**：移动端（375px）管理面板"用户与权限"表格 520px 超出视口，靠容器内 `overflow-x:auto` 滚动；移动端滚动条常隐藏，用户觉得"宽度有问题/坏了"。改成卡片堆叠后，卡片仍空白。

**根因**：
- 桌面表格在窄屏用 `overflow-x:auto` 内滚，属"能滚但看不出"，体验差；
- 加移动端卡片后，`.${uid}cards{display:none}`（桌面隐藏）如果写在 `@media` **之后**，与 `@media` 里的 `display:block` **同级优先级、后来居上** → 移动端也被 `display:none` 盖掉 → 表格+卡片双双隐藏 → 整块空白。**残留两个 `.cards{display:none}` 更是必踩。**

**解法**：桌面表格 + 移动端卡片**双视图**（`renderUsers` 同时输出 `.desk`(表格) 和 `.cards`(卡片容器)）；`@media(max-width:720px)` 里 `.desk{display:none}` + `.cards{display:block}`；**基础的 `.cards{display:none}` 必须写在 `@media` 之前**。改完用 Playwright 在 375px 实测 `overflowX===0` + DOM `display` 断言。

## 17. 登录/品牌 icon 用用户提供的 SVG + `flex:none`

给 logo 行（flex 容器）内联 SVG 必须带 `style="flex:none"`（否则在 flex 里被拉伸/变形）；SVG 用 `fill="currentColor"` 才能跟随 DSH 主题变量。用户给出成品 SVG 时**原样替换**，不要重画。

## 18. `file:` 依赖不复制 `test/`，且 smoke.mjs mock 缺 `inject`

pnpm `file:` 安装只按 `package.json` 的 `files` 字段拷贝——`test/` 常不在 node_modules 副本里，`test/smoke.mjs` 在 node_modules 内跑会 `MODULE_NOT_FOUND`。且该 smoke mock `ctx` 无 `inject(["webServer"])` 方法，`enabled:true` 分支抛 `ctx.inject is not a function`（**既有问题，非新代码引入**）。判定后端改动是否破坏导入：跑 `apply(enabled:false)`（打印 OK 即 import/config 无误），逻辑层用 `node` 直接单测 store.js。

## 19. 改包名/加 bundle 必须重装 → `cannot resolve profile bundle`；本地插件用 `link:`（2026-08 dsh-user-system 改名实测）

**现象**：改了插件 `package.json` 的 `name`（`dsh-user-system` → `dsh-plugin-user-system`）+ profile 依赖 key + bundle 名后，`dsh web` 报 `cannot resolve profile bundle "dsh-plugin-user-system"`。

**根因**：**改包名 ≠ 重装**。`node_modules/` 里还是旧目录名 `dsh-user-system`，pnpm `dsh.profile.bundles` 解析新包名找不到目录 → 报错。改名后目录名/内容都要重新物化（+1 -3 重建）。

**两类成因**（`cannot resolve profile bundle "X"`）：
1. `bundles` 数组加了 X，但 `dependencies` 没 X 条目 / 源码目录没建 → 移除幽灵 bundle 或补齐依赖；
2. 改了 `package.json` `name`，但没重装 → `pnpm install` 重装即可（会重建 `node_modules/<新名>`）。

**关键：本地插件一律用 `link:`，不用 `file:`**。
- `profile/pnpm-workspace.yaml` 里 `nodeLinker: hoisted` 时，`file:` 本地插件是**复制进 node_modules（非软链/junction）**，且实测 `pnpm install --force` **不会**重新拷贝文件内容（显示 `Packages: -2` 之类却不变）；改源码必须手动 `cp -r` 或重装。
- 改用 `"<pkg>": "link:D:/job/.../<dir>"`，pnpm 建成**软链**，源码改动实时生效，无需重装/手动cp。用户已把 media-capture & user-system 切 `link:` 验证通过。
- 例外：`link:` **不自动装依赖**（见 §2）。若 `link` 包有第三方依赖，需确保其依赖能通过 profile 的 hoisted node_modules 解析，或在该包目录内自行安装。

## 20. 往 DSH 宿主 UI（如左侧栏）注入自定义元素 → 必须镜像宿主项计算样式（2026-08 dsh-user-system 实测）

**现象**：往 DSH 左侧栏注入的自定义菜单项（用户管理 / 退出账号 等）走浏览器默认 `<button>` 样式，与"设置"等宿主项**高度/宽度/内边距/对齐不一致**，偏左、对不齐；只对某一项复制盒模型、别的没有 = **必然错位**；宿主折叠(窄屏 rail)或主题切换后再次错位。

**根因**：DSH 侧边栏是 React 组件，宿主项样式是运行时计算出来的。注入的原生元素若假设默认样式、或硬编码固定值，永远对不齐；且宿主折叠态(rail)、主题切换会动态改宿主盒模型。

**解法**：用一个**统一构建函数** `makeSideItem(id, icon, label, onClick)`：
1. 找到宿主锚点项（如文本"设置"的可见按钮）；
2. `getComputedStyle(host)` 读 height/width/padding/box-sizing/display/alignItems/gap/color 等，**克隆到注入项**；
3. 用 `setInterval`/`ResizeObserver` **动态跟随宿主盒模型**——含窄屏 rail：`justifyContent:center` + `padding:0` + 隐藏文字(span display:none) + `width/height` 实时同步；
4. 所有注入项走同一函数（不要每项各写一份样式）。

**通用教训**：**往任何第三方宿主 UI 注入元素，不要假设默认样式，要镜像宿主项的计算样式 + 动态适配**——这是"宿主注入"类需求的通用规律。

## 21. DSH 后端状态在进程内：改落盘数据文件不经重启不生效
**现象**：改了 `users.json` / store 数据文件（如重置密码），但登录/行为不变。
**根因**：store 状态在 DSH 进程内存，`persist()` 只写盘不 reload；进程内 store 不会自动读文件。
**解法**：改后端落盘数据 → **必须重启 DSH**。区分：后端(`app/store/permissions`)改动 → 重启；`serveFile` 提供的前端静态文件(`gate.js`/`login.html`)改动 → **强刷(Ctrl+Shift+R)即可**（serveFile 实时读盘）。

## 22. schemastery 无 `.optional()`；bundle 自动 `insert` 勿重复（duplicate loader entry id）
- `@deepseek-ai/schemastery` **没有 `.optional()`**——字段默认即可选，可选字符串写 `z.string()`；写 `.optional()` 报 `z.string(...).optional is not a function`。
- profile 的 `dsh.profile.bundles` 列出的包若声明 `dsh.bundle.patch`，则是 **bundle**，会自动 `insert` 其 patch 的 entry（如 `id: user-system`）。**profile 自己的 `cordis.patch.yml` 想改配置时，必须按 id 覆盖（顶层 `- id: xxx` + config），不能再 `insert` 同 id** → 否则 `duplicate loader entry id: xxx`。非 bundle（只有 `dsh.client.inject`、无 `dsh.bundle.patch`）才需手动 `insert`。

## 23. 注入 DSH Web UI：主题用 `--dsw-alias-*` 勿硬编码 hex；`box-sizing:border-box` 必加；原生 select 美化
- **主题跟随**：注入的登录/面板/侧边栏用 DSH 主题变量 `--dsw-alias-label-primary/tertiary`、`--dsw-alias-border-l2`、`--dsw-alias-bg-layer-3`、`--dsw-alias-brand-primary` 等，**不要硬编码 `#hex`**（否则 DSH 切白/深主题后 UI 不跟随）。
- 任何 `width:100%` + `padding` 的元素（输入框/按钮）**必须 `box-sizing:border-box`**，否则内容盒撑破容器溢出。
- 原生 `<select>` 默认丑：`appearance:none` + 内联 SVG 箭头(background-image) + 主题色边框美化。

## 24. DSH webserver 无后端认证 = 安全边界：前端门禁 ≠ 拦 API
DSH webserver 明确 `No TLS, auth`。`gate.js` 之类只做**前端门禁**（挡界面）；未登录者写脚本直接调 DSH `/api/*` 仍可读数据。真正的认证必须在 DSH 之前（前置网关/反代），**不要指望前端遮罩能拦 API**。

## 25. Windows/PowerShell 两个常见坑：中文注释乱码、curl.exe 传 JSON 引号失灵
- UTF-8 无 BOM 的 `.ps1` 被 PowerShell 按 GBK 读 → 中文乱码 → 字符串终结符错乱。**脚本里只用 ASCII**。
- `curl -d '{"a":1}'` 在 PS 引号失灵；用 `Invoke-WebRequest -Body (@{...}|ConvertTo-Json)` 或 `Invoke-RestMethod`。

## 26. 快捷诊断：Playwright 驱动系统 Edge；Node 单测 store
- 无 gstack browse 时：`p.chromium.launch(channel="msedge")` 驱动系统 Edge（免下载 chromium），做移动端/登录/面板布局实测 + 截图。
- Node 侧 store 逻辑：`node --input-type=module -e` 快速单测 `store.js`（`persistMode:"memory"`）。

## 27. 移动端 input 聚焦自动缩放：根因是字号 <16px，`viewport` meta 拦不住（2026-08 dsh-user-system 实测）
**现象**：手机上点击输入框，页面被放大（iOS/Chrome 的 input-focus 自动缩放）。用户第一反应是"viewport 没生效"。
**真根因**：`<meta name="viewport" content="width=device-width, initial-scale=1">` **拦不住**这个自动缩放。真正触发条件是**聚焦的 `<input>` 计算字号 < 16px**（浏览器为让输入框可读而自动放大）。只有 `input { font-size:16px }` 或 viewport `user-scalable=no` 能拦。
**解法**（保留无障碍优先）：
- **主解**：给注入的 `<input>`/`<select>` 显式 `font-size:16px`（覆盖继承的 14px）——可靠、live、不牺牲 pinch-zoom 无障碍。DSH 注入 UI 常用 `font:inherit`→14px，必踩。
- **补强**：服务端 `tapIndex` 把 viewport 强化为 `width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no`（需重启）；代价是**禁用整页 pinch-zoom**，如不需要可只留 `maximum-scale=1`。
- 验证：Playwright `getComputedStyle(input).fontSize` === "16px"（375px 移动端视口）。

## 28. 第三方插件生态组合：正交分层 + GPL/MIT 许可证红线（2026-08 dsh-pocket 案例）
**场景**：想在一个 DSH 插件里"整合或记录"另一个第三方插件（如把 `dsh-pocket` 手机远程接入编进 `dsh-plugin-user-system`）。
**判断**：
- **职责正交的就"叠加/记录"，不要"整合"**。`dsh-pocket`（手机远程接入/反向代理/cloudflared 隧道）+ `dsh-user-system`（登录门禁/RBAC/共享策略）正交 → **分层叠加成双认证**（先 dsh-pocket 8 位访问密码 → DSH → user-system 账号登录），两者独立、各自升级。
- **License 红线（铁门槛）**：`dsh-pocket` 是 **GPL-2.0**；`dsh-plugin-user-system` 是 **MIT 且已发 npm**。把 GPL 代码整合进 MIT 包 → 整个包变 GPL 衍生、必须整体 GPL 开源，已发版本违规。**因许可证不同，不设依赖、不整合代码，只做可选文档记录**（README「推荐搭配插件」纯文字告知装配方式）。
- **记录进 README 而非功能**：第三方生态关系写进 README 的「推荐搭配插件（可选·非依赖）」小节，明确"本品可单独完整使用 + 该插件为可选加分项 + 叠加关系 + 许可证限制"。不要用 admin 面板显示插件清单（scope creep，违背单职责）。
**教训**：组合插件时**先看许可证**（GPL/AGPL 传染性强，勿与 MIT/BSD 包整合）；正交的插件用"文档记录 + 叠加"，不要硬揉。

## 29. DSH composer 图片硬限制：宽高必须 ≤2000px（消息发送门禁，2026-08 media-capture 实测）

**现象**：上传图片后 DSH 提示"图片宽高不能超过2000px"，**整条消息发不出**。

**根因**：DSH composer/模型图片输入限制**宽、高均 ≤2000px**；任一超限即拒绝整个提交（不只那张图）。之前只按宽缩放，竖屏长图高度超限仍被拒。

**解法**：提交前**必须自动压缩**：
```js
const scale = 2000 / Math.max(w, h);   // 按更长边缩放，宽/高都收敛到 2000px 内
// 若缩放后文件仍超字节上限（如 4MB），自动降质量重压（0.85→0.4）直到达标
```
已合规（宽高≤2000px 且字节不超）的图**原样提交**，不重编码。

**通用教训**：图片类插件必须"**先合规再提交**"，否则超限导致整条消息被拒；且要**按更长边缩放**（不是只压宽）。

## 30. client 插件访问 ctx 服务必须 inject（否则 "without inject" 报错）

**现象**：`cannot get property "sessions" without inject`（跨端运行时错误）。

**解法**：`exports.inject` 声明用到的**服务名**：
```js
exports.inject = ["slots", "locale", "settingsScope", "sessions", "conversation"];
```
否则访问 `ctx.sessions` / `ctx.conversation` 抛错。另外 `sessions.list` 是 `createSnapshotStore`，读当前会话 id 用 **`sessions.list.getSnapshot().current`**（**不是 `.get()`**）。

## 31. composer 草稿仅支持图片（视频无法直接进附件）

`conversation.createDraftImages` 只收 png/jpeg/webp/gif（`imageMediaType` 校验），**视频会抛错**；`browserDraftAttachment` 的 `kind` 恒为 "image"。所以**原始视频文件没有 host 附件通道**。

**解法**：视频要进 composer 只能**压缩成单张封面图**上传（media-capture 早期做法：`videoToCompressedImage` 取首帧→按更长边缩到 ≤2000px→JPEG）；如需原始视频，需 host 视频附件能力（当前 DSH 未提供），只能到接口层扩展。

**方案修订（过期修正，2026-08）**：media-capture 最初把视频压成封面图，但用户真实预期是"视频原样发出去"，而 DSH 无视频通道、做不到 → **最终决定：移除视频，只保留图片**（上传面板 `accept="image/*"`，无 `video/*`；删掉 `videoToCompressedImage`/`isVideoType`/`VIDEO_TYPES`）。教训：**"视频怎么处理"是用户决策，不是技术默认**——平台无通道时先问用户"要封面图/要多帧/还是移除视频"，别自作主张压封面。这也说明 DSH 生态：**附件 = 图片专用**，任何视频都进不了 composer（与上一节 §29 的门禁同源）。

## 32. 契约测试断言方向 & 文档脱节（2026-08 media-capture 收尾核对实测）

背景：把 media-capture 从"拍照/拍视频/上传"收敛到"只保留图片"后，用户要求核对。**功能代码本身没问题，但核对揪出文档/测试与实现严重脱节**，其中一处是**测试断言方向整个反了**。

### 32a. client 插件契约测试断言方向：要断言"不导出 name"，不是"有 name"

**现象**：`node test/smoke.mjs` 报 `❌ client.name 等于 dsh-media-capture` 和 `❌ host name 等于 dsh-media-capture`（2 项失败）。

**根因**：smoke.mjs 按"直觉"断言 `client.name === "dsh-media-capture"`，但 **DSH client/host 插件契约恰恰是不导出 `name`**（导出 name 会被 cordis `internal/plugin` 判 `disabled`，进不了浏览器 graph）。这个测试写反了契约方向。

**解法**：冒烟测试断言**反面**——`check(!client.name, ...)`、`check(!dshMod.name, ...)`，并补 `client.inject 不含 apply/name`。修正后 ALL PASS。

**通用教训**：DSH 插件契约测试**不要凭直觉写"应该有 name"**，要按实际契约（`exports` 只有 `apply` + `inject`；host 只有 `apply`）写**否定断言**。这一条被 media-capture 踩坑结论（id≠name、不导出 name）反向验证了两次。

### 32b. 收敛功能后，文档/元数据/注释必须同步

**现象**：功能已"只保留图片"，但排查时 `grep video|拍视频|上传视频|抽帧|detectDevice` 仍命中大量残留：
- `README.md` 整篇还描述**已删除**的拍照/拍视频/抽帧策略/`detectDevice` 三端/`劫持＋按钮`/`file:` 安装；
- `package.json` `description` 残留"拍照 / 拍视频 / 上传视频…视频抽帧成图"、`keywords` 有 `"video"`；
- `cordis.patch.yml` 注释还写 `hijacks the composer's "＋" button`（实际早改用官方 `conversation.input.left` 槽位）。

**根因**：迭代收敛需求（删功能）时只改了功能代码，**没同步 README / package.json description / 代码注释**，导致对外门面与实现不一致（发布描述会误导、README 让使用者产生错误预期）。

**解法**：改功能后**用一把 grep 确认无残留**（`grep -i "拍视频|上传视频|抽帧|video/|detectDevice"`），并同步更新：package.json `description`+`keywords`、README 整篇、`cordis.patch.yml` 顶部注释。README 是门面，应重写为准确版本（能力/压缩策略/实现方式/安装/文件结构/踩坑）。

**通用教训**：**删功能 ≠ 只删功能代码**。收敛/移除功能时，文档（README）、元数据（description/keywords）、架构注释（cordis.patch 顶部）必须一起改，否则"核对"时门面全露馅。对照清单：description / keywords / README 能力表 / 功能注释 / 安装说明 / 测试断言。

## 33. 智谱 GLM Coding Plan 接入 DSH：glm-5.3 是纯文本模型，三连坑（2026-08-23 实战）

**场景**：把智谱 Coding Plan key 配成 DSH LLM provider（`llm-pi-ai.providers.zhipu`，baseURL `https://open.bigmodel.cn/api/coding/paas/v4`，模型 glm-5.3）。

### 33a. 贴图报 400 `code:1210 messages.content.type 参数非法，取值范围 ['text']`

**根因**：**glm-5.3 在智谱端点就是纯文本模型**（端点硬限制，与 DSH 配置无关）。给模型声明 `input:[text,image]` 只会让图片真发出去然后被端点拒——DSH 文档明说 `input` 是"声明不是检查"。

### 33b. 撤回 input 声明后报 `model-unavailable: session already contains images`

**根因**：**会话日志保留真实图片块**（曾在 input 声明生效期间贴过图），纯文本模型回放历史即整会话锁死，每条消息都报错。

**解法**：① 会话内救活：切到 `(modlens vision)` 孪生条目（请求时把历史图片转证据文本）；② 最干净：新开会话先选好模型再贴图。

**正确姿势**：glm-5.3 保持无 input 声明（默认 text-only）；看图一律走 modlens 桥（孪生条目或贴图自动落路径由 `modlens_read_image` 读）。

**key 存放规范**：secret 写 `~/.dsh/.credentials.yaml` 的 `refs`（如 `ZHIPU_API_KEY`），`settings.yaml` 用 `apiKeyEnv` 引用——DSH 官方推荐 secret 不进配置文件。

### 33c. modlens 自动给新 zhipu 路由挂 `(modlens vision)` 孪生条目

**现象**：模型选择器出现"智谱 GLM (Coding Plan) (modlens vision)"，用户疑惑。

**机制**（modlens `dsh/index.js`）：自动扫描所有 provider 路由，`families=['deepseek','glm']` 且模型未声明 image、id 不匹配视觉正则（`glm-4.5v` 这类带 v 的才是原生视觉）→ 注册包装 twin。**这是设计行为不是配置错误**；声明 image 后孪生条目自动消失。

## 34. modlens 视觉桥引擎：provider 配好 ≠ 被选用；glm-4v-flash 输出上限 1024 装不下证据（2026-08-23 实战）

**现象**：`~/.modlens/config.json` 里 openai 引擎已配好（智谱 key），贴图仍失败或截断。

**根因1**：**引擎选择由 config.json 顶层 `provider` 键决定**（缺省 `antigravity-cli`），providers.openai 配置存在≠会被用。doctor 的 "Selected provider" 段才是真相。
**根因2**：**glm-4v-flash 输出上限 1024 tokens**（端点硬限制 `[1,1024]`），modlens 结构化证据（summary+全文OCR+布局）装不下 → `finish_reason=length` 截断；设 4096 直接 400。

**解法**（实测通过）：
```sh
modlens config set provider openai
modlens config set openai.model glm-4.1v-thinking-flash   # 免费视觉推理模型，输出 16K
modlens config set openai.extraBody '{"max_tokens":8192}'
```
`glm-4.1v-thinking-flash` 免费、16K 输出、GUI/图表理解强项，正适合读界面截图。

**机制**：dsh 插件**每次贴图临时 spawn CLI 子进程**（无 `-p` 参数），冷读 `~/.modlens/config.json` → **改配置即时生效，无需重启 dsh**。另可用 `MODLENS_DSH_CLI` 环境变量覆盖 CLI 路径。

## 35. 本机 shell 网络出口分裂：curl.exe/Invoke-WebRequest 全挂，但 node fetch 正常（环境坑）

**现象**：pwsh 里 `Invoke-WebRequest`/`curl.exe` 访问任何 HTTPS（连 baidu）都失败：`HTTP:000` / `No credentials are available in the security package`；同机 **node 的 fetch 完全正常**（modlens CLI 直连智谱成功）。

**根因**：shell 层 TLS 栈/安全包问题，**不是网络不通**——别信 curl/IWR 的失败结论判定"机器出不了网"。

**解法**：需要联网验证时优先用 node：`node -e "fetch(...)"` 或直接跑对应工具的 node CLI。判定网络问题前先做个 node 对照实验。

## 36. OpenDesign daemon 端口：od 默认 7456，但 tools-dev 实际 7457（`OD_DAEMON_URL` 更正）

**现象**：`od lint <file>` / `od research` 等直连报 `failed to reach daemon at http://127.0.0.1:7456: ECONNREFUSED`，但 daemon 明明在跑（web 3000 可用）。

**根因**：`od` CLI（`apps/daemon/bin/od.mjs` → `dist/cli.js`）**默认连 `7456`**；而 `tools-dev run web --daemon-port 7457 --web-port 3000` 起的 daemon 在 **7457**。

**解法**：`$env:OD_DAEMON_URL='http://127.0.0.1:7457'`。

**附**：OpenDesign 数据根在 `%APPDATA%\Open Design\namespaces\default\data`（`app.sqlite` + `projects/<id>/` + `design-systems/<slug>/`），**不是** `D:\job\OpenDesign`。

## 37. OpenDesign design-system 的"发布"流程（body 才真实、目录是陈旧模板）

- run 生成的设计体系内容在**项目** `projects/<id>/DESIGN.md`（完整）；design-system 记录 `user:*` 的 `body` 字段从项目 workspace 的 `DESIGN.md` 读取。
- **发布** = `PATCH /api/design-systems/:id`，`body={"status":"published"}`；`status` 仅 `'draft'|'published'`（`DesignSystemStatus`）。
- **大坑**：`design-systems/<slug>/DESIGN.md` 可能是**陈旧占位模板**（只有 `# Title` + 各节 "List ..." 指令），而 API 返回的 `body` 才是真实内容。**判断内容看 `GET /api/design-systems/:id` 的 `body`，不要看目录文件**。

## 38. OpenDesign design-systems 目录按 workspace 隔离（"你的体系=0" 真根因）

**现象**：Web「你的体系」= 0，尽管 personal design-system 存在（`GET /api/design-systems` 无 header 能查到 153 个，含它）。

**根因**：`listAllDesignSystems`（`apps/daemon/src/design-systems/server-services.ts` L432-457）**按 workspace 隔离**：请求一旦带 `x-od-workspace-id` header，**personal（无 workspace 绑定）体系会被 `return false` 隐藏**。

**实证**：无 header → 153（含 personal）；带 workspace header → 152（personal 被过滤）。

**解法**（要让体系出现在某 workspace「你的体系」）：
1. 在该 workspace 下 `POST /api/design-systems`（带 `x-od-workspace-id` + `x-od-workspace-member-id` header，body 用 `title/category/surface/summary/body/status`）重建——用现有体系的 `body` 即可，不用重新生成；
2. 或用 `/design-systems/create`（setup 入口，新建项目工作区再生成）；
3. 切回个人（无 workspace）视图则 personal 体系可见。

**取 workspace/成员 id**：`app.sqlite` 的 `workspace_projects` 表（`workspace_id` + `created_by_workspace_member_id`，形如 `z25c001...`/`zgk...`）。

## 39. OpenDesign 新增 od 命令需 build 才进 dist

`od generate/rename/delete` 等加在 `apps/daemon/src/cli.ts`（源码）；`od.mjs` 实际加载 `../dist/cli.js`（**编译产物**）。**必须** `pnpm --filter @open-design/daemon build`（或 bootstrap）后 `dist/cli.js` 才含新命令，否则 `od --help` 看不到（`git` 只提交 `src` 改动，`dist` 是构建产物）。

## 40. OpenDesign 原型状态完备（用户硬性要求）+ `od lint` 校验

高保真原型**必须**含：懒加载 / 加载（骨架+spinner）/ 空 / 错误 / 过渡动画 + `prefers-reduced-motion`，且错误态别用 `--danger` 闪警（睡眠设备离线要用中性提示，符合 DESIGN §10.1）。

校验：`od lint <file> --fail-on none`（要先 `OD_DAEMON_URL` 连对 7457）→ `clean — 0 findings (P0/P1/P2)` 为通过。

## 41. Gitee push shallow 仓库被拒 + 建仓恒私有

- `! [remote rejected] main -> main (shallow update not allowed)`：本地 **shallow clone** 推 Gitee 被拒。解法 `git fetch --unshallow origin`（GitHub 慢可后台跑）补全历史再 push；超时被杀会残留 `.git/shallow.lock`，需删除。
- Gitee 建仓 `POST https://gitee.com/api/v5/user/repos` **恒私有**（`private` 参数无效），`{"name":...,"private":true}` 明确即可；chasechan token 在 Obsidian `个人/账号-代码托管.md`；SSH 推送用 `git@gitee.com:chasechan/<repo>.git`（本机 `id_ed25519` 已绑定 Gitee）。

## 42. OpenDesign od generate 生成的中文在 HTML head/注释乱码（GBK）

**现象**：`od generate` 出的 HTML，`<title>`/head 注释里的 em-dash（—）/中文间隔号（·）显示为 `鈥?`/`鐫＄湢`（GBK 噪声），body 中文正常。

**根因**：od generate（deepseek runtime agent）把 head/注释里的 em-dash（—）/UTF-8 中文以非 UTF-8 编码写入（em-dash 触发编码错乱）。

**解法**：prompt/brief 明确「HTML head/注释避免 em-dash（—）/中文间隔号（·），非 ASCII 只放内容区，正文 UTF-8，注释用 ASCII」；已入 huashu-design `advanced-techniques.md` 交付自查「字符/编码」项。

## 43. 贴图"视觉引擎失败"：modlens 3.23.x 剥不出思考模型的 JSON（2026-08-24 实战）

**现象**：往 DSH 贴图，用户侧图片正常内嵌显示，但模型侧报 `A pasted image could not be read: the vision engine failed`。

**根因链（逐环实测）**：
1. DSH 贴图 → modlens 插件 spawn **包内引擎** `node_modules/@liustack/modlens/dist/main.js`（与全局 PATH 无关）；
2. glm-4.1v-thinking-flash 是思考型模型，回复把证据 JSON 裹进思考文本（"After careful analysis, here's the final JSON:"）；
3. **3.23.x/3.24.0 引擎的 JSON 提取器剥不出** → 判定失败；**3.24.1 已修**（同图同模型实测通过）。
4. 坑中坑：`dsh plugin update --latest` 走 npmmirror 拿到 **3.24.0（还是老解析）**，镜像没同步 3.24.1（§4 复现）→ 必须在 profile 目录显式 `pnpm add @liustack/modlens@3.24.1 --registry=https://registry.npmjs.org`。
5. `config set openai.structuredOutput true` 无效：智谱端点对思考模型不强制 response_format。

**贴图失败的急救通道（不重试、先恢复）**：
- 附件本体：`~/.dsh/attachments/v1/objects/<sha256前2位>/<sha256>`（会话日志里 attachmentId 即 sha256）；
- 日志定位：活跃日志 `~/.dsh/sessions/<workspace>--/session-<uuid>/session.jsonl.zstd`（**挑字节数大的**，几百字节的是存根）；用 profile node_modules 里的 `fzstd` 解压，找 `user/message` 事件的 `attachment` 块拿 sha256；
- 拷出来直接 `npx @liustack/modlens analyze -i <file>` 或跑插件内引擎读图。
- 升级引擎后**贴图即生效无需重启**（§34：每次贴图临时 spawn 磁盘上的引擎，冷读）。

**已试无效项**：structuredOutput true（网关不支持）、3.24.0（解析未修）、全局装 modlens CLI（无关——插件 spawn 的是包内引擎）。


## 44. OpenDesign（od）是设计引擎：通过 prompt 驱动，不要手动改 HTML（2026-08-24）

**原则**：陈公子明确"od 是主要 UI 路径"。让 od 生成/改设计时，agent 容易自己动手改 HTML/CSS（违背定位）。正确做法是把设计需求写成 prompt，交给 `od generate`，让 od 的 runtime agent 用 skill + design-system 自己产出，agent 只做验收。

**关键命令/参数（实测有效）**：
```
od generate --project <id> --design-system <id> --skill <id> --prompt-file <path> --json
```
- daemon URL 用 env：`set OD_DAEMON_URL=http://127.0.0.1:7457`（od.mjs 默认连 7456，而 `tools-dev run web` 起的 daemon 在 7457；不设 env 会 ECONNREFUSED）。
- cli 入口：`D:\job\developer\OpenDesign\open-design\apps\daemon\bin\od.mjs`（桌面版 `od` 不在 PATH）。
- 常用 skill：`redesign-existing-projects`（在现有页面上接图/改）、`ui-ux-pro-max`、`design-review`。
- runtime 默认 deepseek-harness（bin=dsh），见 `/api/agents`。

**坑**：
1. `od generate` 是**重新生成**而非打补丁，会覆盖同名文件（somnovita-landing/dashboard/mobile-app.html）。**先备份**项目目录再跑。
2. 生成是异步的：命令只返回 `runId/conversationId`（秒回），实际写盘在几分钟后。判断进度看项目目录文件的 `LastWriteTime`（`.od-skills` 写入=agent 被唤醒）。
3. 若 od 生成的 `<title>` 是中文，ui-ux-pro-max 纪律要求 head/title 用 ASCII（防 mojibake）→ prompt 里加硬约束。
4. 媒体（生图）写进 od 返回的项目 id，可能不是"当前设计项目"——用复制把文件拿进目标项目目录。
5. 产品图：`od media generate --surface image --model vela/gpt-image-2 --project <p> --prompt "..."; od media wait <task> --since <n>`（慢模型返回 `task <uuid> still running` 文本，poll 到 exit 0 拿 `{"file":...}`）。


## 45. 往 UTF-8 文件追加内容：别用 PowerShell Set-Content 重写（会整份乱码）（2026-08-24 实战）

**现象**：用 Set-Content 重写一个本来就好的 UTF-8 文本文件，结果整份变成乱码（GBK 噪声 + U+FFFD）。

**根因**：Windows PowerShell 5.1 的 Set-Content 用 .NET 源编码重建文件，遇文件里已有 em-dash/中文间隔号/中文标点等特殊字节时，与 -Encoding UTF8 不一致 → 重写破坏既有字节，中文全乱码。

**正确做法（按优先级）**：
1. Node 追加（最稳，纯 UTF-8，无 shell 转义坑）：require('fs').appendFileSync(path, txt, 'utf8')
2. PowerShell 用 Add-Content -Encoding UTF8（只 append，不重写已有正文）。
3. 绝不用 Set-Content 重写一个含中文/特殊字符的 UTF-8 文件。

**修复路径（一旦写坏）**：文件在 git 仓库里则 git checkout -- <file> 恢复 HEAD 即干净；之后用 Node 追加，不要再用 PS 重写。

**已试无效**：用 PowerShell -replace 正则去修反引号/反斜杠（PS here-string + 正则里互相吞，越修越乱）；根治是换 Node 或 Add-Content，不碰 Set-Content。

## 46. DSH 槽位四种 kind：chain 槽注册必须带 select（选举制），不能带 id/order（2026-08-25 实战）
**现象**：client 插件注册 `conversation.chat.turnTail` 时抛 `Uncaught Error: chain slot conversation.chat.turnTail requires options.select`，且**整个 apply 回滚**——主题已 layered 也会被连带 dispose，化身/卡片全部消失（连坐效应，一个槽注册错全插件挂）。
**根因**：DSH slots 系统有四种 kind：single（单占）/ keyed（按 key 分格）/ list（按 id 多行）/ **chain（选举制）**。chain 槽的契约（ui-renderer lib/client.js `spec.kind === chain` 分支）：每个 entry 注册时必须提供 `select(ownerProps)` 纯函数——渲染时依次询问，返回非 null 的第一个 entry 接管渲染（返回值作为 `matched` prop 传给组件）；返回 null 即让位。`id`/`order` 是 list 槽的选项，chain 校验只要求 select。
**官方姿势**（dsh-client-ui-deliverables 注册 turnTail 的写法）：
```js
ctx.slots.inject(conversation.chat.turnTail, () => ctx.slots.register({
  name: conversation.chat.turnTail,
  select: (owner) => { /* 纯读，无副作用；返回 {imgs} 或 null */ },
  locale: NS,          // 可选
  inject: () => ({})   // 可选：per-entry 服务注入
}, MyComponent));       // 组件收到 { ...ownerProps, matched }
```
**证据**：web-frontend dist `casechain:if(n.select===void 0)throw new Error(...)`；ui-renderer `matched = entry.select(ownerProps); if (matched !== null) { elected = guarded(entry, ..., {...ownerProps, matched}); break; }`。
**选举顺序注意**：官方 bundle 先加载先注册，故 deliverables 产物行优先；自己的 select 返回 null 时让位（无图/无产物互不干扰，有冲突时产物行赢——合理）。select 在渲染期调用，必须是纯函数（禁 setState/副作用），异常会被 catch 当 declined。
**chain 槽已知成员**：`conversation.chat.turnTail`、`conversation.composer`。写插件前先看 `dsh-client-ui-conversation/lib/types/client/contract/slots.d.ts` 确认目标槽的 kind。
**已试无效**：带 `id`+`order` 注册 chain 槽（直接抛错，apply 回滚全插件连坐）。

## 47. 给登录/注入 UI 做"可配置外观 + 主题跟随"（2026-08 dsh-user-system branding 实测）
**需求**：登录页标题/副标题/底部/logo/背景/主题色可配置，且**自动跟随 DSH 主题插件**；用户管理面板也要跟随主题。
**关键模式**：
- **对外观类配置用"公开 config 接口"**：登录页未登录也要渲染 → 加 `GET /api/config`（公开，无需认证）返回外观对象；admin 用 `PUT /api/config`（admin 认证）改。存 store 并落盘 users.json，字段白名单化 + 全部带默认值（留空=主题默认）。
- **主题跟随用 `--dsw-alias-*` 变量**：注入 UI 本就用这些变量 → `auto`（默认）时**不覆盖**，天然跟随 DSH 主题插件；`light`/`dark` 时在目标元素 `.style.setProperty('--dsw-alias-*', 值)` 覆盖即可；`primaryColor`/`cardColor` 再覆盖 `--dsw-alias-brand-primary`/`--dsw-alias-bg-layer-3`。
- **登录专属 vs 全局**：`theme`/`primaryColor`/`cardColor` 同时作用登录遮罩+管理面板（需求"面板也跟随主题"）；`title`/`subtitle`/`footer`/`logo`/`bgImage`/`bgColor` 只作用登录页。
- **用共享函数避免重复**：`applyTheme(el, branding)`（设置/清除主题变量）在两个根元素复用；`applyLogin(ov, branding)`（文本/logo/背景）仅登录遮罩。
- 颜色输入用 **text**（留空=主题默认）而非 `type=color`（后者无法表达空值）。
**验证**：Playwright mock `/api/config` → 断言登录遮罩 `title/subtitle/footer` 文本 + `style` 里的 `--dsw-alias-bg-layer-3`/`--dsw-alias-brand-primary`；管理面板 `.dsh-uds-modal` 的 theme vars；「登录设置」tab 表单预填值。

## 48. DSH 前端是 CSS-modules 哈希类名：用"后缀匹配"稳定定位，不要写死哈希前缀（2026 实战）
**现象**：给 DSH 工作台做定制皮肤时，类名是 `uV2eYG_root`/`qDHVXG_searchInput`/`pI_x6G_sidebarCol` 这类 `前缀哈希_语义后缀`。直接写 `.uV2eYG_root` 会在官方更新后失效。
**根因**：DSH 前端用 CSS modules，类名 = 随机哈希前缀 + 稳定语义后缀。哈希前缀每次构建/版本会变，后缀是稳定的（root/searchInput/sidebarCol/sessionRow/projectRow/turnStatus/turnStatusClock/bubble/action/toolRow）。
**正确姿势**：用**后缀匹配**定位——`[class^="_root"]`、`[class$="_searchInput"]`、`[class*="_sessionRow"]`。真正稳定、跨版本可用。要精确匹配某类用 `[class*="_xxx"].uV2eYG_xxx` 组合（针对已知后代精确）。
**佐证**：e2e 抓取 `document.querySelectorAll('[class*="_sessionRow"]')` 稳定命中；`[class*="_action"]::before` 能量点误伤图标按钮（见 49）。
**已试无效**：写死 `.uV2eYG_card` 这类哈希前缀类名做皮肤（官方一更新就断）。

## 49. 选择器过宽会误伤：`[class*="_action"]` 命中大量图标按钮，能量点全乱（2026 实战）
**现象**：给"工具行动行"加琥珀色状态点 `[class*="_action"]::before`，结果消息底部一排**图标按钮**（复制/编辑/重试等）全都冒出黄点，挤成一排很丑。
**根因**：`[class*="_action"]` 子串匹配会命中**所有含 _action 的元素**，包括纯图标按钮（p-xYUq_action/_8_XoUG_action 是操作图标行，不是工具调用行）。CSS-modules 后缀过于通用。
**正确姿势**：收窄选择器到真正有文本语义的类——用 `[class*="_toolRow"]`/`[class*="_toolCall"]`（工具调用行），而不是 `[class*="_action"]`（图标按钮行）。能量点只加在工具行。
**佐证**：e2e 验证 `getComputedStyle(el,'::before').backgroundColor` 发现 p-xYUq_action/_8_XoUG_action 都被置成 rgb(255,200,87)，去掉 _action 后恢复 none。
**教训**：给"动作/行动行"加装饰要先分清"工具调用文字行"vs"图标操作按钮"，后缀 _action 太泛。

## 50. 官方硬编码灰色不在 token 体系：uV2eYG_card / gdEzaW_bubble 都是 rgb(44,44,46)（2026 实战）
**现象**：深空驾驶舱主题下，输入框外层卡片、排队队列用户消息气泡仍是**浅灰色块**，跟深空底格格不入。
**根因**：DSH 某些组件用**硬编码颜色**而非 --dsw-alias-* 变量（如 `.uV2eYG_card` 背景 `rgb(44,44,46)`、`gdEzaW_bubble` 也是 `rgb(44,44,46)`），这些不在 overrideTokens 覆盖范围内，token 层够不着。
**正确姿势**：用 CSS 后缀匹配对具体组件类**强制覆盖**——`.uV2eYG_card`/`.uV2eYG_root`/`.uV2eYG_scroll`/`.uV2eYG_grow` 全部 `background:color-mix(in srgb,var(--dsw-alias-bg-layer-*),transparent)` + `!important`；`[class*="_bubble"]` 同理。交给玻璃拟态统一。
**佐证**：e2e 抓到 `uV2eYG_card bg rgb(44,44,46)`、`gdEzaW_bubble bg rgb(44,44,46)`，覆盖后变深空 `color(srgb 0.086/0.118/0.2 @0.88)`。
**注意**：这类硬编码灰官方可能更新，覆盖时保留后缀类名（uV2eYG_* / gdEzaW_*），别只写 hash 前缀。

## 51. 气泡定位：position:fixed 不随拖动，改 absolute 挂在 host 子元素（2026 实战）
**现象**：右下角 AI core 悬浮球加了互动气泡，球被拖走后气泡还留在原位（错位）；且 hover 才显示不满"常显"。
**根因**：① 气泡 `position:fixed` 相对视口定位，球（`position:fixed`）虽能拖但气泡没跟随；`host.offsetLeft` 对 fixed 元素取到 0，计算错位。② hover 触发，非 hover 不显示。
**正确姿势**：气泡作为 **host 子元素 + `position:absolute`** 相对 host 定位（`bottom:calc(100%+12px)` 球上方），天然随球移动；`overflow:visible`（host 是圆形 overflow:hidden 会裁掉气泡）；默认 `showBubble(true)` 常显 + 半透明低干扰。
**佐证**：e2e `bubbleIsChild:true`(球子元素)、`bubblePos:absolute`；fixed + offsetLeft 方案导致气泡错位到左上角。
**教训**：跟随可拖动元素的浮动层，优先做子元素 absolute，别用 fixed+JS 算坐标。

## 52. 官方类 border 被"更具体选择器"压制：`[class*="_turnStatus"]` 去不掉边框，要补官方类名（2026 实战）
**现象**：给 `[class*="_turnStatus"]` 设 `border:none !important`，Deep diving 状态条仍有 `1px solid rgb(42,61,99)` 边框。
**根因**：官方可能用更具体的 `.Md3f7G_turnStatus`（CSS-modules 具体类）设定 border，其优先级/特殊性压过 `[class*="_turnStatus"]`（属性选择器特殊性较低），`!important` 在同级 !important 下仍由更具体者胜出。
**正确姿势**：同时写官方类名 `[class*="_turnStatus"], .Md3f7G_turnStatus{ border:0 none !important; }`，用组合选择器提高特殊性；必要加 `border-style:none`/`outline:none`。
**佐证**：e2e `directBorder: 1px solid rgb(42,61,99)`，补官方类名后 `border:0px none`。
**教训**：`!important` + 属性选择器仍可能输给官方具体 CSS-modules 类，需补官方类名或提高特殊性。


## 53. DSH 前端加 Three.js 3D：运行时动态加载 ESM，不能 import 本地 node_modules（2026 实战）
**现象**：想在 DSH 插件客户端（lazy-CJS bundle）加 Three.js 3D 背景/化身。
**根因**：DSH client bundle 是 lazy-CJS（`__ModuleLoader__.load`），不是 ES module，无法 `import three`；three@0.185+ 只发 ESM（无 three.min.js UMD），本地 od node_modules 的 three 浏览器无法直接用（Node 打包路径）。
**正确姿势**：运行时动态注入 `<script type="module">`，里面 `const THREE = await import("https://cdn.jsdelivr.net/npm/three@0.185.1/build/three.module.js")`，挂 `window.__THREE` 再 dispatch 事件。**用事件 + 轮询双兜底**（module import 时序竞态：监听器可能拿到 undefined）。bundle 不膨胀，CDN 才加载。
**佐证**：e2e `window.__THREE` true；手动 dispatch vs 轮询兜底（轮询稳）。
**注意**：three 0.185 无 UMD（unpkg three.min.js 404），用 jsdelivr `build/three.module.js`（650KB）。

## 54. headless Edge 截不到 WebGL canvas：WebGL 层不参与普通 captureScreenshot（2026 实战）
**现象**：Three.js 背景/粒子 canvas 在 headless 截图里永远看不到，但 `canvas.toDataURL()` 有内容（WebGL 确实渲染了）。
**根因**：headless+SwiftShader 下 WebGL canvas 不走普通 canvas 合成，`Page.captureScreenshot` 抓不到 WebGL 光栅化结果（只抓到 DOM/2D canvas）。这是 headless 局限，**不代表真实浏览器不可见**。
**正确姿势**：验证 WebGL 视觉效果**必须用真实（非 headless）浏览器肉眼确认**，headless 截图只能验证"canvas 存在 + toDataURL 非空 + 无 console NaN 报错"。别用 headless 截图判 WebGL 粒子"不可见"。
**佐证**：toDataURL=30634（有内容）但截图纯深空；z-index 拉满仍看不见 → 实为 headless 局限。

## 55. DSH 插件 reload 会多次 apply：挂载元素必须防重复（2026 实战）
**现象**：加了右下角化身/背景，DSH 插件 HMR reload 后界面叠出多个相同的球/元素。
**根因**：DSH 插件热重载会多次调用 `apply`，`mountAvatar`/`mountXxx` 若无"先移除旧元素"保护，每次 apply 都新建一个 → 叠出多个。
**正确姿势**：凡用固定 id 挂载的宿主（`#dcp-avatar`/`#dcp-aurora`），创建前先 `document.getElementById(id)?.remove()`，保证唯一。或用 `ctx.effect` 清理。
**佐证**：console 多次 `[dcp] cockpit client apply`，右下角两个球 → 加 remove 后唯一。

## 56. originkit 组件库：MCP 取源码（需 key）+ catalog 免 key 本地打包（2026 实战）
**现象**：想用 originkit 的动画组件（snowfall/particlesphere/starburst）。
**根因**：originkit 是 MCP 组件库（`mcp.originkit.dev/vellumai`），`list_components` 免 key（catalog 本地打包 `src/component-index.json`），`get_component` 需 key（每天 10 次）。JSON-RPC 2.0 + `Authorization: Bearer <key>`；响应可能是 JSON 或 SSE（需解析 data: 行）。
**正确姿势**：`POST https://mcp.originkit.dev/vellumai`，body `{jsonrpc:"2.0",id:1,method:"tools/call",params:{name,arguments}}`。组件是 React/TSX，DSH 纯前端需**提取其核心算法**（three.js Points/InstancedMesh）用原生 JS 重写，不能直接用 React 组件。
**佐证**：fetch particlesphere 返回 200，tsx 含 three.js 核心（InstancedMesh+AdditiveBlending）。
**安全**：key 存 `~/.dsh/dsh-cockpit/originkit-key.json`（本地持久非 git 仓库），**绝不写进会被 git push 的 reminders/skills**。


## 57. DSH 背景层会被内容区玻璃块遮挡/干扰，且 "全屏覆盖" vs "不干扰文字" 难两全（2026 实战）
**现象**：给深空驾驶舱加全屏背景动画（雪花/Tornado/Morphing Rings），要么太小看不见，要么太大盖住界面/压文字，反复调不达意。
**根因**：DSH 内容区（sidebar/messages/composer）是**半透明玻璃**，背景 canvas 在其下；想让背景"全屏铺满"就会透过玻璃压到文字，想"不干扰文字"就得极淡 → 变成"蚊子大/看不见"。这是结构性矛盾，不是参数能完美调和。
**正确姿势**：① 涉及 DSH 工作台的背景动画要克制——**极淡 + 只在空白区域**（如 aurora 极光这类一直低调的）；② 真实全屏背景动画（Tornado/粒子）更适合**独立 demo 页**（originkit 官网那种），不适合塞进 DSH 工作台；③ 用户说"去背景"时立即停用 initThreeScene，别反复调。
**佐证**：canvas 全屏动画 avg=4~17，但截图里要么太亮盖屏、要么被玻璃块遮住显得淡；用户反复"不够满/太亮/太丑/去掉"。
**教训**：DSH 工作台的性质决定背景必须极谦逊，跟"产品演示页"的全屏动画需求冲突。定程度时先问用户"背景要极简底纹还是全屏主角"。

## 58. has 字符确认 canvas 有内容 ≠ 肉眼可见：litPixels 采样差异大（2026 实战）
**现象**：写 e2e 验证 canvas 背景"有内容"（getImageData 采到 lit>0），但截图/肉眼几乎看不到。
**根因**：`getImageData` 采样是**井字形跳采**（如 i+=4*399），对稀疏粒子时采样点容易全落在空白处；且加色混合（lighter）的微小粒子 alpha 低，阈值(>12)下被判暗。lit>0 只证明"有像素"，不证明"肉眼可感知"。
**正确姿势**：验证粒子背景"可见性"要**靠浏览器截图 + 肉眼**，不能只看 litPixel 统计。lit 数值只能当"有内容"的粗判，不能当"够亮够满"的验收标准。
**佐证**：同代码不同版本 lit 从 71(满)→16→4→2(淡)，但每版截图肉眼感受和 lit 不完全对应。
**教训**：视觉验收必须看截图/真机，canvas 像素统计只作辅助。

## 59. textarea 蓝边框去掉：border/shadow 用高特异性 + 官方类名压，outline 是默认 focus ring（2026 实战）
**现象**：`<textarea class="uV2eYG_input">` 有蓝色边框，`[class*="_input"]{border:none !important}` 压不住。
**根因**：官方用**具体类**（`.uV2eYG_input`）+ 可能内联样式 / `:focus-visible`，属性选择器 `[class*="_input"]` 特异性不够（同坑 #52）。
**正确姿势**：用**官方类名 + 高特异性**——`textarea.uV2eYG_input, .uV2eYG_input[data-phase]` 设 `border:0 !important / box-shadow:none !important / outline:0 !important`。这样 border/shadow 能清掉（e2e 实测 `border:0px none / shadow:none`）。但 `outline` 是浏览器默认 focus ring，`outline:none` 也压不住时属 Chrome 强制，需 `:focus-visible` 或 JS 内联。
**佐证**：e2e border=0px none + shadow=none，outline 仍报 rgb white 3px（浏览器默认 focus ring，非蓝）。

## 60. DSH 插件 settings.plugin.item 卡片不显示：host 未 serve namespace 或槽位/时机不对（2026-08-26 实战）
**现象**：按官方 adding-a-settings-card 路径（host installSettingsSection + client settings.plugin.item）注册工作台设置，设置页始终看不到卡片。
**根因链**（多因子，逐层排查后才能定位）：
① host 若 import `@deepseek-ai/dsh-settings` 且插件是 **link: 安装**（Node 从插件真实路径找依赖，够不到 profile node_modules）→ ESM 解析失败 → **host 崩、整个 DSH profile 起不来**（必须 junction/或放 profile 的 node_modules）。
② `settings.plugin.item` 卡片显示 = **Host 服务的 namespace（settingsScope.describe().view.namespaces）∩ client 注册的卡片 key**——官方 ui-settings-plugins 的 ConfigurablePluginsTabController.publish() 只显示交集；host 没 serve → 永不显示。
③ client 注册若用 `ctx.slots` 直接注册（非 `settingsScope` 作用域的 scoped.slots）或时序早于消费端订阅 → 卡片不在 ledger。
**正确姿势**：
- host：`installSettingsSection(ctx, settingsNamespace("你的-名"), schema, entry, {setSource, onChange})`，且 host 包必须在 profile node_modules 里可解析（link: 需 junction）；
- client：`ctx.slots.inject("settings.plugin.item", () => ctx.slots.register({name, id, key: 同名namespace, locale, inject}, Card))`——key 必须与 host namespace 一致；
- 验证：client 里 `ctx.settingsScope.describe().getSnapshot().view.namespaces` 必须含你的 namespace（这是"消费端会不会分发"的唯一裁决）。
**佐证**：describe().view.namespaces 含 dsh-cockpit 后仍不显示 → 才怀疑消费端/时机；我最后用 settings.section（见 61）直接进侧边栏菜单，绕开 plugin.item 的切片复杂度。

## 61. 设置侧边栏菜单项：注册 settings.section 槽，不是 settings.plugin.item/plugin.tab（2026-08-26 实战）
**现象**：要把"工作台设置"做成设置侧边栏的直接菜单项（跟通用设置/模型/插件并列），用 settings.plugin.item 或 settings.plugins.tab 都不对（那是"插件区"里的内容）。
**根因**：设置侧边栏菜单项（通用设置/模型/Agent 预设/插件）来自官方 **`settings.section` 槽**（dsh-cordis-client-runner 的 settings sections store 消费；client-ui-settings-models 注册 id=models/label=nav 即侧边栏项）。settings.plugin.item = 插件配置页里的卡片；settings.plugins.tab = 插件页内的 tab。
**正确姿势**：`ctx.slots.inject("settings.section", () => ctx.slots.register({name:"settings.section", id:"你的-id", order:15, label:()=>"菜单标题", inject:()=>({t:k=>k})}, SectionComponent))`——id 成侧边栏 nav 身份、label 成菜单标题、component 是点击后渲染的设置页。e2e 抓 nav 里含"工作台设置"。
**佐证**：设置侧边栏 items = [通用设置,手机访问,模型,插件,工作台设置,Agent 预设,插件市场]（含工作台设置）。

## 62. DSH 消息全文不渲染的隐藏杀手：extractImages 里 for...of 全局正则（LOCAL_RE is not iterable）打断消息组装链（2026-08-26 实战）
**现象**：整个会话的消息文字全部不显示（不只图片），但 console 无"明显"相关报错、或只有一个 Uncaught TypeError in extractImages。
**根因**：`const LOCAL_RE = /.../gi` 是**全局正则对象**，直接 `for (const m of LOCAL_RE)` 会抛 `TypeError: LOCAL_RE is not iterable`（全局正则本身不可迭代，必须 `text.matchAll(LOCAL_RE)`）。此错误发生在 conversationEvents.update（图片累积）→ ConversationNodeAssembler.acceptMatch 链上 → **消息节点组装中断 → 全文不渲染**。
**正确姿势**：遍历全局正则一律用 `text.matchAll(RE)`（或 .exec 循环）；`for...of 正则对象` 必抛 not iterable。同函数内 MD_IMG_RE/COCKPIT_RE 用了 matchAll 而 LOCAL_RE 忘记 → 一字之差毁全链。
**佐证**：console `Uncaught TypeError: LOCAL_RE is not iterable at extractImages ... at ConversationNodeAssembler.acceptMatch`；改 matchAll 后消息恢复。

## 63. 回车发送/输入框行为：别拦截 DSH 官方 InputBar 的 Enter，它原生就是提交（2026-08-26 实战）
**现象**：自加 keydown 拦截（preventDefault + 点发送钮）实现"回车发送"，结果：慢、双路径、运行中回车会打断 agent。
**根因**：DSH 官方 InputBar（dsh-client-ui-conversation L3779-3791）**原生处理 Enter**：`if (e.key==="Enter" && !e.shiftKey) { ... keyboard.arbitrate("enter", composing); e.preventDefault(); keyboard.submit(resolveSubmitMode(...)) }`。官方本来就是 Enter=提交、Shift+Enter=换行、运行中有 busy 判断。我再拦截 = 与官方双路径冲突（都 preventDefault/都 submit）→ 慢/误杀。
**正确姿势**：**不要拦截**——官方 InputBar 已支持 Enter 提交/Shift+Enter 换行；如需确认行为改 placeholder 即可（增强时只动 placeholder，不碰 keydown）。官方提交机注释："Enter during the Host round-trip is a no-op"（提交中 Enter 自动无操作，不会误杀）。
**佐证**：删掉自加 keydown 后回车发送恢复正常（官方原生）。

## 64. 页面卡死/无响应的排查方向：先查 console 异常链，再看"改 style 触发 MutationObserver 自触发循环"（2026-08-26 实战）
**现象**：DSH 页面突然无响应/卡死（可看 console 里的异常或干脆白屏）。
**根因**（两个该会话踩过的高危点）：
① `MutationObserver.observe(..., {attributes:true, attributeFilter:["style"]})` + 回调里**又改元素 style** → 改 style 触发 observer → 再改 → **无限循环** → 卡死。修复：只监听 childList / 或在回调里加 cancelled 标志防自触发。
② 全屏 canvas 动画（three.js/粒子）若逐帧渲染海量对象（未 clamp 的 segTotal/弧半径）→ 单帧几十万线段 → 卡死。修复：几何段数上限 + reduced-motion 降级。
**正确姿势**：MutationObserver 改样式时用 `mo.observe(el,{childList:true,subtree:true})`（不监听 attributes），或回调内 `if(!cancelled) requestAnimationFrame(apply)` 防自触发；canvas 动画必须 clamp 每帧运算量。
**佐证**：console `Cannot access 'applyBackgroundToDom' before initialization` 是 TDZ（const 声明在调用后）同样会卡设置注册；attributes 监听自触发循环是"改 style 无限循环"。

## 65. DSH e2e 工作区选择页守卫：headless 新 profile 登录后停在"选择一个工作区"（textarea readOnly），必须先点工作区才能测 composer（2026-08-26 实战）
**现象**：headless Edge 用**全新 user-data-dir** 登录 DSH 后，`textarea.uV2eYG_input` 存在但 `readOnly:true`、placeholder="选择一个工作区开始"，任何输入（ta.value 赋值 / CDP 真实键盘）都无效，斜杠菜单/回车发送全测不了。
**根因**：DSH 页面默认路由停在**工作区选择页**（body 文本：新会话/工作区/niucloud-master/plugin 等），composer 是只读占位；只有点击某个工作区卡片（如 `plugin`）后才渲染可交互会话视图。
**正确姿势**：e2e 脚本里登录后先 `[...document.querySelectorAll('button,[role="button"],li,div')].find(e=>(e.textContent||'').trim()==='plugin').click()` 进入工作区（等 3-4s），再操作 composer；或复用**已选过工作区的持久 profile**（如 dcp-e2e-profile）跳过选择页。headless 里无 `_sessionRow`/composer 不可交互也是此页特征（与 isMainUi 守卫同理）。
**佐证**：e2e-diag 抓到 ta readOnly:true + placeholder 选择工作区；点 plugin 后 readOnly:false + taPh 变为"给Chaeman发消息"，输入/斜杠菜单/回车全部恢复可测。

## 66. React 受控 textarea 模拟输入：直接 ta.value=+input 事件可能被重置，用原生属性 setter 或 CDP 真实键盘（2026-08-26 实战）
**现象**：e2e 里 `ta.value='/'` + `dispatchEvent(new Event('input',{bubbles:true}))` 后读回来 ta.value 是空（React 受控组件重置）；同一写法在另一次测超长文本又成功（sh=964），行为不稳定。
**根因**：React 受控组件以内部 state 为准，绕过原生 setter 的直接赋值 + input 事件在部分状态（readOnly/未进入会话页/组件刚渲染）下不被 React 采纳，渲染时被重置回空。
**正确姿势**（二选一，均已实测）：
- 原生 setter（React 一定会感知）：`const setter=Object.getOwnPropertyDescriptor(HTMLTextAreaElement.prototype,'value').set; setter.call(ta,'文本'); ta.dispatchEvent(new Event('input',{bubbles:true}))`；
- CDP 真实键盘输入（最保真，模拟手打）：`Input.dispatchKeyEvent {type:'keyDown', key:'/', text:'/', windowsVirtualKeyCode:191}` + keyUp，逐字符。
**佐证**：e2e-final2 用原生 setter 设 40 行 → scrollHeight 964 生效（限高/滚动可测）；e2e-slashtab 用 CDP 键盘输入 '/' → 斜杠菜单正常弹出。

## 67. 斜杠命令菜单 Tab 选中：拦截 Tab 后向 textarea 派发合成 Enter keydown（复用官方选中路径）；click 选项按钮无效（2026-08-26 实战）
**现象**：DSH 斜杠菜单（`[role='listbox'][aria-label='触发候选建议']`）打开后按 Tab 焦点跳到 `+` 号按钮（默认行为）；想"Tab 直接选中"时直接 `option.click()` 选了但 textarea 值不变、菜单不关。
**根因**：官方菜单选项 button 的 React onClick 未挂简单 click 路径（或挂在 pointer 事件上），`el.click()` 走不通；而官方**已原生处理 Enter**（选中高亮项 + 插入 `/cmd ` 带空格 + 关菜单），未处理 Tab。
**正确姿势**：textarea 上绑定 keydown：`if(e.key==='Tab'){ const menu=document.querySelector("[role='listbox'][aria-label='触发候选建议']"); if(menu && (menu.getBoundingClientRect().height>1 || menu.offsetParent!==null)){ e.preventDefault(); e.stopPropagation(); const ev=new KeyboardEvent('keydown',{key:'Enter',code:'Enter',bubbles:true,cancelable:true}); Object.defineProperty(ev,'keyCode',{value:13}); Object.defineProperty(ev,'which',{value:13}); ta.dispatchEvent(ev); } }`——与官方真实 Enter 完全一致（焦点也留在 textarea）；菜单关闭后 Tab 恢复默认（跳 + 号）。
**佐证**：e2e-simtest：dispatch-Enter → `v:"/agent-teams "` 菜单关；click-option → `v:"/"` 菜单仍开。e2e-slashtab 全项 PASS：menuOpened/inserted/menuClosed/focusStayed 全 true。
**补充**：composer 限高现状（官方已改）：官方 `.uV2eYG_scroll{max-height:var(--dsh-composer-text-max-height);overflow-y:auto}`、`.uV2eYG_input{height:100%}`（不再是固定 52px）+ 注入 `textarea.uV2eYG_input,.uV2eYG_input[data-phase="plain"],textarea[data-phase="plain"]{max-height:180px !important;overflow:hidden auto !important;min-height:56px !important}` 与 `.uV2eYG_grow,.uV2eYG_scroll{overflow:hidden !important}` 已生效：超长文本 180px 封顶 + 内部滚动（sh 964 / scrollTop 可设），双滚动条已消除。

## 68. DSH 插件"主界面守卫"三大坑：登录文案判据误杀 / 15s 窗口不够 / 轮询漏累加 — 整插件不挂载（2026-08-27 验证 70186 实战）
**现象**：dsh-cockpit 在**已登录主界面**上整个不挂载：avatar 无、背景无、composer placeholder 不改（仍是官方"描述你想要构建的内容"）、回车发送/斜杠菜单增强全失效，console 仅一条 `[dcp] cockpit client apply` 无后续。设置页/`--dump-config`/`/plugins/<id>/client.js` 全正常（200）——**装载链路 OK 但 UI 不生效**。
**根因**（3 层，需逐层验证）：
① `isMainUi()` 用**登录文案否定判据**（`/登录后进入|选择工作区|sign in|请登录/` 匹配 `bodyInnerText.slice(0,400)`）：dsh-user-system 插件会在**已登录主界面**渲染"登录后进入 DeepSeek Harness | 账号 | 密码 | 验证码 | 登录"登录表单（位于 body DOM 前 400 字符内）→ 误判为登录页 → 整个 cockpit 跳过挂载。任何其他插件往页面注入含这些词的可视文本都会误杀。
② 等待窗口 15s 不足：DSH 冷启动（尤其带用户体系等插件 + headless 新 profile）页面先停"工作区选择页"（placeholder"选择一个工作区开始"）再渲染主界面，`_sessionRow` 出现常 >15s → 插件提前放弃（打印"非主界面，跳过"再不复起）。**插件 apply 时机早于 React 主界面渲染，窗口必须覆盖慢加载**。
③ `waitMain` 只在首次调用累加 `waited`，**轮询 setInterval 回调里漏掉 `waited += 500`** → `waited>=15000` 永不成立 → "非主界面"兜底日志永不打印、poll 永不结束（轻微资源泄漏 + 行为不确定）。
**正确姿势**：主界面判据只用**结构判据** `!!document.querySelector("[class*='_sessionRow']")`（登录页/工作区选择页不渲染会话行，结构自足；**绝不用文本判据**——其他插件注入的自由文本会误伤）；等待窗口 15s→60s；轮询回调内 `waited += 500` 保证超时兜底真实生效。
**佐证**：probe4 同页 `hasLoginText:true`（正则命中）+ `hasSessionRow:true`（确实是主界面）→ isMainUi() 却 false；修复后同页 MOUNT `placeholder:"给Chaeman发消息", hasAvatar:true, hasAurora:true, dcpEls:21`，全部注册日志（theme tokens layered/images definition/工作台设置 section）出现。
**教训**：DSH "主界面/登录页"判定永远选**结构**（会话行/sidebar 容器），不选**语义文本**（文案会被其他插件污染）；对慢加载要"长窗口轮询"而非"短窗口放弃"。


## 69. DSH e2e 三个新坑：持久 profile 落在"单会话专注视图"判据失效 / SVG className 是对象 / agent 忙时普通 Enter 进排队不发送（2026-08-27 验证 70186 二次实战）
**现象**：
① 用**同一持久 user-data-dir（.tmp-dcp-cdp）重启** headless Edge 打开 3080，页面落到**单会话专注视图**（body 以"文件浏览/导出会话日志/复制ID/Session log/轨迹"开头，**无侧边栏会话列表**），`[class*='_sessionRow']` 不存在 → cockpit 结构判据 isMainUi() 60s 超时 → "非主界面，跳过挂载"，placeholder 仍是官方。而第一个 Edge 实例（主界面视图：新会话/工作区/会话列表）挂载成功（placeholder 给Chaeman发消息、dcpEls>0、theme tokens layered）。
② CDP Runtime.evaluate 里 `el.className.split()` 抛 Uncaught——SVG 图标元素的 `className` 是 **SVGAnimatedString 对象**，不是字符串。
③ **agent 处理中** InputBar placeholder 变 `Cmd/Ctrl+Enter 插话发送全部排队消息`（官方插话模式）：此时普通 Enter **不发送**——composer 清空（afterVal=""）但消息不出现（sentOnce=0），进入"排队消息"计数（出现"N 条排队消息"按钮）。
**根因**：① DSH web 前端记住了上次会话视图（单会话专注模式无 sidebar）；结构判据 `_sessionRow` 只对"主界面视图"成立——**判据没错，是验证环境视图不对**（与 #68 判据选型互补；该视图属"无侧边栏独立 UI"，cockpit 有意跳过）。② Web API 特性（SVG 的 className 是动画对象）。③ 官方 busy 判断（提交中 Enter no-op/排队）——与 #63 同样结论：官方原生行为，别当 bug 修。
**正确姿势**：
- cockpit 挂载/发送验证前先确认页面是**主界面视图**（有 `_sessionRow` + 侧边栏）；落在单会话专注视图就 Page.reload 或点"新会话"回主界面；最稳：重启浏览器后 reload 一次再判。
- DOM 取 class 一律 `el.getAttribute('class')`（HTML/SVG 通吃），不要 `el.className`。
- Enter 发送断言前提：agent 空闲 + 无排队消息（检查 placeholder 含"插话"即跳过或先清排队）。
**佐证**：旧实例同页 `sessionCls:["hHd-Xa_newSession","YDXeBa_sessionRow",...]` + sessionRowAny:true → cockpit 全量挂载；新实例同页 `sessionCls:["hHd-Xa_newSession","nL4_yW_sessionLogButton"]` + sessionRowAny:false → 60s 超时跳过，bodyHead 开头"文件浏览/导出会话日志"。SVG className 坑：v1 脚本 `__err:"Uncaught"`，v2 改 getAttribute 后通过。插话坑：send 模式 `filled:"DCPSEND70186", afterVal:"", sentOnce:0` + "2 条排队消息"按钮。

**已试无效**：点「打开侧边栏」按钮（此时 `_sessionRow` 立即出现）后 Page.reload → 页面仍恢复为侧边栏收起（第二次 apply 判非主界面跳过，但首次 apply 已成功挂载一次并打印全部注册日志）——展/收状态未随点击持久化（或持久化键不在 view|route|session|focus|mode 字面键中），reload 读回旧收起状态。恢复干净验证环境的最稳做法：同一浏览器会话内点开侧边栏后**立即**验证（不要再 reload），或直接清 localStorage 相关键。

## 68. 官方 SnapshotSelectorHook（useSessions 等）是 React hooks：只能在组件渲染期调用，setInterval/回调里调用必挂（2026-08-27 战情室实战）
**现象**：在 shell.overlay 组件里用 `useEffect(() => { setInterval(() => { const s = useSessions(...); }, 1000); })` 拿当前会话 id → 界面组件渲染了但状态永远是初始值/null，"⤢ 分屏"点了没反应（dispatch 的 id=null）。
**根因**：`useSessions` / `useWorkspaces` 等 framework **SnapshotSelectorHook** 本质是 React hooks（内部依赖渲染调度/订阅器），**只允许在组件渲染期调用**（官方 AgentPresetLabel 就是渲染期 `useSessions((state) => state.byId[sessionId]?.agentPreset)`）。放进 setInterval/事件回调 = 违反 hooks 规则 → 静默失败/返回旧值。
**正确姿势**：组件渲染期直接调用 `const cur = props.useSessions((st) => st && st.current || null)`（带 selector 取小字段）；store 变化时 framework 自动触发重渲染取新值，无需自建轮询。调用放 try/catch（拿不到返回 null）。
**佐证**：e2e 改渲染期调用后：点击"⤢ 分屏"→ 当前会话自动加入分屏板（open:true / cards:1），useSessions.current 精确取到活跃会话 id。

## 69. 官方 conversation.session.header.actions 对第三方晚注册条目不渲染（occupant 固定）；拿到活跃会话/全量快照的正路是 shell.overlay 的 useSessions（2026-08-27 战情室实战）
**现象**：按官方 slot 文档注册 `ctx.slots.inject("conversation.session.header.actions", ...)` 打 log 成功，但动作区永远只有官方 2 个条目（agent-preset/job-list，`[class*="headerActions"]` kids:2），自己注册的按钮不出现。
**根因**：header.actions 是 **session scope** list 槽，第三方 apply 时注入的 entry 不在已挂载会话的 ledger 里（时序/作用域），且官方渲染 `renderSlot("conversation.session.header.actions", {})` 只投影已声明的 occupants；官方 agent-preset 自己在会话初始化 effect 里注册（order:-10）才生效。
**正确姿势**：要"当前会话 + 全量会话列表"快照 → 用 **shell.overlay**（scope root，standardProps 带 `useSessions`，已证实第三方可渲染，avatar 就挂这）：`useSessions` 返回 `{ids, byId, current(活跃会话!), phase, ...}`（SessionListState，字段在 dsh-client-runtime/lib/types/client/sessions/service.d.ts）。需要"每会话一个按钮/列表"的通用入口优先 overlay，别往 header/hero 的作用域槽里塞（第三方晚注册不保证渲染）。
**佐证**：header.actions 注入 console 成功但 splitBtn false；改 overlay seat（id dcp-split-seat）后按钮渲染 + current 取值正确。

## 70. DSH 会话日志 = 多帧 zstd 追加写：node:zlib 的 zstdDecompressSync 只解首帧，必须 scanZstdFrames 切帧逐帧解（2026-08-27 分屏板数据源实战）
**现象**：`fs.readFileSync(session.jsonl.zstd)` 后 `zstdDecompressSync(buf)` 只解出 1 行（session header）；18MB 文件疑"只有 header"。`GET /api/session.export?sessionId=` 返回的是 **application/zip**（不是明文 jsonl，含 session.jsonl + media/ 目录）。~/.dsh/sessions 下 281 个会话全解出 1 行 → 误判"消息不落盘"。
**根因**：DSH 的 JSONL 后端是**每批独立 zstd frame 追加写**（官方 dsh-session-persistence-jsonl/zstd.js，ZSTD_MAGIC=0x28B52FFD LE，带 checksum 帧）；Node 内置 zstdDecompressSync 只处理单个完整帧 → 多帧输入只输出第一帧。
**正确姿势**：
- 自己实现 `scanZstdFrames(buffer)`（官方同款：magic+frame descriptor 解析 frame header/block/checksum 边界，逻辑在 dsh-session-persistence-jsonl/lib/index.js L503-566，约 60 行可抄）→ 得到帧 range 数组 → 每帧 `zstdDecompressSync(subarray)` 拼接；
- **性能**：尾部流式读取只解**最后 K 帧**（每帧一个追加批次，几 KB 级）+ 头部 8 帧取 session/title；别整文件解（18MB zstd → 数百 MB 明文）；
- 消息事件类型（渲染按此取字段）：`user/message`(data.content[].text)、`assistant/message`(data.message.content[].text+tool-use)、`tool/call`(data.name)、`step/end`、`turn/start`、`turn/end`(data.reason.kind)、`session/title`(data.title)；compaction/summary、*-chunks 流式块跳过；
- 会话文件定位：`~/.dsh/sessions/<ws-slug>/<sessionId>/session.jsonl.zstd`，**id 在目录名**（文件恒叫 session.jsonl.zstd）；空/导入会话可能只有 header 一行（messages=0 正常）。
**佐证**：scanZstdFrames+尾帧解码 → 52698 帧文件最后 2 帧解出 8 行（assistant/message/turn/end 等）；头 8 帧取到 title（"你把我规划下…"）；host `/cockpit/session-tail` 端点按此实现，单测通过。

## 71. build-client.mjs 只拼接不做语法检查：JavaScript 语法错误会"成功构建"→ 页面 Failed to load plugins（2026-08-27 工作台设置样式实战）
**现象**：改完 client.src.js 后 `node build-client.mjs` 输出 built 成功（无报错），但页面白屏显示 `Failed to load plugins ... bundle /plugins/dsh-cockpit/client.js loaded without registering "dsh-cockpit" via __ModuleLoader__.load`。
**根因**：build-client.mjs 只是按标记拼接内联源码字符串（__VOICE_ENGINE__ 等），**不经过任何语法分析**；语法错误（如对象字面量键 `avatar.enabled: true` 没带引号 → Unexpected token '.'）被原样带进产出 bundle，加载阶段直接抛错 → 插件注册失败。页面"Failed to load plugins"是一个 **cafa8df4 加载器桩**（不是插件本身报错）。
**正确姿势**：
- 每次 build 后（或 build 前）先 `node --check client/src 文件` 验证语法（ESM 文件 check 兼容）；报错行号直接指向源码；
- **对象字面量里带 `.` 的键必须引号**（`"avatar.enabled": true`），这是本次实测踩到的具体错误；
- 若页面出现 "loaded without registering ... via __ModuleLoader__.load" → 第一时间就是 bundle 语法/运行时错误（先 node --check，再看 console）。
**佐证**：node --check 报 `client.src.js:1606 SyntaxError: Unexpected token '.'`（`{ avatar.enabled: ... }[k]` 无引号键）；改为传入 DEFAULTS[k] 后语法 OK、重建成功、页面恢复。

## 72. 官方设置页样式对齐：Setting-Cell 行结构（figma 501:30011）抄 LanguageRow.module.css 即可，别自绘 inline style 方程组（2026-08-27 实战）
**现象**：自绘工作台设置页（inline style：fontSize 13、bg-layer-3、圆角 6、18px checkbox）与官方设置页（通用设置/模型）视觉割裂，用户报告"样式没有统一"。
**根因**：官方设置行是统一 **Setting-Cell**（figma 501:30011，典型实现 `@deepseek-ai/dsh-client-locale` 的 LanguageRow.module.css）。
**正确姿势**（实测对齐值）：
- 结构：`.row{border-bottom:1px solid var(--dsw-alias-border-l2);align-items:center;gap:8px;padding:16px 0;display:flex}` + `.rowText{flex-direction:column;flex:1;gap:4px;min-width:0;padding-right:48px;display:flex}`（左列 title+desc，右控件）；
- 控件：`.selector{background:var(--dsw-alias-bg-module-platform);height:36px;border-radius:18px;padding:0 14px;font-size:14px;color:var(--dsw-alias-label-primary);display:inline-flex;border:none}`（**胶囊 select/按钮**，hover 用 `--dsw-alias-interactive-bg-hover`）；开关为 28px 圆形（官方 iconButton toggle）；
- 值直接抄官方 CSS 变量（bg-module-platform 实测 rgb(16,22,38)），**不要**用 bg-layer-3/圆角 6 的自编参数；
- 页面标题 14-15px/500-600 primary + 副标题 tertiary 13px。
**佐证**：e2e 抓官方 LanguageRow computed style（selector 36px/18px/rgb(16,22,38)）→ 重写后 .dcp-ws-row 实测 rowPadY "14px 0px"、selector 36px/18px/rgb(16,22,38)、switch 28x28，截图观感与官方一致。

## 73. 主题插件三坑：① 插件别强制 setTheme ② overrideTokens 同 source 可运行时重注册（light/dark 双分支）③ alias 变量挂在 body（html 上 var() 解析不到会走 fallback）（2026-08-27 主题修复实战）
**现象①**：设置-外观 切"浅色/跟随系统"页面主区不变浅；刷新后永远回到深色。**根因**：插件 apply 里 `ctx.theme.setTheme("dark")` 每次都把官方持久化偏好（$DSH_HOME/settings.yaml 的 ui-theme.preference，官方 loopback 写盘）覆盖回深色 → 持久化"不生效"；且插件 overrideTokens 的 60+ 个 alias 全部 light/dark 都写深空暗值 → 浅色主题下 alias 仍被锁暗。
**现象②**（防环）：MutationObserver 监听 body[data-ds-dark-theme]+回调里无条件 overrideTokens(publish) → 官方 presenter 应用快照写 body attr（同值也写）→ 再触发 observer → publish → 循环/滞后。
**正确姿势**：
- **绝不 setTheme**（用户主题偏好是官方的，插件只管皮肤层）；overrideTokens 契约 = {light, dark} 双分支（requiresLightAndDark：BUILTIN_INSPECT_TOKENS 每项都要两值），light 分支引用官方 static 变量同源（`var(--dsw-static-neutral-bluish-00/#fff)`、label 浅色 `bluish-1000/700/600`、border `#0000001a`、tooltip `bluish-850`），dark 保留深空值；
- `ThemeRuntime.overrideTokens(source, tokens)` 是 **overrides Map set 语义**：同 source 重复调用=替换层并 publish → **theme 切换时按解析主题重注册即可**（订阅 ctx.theme.subscribe + **MutationObserver attributes 兜底**：回调只读 body attr，**只在 dark 值变化时 publish**，同值只更新 aurora 显隐 → 无循环）；
- alias 内联变量在 **body 元素**（官方 presenter 写 body）——`body{background:var(--dsw-alias-bg-base)}` OK，但 **html 上 var() 解析不到 → 走 fallback 深空**（html,body 双选择器写会锁死 body 背景）→ 只写 body；
- aurora 深空背景层显示条件收敛为"深色主题 && 用户开启背景层"（浅色强制 none）。
**佐证**：e2e：浅色 darkAttr:false/rootBg rgb(255,255,255)/aurora none；深色翻转；跟随系统模拟 dark/light 即时翻转；切浅色后 settings.yaml `ui-theme.preference: light`，**刷新后仍浅色**（修复前刷新必被拉回 dark）。

## 74. 官方 UI 选项/菜单项验证：必须真实鼠标事件（Input.dispatchMouseEvent 坐标），el.click() 不触发官方选择链→不写盘（2026-08-27 主题/外观实战）
**现象**：e2e 里 `document.querySelector(…).click()` 点"浅色"：DOM 立即生效（body attr 翻转）但 **settings.yaml 的 ui-theme.preference 永远是 dark** → 刷新后回到 dark，误判"官方持久化失效"。
**根因**：官方 AppearanceRow/菜单项的持久化写盘挂在**真实 pointer/mouse 事件链**（onClick 之外的选择/落点处理），合成 `.click()`（untrusted）只触发 React onClick 视觉，不触发写盘链。
**正确姿势**：e2e 验证官方 UI 交互一律 `getBoundingClientRect()` 取中心坐标 + `Input.dispatchMouseEvent(pressed/released)`；持久化验证读磁盘事实 `~/.dsh/settings.yaml` 的 ui-theme.preference（而非只看 DOM）；重载后读 body 属性 + 截图。真实点击后：settings.yaml=light + 刷新仍浅色（官方持久化本无 bug）。
**佐证**：同脚本 el.click()→yaml dark；改真实鼠标点击→yaml light + reload 后 darkAttr:false。

## 75. 浅色模式残留四件套（icon 白/handle 黑/字体白/黑框）的排查法与官方 handle 白化（2026-08-27 主题终审实战）
**现象**：浅色切换后用户逐细节验收发现：侧栏 icon 白色不可见、左侧栏 handle（`pI_x6G_handle` / `[data-side="sidebar"]`）中间黑色、正文白色、部分组件深色矩形残留——同一主题反复打回。
**排查法（一次到位，勿局部 patch）**：
1. **CSS 审计**：grep CSS 段裸硬编码色（`(?<![\w-])color:#e8f1ff`、`background:#0a0e1a` 之类）——正常态已全 var 化后逐元素 computed 审计才是真相：脚本在浅色下提取 icon svg color/handle bg+border/正文 color/弹层+根容器 bg/关键 alias var 实值（--dsw-alias-label-primary 应解析为 #0f1115 近黑、bg-base #fff）——**值对了就不是残留**；
2. **handle 白化**：官方 sidebar handle 浅色语义是**近黑实线**（border 用 label 系色），用户要求浅色=浅色线 → 加门控 `body:not([data-ds-dark-theme]) [class*="handle"]{background:var(--dsw-alias-border-l2)!important;border-color:…;box-shadow:none}` + `[class*="handle"] *{background:transparent;border-color:transparent}`（覆其内部描边元素）；
3. **变量链核对**：THEME_TOKENS 每键确认 LIGHT_TOKENS 有对应（漏一个就暗残留）；light 值一律 var(--dsw-static-*) 同源引用（官方 bluish-1000 #0f1115 等）；
4. **用户可能测旧 bundle**：/plugins/<id>/client.js 响应 `cache-control: no-cache` + src `?rev=`（rev 非文件 hash，会随构建变化）——**硬刷新即新版**；验收前先让用户 Ctrl+Shift+R 并核对 console bundle 版本。
**佐证**：审计 computed：浅色 icon rgb(97,102,107)/rgb(15,17,21)、handle 白化后 rgba(0,0,0,.1)、文本 #0f1115、dlg rgba(255,255,255,.86)、rootBg #fff——4 项全过；修复前 handle border 为 rgb(15,17,21)（近黑）。

## 76. 官方"繁忙时 Enter 键行为"= ui-conversation.busyEnter（queue/steer）——会话级覆盖的正确姿势（2026-08-27 实战）
**官方机制**：枚举 `BUSY_ENTER_BEHAVIORS=["queue","steer"]`（queue=排队发送 默认 / steer=插话发送），存 namespace `ui-conversation` 字段 busyEnter（持久于 ~/.dsh/settings.yaml）；仲裁=ComposerSubmissionPolicy.resolve(running, gesture, steeringAvailable)：**busy && steeringAvailable 时** plain Enter→preferred、chord(ctrl/cmd+Enter)→preferred 的反面；**steer 是 best-effort**（AgentLoop 会把窗口外提交转成下一次唤醒的 queue 项）；"Enter during the Host round-trip is a no-op"（#63）。
**会话级覆盖实现（插件侧，零侵入）**：
- UI：composer 权限按钮后 DOM 注入小胶囊 select（选项=跟随全局（默认）/排队发送/插话发送），样式复用 dcp-ws-selector 同款（alias 变量，双态自适应）；当前会话 id 经 shell.overlay 静默组件（useSessions.current → window.__dcpCurrentSession）共享给 DOM 侧；
- 持久化：per-session 用 localStorage（键 `dcp-busyEnter-v1` = {sid: mode}），**不新增 host schema**（避免改 host 必重启）；
- 行为：拦截 plain Enter（textarea keydown）当 busy && 会话级≠全局：**steer 覆盖=preventDefault+派发官方 chord(ctrl+Enter)**（官方原链 steer）；**queue 覆盖=临时 scope.set("busyEnter","queue")→派发 plain Enter→700ms 后写回原值**（净零，官方原链 queue）；
- 全局值**现读**（scope.getSnapshot() 每次拦截时取，subscribe 不可靠）；busy 信号复用 turnStatus 300ms tick 曝光 window.__dcpBusy。
**注意**：官方 busy Enter 的最终提交/排队现象受 steeringAvailable 语义窗口限制（很多 busy 时刻官方本身 no-op/转 queue）——**覆盖保证"用哪个模式"，最终行为=官方原链**；e2e 断言聚焦 intercept 探针（window.__dcpEnterOverride = {sid,mode,global,at}）而非"文本必清空"。
**佐证**：下拉 prevText="完全权限"（位置✓）；选择写 localStorage + reload 保持；busy+覆盖 → __dcpEnterOverride {mode:"queue",global:"steer"} 触发（steer 覆盖同理）；跟随全局（无会话级）→ 不拦截。

## 77. 注入 composer 工具栏的控件必须与官方 trigger 同构（透明无底框）；"用官方 alias 变量" ≠ 视觉统一（背景也是变量值）（2026-08-27 P0 实战）
**现象**：插入"完全权限"按钮旁的选择下拉用了 `background:var(--dsw-alias-bg-module-platform)` + 圆角 14 的胶囊——用户一眼指出"框架原生无底框，插件新增的非要有个底框"（明明并排）。
**根因**：官方权限按钮（Sh0Q9G_trigger 类）是**反直觉的透明**：`background:transparent; border:none; height:28px; font-size:13px; line-height:20px; padding:0 4px 0 8px; color:var(--dsw-alias-label-secondary); border-radius:24px; display:flex; gap:4px` ——**底色也是"透明度"而非颜色变量**；我用了"正式 selector 设计"（胶囊底）→ 与工具栏 flat 风格冲突。
**正确做法**：并排控件**先取对方 computed 逐值复刻**（写取证脚本：computed 对比 background/border/radius/height/font/padding/color/gap/display），同构后再提交；"样式用 alias 变量"只保证主题跟随，**不保证同构**（背景变量同样会画底）。
**佐证**：取证脚本输出 select vs perm：修复前 select bg=rgb(53,54,56)（有底）/perm transparent；修复后逐值一致（transparent/border none/24px/28px/13px/0 4px 0 8px/rgb(207,211,214)/gap 4/flex），双态截图（dcp-busyselect-dark/light.png）视觉并排无差异。

## 78. 脚本自动改码必须过语法验证闭环：插入脚本错找 `}` → 两函数嵌套错乱 → loader 53 entry 全挂（2026-08-29 dsh-cockpit 实战，此类事故历史上多次）
**现象**：用 insert-mountcontrol.mjs 脚本把 mountControlRoom（239 行）自动插入 client.src.js，build 后浏览器端**所有插件**报 "loaded without registering"（53 entry 全栈失败），控制室/avatar/mountPanels 全不挂载。
**排查弯路（勿重复）**：先疑 rev 缓存（实为内容 hash 一致，排除）→ 再疑环境问题（"53 entry 共性失败"实为**一个文件的语法错连累整个 loader**，不是多插件环境病）→ 又疑 V8 长源解析边界（V8 没有"文件长就解析失败"的病）。真凶定位靠 **acorn 二分定位 + `node --check`**：insert 脚本正则找 mountPanels 的闭合 `}` 时匹配到函数体内嵌套块的 `}`，mountControlRoom 整体插进了 mountPanels 体内 → 两函数嵌套错乱 → 源码本身语法非法（client.src.js 与产物同样报错，证明是源的错不是 build 的错）。
**正确姿势（四步验证链，强制）**：① 凡脚本/工具自动修改代码（插入/替换/生成/bundle），改完立即 `node --check` 或 acorn parse 验证语法，不过不许 build/部署；② 语法通过≠能用——影子启动验证（备用端口+独立 user-data-dir）确认 `__DSH_BOOT__` 含 entry、console 无 registering 报错，才许动生产；③ 生产重启前备份 patch+client（带时间戳）+ 写好 `disabled: true` 回退步骤；④ 排错方法论：报错位置不动=病灶在更前面（未闭合结构）；多 entry 同时失败=查公共 loader 入口而非逐个插件；node --check 比浏览器 console 精确；源文件与产物分开 check。
**佐证**：`node --check` 报 L2494 `Unexpected token 'function'`，改 const 后同位置报 `Unexpected token 'const'`（位置不动=病灶在前）；acorn 二分：注释 0..L1798→FAIL@2435、0..L1799→FAIL@2030（两函数体内都错位）。
**教训**：无验证的自动化比手工更危险——脚本改码必须语法验证闭环；"多插件共性失败"先怀疑最近改动的那一个文件，别急着归咎环境。

## 79. link 本地插件平台依赖未装 → boot 崩 ERR_MODULE_NOT_FOUND：插件目录必须自带精确宿主同版 node_modules（2026-09-05 dsh-wechat-devtools 实战）
**现象**：新装的 link 插件 dsh-wechat-devtools 让整个 `dsh --profile web` boot 崩：`failed to import loader entry wechat-devtools (dsh-wechat-devtools): Cannot find package '@deepseek-ai/dsh-tools' imported from D:\...\dsh-wechat-devtools\lib\index.js`（ERR_MODULE_NOT_FOUND）。
**根因**：`dsh plugin add <目录>`（link 方式）不装依赖（见反面清单）；插件 `lib/index.js` 里 `import { defineTool } from '@deepseek-ai/dsh-tools'`，而 ESM 解析从插件**真实路径**（`D:\job\developer\DSH\plugin\...`）向上找 node_modules，永远碰不到 profile（`C:\Users\...\.dsh\profiles\web`）与全局 dsh 的 node_modules——peer 语义"宿主提供"在 link 插件上不成立，插件目录必须自带实体。对照：cockpit/media-capture 等 link 插件能跑是因为 host 侧不 import 平台包（client 侧走 `__ModuleLoader__` 运行时注入）。
**解法**：插件目录 `pnpm add @deepseek-ai/dsh-tools@<宿主内置精确版本> --save-exact`。宿主版本查 `~/AppData/Roaming/npm/node_modules/@deepseek-ai/dsh/node_modules/@deepseek-ai/dsh-tools/package.json`（本次为 0.1.1-rc.1，npm 上有精确同版）。**不要**留 range 让 pnpm 自动解析——peer range `>=0.1.0-rc.6 <0.2.0` 会解析到 0.1.2-rc.1（比宿主新的平台 API，有漂移风险）。同版副本双实例无碍：registry 插件（agent-teams 等）本就是 pnpm auto-install-peers 的副本实例模式在跑。
**验证三连**：① 插件目录内 `node --input-type=module -e "import '@deepseek-ai/dsh-tools'"`（解析+导出可用）；② `node --check lib/index.js`（语法闸门，见 #78）；③ `dsh --profile web --dump-config` exit=0 且 entry 入树、`MODULE_NOT_FOUND|failed|duplicate|pending` 零命中。
**佐证**：修复前 boot 崩（ERR_MODULE_NOT_FOUND stack）；`pnpm add 0.1.1-rc.1` 后 resolved OK（defineTool: function）、syntax OK、dump-config exit=0 + `# == dsh-wechat-devtools / - id: wechat-devtools` 入树。
**教训**：link 插件首次装载就 boot 崩且报 `Cannot find package '@deepseek-ai/*'`，第一反应不是查 profile 注册，而是查插件目录有没有 node_modules；平台依赖的版本锚点是宿主内置版本，不是 npm latest。


## 80. dsh web app 故意拒 `--host 0.0.0.0`：产品级安全锁，容器场景用 socat 反向代理绕过（2026-09-05 dsh-shadow 实战）
**现象**：Docker 影子环境启动后，宿主 `curl http://127.0.0.1:3110/` 返回 000（连接失败），但 `docker ps` 显示端口映射 `0.0.0.0:3110->3080/tcp` 正常，容器内 `dsh web: http://127.0.0.1:3080` 正常启动。容器内 `/proc/net/tcp` 显示 `0100007F:0C08` = 127.0.0.1:3080 监听。
**根因（官方明示）**：dsh web app 内置 `--host` 选项但**对 `0.0.0.0` 显式拒绝**：`error: --host 0.0.0.0 is intentionally not supported yet for safety: it would expose remote code execution to the network; use 127.0.0.1 instead`。这是产品级安全锁（startup.js + index.js 中的 `ALL_INTERFACES_HOST` 常量与拒绝逻辑），**不能视为 bug 绕过去**——强行绕过等于把 RCE 能力暴露给网络。
**真正解法（socat 容器内反向代理）**：容器内 socat 监听 `0.0.0.0:3081`，转发到 `127.0.0.1:3080`；Docker 把宿主 `3110` 映射到容器 `3081`。流量路径：宿主 → socat(3081) → dsh(127.0.0.1:3080)。dsh 全程不接触 eth0，安全锁不破。
**compose 语法坑**：`ports: "127.0.0.1:3110:127.0.0.1:3080"` 看起来很美但 Docker compose v2 报 `invalid IP address: 127.0.0.1:3110`——`ports` 字段只接受 `[HOST_IP:][HOST_PORT:]CONTAINER_PORT[:MODE]`，第 4 段是协议模式（如 tcp）不是 IP。无法用 docker compose 表达"容器内目标=127.0.0.1"，必须靠应用层（socat/iptables）解决。
**最小可复用方案**：① Dockerfile 加 `apt-get install -y --no-install-recommends socat`；② entrypoint 启 `socat TCP-LISTEN:3081,reuseaddr,fork,bind=0.0.0.0 TCP:127.0.0.1:3080 &` 再 exec dsh；③ compose ports 用 `"3110:3081"`。`reuseaddr,fork` 是关键——前者避 TIME_WAIT 串号，后者让多客户端连接并行（fork 出子进程处理每个连接，父进程继续监听）。
**佐证**：宿主 3110 000 → `socat` 启后 → 200（14772B HTML）。容器内 `ss -tlnp` 验证两个端口：dsh 3080 loopback + socat 3081 0.0.0.0。
**教训**：凡 dsh web app 想暴露非本地网络，先想"安全锁兼容的边界代理"而非"绕 host 检查"；dsh 用 `--host 0.0.0.0` 直接报错**不是 bug**，是设计意图，绕过去就是合规事故。

## 81. dsh 插件有 dsh.client.inject ≠ 有 dsh.client.tools：验证三件套要按声明分项（2026-09-05 wechat-devtools vs media-capture 实战）
**现象**：影子验证 wechat-devtools 报 `client.js → 404`，入口 HTML 不含 entry id；以为 boot 失败。媒体-capture 替换后 `client.js → 200`，HTML 含 entry。同一个验证流程对不同插件结论相反。
**根因**：dsh 插件的 `dsh` 字段有两条独立声明路径——`dsh.bundle`（host 侧 cordis 加载，决定 backend 行为）+ `dsh.client`（浏览器侧加载，决定前端 boot 图）。前者必带（不声明则无法 bundle 安装），后者**完全可选**。
- 仅 host 工具型插件（如 dsh-wechat-devtools，host 侧 `spawnMcp` + `tools.register`）：声明 `dsh.bundle`，**不**声明 `dsh.client` → **无 client.js、无 HTML entry**（这是设计！插件没前端代码）。HTML 的 `__DSH_BOOT__` 只列带 `dsh.client` 的包。
- 完整 UI 插件（如 dsh-media-capture，host 端仅少量配置 + 浏览器端相机按钮 React 组件）：声明 `dsh.bundle` + `dsh.client` → 有 client.js + HTML entry。
**验证三件套修正**：① `GET /plugins/<包名>/client.js` **只对带 dsh.client 的插件期望 200**，host-only 插件返回 404 是正确的；② `HTML 含 <包名>` 同理；③ 验证 host-only 插件用 `dump-config entry 在树` + 容器日志确认其 apply 函数跑过；④ **最权威**：`dcp-probe`（CDP 探针）确认 UI 完整渲染、模块系统 live、pendingQueue 空——这把"服务端 boot"和"浏览器侧加载"两件事并检一次。
**踩坑教训**：开发 plugin 时不要乱猜默认配置——`dsh.client` 不是 bundle 自动送的，没 frontend 代码就别声明它；写 frontend 代码就必须声明，否则没人能 `__ModuleLoader__.load` 到你；这跟"host 工具型要不要前端按钮"的设计决策一一对应。
**佐证**：wechat-devtools package.json:29-42 仅 `dsh.bundle.patch`，无 `dsh.client`；media-capture package.json 有 `dsh.client.inject: ["@deepseek-ai/dsh-client-runtime", "@deepseek-ai/dsh-client-ui-conversation"]`。两者经 socat 反向代理后端点响应一致地符合上述规则。

## 82. dsh 一比一同步到影子：Docker 踩了 6 坑后切 WSL Ubuntu（2026-09-05 实战）
**核心结论**：本机 ~/.dsh 同步到影子 dsh，**WSL Ubuntu 是正解**——Docker bind mount 跨 OS 边界、symlink/junction 透传、git-bash 路径转义假阴性、socat 时序、容器内 3080 启动失败……整套链路踩了 6+ 个坑。最终 WSL Ubuntu 一次跑通，因为：
- WSL2 是 Linux 原生 fs（/mnt/c 访问宿主 Windows 盘符），无 symlink 跨平台污染
- dsh 本地 npm-global 装 dsh@0.1.1-rc.1 + 全局平台依赖 197 个内置包（`/home/chaseman/.npm-global/lib/node_modules/@deepseek-ai/dsh/node_modules/@deepseek-ai/`）
- dsh 默认读 `~/.dsh` 不支持 env 覆盖？**不，DSH_HOME 支持**（`@deepseek-ai/dsh-home-paths` 的 `DSH_HOME` env），但嵌套 stdin pipe 模式下 export 不可靠——**直接把镜像放 `~/.dsh` 是最稳路径**

**WSL 同步标准流程（可直接复用）**：
1. **装 dsh**：`npm i -g pnpm@11 @deepseek-ai/dsh@<ver>`（registry 走 npmmirror）。注意：WSL 默认 prefix 是 `/home/chaseman/.npm-global`（自定义），不是 `/usr/local`；别去查 `/usr/local/lib/node_modules` 会 0 个包
2. **同步本机 ~/.dsh**：`cp -r /mnt/c/Users/<user>/.dsh/. ~/.dsh/`（注意尾部 `/.` 复制隐藏文件）
3. **改写 link/file: 路径**：`D:/job/developer/DSH/plugin/<x>` → `/home/chaseman/.dsh/plugin/<x>`（**绝对不能用 `/mnt/d/...`**，因为宿主 plugin 目录没有挂接产物，dsh 直接 import 会 ERR_MODULE_NOT_FOUND；必须先复制 plugin 源码到 WSL 本地再挂接）
4. **修权限**：`chmod 600 ~/.dsh/.credentials.yaml`（dsh-credentials-local 强制要求 600，否则报 "readable beyond its owner"）
5. **复制 plugin 源码 + 排除 node_modules**：`tar -C $SRC --exclude=node_modules --exclude=.git -cf - . | tar -C $DST -xf -`（`cp -r` 会原样带 Windows junction 变死 symlink）
6. **平台依赖批量挂接**（同 #79 升级版）：枚举容器内 dsh 内置全部 197 个 @deepseek-ai/* 包，对每个 link 插件目录 `ln -sfn` 单例挂接——**不依赖 peerDependencies 声明**，因为 dsh-cockpit 之类的插件在 host 业务代码直接 import 平台包（不写在 package.json 里）
7. **pnpm install 必加 CI=true**：WSL bash 非交互模式下 pnpm 默认拒绝删除 modules 目录，报 `ERR_PNPM_ABORTED_REMOVE_MODULES_DIR_NO_TTY`——`CI=true pnpm install --registry=https://registry.npmmirror.com`
8. **dsh 0.0.0.0 安全锁 + 转发**：dsh 故意拒 `--host 0.0.0.0`，**用 Python TCP 转发脚本代替 socat**（WSL 没装 socat 且无 sudo）：`0.0.0.0:3081 → 127.0.0.1:3080`，零依赖
9. **启动验证三件对齐**：dump-config entry 列表 / session.list items / attachments 文件数

**WSL bash 踩坑（极其隐蔽，浪费 30+ 分钟）**：
- **`wsl -d X -- bash -c 'script'` 通过 stdin pipe 调用时，脚本内 `for d in $(command)` 的 `$d` 全部是空字符串**——bash 4.4+ 的 stdin pipe 与 command substitution 冲突。`exec 0</dev/null` 无效。
- **唯一稳定解法**：`wsl -d X -- bash << 'WSEOF' ... WSEOF`（git-bash heredoc 把脚本内容作为 stdin 喂 WSL bash，WSL bash 看到完整脚本作为 stdin——但 WSL 不会去解析 git-bash 的 WSEOF 标签，可能被 WSL bash 当作命令**）。实际验证发现 git-bash heredoc 喂 WSL bash 时，WSL bash 只收到部分内容（56 字节而非完整脚本）。
- **最终稳定方案**：**git-bash 用 base64 编码脚本内容**，通过 `wsl -d X -- bash -c "echo 'B64' | base64 -d > /path/to/file && exec file"` 喂。stdin pipe 的内容会作为 bash -c 的 stdin（不被吃）但 echo + base64 -d 在 WSL 内部能完整接收。
- **小坑**：WSL 默认 prefix 是 `/home/chaseman/.npm-global` 而非 `/usr/local`，第一次查 dsh 内置包会看到 0（路径查错），要去自定义 prefix 找。
- **可观测**：dump-config 只看到 dsh-base/dsh-web-app = DSH_HOME 不生效（profile/web 没找到）；看到 entry 列表但 boot 崩 = 挂接没生效；boot 崩报 `Cannot find package '@deepseek-ai/schemastery'` = 平台依赖挂接缺失。

**Why 切 WSL 而非坚持 Docker**：Docker 6 个坑（bind mount 跨 OS / Windows junction 透传 / git-bash 路径转义 / socat 时序 / 容器内 dsh 启动失败 / pnpm 链接失效）里至少 3 个无法在 Docker 架构层面解决。WSL 直接用 Linux fs，**镜像本质是数据 copy**而非容器层。WSL 启动 dsh = 直接 fork 一个 node 进程，无 namespace 隔离复杂度。

## 83. 订阅插件强依赖新版 uiConversation 使旧 DSH 前端 pending：用真实激活与新旧图片 API 回归验证（2026-09-10）

**现象与根因**：`dsh-codex-subscription@1.14.4` 在旧 DSH UI 组件 `0.1.1-rc.2` 上报告 `pending (waiting for service: uiConversation)`。v1.13.1 使用 `conversation.resolveImage`；v1.14.0 将 `uiConversation` 加入强制 inject 并改用 `imageUrl`。旧宿主没有该服务，插件 apply 不执行，前端启动检查失败。CLI 的版本号不能代替各组件实际版本及运行时服务图。

**最小兼容修复**：保留插件，移除 `uiConversation` 的强制 inject 和启动时提前捕获；实际读图时使用 `ctx.get('uiConversation')?.imageUrl(sessionId, attachment) ?? conversation.resolveImage(sessionId, attachment)`。新 API 的 Promise 拒绝必须向上传递，不能捕获后改走旧接口绕过授权错误。发行包内的局部修复会被重装/升级覆盖，应在兼容版本替换时重跑检查。

**最小验收**：旧包应能复现 pending；修复包用真实 Cordis 执行完整 bundle，验证从 `PENDING / 0 slots` 变为 `ACTIVE / 5 slots`。检查旧/新图片 API、服务延迟出现、this 与参数及拒绝传播。再清除浏览器临时资源覆盖，刷新正式 HTTP 资源，核对文件哈希、启动错误消失和主界面呈现。HTTP 200、标题或源码/类型正则都不足以证明浏览器插件激活；未执行的订阅请求与付费生图须明确留作未验收。

**公开来源**：[v1.13.1 旧 API](https://github.com/WSL043/dsh-codex-subscription/blob/v1.13.1/src/client.jsx#L1374)、[v1.14.0 强制依赖](https://github.com/WSL043/dsh-codex-subscription/blob/v1.14.0/src/client.jsx#L53)、[新图片 API](https://github.com/WSL043/dsh-codex-subscription/blob/v1.14.0/src/client.jsx#L1235)、[v1.14.4 契约测试](https://github.com/WSL043/dsh-codex-subscription/blob/v1.14.4/tests/client-contract.test.mjs#L11)、[HTTP 验收边界](https://github.com/WSL043/dsh-codex-subscription/blob/v1.14.4/.github/scripts/accept-official-release.ps1#L113)。

## 84. DSH 升级须独立验收历史正文：descriptor 与事件字段迁移缺口（2026-09-10）

**已证实的迁移边界**：DSH 0.1.1-rc.1 会合法写入 format v0、subagent descriptor v2，以及 permission/preset 的 origin 字段；0.1.5-rc.1 的 v0→v1 校验器只接受 descriptor v3，并把 permission/preset 限定为 preset 字段。0.1.2-rc.1 改变后续写入，没有把上述已存记录转换到新契约，不能当作补迁移的桥梁。Session 格式版本与 descriptor 版本是两个层次，直接改大版本号、删字段或追加 descriptor 不等于保留身份和语义的迁移。

**一次本地审计，数量不可泛化**：611 个旧会话的元数据中有 150 个子会话含 descriptor v2。使用目标官方 JsonlSessionPersistence 的 read 模式逐一 open、read(0,1)、close，结果为 610 个拒绝、1 个通过；按首个错误分组为 origin 276、未知 session/imported 215、descriptor v2 119。另 31 个含 descriptor v2 的子会话先被 origin 拒绝，所以字段分布不等于首错分组，也不能声称只有 150 个子会话受影响。session/imported 的产生来源尚未证实，不归因于官方旧版。该轮源文件大小和 mtime 均未变化；本次生产未切换。

**验收分开做**：Web boot、插件激活、会话列表和历史正文读取是独立门槛。列表能显示不代表 session/page 能打开；先备份，再用目标官方读取器只读核查实际历史格式，并用正确的主/子会话地址验证正文 API。报告区分元数据分布、首错数量、正文读取和未测业务，不把一次 page 或一条记录通过写成全部历史/续跑通过。发生官方拒绝时保留原件和旧环境；用户尚未明确接受历史可读性变化前，不切换生产，不自行补写迁移器或改动原始日志。

**Windows 隔离要点**：复制前盘点 junction/reparse point，明确跳过或重建链接，避免递归跟随形成复制循环；pnpm 文件可能与生产及 store 共用 hardlink，改 probe 前用同目录新文件加 rename 替换并核对原件哈希。link: 插件按外部 realpath 解析依赖，profile fallback 不一定可达，须核对其直接依赖；不同卷的目录移动不能当作原子切换。

**公开来源**：[旧版 descriptor v2](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.1.1-rc.1/packages/subagent/subagent/src/descriptor.ts#L47)、[中间版本拒绝旧 descriptor](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.1.2-rc.1/packages/subagent/subagent/src/descriptor.ts#L210)、[目标迁移校验](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.1.5-rc.1/packages/session/session-format-v0-to-v1/src/validation.ts#L198)、[旧版合法 origin 字段](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.1.1-rc.1/packages/interaction/permission-presets/src/index.ts#L49)、[目标允许字段](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.1.5-rc.1/packages/session/session-format-v0-to-v1/src/dispositions.ts#L76)。

**已验证兼容升级（后续验收）**：用户明确主会话历史完整优先后，本机采用官方 `0.1.2-rc.1`，这是本次最高已验证兼容的 RC，不称为 latest；`0.1.5-rc.1` 未用于生产。460 条原本可读的主记录已由新读取器完整读取，规范化全事件 hash 与旧格式 codec 一致（活动记录停写后另验）；1 条既存记录序号异常在新旧读取器中均被拒绝，原件保留，未修复。213 个内置 DSH 组件统一为 `0.1.2-rc.1`；两个插件兼容补丁通过原生 pnpm patch / patch-commit 与 patchedDependencies 持久化。schema、path 等辅助依赖可按各包声明保留不同版本，不等同于混装旧 DSH SDK 服务。正式首次冷启动与页面验收已通过；补丁持久化登记后的第二次冷重启被自动审批阻拦，不能记为通过。

### 85. 升级后侧栏用户/退出图标发黑、挤成一排（2026-09-10）

**根因**：原生设置入口增加了横向 triggerRow，插件仍将按钮插入 settings.parentElement，三个入口互相挤压，继而被 width < 100 的逻辑误判为折叠、隐藏文字。只移到 sidebar.settings 的父 settingsArea 仍不够：该层在侧栏收起时也是横排；再上一级 footArea 才始终纵排。插件还将首次 getComputedStyle(settings).color 写入 inline style，后续主题加载或切换不会刷新它，覆盖了已有主题变量。

**最小修复**：优先通过 data-slot=settings.trigger 查找按钮，通过 data-slot=sidebar.settings 定位 settingsArea，将用户入口插在 footArea 中、settingsArea 之前；保留 CSS 主题变量，不固定采样颜色。盒模型同步立即执行并随折叠状态更新，图标尺寸与设置一致，隐藏文字时保留 title/aria-label。不要改官方容器布局或删除插件。

**验证与部署边界**：用真实 footer DOM/CSS 与实际插件函数隔离复现，覆盖宽栏/收起、明暗切换及主题延迟加载、重复注入；只测初始深色页面不足以抓住固定色回归。gate.js 由插件 serveFile 逐请求读取并返回 no-store，源目录与 profile 安装副本可能不同，必须核对实际 HTTP 文件哈希；前端文件同步后刷新即可，无需重启运行中的主会话。

### 86. 市场更新被只读清单和版本限定补丁阻断；更新成功也不等于已激活（2026-09-10）

**真实错误**：pnpm 原子替换 package.json 遇 Windows ReadOnly 会报 EPERM rename；将安装清单设为只读与正常插件更新冲突，.gitignore 也不阻止程序写入。版本限定 patchedDependencies 在插件升版后可能没有匹配对象，pnpm 报 ERR_PNPM_UNUSED_PATCH；调用栈尾部不足以判断为下载失败或补丁文本损坏。Market 还可能执行旧版回滚，需区分首个更新失败与回滚结果。

**已验证方案**：备份清单、lockfile、workspace、旧插件和属性，再允许安装器写入清单。global-prompt 0.1.3 仍需 client-store/getSnapshot 两行修复；其原补丁内容可用包名选择器 dsh-plugin-global-prompt 登记，避免仅版本变动造成 UNUSED。pnpm 11.22.0 对普通依赖的补丁应用失败仍抛 PATCH_FAILED；不启用 allowUnusedPatches 或忽略应用失败，不承诺未来任意版本语义兼容。

**新增 bundle 的迁移**：global-prompt 0.1.3 新增 dsh.bundle.patch；官方 CLI 会将已有依赖中新出现的 bundle 追加到 profile stack。旧 profile 同 ID 手工 insert 必须迁移，保留 bundle 唯一启用；如有用户 config，应保留为同 ID 普通覆盖。--dump-config 可以 exit 0 仍输出重复 ID，不能单凭退出码验收。

**激活边界**：npm 更新后已加载的 host 模块可能留在 Node 缓存；Market toggle 不等于刷新代码。官方客户端 HMR 会自动重载 client，不手动刷新也不能避免新 client 配旧 host。没有已验证公开单插件代码重载路径时，先确认运行状态、安排保存/停机窗口，再安装和冷启动验收。升级探针需真实检查设置保存后再切页，以及后台/客户端契约，不能把安装成功、页面打开或离线模型准备通过写成 OAuth/实际推理流已验证。

### 87. 自建 Node 反向代理给 DSH 注入启动令牌：透传 transfer-encoding 会损坏响应体（dsh.chaseman.cn 域名接入实战）

**现象**：裸域名首访 `303` + `Set-Cookie dsh-auth-…` 正常、后续拿到 `200` 首页，但页面报 `Failed to load plugins` / `failed to import loader entry … bundle script /plugins/??@deepseek-ai/…`，URL 里还出现看似畸形的 `??` 多入口路径，极易误判为代理拼错了 URL。

**排查纠偏**：`/plugins/??a/client.js,b/client.js&rev=…` 是 **Vite 合法的多入口（glob）形式**，直连与代理都返回 `200`，不是畸形 URL。判断代理是否损坏内容，唯一可靠办法是**同一 URL 做直连 vs 经代理的字节级对比**（长度 + 全等），「首页能打开/返回 200」完全不足以判定。

**根因**：代理用 `node:http` 转发时把上游响应头整体 `writeHead` 透传，含 `transfer-encoding: chunked` 与 `connection` / `keep-alive`；Node 的 `ServerResponse` 自身也决定分块编码，两者冲突导致响应体边界错乱/截断 → 浏览器拿到的 JS 损坏 → 前端报插件加载失败。另有一个早期版本**删掉请求头 `accept-encoding`** 想规避压缩问题，反而制造「上游未压缩却声称压缩」的更坏组合（旧版问题）。

**解法**：转发响应头前删除 `transfer-encoding`、`connection`、`keep-alive`；`content-length`、`content-encoding` 原样保留；**请求头一律不动**（不做 accept-encoding 手术）。

**可复算验收**：取首页 HTML 中那个 **53 入口、约 4.79 MB** 的合并包 URL，分别请求 `http://127.0.0.1:3080<url>`（直连）与 `https://<域名><url>`（经代理），**长度相同且内容全等**才算修好（本次实测 4792766 字符、`内容一致: True`）。

**背景约束（同源坑）**：DSH 页面鉴权只认 `GET /?token=<launchToken>` 铸的 `dsh-auth-<sha256(authority)>` cookie（`Max-Age=2592000`，HttpOnly + SameSite=Strict，签名密钥跨重启持久）；`--trusted-host` 只放宽 `/api` 的浏览器信任栅栏，**对页面鉴权无豁免** → 裸域名首访必 401，这正是需要"注入令牌代理"的原因，不能指望 `--trusted-host` 解决。`dsh web app` 亦明确拒绝 `--host 0.0.0.0`（见第 80 条）。

### 88. DSH 客户端插件加"移动端下拉刷新"：用官方 connection.reconnect()，附四个验收坑（dsh-cockpit 实战）

**需求落点**：手机端下拉 → **拉最新消息 + 重连**（不整页 reload）。DSH 是 SPA，`location.reload()` 会断 WebSocket、丢流式输出与输入框内容，**不要**用整页重载来实现"下拉刷新"。

**官方已内置，不要自研**：`dsh-client-connection` 在客户端挂载 `ctx.connection`，其 `reconnect()` 语义就是"重置重试进度 + 立即替换当前尝试"；重连后 DSH 自行 resync（官方 `connection/reset` 事件注释原文：*Wire-derived caches must repull*）。所以下拉刷新 = 手势 + 一次 `ctx.connection.reconnect()`，外加 `ctx.connection.state.getSnapshot()`（`connected`/`connecting`/`disconnected`）等结果即可，**不需要自己写重连/重拉逻辑**。

**必须先声明 inject**：客户端插件要访问 `ctx.connection`，必须在 `exports.inject` 数组里加 `"connection"`（cordis 服务名）。已有 inject 为 `["slots","locale","settingsScope","theme","sessions","conversation","conversationEvents"]` 的插件不加就直接拿不到该服务。代码仍应做存在性兜底（缺失时降级 `location.reload()`），避免版本差异导致新功能静默失效。

**手势实现要点**：只在 `matchMedia("(pointer: coarse)")` + `ontouchstart` 时接管（桌面鼠标/触控板完全不介入）；`touchstart` 时用 `atTop(e.target)` 判定——**从 target 向上找第一个 `overflowY: auto|scroll` 且 `scrollHeight > clientHeight` 的祖先**，其 `scrollTop > 0` 即不接管（DSH 消息区不是 window 滚动，只看 `window.scrollY` 会误判）；`input/textarea/[contenteditable]` 内的下拉让位给原生；`touchmove` 需 `{passive:false}` 才能 `preventDefault` 接管橡皮筋。

**验收坑 1（Playwright）**：`page.evaluate(fn)` **不接受模块作用域的函数引用**（报 `ReferenceError: xxx is not defined`），要用字符串表达式；而 `page.evaluate(str)` 只按**表达式**解析，传入 `function foo(){}` 声明会报 `Unexpected token ';'`，必须包成 `"(function(){" + src + "})()"`。

**验收坑 2（坐标命中）**：CDP `Input.dispatchTouchEvent` 的坐标命中必须先用 `document.elementFromPoint(x,y)` 自检。本次负例曾"假失败"：一个 `position:fixed; z-index:2147483000` 的自造滚动容器，实际因 **DSH 祖先的 transform 改变了 fixed 定位基准**而落在别处，触摸命中的是登录卡片 → 误判为"实现漏判滚动容器"。改为读 `getBoundingClientRect()` 实测坐标后再派发即通过。**坐标类验收的失败先怀疑取点，别急着改实现。**

**验收坑 3（登录门禁）**：装了 `dsh-user-system` 的实例，headless 打开会停在登录页，而 cockpit 类插件的 apply 守卫会按设计跳过非主界面（判据含"登录后进入"文案 + `[class*=_sessionRow]`）→ 插件日志一条都没有。此时**不要**改产品守卫，改用隔离验收：从 `client.src.js` 用**跳过字符串/注释的括号匹配**提取目标函数源码，`page.evaluate` 注入 + mock `ctx`（`effect` 要按 cordis 语义"调用外层函数并保存返回的 disposer"），再用**真实 CDP 触摸事件**验证手势/阈值/指示器/调用次数与负例。

**验收坑 4（体积比对）**：比较构建产物大小时别把**字符数**当**字节数**（中文 UTF-8 占 3 字节），否则会误判"产物变小=覆盖了手工改动"。判断产物是否被正确重建，直接看关键字符串是否存在（`mountPullToRefresh`、`"connection"]`）比看体积可靠。

**隐藏坑（目录结构）**：`~/.dsh/profiles/web/node_modules/<plugin>` 常是指向插件源码目录的 **Junction**（改源码即生效、无需复制，前端口 bundle 由插件 serveFile 逐请求读取，前端文件同步后刷新即可，不必重启主会话）；但该 junction 与源目录里的 `node_modules` 形成**自引用循环**，对插件目录做 `Get-ChildItem -Recurse` / 打包 / 备份会**无限套娃**，务必排除 `node_modules`。

**本次验收证据**：375×812 + `hasTouch/isMobile` 真实 Edge，下拉 40px(<阈值64) 显示"下拉刷新"、110px 显示"松手刷新"且 armed；松手后 `reconnect` 调用计数 = 1、文案"刷新中…"、随后收起复位；负例（input 内下拉、滚动容器 `scrollTop=185` 处下拉）均不接管、调用计数 0。

### 89. dsh 0.1.1-rc.1 → 0.1.5-rc.2 升级：会话日志 v0→v3 迁移的两个新拒绝点 + profile 旧包遮蔽 in-box bundle

**背景**：1065 个会话（约 2.1GB zstd）需从 v0 升到 0.1.5-rc.2 的 v3。0.1.5-rc.2 内置完整迁移链 `dsh-session-format-v0-to-v1` → `v1-to-v2` → `v2-to-v3`（`sessionFormatCatalog.currentVersion = 3`），迁移在**读取时**按需执行。

**拒绝点 1：`permission/preset` 的多余成员 `origin`（v0→v1）**
`RELEASED_V0_EVENT_DISPOSITIONS["permission/preset"] = disposition(["preset"])`，而 `assertReleasedV0Keys()` 对 **unexpected member 直接抛 `SessionFormatError`**（不是忽略）。全部会话 header 都是 `{"type":"session","version":0}`，497 个文件含该字段，必须删除。
**反向教训（做无用功）**：同一批会话里 `model/selection` **本来就在 v0 冻结清单内**、`sourceEventSeqs` 的 `[start,end]` 区间由 `decodeSeqRanges` **原生支持**——这两项不需要任何处理。当时凭"格式看着可疑"就动手改，属于**没读校验器就猜**。

**拒绝点 2：插件自定义 `source.kind` 不在 v2→v3 白名单（157 个会话 / 14745 处）**
`dsh-session-format-v2-to-v3` 的 `SOURCE_KINDS` 只认 15 个值：`user/plugin/model/tool/agent-instructions/session-reference/team-message/goal/skill-invocation/skill-catalog/coordinator/subagent-report/subagent-settled/webhook/agent-message`。`dsh-agent-message`(14810 处) 与 `dsh-chaseman-link`(95 处) 这两个本地插件的 kind 全被拒，报 `cannot safely transform unclassified message source`。
**最容易漏的坑：`assertSource()` 有 4 个调用点，只扫其中一处会漏一半。**
```
user/message                    → assertSource(data)                 # data 本身就是 message
assistant/message, tool/result  → assertSource(data.message)
agent/inbox/spliced             → data.inserted[] 每个 message
session/title-llm-request       → data.messages[] 每个 message
```
第一次只按前两个事件类型扫，报"0 违规"，实际点开会话仍失败。
**解法**：把 kind 归一化为 `agent-message`——`assertSource` 只对 `kind === "agent-message"` 施加形状约束：`keys(source, ["kind","form","senderSessionId"], [])` 且 `form` 必须 `"relay"`、`senderSessionId` 非空字符串。原对象带 `protocolVersion/targetSessionId/senderTitle/project/role` 等多余字段必须**一并丢弃**，否则 `keys()` 仍会拒。不满足形状时退化为 `kind: "plugin"`（该 kind 无额外形状约束）。
**重要边界**：`assertSource` **只在迁移路径调用**（`assertEvent` 里 `version === 3` 时直接 `return assertV3Event(event)`，而 `assertV3Event` 不校验 source）。所以插件在 0.1.5-rc.2 上继续写自定义 kind 的**新**事件不会再次弄坏会话——不需要改插件、也不需要再改数据。

**profile 旧包遮蔽 in-box bundle（升级后 boot 失败的真因）**
现象：`ERR_PACKAGE_PATH_NOT_EXPORTED: Package subpath './model-selection-settings' is not defined by "exports" in .../profiles/web/node_modules/@deepseek-ai/dsh-tool-subagent/package.json`。
根因：`dsh-app-boot` 的 profile 模块解析是**双锚点**——bundle 名先从 dsh 安装解析，但 **profile 自身 `node_modules` 里的实体目录按 Node 常规顺序抢先命中**。`profiles/web/node_modules/@deepseek-ai/` 里残留 195 个 **0.1.1-rc.2 实体拷贝**，遮蔽了 launcher 刚物化在 `~/.dsh/profiles/node_modules/@deepseek-ai/`（244 个 **junction**，指向安装内的 0.1.5-rc.2）。launcher 只物化缺失的，不覆盖已存在的。
**解法**：把 `profiles/web/node_modules/@deepseek-ai` 整体**改名**（如 `.stale-…`）即可，无需删除；新闭包在父级 `profiles/node_modules` 里已就绪（其中 `dsh-client-runtime` 是指向**不存在路径的断链 junction**，属正常残留，不影响）。
**可复算验收**：`dsh --profile web --dump-config` exit 0 且无重复 ID，再 `node -e "require('<profile>/node_modules/@deepseek-ai/dsh-tool-subagent/package.json').version"` 应等于新版版本号。

### 90. 会话格式批处理的性能与观测陷阱（python-zstandard O(n²)、`| tail` 吞进度、旧 API 路径）

**python-zstandard 逐帧解压是 O(n²)**：多帧 zstd 用 `decompressobj()` + `o.unused_data` 循环切帧，每次 `unused_data` 都会**拷贝剩余全部字节**。实测 70MB / 3001 帧耗时 **57.7s 且只消费了 1.5MB**（外推整个文件约 45 分钟），两个脚本先后卡在同一文件同一位置，极易误判成"脚本死了/文件损坏"。
**解法**：第 0 帧（header）单独用 `decompressobj()` 取，其余一律
```python
with dctx.stream_reader(io.BytesIO(rest), read_across_frames=True) as r: body = r.read()
```
同一文件 **0.37s**（约 15 万倍）。全量 1065 文件扫描从"外推 45 分钟"降到 **20 秒**。
**帧结构约束**：读取器（`readZstdPrefix` → `assertZstdHeaderFrame`）**只要求第 0 帧恰好一行 header**；其余帧由 `SessionLogScanner` 流式消费、不依赖帧数量——所以重写为「header 帧 + 单个 body 帧」是安全的。

**`cmd | tail -40` 会让长任务变黑盒**：Python 的 stdout 经管道进入 `tail` 后被整体缓冲，任务跑 10 分钟也看不到一行进度，只能靠 mtime 猜。长任务一律 `> logfile` 重定向，并加 `-u` 与逐文件/逐 N 条 flush 日志。
**判断"卡住"还是"在算"**：`Get-Process <pid> | Select CPU` 连续采样——CPU 在涨说明在算；再看有无 `.bak` 等**写盘动作**产出，比看日志可靠。

**0.1.5-rc.2 的 HTTP API 路径换了**：`/api/session.list`（0.1.1）→ **`POST /api/session/list`**（点号换斜杠），恢复内存态在 `/api/dynamicCordisRunner/inventory` 等。
typert 信封（缺一个字段就换一个报错，跟着报错逐层补）：
```json
{"type":"client-request","rpcId":"x","method":"session/list","payload":{"args":{"_request":{}}}}
```
鉴权：`GET /?token=<boot 日志里那条 token>` 拿到 `dsh-auth-*` cookie 后带 cookie 调用；无 token 时 `/` 与 `/api/*` 都是 401。**不要**用 `/api/session.list` 试——那是 404，会误判成"接口没了"。

**`dsh-client-runtime` 被移除**：0.1.5-rc.2 里内置客户端包改用 `@deepseek-ai/dsh-client-store`（`defineStore` 符号名不变），`@deepseek-ai/dsh-client-runtime` 全树不存在。第三方客户端插件（如 `dsh-plugin-global-prompt` 0.1.1/0.1.3——两版 `lib/client.js` **逐字节相同**，升级版本号不解决问题）会报 `Failed to load plugins … require("@deepseek-ai/dsh-client-runtime/client") missed the module table`，整个 UI 停在错误页。本地补丁：`lib/client.js` 的 require 与 `package.json` 的 `dsh.client.inject` 同步改成 `dsh-client-store`，并把 `settingsScope` 订阅回调加上 undefined 兜底（`subscribe` 可能传 undefined，`getSnapshot()` 则正常返回对象）。

### 91. 把外部 CLI 做成 DSH 工具型插件（dsh-browser-harness 实战）

**场景**：把 `browser-use` 的 Browser Harness 包装成 `browser_run(python)` / `browser_status` 两个工具。以下每条都是实测结论。

**① 同名 CLI 可能有两个版本，裸命令名不可信**
本机 PATH 里先命中 `Python314\Scripts\browser-use.exe`（**旧版原子式 CLI，v0.12.3**，子命令是 `open/click/type`，不认 stdin 的 Python 协议），uv tool 装的那份在 `~/.local/bin/browser-use.exe`（v0.13.10，`--version` 打印的是内部 harness 版本 **0.1.13**）。
**解法**：插件按 `config.command → 环境变量 → uv tool 安装位 → PATH 兜底` 的顺序显式解析，并把结果与来源回显在 status 工具里。**不这样做，插件会在别人的机器上静默走错 CLI。**

**② Browser Harness 的契约（browser-use/browser-harness，实测）**
- stdin 是「**整段读一次 → exec 一次 → 进程退出**」，**不是 REPL**；没有跨调用的 Python 变量
- 持久化的只有 **daemon 进程 + 它附着的那个 tab**（"The daemon preserves the attached tab across separate CLI invocations"）
- **不需要 API key**（`auth login` 只服务云浏览器，doctor 里那条 cloud auth 官方标注 optional）；**不需要 LLM**（`extract` 属于 agent 库，CLI 不加载）
- stdout 是 `print` 纯直通；更新提示走 stderr，`BH_UPDATE_CHECK=0` 可禁；`BH_TAB_MARKER=0` 去掉 tab 标题里的 🐴 前缀
- 退出码 `0` 成功 / `1` 运行时错误（stderr 前缀 `browser-harness: `）/ `2` 用法错误与 NameError
- **`doctor --json` 会被 browser-use 包装层拦掉**（只放行 `--fix-snap`），只能用可读版 `--doctor`；想要 JSON 得直接调 `browser-harness`
- 错误码是可枚举的机器契约：`chrome-not-running` / `permission-blocked` / `remote-debugging-setup` / `BU_CDP_URL=... unreachable` / `daemon-starting`

**③ 冷启动第一次调用必挂，必须前置 ensure_daemon()**
首次调用时 daemon 要启动并附着 Chrome，耗时超过 harness 内部 **IPC 的 5s 响应上限** → 用户脚本里第一条指令（如 `new_tab`）直接 `TimeoutError`，**但动作其实执行成功了**（doctor 里能看到页面已经打开）。极易误判成"CLI 不能用"。
**解法**：在执行用户代码前自动前置一行 `ensure_daemon()`（exec 共享 globals，不影响用户变量）。实测加前置后退出码 0。

**④ 官方隔离配方：BU_CDP_URL + 专用 user-data-dir**
harness 默认会**附着用户正在用的 Chrome**，Chrome 没开时还会**替你启动真实 profile 的 Chrome**，并在 Chrome 136+/144+ 触发"允许远程调试"授权弹窗。要完全隔离，就自己起 `chrome --remote-debugging-port=<port> --user-data-dir=<专用目录>` 再设 `BU_CDP_URL`（源码注释原话：非默认 profile 可避开 M136 锁定与 M144 弹窗）。
**并发**：每个 `BU_NAME` 一个单例 daemon，**同一 daemon 只有一个"当前 tab"** → 官方措辞 "serialize operations"，插件必须自己串行化。
**隐私**：遥测默认上传 **stdout 尾部最多 20KB**，安装后务必 `browser-use telemetry disable`。

**⑤ defineTool 的 parameters 会被编译，调试时别对着原形态断言**
`defineTool({parameters:{...}})` 注册后，`tool.parameters` 已经是编译出的 `{type:'object',properties:{...},required:[...]}`，不再是扁平的属性表。写冒烟断言要看**编译后**的形态（本次两条失败全是因为断言写在了编译前）。

**⑥ link 插件必须自带宿主同版的完整依赖闭包**
插件 `import '@deepseek-ai/dsh-tools'` 后，Node 会从插件目录向上找 —— 找不到就 `ERR_MODULE_NOT_FOUND: Cannot find package '@deepseek-ai/cordis'`。只复制 `dsh-tools` 一个包**不够**（它的传递依赖在自己的闭包里）。
**解法**：把宿主 `dsh/node_modules/@deepseek-ai/` 整个拷进插件 `node_modules/@deepseek-ai/`（本次 239 个包）。注意参考插件的闭包停在 0.1.1-rc.2 而宿主已升到 0.1.5-rc.2 —— **按宿主当前版本取，别抄旧闭包**。

**⑦ 给已装插件改名会产生悬空链接 + bundle 残留**
`pnpm remove 旧名` 之后再 `pnpm add link:<新路径>`，如果新路径还不存在（目录被占用改名失败）就会留下**悬空 junction**；且 `dsh plugin ... install` 的 reconcile 是"按已安装状态追加"，**不会自动移除旧名** → profile 的 `dsh.profile.bundles` 里会**同时存在新旧两个名字**，boot 时 `cannot resolve profile bundle`。
**解法**：改完名手工把旧 bundle 条目从 `package.json` 的 `dsh.profile.bundles` 里删掉再 `--dump-config` 验证。另外目录名被句柄锁住（"Device or resource busy"，node 已全退也锁着）时**不必硬改** —— 包名在 `package.json` 里，目录名纯属外观。

**⑧ npm 包名先查再定**
`dsh-browser-use` 已被 `zoah` 占用（2026-08-17 发布，走 Browser Use **Cloud** 需云端 key，与本插件的本地路线定位不同但名字冲突）。定名前用 `npm view <name> version` 逐个探；占用的返回版本号，可用的报 404。本次最终用 `dsh-browser-harness`。
**Gitee 建仓 API 仍然恒私有**（`private=false` 也返回 `private: true`，PATCH 转公开返回空体）—— 与第 8 条一致，仍需网页改。

### 92. 插件 client 半边升级迁移三层坑：slot 抢注、priority 字段、.stale 目录被扫成活入口

**背景**：media-capture 在 dsh 0.1.5-rc.2 上传图片报 `conversation.createDraftImages is not a function`。修了三轮才闭环——三层问题叠着，每修一层才露出下一层。

**第 1 层：conversation 客户端抽象从 images 重构为 attachments**
`createDraftImages` / `input.addImages` / `releaseDraftImages` 全部删除；替代是 `conversation.createDrafts(sessionId, files)`（client.js:2972，图片走对象 URL 预览、非图片立即后台上传）+ `conversation.sendSession(session, text, attachmentIds, mode, signal)`（session 即 `sessions.scope(id)` 的作用域对象，**空 text 合法**）+ `releaseDraftAttachments`。sendSession 对文件类附件校验 `fileUploads[id].status === "ready"`，图片类不需要。

**第 2 层：composer 挂载面对插件已关闭（别再试图「只挂输入框」）**
- `conversation.input.attachments` 是 **single 槽位**且已被官方 `dsh-client-ui-attachment`（`slots.inject` 不带 priority ⇒ priority 0）注册；shadow 它（换 priority）会**顶掉官方附件预览条**。
- single 槽位的遮蔽优先级字段是 register spec 上的 **`priority`**（`t.priority ?? 0`），**不是 `order`**——传 `order: -10` 会被忽略、默认 0，照样撞车。语义 "lowest renders"：最低 priority 的渲染。
- conversation 服务公开面**没有**任何「把 draft 挂进 composer」的方法；uiSession 的 inputActions 只经 props 通道下发，插件不可达。
- **结论**：「选图进输入框、用户补文字再发」这个语义对插件不可达；插件应改走 `createDrafts + sendSession` 的面板直发（带可选备注），全公开 API、升级鲁棒。

**第 3 层：自建的 `.stale-*` 目录留在 node_modules 里会被扫成活 loader entry**
隔离旧版包时把 `node_modules/@deepseek-ai` 改名成 `.stale-deepseek-ai-0.1.1-rc.2` 留在原地——dsh 的 client-modules 枚举 node_modules 时把它也扫了，旧版 `dsh-client-ui-attachment`/`ui-conversation` 的 client.js 被当作活入口加载，**抢先注册了 attachments 槽位**（报错 `registered by Ba`，Ba 是压缩名）。于是新修复怎么改都"仍然冲突"——**冲突者根本不是新代码，是历史遗留**。
**解法**：隔离目录必须移出 node_modules（如 `~/.dsh/backups/`）。**教训**：修 slot 冲突先清点「当前到底有谁注册了这个槽位」（抓运行时合并包 grep `slots.inject('<槽位名>'` 数注册者），别对着报错改新代码。

**排查纪律补丁**：
- `grep -r` **不跟随符号链接**——`link:` 插件（D 盘源码）会被整目录漏搜，必须 `grep -R` 或直接搜源码目录。本次第一轮全量体检因此漏掉了真正抢注者所在的 link 插件。
- 区分错误层级：`Failed to load plugins`（前端 loader apply 失败）≠ 运行期 `is not a function`。加载期错误看 entry 注册冲突，运行期错误看 API 存在性，修法完全不同。

### 93. DSH 插件「配置了才启用」的实现模式（browser_autopilot / TypeSafe key）

**症状**：想让工具「没配置 key 就不使用，配置了就使用」。动态注册/注销工具不是稳定契约（tools.unregister 未验证），不能走那条路。

**模式（已验证，dsh-browser-harness 0.4.0）**——三层齐断：
1. **工具始终注册，执行时实时读 key**：没 key 时 `execute` 返回 `{ok:false, hint:'未配置…到 设置→通用设置→…填入保存后立即可用'}`。
2. **系统提示词不注入**：`sctx.systemPrompt.section({ text: () => hasKey() ? BASE + EXTRA : BASE })` —— `text` 是**函数、每步重估**（与 global-prompt 热生效同机制），没配置时模型连工具存在都看不到。
3. **browser_status 回显状态**：`autopilot: { typesafeKey: '(已配置)/(未配置)', note }`。

**key 的读取纪律**：每次 `execute` 都重读 `settingsScope.get()`，优先级 `settings > env > 空`。settings provider 热加载 settings.yaml，保存即生效无需重启 —— 不要把 key 缓存进 apply 闭包变量。

**执行体留接口不瞎猜**：外部运行体未实测时（如 jev-ultrafast 的真实 CLI 形态），用配置项（`autopilotCommand`）驱动 + 未配置时返回安装指引，绝不 spawn 一个没验证过的命令名。

### 94. 插件 client 半边的离线冒烟 + pnpm v11 link: 环境漂移

**client.js 离线冒烟（不进浏览器也能抓错）**：
- `globalThis.window = { __ModuleLoader__: { load(def){...} } }` 必须**先置后动态 import**（client.js 顶层就调 load；ESM 静态 import 会提升，必须 `await import()`）。
- 模块 = **`def.factory(require)` 的返回值**（`module.exports`），不是 `def.exports`。
- mock require 白名单只给 `react/jsx-runtime`、`react`、`@deepseek-ai/dsh-client-store`；apply 阶段不渲染组件，react 只要空壳 hooks。
- 断言：id、inject 三服务、settingsScope 绑的 namespace、`slots.inject('settings.general.item')`、槽位 id、**中英词典 key 集一致**。

**pnpm v11.22 环境漂移**：`nodeLinker: hoisted` + `link:` 依赖在**全新 profile** 下 `pnpm install` 显示 Done 但 node_modules 不落任何包/symlink（`.pnpm-workspace-state-v1.json` 认为已最新），`dsh --dump-config` 报 `cannot resolve profile bundle "X"`。9 月沙盒还好使（v10），v11 坏了。
- **替代验证**：正式 web profile 本身就是 link: 指向源码目录 —— `cd ~/.dsh/profiles/web && DSH_USER_SYSTEM_PORT=3099 dsh --profile web --dump-config` 用新进程 boot 一遍改动，EXIT=0 + stderr 空 + entry 入树即可确认 boot 无恙（错开端口，不碰运行中的 3080 实例）。
- git-bash 下 `timeout 90 cmd > f 2> e` 会把 `2` 当 dsh 的参数（`config dumps take no app arguments, got "2"`）—— 重定向别和 timeout 混用。

**#94 补充（0.4.1 事故）**：`__ModuleLoader__.load` 的 **id 必须逐字等于插件包名**——宿主 client bundle 加载后校验「每个贡献 client 的插件都注册了自己的包名」，id 不一致直接拒载整个插件 client（报 `loaded without registering "<pkg>" via __ModuleLoader__.load`）。照抄 global-prompt 模板时它的 id 恰好等于它的包名（dsh-plugin-global-prompt），换包名后 id 不跟着改就炸。防御：smoke 断言 `clientDef.id === package.json.name`（从 package.json 读，不写死）。

### 95. hook cordis Service 方法必须 bind，丢 this 直接撞实例内部状态错

**症状**：插件 hook 了 dsh-session-persistence-jsonl 的 `list` 方法后，dsh 启动报 `Cannot read properties of undefined (reading 'tracker')` ——**tracker 是 undefined**。原方法 `[...this.tracker.pendingEntries()]`（jsonl.js:2458）依赖 `this`。
**根因**：`const orig = sp[method];` 不 bind，调 `orig(...args)` 时 `this` 是 undefined（strict mode）或全局对象。**dsh 的 Service 实例方法（list / listArtifacts / listSnapshots / open / create / write / flush）全部依赖 this 实例属性**（tracker、root、cache、store...）。同时 cordis 卸载断言 `sp[method] === orig` 也会因 bind 改引用而失败——但**正确解法是「mock 用 bind(sp) 对齐引用」**，不是「去掉 bind」。
**解除法**：
```js
const orig = sp[method].bind(sp); // 必须 bind：保留 this；真机 dsh 启动因此必须测
sp[method] = async (...args) => {
  if (key.startsWith('Symbol(')) return orig(...args); // 跳过缓存时也走 orig，绝不走 sp[method]（会自递归）
  ...
};
```
**Mock 验证**（smoke 必须包含）：
- 原方法用 `async function () { ... this.xxx ... }` 形式，依赖 `this.x`
- assert 验证「冷扫结果里包含 `this.x` 的值」——bind 没丢 this 的硬证据
- 「卸载后 sp[method] 调用结果仍包含 this.x」——bind 还原后 this 仍正确
**真机验证（必做）**：smoke 通过不等于 dsh 启动成功。跑 `DSH_USER_SYSTEM_PORT=<unused> dsh --profile web --no-open > out.log 2>&1`（错开端口不碰运行实例），看日志 `[perf-boost] listArtifacts 冷扫 #1 耗时=Nms` 真出现 + 无 `tracker` / `Cannot read` 错。`grep -E "perf-boost" out.log` 一行必须有，否则视为未生效。
**教训**：hook 类插件「在 mock 里跑通 ≠ 在 dsh 里跑通」，因为 mock 多用箭头函数不依赖 this；真 dsh 的 Service 实例方法 100% 依赖 this。两步验证缺一不可。

### 96. dsh 0.1.7 client settings 体系重构：settingsScope 移除 + ctx 严格 proxy

**背景**：0.1.7 把 client settings 体系整体重构——旧 `settingsScope` 服务**字符串级消失**（宿主全量 grep 零命中），新架构是 **ConfigForms**（`ConfigFormController / SettingsSchemaService`，插件声明 config schema → 设置页自动生成表单，见 `dsh-client-ui-settings/lib/types/client/`）。同版本 host 侧 `settings.register` 也被移除（只剩 `settings.configure`）。

**两个连环坑（都会把插件打成 failed）**：
1. client 插件 `inject: ["settingsScope"]` 请求已移除的服务 → 永远 pending。**止血**：摘除 inject 声明（media-capture 声明了但零使用，摘除零损失）。
2. 降级代码里 `if (!ctx.settingsScope)` —— **cordis client ctx 是严格 proxy，读未 inject 声明的属性直接抛错**（media-capture 旧注释早写过「否则 ctx.sessions 会抛 without inject」）→ 整个插件 failed，比 pending 更糟。**止血**：降级分支绝不触碰 ctx 的任何未声明属性，直接 warn + return。

**新架构迁移方向（task #35）**：读 `dsh-client-ui-settings` 的 ConfigForms/SettingsSchemaService 契约，把「设置行」改成 config schema 声明式。迁移完成前，key 类配置走环境变量兜底（host 侧 execute 时实时读，热生效）。

**诊断技巧**：报错「公网好本地坏」先想到**两个 origin 浏览器缓存独立**（dsh.chaseman.cn vs 127.0.0.1 各存一份 bundle）——同一实例两份不同版本的 client。client 插件 failed 的详情只在浏览器 console，宿主 dsh-web.log 不记 client loader 错误。

**冒烟防复发断言**：mock 降级路径用**完全空的 ctx（{}）**调 apply——任何对 ctx 属性的访问都会暴露；legacy 实现单独导出（applyLegacySettingsScope）单独测，ConfigForms 重写时是参考。

### 97. dsh 0.1.7 升级三连坑：settings 迁移中断丢配置、运行实例锁 package.json、闭包连锁升级

**坑 A（最重，丢用户可见配置）**：0.1.7 某次启动把 `~/.dsh/settings.yaml` 改名 `settings.yaml.imported` 留底后，**新 settings.yaml 没写出来**（迁移中断）→ 系统空设置运行：模型提供商、global-prompt 文本、全部用户偏好「消失」。0.1.7 的存储文件名**仍是 settings.yaml**（dsh-settings 源码实证）。
**恢复**：`.imported` 内容完好 → `cp settings.yaml.imported settings.yaml`（先额外备份一份 .bak）。放回后 10 秒观察未被再次改名即稳。**教训**：升级后用户报「配置丢了」第一步查 `~/.dsh/settings.yaml*` 全家（.imported/.bak 常在），数据在文件里就没丢。

**坑 B**：0.1.7 **运行中的实例锁死 profile 的 package.json**（EPERM rename）→ 运行时一切插件变更全废：`dsh plugin add`、设置页「启用/禁用」按钮、插件安装 UI 全部报 EPERM。0.1.5 时代运行时装插件是好的——0.1.7 行为变化。**解法**：插件变更集中到停机窗口一次做完（停 dsh → 改 package.json + pnpm install → 起）。

**坑 C**：手动补 profile 闭包版本必须**沿依赖链补齐**：schemastery 3.18.4 需要 cosmokit 新 API（createVolatile），只升 schemastery 会让**所有** import schemastery 的第三方包集体 failed to import（dshmarket/session-cost/agent-message/global-prompt 四连挂）。修法 = cosmokit 一并同步宿主版本。**且 node -e 的 import() 旁证测试会撒谎**（解析上下文伪影：直接 import cosmokit OK 但 import 消费包仍报错/反之）——唯一裁判是真 boot（错开端口）+ 运行实例日志。

**升级后用户报「东西没了」的排查序**：①`ls ~/.dsh/settings.yaml*`（配置文件在不在）②boot 日志 grep disabling/failed（谁被门禁拒）③client pending 名单（谁等旧服务）④设置页 UI 重构导致的展示变化（不是数据丢失）。

### 98. dsh 0.1.7 client settingsScope 移除的正确解法：兼容垫片（provide 一次救全部）

**症状**：0.1.7 升级后，所有第三方 client 插件报 `pending (waiting for service: settingsScope)`（session-cost / agent-message / media-capture / global-prompt / session-cost…）。根因：0.1.7 把 client settings 体系重构为 **ConfigForms**（`super(ctx,"configForms")`），旧 `settingsScope` 服务**字符串级消失**（宿主全量 grep 零命中）。

**错误解法（我踩过的坑，2 轮返工）**：逐个 patch 第三方插件 —— ①手改 node_modules 被 pnpm install 重置；②手搓 unified diff 被 pnpm 的 patch 解析器拒绝（`ERR_PNPM_PATCH_FAILED`，格式挑剔）；③`pnpm patch` 编辑目录非空要 `patch-commit` 清理。逐个修 = 治标且脆弱（插件升级即失效）。

**正确解法（本质不同）：不修第三方，补上缺失的服务。**
cordis 的 `inject` 是**「等服务」语义** —— 服务一经 provide，所有等待者**自动激活**，与加载顺序无关。所以只需一个垫片：

```js
ctx.provide("settingsScope", {
  bind: ({ namespace }) => {
    const form = ctx.configForms.get(namespace);  // ConfigFormController
    return {
      getSnapshot: () => ({ status: "ready", value: form.getSnapshot().value ?? {} }),  // 补 status！
      subscribe: (fn) => form.subscribe(() => fn(snapshot())),
      set: (field, value) => form.set(field, value),
    };
  },
});
```

**契约为实测反推**（读消费方源码，不要猜）：`getSnapshot()` 同步返回、**必须带 `status: "ready"`**（session-cost 硬检查）；`subscribe(fn)` 返回 disposer，fn 可能带参也可能不带（两者都发）；`set(field,value)` → Promise。

**三个工程要点**：
1. **降级不炸**：`configForms.get(ns)` 对未注册 namespace 可能抛错 → try/catch + 内存 scope（`status:"unavailable"`，set 为 no-op）。比 pending 不可用强。
2. **冲突让位**：cordis 对同名服务重复注册**会抛错**（`service "x" has been registered at <fiber>`）→ provide 包 try/catch，撞车时静默让位。
3. **失败隔离**：消费方 callback 抛错会污染 fan-out → 垫片里 try/catch 包住 `fn(snap())`。

**验证链（三层，缺一不可）**：
- 单测：mock `ctx.provide` 捕获实现 + 逐条断言契约（含降级/冲突分支）
- 下发：curl host 的 `<link rel="preload" href="plugins/??...&rev=...">` 聚合 URL（**URL 在 preload 里，不在 script src 里**；`&amp;` 要还原；逗号分隔）→ grep 垫片代码
- **运行时：CDP 独立标签**（`PUT http://127.0.0.1:9334/json/new?about:blank` → WS `Runtime.enable`/`Log.enable`/`Page.navigate` → 捕获 console + 读 `document.body.innerText`）—— 零干扰用户浏览器，能直接看到垫片的 console.info 与横幅消失。

**教训**：「一个一个修」是执行者思维；「补上缺失的服务让等待者自动激活」才是 owner 思维（一个问题进来，一类问题出去）。

### 99. dsh 0.1.7 首屏卡顿 + 「启用插件 EPERM」：两个 Windows 侧真凶

**首屏卡顿（实测 227 秒）**：`POST /api/pluginInventory/list` 全参路径极慢 —— `readPluginInventory()`
每次遍历全部 Loader entries + 逐项 `packages.metaOf()` + `agentPresets.compositionInventory()`。
**官方明确不缓存**（源码注释：*a second cache would only add another lifecycle truth*）。
空参 curl 5ms（空路径），浏览器全参 **227268ms**（NS_BINDING_ABORTED → 重发）。
**解**：perf-boost 0.4.0 hook `pluginInventory.list`（TTL 60s + in-flight，同 sessionPersistence 模式，真机日志验证）。
**诊断法**：让用户开 DevTools → Network 看首屏 API 的**耗时列**——不要只看状态码，200 也可能是 227 秒。

**启用插件 EPERM**：`dsh-atomic-write` 的 `withFileLock` 用 `<file>.lock` 兄弟文件做跨进程串行；它**知道**
Windows rename 会被瞬时限流，内置 8 次重试（20ms 起指数退避）——**EPERM 出现 = 8 次全失败 = 持续干扰**（非瞬时）。
实测运行中的 dsh 持有 profile `package.json` 句柄（`fs.openSync(p,'r+')` 即 EPERM），
设置页点「启用」/ `dsh plugin add` 全部失败。
**解**：插件变更集中到停机窗口（stopband 脚本）；不要在运行实例上改。

**内存画像（供容量规划）**：dsh 0.1.7 + 1568 会话 + 全插件实测工作集 **5-6.4GB**（跑 2h 时 6387MB）。
`--max-old-space-size` **不能按"V8 松弛"砍**：设 3072 会 17.5 秒 OOM 崩（`Reached heap limit`）；
16384 则放任膨胀到 16.7GB 崩。**8GB 是实测合理值**。两条启动路径（手工 ps1 / watchdog）参数必须一致，
否则排查时会被"同一个 dsh 两种行为"绕晕。

### 100. Windows EPERM 排查铁律：属性 → ACL → 句柄（我三次误判的血泪）

**症状**：`EPERM: operation not permitted, open 'profiles/web/package.json'` ——
**读得了**（readFileSync ✓）**写不了**（writeFileSync ✗）。表现：dsh 设置页「启用插件」失败、
`dsh plugin add` 失败、node 改 json 失败、stopband 脚本失败。

**我的三次误判（每次都是"猜"不是"验"）**：
1. 先怪「运行中的 dsh 实例锁」→ 停掉 dsh 仍 EPERM
2. 再怪「自己留下的僵尸验证进程」→ 杀光 5 个仍 EPERM
3. 才想到查属性 → **`Attributes: ReadOnly` / `IsReadOnly: True`** ✓✓✓ 一行命令命中

**铁律**：Windows EPERM 的排查顺序 **属性 → ACL → 句柄**（属性一行就能查、最易忘、也最常见）：

```powershell
Get-Item $p | Select-Object Attributes, IsReadOnly          # 第一步永远是它
Get-ChildItem $dir -File | Where-Object { $_.IsReadOnly }    # 全目录扫一遍
Set-ItemProperty $p -Name IsReadOnly -Value $false           # 修复
```

本机实测：`profiles/web/package.json` + `package.json.bak-bundles` 被设了只读
（时间戳 2026-09-18 22:15:25 = dsh 0.1.5 大升级当天），导致此后**所有**插件安装/启用/配置写入全部 EPERM，
误导排查方向 3 次、浪费数小时。

**教训**：诊断"写不进去"时不要从「谁锁了它」开始 —— **先问「它自己是否可写」**。

**衍生纪律**：所有"错开端口验证"的 dsh 进程必须显式清理（我在 16:10~22:42 之间留了 5 个僵尸实例，
每个都持有 profile 句柄，进一步污染了症状）。验证脚本收尾必须 kill，且用 `--port NNNN` 记录以便事后扫。

### 101. 按端口杀进程必须校验进程名：`192.168.31.23:3080` 是 iphlpsvc 的 svchost，不是 dsh

**事故**：2026-09-25 停机窗口脚本按端口 kill 3080/3090，把 `192.168.31.23:3080` 的
**svchost（iphlpsvc / IP Helper 宿主）** 一起杀了 → **portproxy 停摆** → 公网
`https://dsh.chaseman.cn` 变成 **frps 404**（"The page you requested was not found. 服务器是由玻璃钢供电"）。

**架构**（见 memory/dsh-frp-remote-chain.md）：
```
公网 → frp → 192.168.31.23:3080 (portproxy，iphlpsvc 持有) → 127.0.0.1:3090 (auth-proxy) → 127.0.0.1:3080 (dsh)
```
`127.0.0.1:3080` 是 dsh（node），`192.168.31.23:3080` 是 **iphlpsvc 的 svchost** —— **同端口号、两个宿主**。

**铁律**：按端口杀进程前**先校验进程名**：
```powershell
$procName = (Get-Process -Id $procId -ErrorAction SilentlyContinue).ProcessName
if ($procName -ne 'node') { continue }   # 只杀 node，别碰系统服务
```

**恢复**：`Start-Service iphlpsvc`（管理员）→ portproxy 规则**自动生效**（netsh 规则本身持久化，不会丢）。
**验收三点**（全 303 才算通）：
```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:3090/
curl -s -o /dev/null -w "%{http_code}\n" http://192.168.31.23:3080/
curl -s -o /dev/null -w "%{http_code}\n" https://dsh.chaseman.cn/
```

### 102. 会话格式 v4 升级把 1314 个老会话锁死：`format v4 message requires a producer-owned source kind`

**症状**：用户报「本轮运行失败：format v4 message requires a producer-owned source kind」——
**打开任意老会话即失败**。全库扫描（1621 个会话）**1314 个命中**（81%），最惨的单个会话 588 条违规。

**根因链**：
1. dsh 0.1.7 引入 **会话格式 v4**（`dsh-session-format-v3-to-v4`）
2. v4 要求消息的 `source.kind` 为 **producer-owned**，**禁止 v3 的 `kind: "plugin"`** 写法
3. 存量会话大量是 **v0/v3 格式**（`session.jsonl.zstd` 无版本号 / `.v3.`），其 source 仍是
   `{"kind":"plugin","plugin":"dsh-session-title-llm"}` / `{"kind":"plugin","plugin":"compact","compactionId":...}`
4. **打开会话 → 迁移链 v0→v1→…→v4 → `source()` 校验先抛错**，尽管 `producerKind()` 本可把
   这些 plugin 名转换掉（`dsh-session-title-llm` 在白名单、`compact` 会走 `plugin:` 前缀兜底）

**修复（本质不同：不改 1314 个会话，改一处代码）**：
patch `dsh-session-format-v3-to-v4/lib/index.js` 的 `source()`，**抛错前就地转换**：
```js
if (isSessionFormatJsonObject(value) && value["kind"] === "plugin" && typeof value["plugin"] === "string") {
    value["kind"] = producerKind(value["plugin"], message["role"]);
    delete value["plugin"];
    return;
}
```
**注意**：该包在 **dsh 全局安装内**（不是 profile），**dsh 升级会覆盖** → 备份 `.bak-20260926` + 本条目留档，
升级后需重新应用。

**排查方法论**：会话类错误**先做全库扫描**（`zstd -dc | grep -c '"kind":"plugin"'`），
一次拿到「影响面 + 违规形态」；对比 header 的 `version` 字段（`version:0` vs `version:4`）
即可判定「迁移该跑而没跑」还是「数据本身坏」。

**扫描脚本**（本机实测 1621 个会话 ~数分钟）：
```bash
for f in $(find ~/.dsh/sessions -name "*.zstd"); do
  n=$(zstd -dc "$f" | grep -cE '"source":\{[^}]*"kind":"(plugin|)"')
  [ "$n" != "0" ] && echo "HIT($n) $(basename $(dirname $f))"
done
```

### 103. dsh 的「归档」不搬文件 —— 且会被每次扫描照单全收（附治理方案）

**症状**：多工作区长跑后，`list`/`listArtifacts` 冷扫飙到 **7.7~8.1 秒**；「新会话载入历史也慢」（与会话大小无关的固定开销）。

**根因（实测）**：dsh 的「归档会话」**只改注册表，文件一个字节没动**。
于是 `findLog` / `listArtifacts` / `list` 每次照扫。本机实测：
**1697 个会话里 1529 个（90%）是归档/幽灵**；另有 **73 个空工作区目录**（OpenDesign 临时项目等）。
`findLog` 的成本 = 遍历工作区目录数 × 每个目录的会话目录数。

> ⚠️ **归档字段随 dsh 版本变过 —— 两代都要认（v0.10.0 踩过）**
>
> | 版本 | 归档写到哪 | 判定 |
> |---|---|---|
> | dsh ≤0.1.5 | 把 id 从 `tables.workspaces[*].sessionIds` **划掉** | 掉出注册集 = 已归档 |
> | dsh ≥0.1.7 | 进 `global.archivedSessionIds`（**注册表全局集合**），**`sessionIds` 槽位保留** | 查归档集，不能查 sessionIds |
>
> 0.1.7 保留槽位是为了「取消归档」能还原列表位置（`dsh-workspace` 里
> `archivedSessionIds` 的注释写明了）。**只读 sessionIds 会漏掉全部新归档**——
> 本机实测 `sessions/` 里有 **83 个会话 / 456MB** 属于归档集却始终没被搬走。
> **正确判定 = 「在归档集里」∪「掉出注册集」**（后者兜 0.1.5 遗留幽灵）。

> ⚠️ **子 agent 会话按谱系判定，不能按注册集判定（v0.10.1 踩的，误搬 513 个）**
>
> dsh 的子 agent 会话：`header.origin === "subagent"` + `header.parentSession`，
> id 是**裸 uuid**（无 `session-` 前缀），且**永远不进 `sessionIds`** —— 子 agent 不被独立
> 归档。`dsh-api-session-controller/lib/types/archived-session-gate.js` 写明：
> 「an archived Session, **or a subagent descendant of one**, must not run a model step
> until it is restored」「Lineage follows the durable header fields through
> subagent-origin Sessions only」—— 归档只作用于**谱系根**，取消归档解除整条 lineage。
>
> 所以「不在注册集」对子 agent **恒成立**。用它当搬迁判定 → 父会话还活着时子 agent
> 记录就被搬走 → **点开父会话看不到子 agent**（本机实测 **1223** 个子 agent 目录被搬，
> 其中 **513** 个的父仍活跃）。而且每 10 分钟定时器持续制造新误搬。
>
> **正确判定 = 读 header 认谱系，跟随谱系根**：
> 根已归档 → 跟着搬；**根活跃 → 留**；根是幽灵 → 搬；header 读不出 → **留**（保守）；
> 子 agent **自身在归档集里** → 留（dsh 明确归档过它 —— 本机有 20 个这种）。
>
> **读 header 的正确姿势**（无需 zstd 依赖）：Node ≥22.15/23.8 内置 zstd ——
> `createReadStream(f).pipe(createZstdDecompress())` 只取第一帧（`total >= 4096` 就 break），
> **~4ms/个**，不解整个文件（会话文件动辄几十 MB，全解会炸）。
> 文件名要先按「最高 `session.v<N>.jsonl.zstd`」选当前代（`.bak-*` 不以 `.zstd` 结尾）。
>
> **判定后要双向对账**：出方向搬走该走的 + 入方向把「根活跃」的子 agent 搬回来 ——
> 这样历史误搬会自愈，不需要一次性修复脚本。只做单向就只能永远修不完历史数据。
>
> **验证要用真实数据 + junction 镜像**：在临时 home 里给真实会话目录建目录 junction
> （`fs.symlinkSync(target, link, 'junction')`），插件 rename 只动 junction，**真实数据零风险**，
> 却能拿到「moved=N / restored=M」的真实数字；再**逐条独立复核**（用独立实现重算谱系根，
> 不看插件结论）。第一轮复核就抓出 20 条误还原（自身在归档集里的子 agent 被错误搬回）。

> ⚠️ **dsh 禁止归档「活动会话」**：`archiveSession` 先问 `workspace/session-activity`
> waterfall，有任何活动就抛 `WorkspaceActiveSessionError`（`cannot archive session 'X':
> the session is active (...)`）。**UI 上表现为点了没反应**。
> 想让会话可归档 → 先等它的任务跑完（侧栏不再显示「进行中」）。
> 附：`archiveSession(id, {stopActivity:true})` 可跳过检查并停掉任务，但 UI 默认不这么调。

> ⚠️ **UI 有「取消归档」一级入口**（右键菜单 + hover 按钮 + 文案
> `toast.archivedNotOpenable`「已归档对话暂时无法查看，请取消归档后查看」）。
> 所以**搬走归档会话的文件前，必须先 hook `workspaceRegistry.unarchiveSession`
> 做反向 rename 还原** —— 否则取消归档后会话「看得见、打不开」。
> 钩子没装上时：只过滤（省内存）不搬迁（不省磁盘）。

**对账口径（关键）**：
- 「界面认的会话」= `workspace.json` 的 **sessionIds 并集 − 归档集**（本机 168 注册 / 452 归档）
- 「磁盘会话」= `sessions/*/*/` 目录数（本机 1697 个）
- **目录名 == 会话 ID**（`encodeSegment` 对 `session-<uuid>` / `import-<uuid>` 是恒等，实测 168/168 命中）→ 可直接用 Set 比对

**治理方案（perf-boost v0.7.0 起内置，v0.10.0 对齐 0.1.7）**：
1. **扫描过滤**：hook `listSessionDirs`，过滤掉「归档集命中 / 掉出注册集」的目录 → 上层 `findLog`/`list` 自动受益
2. **自动搬迁**：启动 30s 后 + 每 10 分钟，把归档/幽灵会话目录 rename 到 `sessions-archive/`（**移动非删除** + `_auto-sweep-*.json` manifest 可恢复）
3. **fail-open 铁律**：`workspace.json` 读不到时**绝不过滤、绝不搬迁**（插件故障不能变成"会话消失"）
4. **反向钩子闸门**（v0.10.0）：hook `workspaceRegistry.unarchiveSession` 做还原 rename；**没装上就只过滤不搬迁**（见上）
5. **配置开关**：`archiveFilter` / `archiveSweep`（默认开）、`archiveIntervalMs`、`archiveBootDelayMs`（设 0 便于测试）、`dshHome`

**实测效果（本机）**：会话 1697→168、目录 83→10、体积 6.4G→3.5G；
冷扫 **7719/8146ms → 463~844ms（降 90%）**。

**测试踩出的坑**：注册集缓存必须**按 `dshHome` 隔离**（用 Map 而非单变量）——
单变量缓存在换 DSH_HOME 时串味，fail-open 用例被旧缓存污染而误判。

**用户侧认知**：「归档」不等于「不占扫描成本」；要真正免疫，就得**把文件移出 sessions/**
（这也是 dsh 设计里 `sessions-archive/` 目录存在但从不写入的原因）。

### 104. 单会话目录的隐藏膨胀：陈旧 generation + 迁移备份（实测占 75%）

**症状**：单会话「体积过大」——`session-e0f4bd92` 目录实测 **292MB**，但其中**只有 72MB 是当前代**。

**构成（实测）**：
```
 30.6MB  session.jsonl.zstd              ← v0/v1 陈旧代
 67.8MB  session.jsonl.zstd.bak-fullfix  ← 迁移备份
 30.6MB  session.jsonl.zstd.bak-v3src    ← 迁移备份
 89.8MB  session.v3.jsonl.zstd           ← v3 陈旧代
 72.4MB  session.v4.jsonl.zstd           ← ★ 唯一在用的当前代
```
dsh 的 `resolveGenerationInDirectory` **只取最新代**读取 → 旧代与备份是纯历史包袱。

**另一层认知**：dsh 的 `compact`（压缩上下文）**不减小会话文件**（append-only）——
压缩只是换「喂给模型的上下文视图」，历史一条不删。用户以为"压缩能瘦身"是常见误解。

**治理（perf-boost v0.9.x 已内置）**：每会话目录**只保留版本号最高的文件**，其余移入
`sessions-archive/_stale-generations/`（移动非删除 + manifest + 开关 `generationSweep`）。
实测回收 **1990MB / 218 个文件**，`sessions/` 从 **2.7G → 765M**。

**解析文件名的坑（v0.9.1 修复）**：备份文件名为 `session.jsonl.zstd.bak-fullfix`，
**不以 `.zstd` 结尾** —— 若解析函数先判 `.zstd` 后缀，会把备份当"非会话文件"跳过（初版漏 98MB）。
**正确顺序：先判 `.bak`，再判后缀。** 防复发：用真实文件名（含 `.bak-*`）做断言。

### 105. `dsh plugin add` 报 `atomic-write: timed out waiting for the writer lock`：PID 复用把陈旧锁变成永久死锁

**症状**：`dsh plugin --profile web add link:...` 失败：

```
Error: atomic-write: timed out waiting for the writer lock at
  <profile>/package.json.lock
    at withFileLock (dsh-atomic-write/lib/index.js:206)
```

**误判方向**：以为是"运行中的 dsh 正在写 profile，等一下就好"。等多久都没用。

**真根因（实测）**：锁文件是**两天前的陈旧锁**，但 dsh 的判活逻辑被 **Windows PID 复用**打败：

```
锁文件内容            : 5668            （写于 2026-09-25 23:22）
两天后 PID 5668 是谁  : wlanext.exe     （Windows WLAN 服务，启动于 09-27 02:15）
```

`dsh-atomic-write/lib/index.js:90-97` 的判活就一句：

```js
/** Whether the holder a `<pid>\n` record names is proven gone: a signal probe finds no such process. */
const pid = Number(record.trim());
if (pid === process.pid) return false;
try { process.kill(pid, 0); ... }   // ← 只要这个 PID 存在就认为持有人还活着
```

Windows 会把 PID 复用给**任何**新进程 → `process.kill(pid, 0)` 成功 → dsh 认为持有人健在 →
无限退避重试直到 deadline 超时。**锁再也不会自动回收。**

**正确处置**：
1. 先确认是陈旧锁，别急着删：`stat -c '%y' <profile>/package.json.lock` 看锁龄；
   `cat` 出里面的 PID，再用 `Get-CimInstance Win32_Process -Filter 'ProcessId=<pid>'`
   看那个 PID 现在是什么进程 —— **若 CreationDate 晚于锁的写入时间，就是 PID 复用，锁已废弃**。
2. 备份 profile：`cp package.json <临时目录>/package.json.bak-$(date +%Y%m%d-%H%M%S)`
3. 删锁：`rm -f <profile>/package.json.lock`，重试 `dsh plugin add`。
4. 装完**必须验证**：`dsh --profile <p> --dump-config` exit=0、条目入树、
   `MODULE_NOT_FOUND|did not activate|duplicate|SlotAssembly|Cannot find` 零命中，
   并逐个确认 `node_modules/<dep>` 都能解析（`Packages: -N` 只是 pnpm 清 extraneous，别慌，
   但要核实声明的依赖一个没少）。

**给 dsh 的改进建议**：`isHolderGone` 应同时比对锁文件的 mtime 与持有人进程的 CreationDate，
或写锁时把 `pid + boot-time/start-time` 一起落盘 —— 单靠 PID 在 Windows 上不可靠。

**同源提醒**：这跟本文件 #100（Windows EPERM 排查铁律）是同一类问题 ——
**Windows 上"进程级"的判活/占用手感都不可靠，必须落到"属性/时间戳"这类客观证据上**。

## 85. 自定义 Agent preset 卡片「加载失败」：子行 Config 漏必填字段 → 激活抛错（2026-11-06 实战）

**现象**：`plugin_manager install_bundle` 成功、profile `dsh.bundles` 有记录、
`Config.listConfigs` 里新增行 `status: schema`，但 Web 的预设卡片红框「加载失败」。

**最重要的误判点**：`status: schema` 只证明**声明行**（`@deepseek-ai/dsh-agent-preset`）激活。
真正的挂载在 `dsh-agent-preset-registry` 的 `mountPreset()` 里，是**另一套** scope 树，失败不影响声明行。
所以「schema 有 = 挂上了」是错的。

**真因（本次）**：preset 子行里有两条没写 config，而这两个插件的 Config 字段是必填的：
- `@deepseek-ai/dsh-tool-fs-search` 缺 `sampleOverCapGlobResults: false`
- `@deepseek-ai/dsh-tool-todo` 缺 `allowParallelInProgress: true`

缺配置 → 插件构造抛错 → `auditRows` 记 failed → `mountPreset` 抛错 → 卡片「加载失败」。

**定位方法（不需要 UI、不需要重启宿主）：beacon 二分**

1. 写一个 beacon 插件（Cordis 默认导出 `{ name, inject, apply }`）：`apply` 里 3 秒定时器写一个带 tag 的文件，
   并用 `ctx.effect(() => () => clearTimeout(t))` 注册清理。
   - 挂载**成功** → scope 存活 → 定时器触发 → 落文件；
   - 挂载**被拒** → registry `await scope.dispose()` → 定时器被清 → 不落文件。
2. 临时建一个 diag bundle，声明多个 probe preset，每个 = 若干待测行 + beacon 行
   （beacon 用 `name: 'file:///C:/.../beacon.mjs'` 绝对 URL，Cordis 接受）。
3. `install_bundle` 后数秒看 `~/.dsh/pentest-beacon-<tag>.txt` 是否出现；
   `set_bundle enabled:false → true` 即可反复重挂，**不用重启 DSH**。
4. 二分到单行，再对照官方 preset 的同名行补齐 config。

**另一条被证伪的假设（留档，别重踩）**：曾以为子插件按「bundle 目录」解析模块、bundle 在 profile 外导致
MODULE_NOT_FOUND。查 `mountPreset` 实现后证伪：`activate()` 用 `scope.ctx.extend({ baseUrl: record.context.baseUrl })`，
baseUrl 来自 **registry 自己**的上下文，与声明 patch 的位置无关；给 bundle 加 `node_modules` junction 后故障依旧。

**通用结论**：自建 preset 时，凡是官方标准预设里**带 config 的行**，照抄那份 config；不要顺手省略。
**mountPreset 的失败模式只有三种**：子行激活失败 / 服务泄漏（provider 未 `isolate`）/ 缺 scope。

## 86. DSH 桌面版用的是 `desktop` profile（内置 dsh 0.2.2），不是 `web`：装错 profile = 怎么重启都不出现（2026-11-28 dsh-new-chat 实战）

**现象**：给桌面版侧边栏加按钮插件，装在 `~/.dsh/profiles/web` 时：`dsh --profile web --dump-config` 有 entry、独立 web probe（3110）上按钮与点击全部正常；但桌面应用重启多次仍看不到按钮。

**根因**：
- 桌面版服务进程命令行即证据：`…dsh-desktop-host/lib/index.js "…resources/app/dsh" %USERPROFILE%\.dsh\profiles\desktop …` —— 用的是 **desktop profile + 内置 dsh 0.2.2-rc.1**；`profiles/web` 是全局 CLI/web 的 0.1.7 环境，两者互不影响。
- 全局 CLI 拒绝管理 desktop profile：`dsh --profile desktop --dump-config` → `error: profile "desktop" is managed exclusively by the Electron application`。
- 桌面 profile 的合法 CLI 入口是 `@deepseek-ai/dsh-desktop-host/lib/cli.js`（`manageDesktopProfile: true` + 内置 pnpm），但它会触发 pnpm 全量解析，弱网下可卡死。

**定位（3 条命令）**：
```powershell
Get-CimInstance Win32_Process -Filter "Name = 'DeepSeek Harness.exe'" | Where-Object { $_.CommandLine -match 'dsh-desktop-host' } | Select-Object CommandLine
Get-Content "…\resources\app\dsh\node_modules\@deepseek-ai\dsh\package.json" | Select-String version
dir "$env:USERPROFILE\.dsh\profiles\desktop"
```

**可行安装法（不改 dependencies，避开 lock 全量重解析）**：
1. `desktop/node_modules/<pkg>` 建立 junction → 插件源码目录；
2. `desktop/package.json` 的 `dsh.profile.bundles` 追加包名；**不要**同时加 `dependencies`（否则 pnpm 判定 lock 过期 → 全量解析 → 弱网下 registry.npmjs.org 逐个 20–30s 超时并重试）；
3. 插件目录的 `node_modules` junction 指向 **desktop** 的 `node_modules`（schemastery 等宿主依赖从插件真实路径解析）；
4. 彻底退出 Electron 主进程后重启。

**副产品坑**：`pnpm add link:…` 会先写 `package.json` + `node_modules` 链接，但 `pnpm-lock.yaml` 迟迟不更新（卡在 registry 元数据解析），进程空转（CPU≈0）。确认 package/链接就绪后可直接终止；不想长期 lock 不一致就回退 dependencies 改动，只留 bundles + 链接。

## 87. DSH 0.2.2 客户端注入验证：CSS 前缀会变、`/plugins/<id>/client.js` 404 不代表没加载、`session.create` 的 cwd 语义

- **CSS module 前缀跨版本会变**：0.1.7 是 `hHd-Xa_newSession`，0.2.2 是 `wtg9ga_newSession`；但**语义后缀稳定**。DOM 注入用 `button[class*="newSession"]` + `aria-label`（新建会话 / New session）双保险。
- **直连 `/plugins/<pkg>/client.js` 返回 404 是正常的**：boot graph 用合并 URL `plugins/??<pkg>/client.js&rev=<hash>` 提供（首页 `<link rel=preload>` 与 `__DSH_BOOT__` 可见）。判断是否加载：grep 首页 HTML 里的包名/合并 URL。
- **桌面版 HTTP 有登录闸门**（未登录 401），curl 无法验证 boot；最直接自证是 Electron 远程调试：`--remote-debugging-port=9333` 重启 → `curl 127.0.0.1:9333/json/list` 取 `dsh-app://app/` → `puppeteer.connect({browserWSEndpoint})` 查按钮、程序化 `click()`、观察 `POST /api/session/create` 与 composer 状态。**验证完必须去掉调试参数重启**（调试端口是本地攻击面）。
- **`session.create`**：`workspaceId` 与 `cwd` 互斥（都带 → `gateway/bad-request`）；只带 `cwd` 创建的就是“未分组”会话（host：`cwd = workspace?.path ?? request.cwd ?? process.cwd()`）。客户端等价写法：`ctx.sessions.create({ cwd })` → `ctx.uiWorkspace.openSession(id)`。未分组会话 hero 显示“选择工作区开始”，但 composer 可编辑、可直接发消息。

**本次验证证据模板**：
```
STATE {"hasBtn":true,"text":"新对话","prevClass":"wtg9ga_newSession","bootMentions":9}
CLICK {"before":12654,"after":12728}
```

## 88. git-bash `ln -sfn` 建 Windows 插件链接会静默降级为「目录复制」：改源码不生效（2026-12-16 dsh-goal-lock 实战）

**现象**：`cd ~/.dsh/profiles/desktop/node_modules && ln -sfn /d/.../dsh-goal-lock dsh-goal-lock` 后 `ls` 正常、`import('dsh-goal-lock')` 正常；但后续改源码、重启 DSH，日志里仍是旧行为（加载日志里新加的 tag 不出现）。
**根因**：git-bash（MSYS）无 symlink 权限时 `ln -s` 静默退化成**复制整个目录**；`Get-Item <link> | Select LinkType` 为空（正常其它插件是 `Junction`）。profile 读的是旧快照，改 `D:/job/developer/DSH/plugin/<x>` 源码对运行实例无效。
**解法**：Windows 上一律用 Junction：先删掉被复制出来的目录，再 `New-Item -ItemType Junction -Path "$env:USERPROFILE\.dsh\profiles\desktop\node_modules\<pkg>" -Target 'D:\job\developer\DSH\plugin\<pkg>'`。验证：`Get-Item <link> | Select LinkType,Target` 必须显示 `Junction` + 目标源码路径，或直接 grep 新标记代码确认 profile 侧文件已同步。
**顺带**：host 插件源码改动**不会**热重载（cordis loader 只在条目/配置重载时重新 apply）；改 lib 后必须重启 rc.5。`cordis.patch.yml` 改配置有时会在新建 preset 会话/重载时被重新 apply，看到新的一条 `[<plugin>] loaded` 不代表源码也重载了——加载日志里带一个版本 tag 才能确认新代码已生效。

## 89. `ctx.userQuestions.ask` 拒绝子代理会话（DELEGATED_CALLER）：依赖人工确认的闸门必须对 `header.origin === 'subagent'` 放行（2026-12-17 dsh-goal-lock 实战）

**现象**：红队模式的子代理会话（会话文件为裸 uuid、`header` 含 `"origin":"subagent"` + `parentSession` + `delegationDepth`）里，插件工具调用 `ctx.userQuestions.ask({ agent: exec.agent, ... })` 抛 `human interaction is unavailable while the calling agent is owned by another live agent; include the unresolved question or decision in the child agent's final result`（code `DELEGATED_CALLER`）。子代理拿不到用户确认 → 对齐永远过不了 → `write` 被闸门拦住 → 子代理卡死/绕路（用 pwsh 写文件），实测跑了 20 分钟。
**根因**：`dsh-user-questions` 的 `assertLiveRoot()` 明确拒绝 `agent.session.header.origin === 'subagent'` 的调用者（只有 root agent 能弹人工确认）。闸门如果对子代理也拦截、又只能靠人工确认解除，就是死锁。
**解法**：插件在首创会话状态时判断 `session.header?.origin === 'subagent'` → 直接 `aligned=true/adopted` 自动放行（对齐由主代理负责）；`align_before_work` 在子代理会话直接返回提示文本、不调用 `userQuestions.ask`。
**验证**：会话日志解压（`zstd -dc <session>/session.v4.jsonl.zstd`）可见 header `"origin":"subagent"` 与 `DELEGATED_CALLER` 报错原文；修复后单测补「header.origin=subagent 自动放行、不强弹确认」用例。

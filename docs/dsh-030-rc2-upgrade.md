# 琉璃适配 DSH 0.3.0-rc.2

本次把插件的目标宿主从 `0.2.1-rc.5` 升到 **`0.3.0-rc.2`**，产物版本 `0.2.0-rc.1`。
中间隔着 `0.2.2`、`0.2.3` 两个 minor（约 30 条客户端相关升级指南）与 `0.3.0-alpha.1 → rc.2`。

## 结论先行

- **激活面零事故**：`engines.dsh` 保持范围写法（本轮起为 `>=0.3.0-rc.2`），宿主
  `app-boot/src/plugin-compatibility.ts` 与 0.2.1 逐字节相同，兼容判定直接通过。
- **依赖的 28 个宿主包全部原名原位保留**，0.3.0-rc.2 统一版本；`dsh.client.inject`
  语义未变；插件用到的全部槽位键（`sidebar`、`conversation.session.header.*`、
  `conversation.composer.dock`、`settings.section`、`settings.general.item`、
  `sidebar.right.pane.tab*`）在 0.3.0-rc.2 全部健在。
- **dockkit 补丁退役**：0.3.0 上游把 tab-strip 渐隐改成纯 CSS scroll-driven
  animation（无脚本测量），琉璃当年为性能打 `useStripScrollFades` 补丁的目标消失，
  `patches/` 整目录删除、`pnpm-workspace.yaml` 的 `patchedDependencies` 移除。
- **dockkit 从内联改外置**：0.2.3-alpha.2 起 ui-slots/ui-primitives/ui-dockkit 是
  `immediately:true` 动态 Client 行，dockkit 进入宿主 `PLATFORM_MODULES`。琉璃改为
  require 模块表（`scripts/platform.ts` 增加、`DOCKKIT_LIBRARY` 内联白名单删除），
  client bundle 从 2.17 MB（rc.5 时代）降到 **2.05 MB**，且不再与宿主各持一份
  dockkit.module.css。
- **React 18 → 19 硬迁移**：宿主 React 19.3 由 `dsh-client-ui-react` 行经模块表送达，
  「bundled React 18 副本创建的元素在 React 19 下不渲染」。琉璃 react/react-dom 从
  `dependencies`（会装进 profile）改为 `devDependencies` ^19.3.1（类型与浏览器测试用），
  bundle 里 react 系保持 external（0.2.1 起已如此）；`@types/react` ~19.3.2、
  `@types/react-dom` ~19.3.0。插件已用 `createRoot`，无 `ReactDOM.render` /
  `findDOMNode` 遗留；tsc 零错误通过 React 19 类型。
- **测试 72/72 通过**（15 个文件，`node --test tests/<name>.test.mjs`）。

## 变更明细

### 1. 版本迁移

| 位置 | 变更 |
|---|---|
| `package.json` deps / peer / dev | 所有 `@deepseek-ai/dsh-*` → `0.3.0-rc.2`；`@deepseek-ai/cordis` → `~4.2.0`；`@deepseek-ai/schemastery` → `~3.20.0`（cosmokit 1.8.6→1.10.0 为传递依赖） |
| `package.json` `version` | `0.1.2-rc.39` → `0.2.0-rc.1` |
| `package.json` `engines.dsh` | `>=0.2.1-rc.5` → `>=0.3.0-rc.2` |
| `package.json` `dsh.compatibility.dsh` | `0.3.0-rc.2`（dshReleases 保留 0.2.1 系历史条目） |
| `pnpm-workspace.yaml` | `minimumReleaseAgeExclude` 全表换到 0.3.0-rc.2 线 + cordis-plugin-loader/include/group 1.2.0 |
| `pnpm-workspace.yaml` | `patchedDependencies` 删除（dockkit 补丁退役） |

新增依赖声明（peer + dev）：

- `@deepseek-ai/dsh-api-workspace-files`：`remote.session.openWorkspacePath` 的替代
  `remote.desktopFiles.open` 的类型面来自它。
- `@deepseek-ai/dsh-client-ui-session-status`：sessionStatus 实现迁到的新包（见 §3）。
- `@deepseek-ai/dsh-tool-registry-ptc`：ptc 子调用事件声明的迁移地（见 §4）。

移除依赖声明：

- `@deepseek-ai/dsh-client-ui-dockkit`：dependencies → peer + dev（宿主模块表送达）。
- `@deepseek-ai/dsh-tools`：0.3.0 包不再有 `/types` 导出，唯一用途（ptc 事件声明）已迁走。
- `react` / `react-dom`：dependencies（^18）→ devDependencies（^19.3.1）。

`dsh.client.inject` 增加 `@deepseek-ai/dsh-client-ui-dockkit`（bundle 的 require 依赖它，
与 slots/primitives 同列）。**刻意不加** `remote.desktopFiles`：web-app bundle 虽常驻该行，
但自定义最小组合可能缺席，进包级 inject 会造成启动图死锁（与 ui-layout/ui-conversation
同理由）。

### 2. `dsh-session` 收缩：`/surface` 子路径移除

0.2.3-alpha.3 起 `@deepseek-ai/dsh-session` 拆为「库（root + `/types`）+ 插件包
`dsh-session-store`」，`/surface`、`/fork`、`/locale/*.json` 子路径入口全部移除。
`isAppendSurfaceEvent` 现由包根与 `/types` 导出（`compat.ts` 改从 `/types` 值导入，
仍是 INLINE_SAFE 纯函数层，内联合法）。组合行不受影响（琉璃从未在组合里挂
`dsh-session` 行）。

### 3. sessionStatus：实现换包，注入要求深路径

读取状态实现从 ui-session 拆到新包 `dsh-client-ui-session-status`，服务仍声明合并进
`ctx.uiSession.sessionStatus`（新包 `/client` 的 `declare module`）。访问式不变，但
**cordis 4.2 对 service 型子属性要求显式深路径注入**：只声明 `'uiSession'` 再读
`.sessionStatus` 会激活失败（`cannot get property "uiSession.sessionStatus" without
inject`，实机插件页可见）。琉璃的客户端 inject 清单补了 `'uiSession.sessionStatus'`。
`SessionStatusSnapshot` 类型导入改到新包 `/client`。

### 4. `remote.session.openWorkspacePath` → `remote.desktopFiles.open`

session remote 不再有该 action。0.3.0 的等价物是 `dsh-api-workspace-files` 的
`DesktopFiles`（`ctx.remote.desktopFiles.open({ path }, signal?)`，宿主校验路径后交给
原生关联程序）。琉璃四处 `openPath` 桥（dock bridge / 官方右栏 / 面板驱动 / sidebar tabs）
统一改走 `openHostPath(ctx, path)` 辅助函数：可选链访问，服务缺席（web-only 自定义组合）
时静默放弃。

### 5. `SidebarOwnerProps` 增必填 `drawer` / `animating`

琉璃 dock 面板内嵌官方 sidebar 槽位（`renderSlot('sidebar', …)`）补
`drawer: false, animating: false`——dock 里的侧栏是常驻内联列，无抽屉形态、不参与宿主
帧层轨道缓动。

### 6. ptc 子调用事件声明的迁移

`tool/ptc-dispatch-start` / `tool/ptc-dispatch` 的 `SessionEventMap` 增补从
`@deepseek-ai/dsh-tools/types` 迁到 `@deepseek-ai/dsh-tool-registry-ptc`
（`TurnFileCard.tsx` 的 `import type {}` 改 `/client`；数据形状不变：
`subCallId` / `name` / `arguments` / `isError`）。同时这些事件进入 session 的
`known-event-types.ts` 运行时准入表。

### 7. 不需要动的（调研确认）

- `remote.llm.listConfigurableProviders`、`remote.settings.describe/mutate`：原样保留。
- `ctx.slots` 全部席位、`_core.spec('main')` v209 探测、`ctx.theme.setFontFamily(role, value)`：
  琉璃已是双参形态（与 0.3.0 服务签名一致）。
- primitives `Menu`：新签名保留 `anchor`/`portal`/`align`；`getAnchorRect` 移除不影响琉璃
  （琉璃只用 `FontPriorityEditor` 一处，走默认 anchor；dock picker 是自绘弹层）。
- cordis 4.2.0 元数据 API（`ctx.root` → `ctx[Context.root]` 等）：琉璃未使用。
- CSS Modules hash 顺序翻转（`_<local>_<hash>` → `<hash>_<local>`）：琉璃自己 bundle 用
  `[hash]_[local]` 已是新序；对宿主类的 `[class*="…"]` 碎片匹配按子串语义大多不受影响。
  **已知的降级点**：前缀式碎片（如 `[class*="_crumbSeg"]`）在宿主类名变长时会失配——
  这些是装饰性增强钩子，失效即回退官方形态，不破坏功能。

## 0.3.0-rc.4（0.2.0-rc.2，2026-12-19）

rc.3 / rc.4 **没有任何升级指南**（无文档化破坏性变更）。逐包 diff 确认：琉璃依赖的
ui-slots / ui-primitives / ui-dockkit / ui-session-status / workspace-files /
web/src/platform.ts / app-boot 的 plugin-compatibility 在 rc.2 → rc.4 之间
**只有 package.json 版本号变化**，逻辑零改动。适配内容是纯声明升级：

- 全部 `@deepseek-ai/dsh-*` 依赖 `0.3.0-rc.2` → `0.3.0-rc.4`；
- 底座对齐 rc.4 的 vendor 版本：cordis `~4.2.1`、schemastery `~3.20.1`（cosmokit 1.10.1 传递）；
- `dsh.compatibility.dsh` → `0.3.0-rc.4`，`dshReleases` 增补 rc.3 / rc.4；
- 插件版本 `0.1.2-rc.39` 线之后：`0.2.0-rc.2`。

验证：tsc 0 错误、72/72 测试通过；本地 `web` profile @ 0.3.0-rc.4 实机
（`__DSH_BOOT__.release = 0.3.0-rc.4`）：琉璃在启动图、24 个样式标签挂载、
插件页无异常、dock shell 正常。

## 测试适配（非功能变更）

- `global-pages-layout`：宿主 primitives 不再随包发布裸 `Input.module.css`
  （0.2.2-rc.2 起 staticLinked 库样式经 meta.stylesheets 由 renderer 安装）。fixture 改为
  自带等价 Input 几何 stand-in；被测对象始终是琉璃自己的样式表。
- `sidebar-motion`：React 19 移除 UMD 构建。测试服务器的 `react.js` / `react-dom.js`
  改为包一层 IIFE 挂 `window.React` / `window.ReactDOM`（cjs dev 构建 + 假
  `process`/`require`）；`react-dom-client`（`createRoot` 所在）与一个会真正执行回调的
  迷你 scheduler 一并内联——React 19 的被动 effect 走 Scheduler，空实现会让
  useSidebarPresence 的相位机永远停在 `preparing`。

## 验证记录

- `tsc -p tsconfig.json`：0 错误（React 19 类型）。
- `pnpm build`：exit 0；`lib/index.js` + `lib/client.js` 2.05 MB（map 3.01 MB）。
- `node --test tests/*.test.mjs`：15 文件 72/72 通过。
- 本地宿主：`E:\deepseek-harness` @ 0.3.0-rc.2（`dsh` CLI 同版本），装进 `web` profile
  实机验证：
  - `window.__DSH_BOOT__.entries` 含 `dsh-liuli-ui-enhance`（rev 正常，combo 路由下发）；
    `dsh-client-ui-react` / `dsh-client-ui-dockkit` 均 `immediately:true` 在册；
  - 插件页无异常（第一轮曾报 `cannot get property "uiSession.sessionStatus" without
    inject`，即 §3 的深路径注入修复）；
  - 24 个 `<style data-plugin="dsh-liuli-ui-enhance">` 挂载；dockkit 样式仅宿主一份
    （外置生效，无重复实例）；
  - 悬浮球「琉璃工具」渲染，设置页「外观」「功能」分区完整（取色/材质/圆角/泛光/阴影
    控件可交互），会话列表时间分组生效。

## 已知边界

- `engines.dsh >= 0.3.0-rc.2`：0.2.x 宿主整包拒绝激活（有意为之，旧宿主请装 0.1.2 线）。
- `settings.general.item` 仍可用（追加到默认偏好组）；0.2.3-alpha.2 的组槽位迁移只影响
  「遮蔽内置行」的用法，琉璃没有这类用法，故未迁移。
- 琉璃对宿主类名的前缀式 `[class*="_xxx"]` 增强钩子在 0.3.0 下可能失配（见 §7），
  失配的后果是该装饰效果回退官方形态。

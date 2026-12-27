# dsh-session-purge × DSH 0.3.0-rc.3 兼容性核查

日期：2026-12-17
插件：`dsh-session-purge@0.5.11`（本轮**产品代码零改动**，只更新兼容性文档）
目标 DSH：`0.3.0-rc.3`（标签 `dsh-v0.3.0-rc.3`，`181d6850adc0`，2026-12-16 14:24，
merge #10635）
基线：`0.3.0-rc.1`（标签 `dsh-v0.3.0-rc.1`，`bb6cdc38265d`，2026-12-12 18:18，
merge #10360）；中间版本 `0.3.0-rc.2`（`3c8592f5417a`，2026-12-14 15:17，merge #10504）
取证方式：**源码级 git 标签 diff + 用已安装的 rc.3 二进制装载隔离 profile 实跑 +
服务端 boot graph 解析 + 客户端锚点复核**。

## 结论

**无需更新插件代码，无兼容性阻断项。** 插件在 `0.3.0-rc.3` 上可正常装载并工作：
版本门接受当前 `engines.dsh`，9 类端点与回收站闭环实跑通过，客户端 bundle 与
`dsh.client.inject` 依赖边正常下发；13 项 Host 契约与 18 项浏览器锚点全部不变。

rc.1 → rc.3 的标签 diff 看起来很大：**4269 个文件、`+26090 / −58207`、166 个 commit**
（rc.1 → rc.2 有 4112 个文件 / 104 个 commit，rc.2 → rc.3 有 713 个文件 / 62 个 commit）。
体量主要来自：

- `packages/experimental` 的 CUA / frame-forwarding 拆包迁移：`packages/experimental/cua*`
  → `packages/computer-use/`，`packages/experimental/frame-forwarding` →
  `packages/shared-texture/`；
- `.agents/notes` 重排（约 1891 个文件）与 `docs/subsystems`、snapshots 更新。

去掉这轮与插件无关的重排后，落在 Host / 会话 / 客户端契约包上的真实源码改动很少，
且没有一处触及插件调用的接口、认证模型、会话落盘格式或 DOM 锚点。已装的
`0.3.0-rc.3` 二进制通过 `engines.dsh: ">=0.2.0-rc.2 <0.4.0-0"` 的版本门把当前工作树
（junction）装载进隔离 profile 并成功启动，是这一结论的直接证据。

## 核查方法

- 差异规模：`git diff --shortstat dsh-v0.3.0-rc.1..dsh-v0.3.0-rc.3` → 4269 files，
  `+26090/−58207`；`git rev-list --count` → **166** 个 commit。
- 源码级复核：对 `packages/core`、`packages/host`、`packages/session`、
  `packages/workspace`、`packages/boot`、`packages/api`、`packages/client` 逐文件列出改动，
  去掉 `package.json`、README、文档引用、测试与 locale 文件后，逐段查看 diff 归类。
- 浏览器锚点：`ui-sidebar`、`ui-settings`、`ui-workspace`、`ui-context-menu`、`ui-theme`、
  `client-locale` 六个包在 rc.1 → rc.3 间**源码无功能改动**（`ui-settings/src/client/index.ts`
  仅一条注释改写），因此 rc.1 报告中的行号与锚点形状全部沿用。
- 升级指引：新增的 0.3.0 指南只有
  `v0.3.0-rc.1/cua-bundle-retired`、`v0.3.0-rc.2/chat-tools`、
  `v0.3.0-rc.2/computer-use-skill`、`v0.3.0-rc.2/cua-default-enabled`、
  `v0.3.0-rc.2/cua-native-cleanup`，全部围绕内置 Computer use 与 Chat preset，
  与本插件无关；没有 rc.3 专属迁移指南。
- 实机：复用 `.probe/030/home` 隔离 profile（`dsh-session-purge: file:D:/dsh-session-purge`
  的 junction），用全局已安装的 rc.3 二进制起 `--port 3103` 实例；token 换 cookie 后跑
  state/trash/restore/empty/sweep，并解析首页的 `globalThis["__DSH_BOOT__"]`。

## 契约复核

### Host 半（13 项，全部「不变」）

| # | 契约 | rc.3 证据 | 判定 |
|---|---|---|---|
| 1 | `webServer.register` 形状（5 处调用，默认 `required`） | `host/webserver` 源码零 diff；实机裸请求仍 401、跨源 403 | 不变 |
| 2 | `sessionPersistence` 注入 + `locate()` | `session/session-persistence` 源码零 diff | 不变 |
| 3 | 会话格式版本 4 与落盘布局 | `session-persistence` / `session-persistence-jsonl` 源码零 diff | 不变 |
| 4 | `sessions` 服务（`store`/`flush`/`get`/`list`/`detachEntered`） | `core/session-store` 与 `core/session` 源码零 diff | 不变 |
| 5 | `agents`（`enter`/`get`/`list`、`phase.kind`） | `core/agent` 源码零 diff；`enter(agent: Agent)` 单参仍在（`:542`） | 不变（遗留仍在） |
| 6 | `workspaceRegistry` / `archiveSession` / `unarchiveSession` / `archivedSessionIds` | `workspace/workspace` 源码零 diff；`:549` 无 try/catch 仍沿用 rc.1 结论 | 不变（条件性风险仍在） |
| 7 | `ctx.get('dshHomePath')` 是函数 | `boot/app-boot/src/index.ts` 零 diff；`:1376` `provide('dshHomePath', …)` | 不变 |
| 8 | profile + `cordis.patch.yml`（`- insert:`） | `app-boot` 源码只有 `migrate-cua.ts`（新）与 `profile.ts` 的 CUA bundle 转换；manifest 与 patch 装载路径不变，实机 profile 装载成功 | 仅 CUA 迁移，插件不受影响 |
| 9 | 插件装载预检 / 版本门 | `boot/plugin-manager` 与 `app-boot/src/plugin-compatibility.ts` 源码零 diff；声明的 `engines.dsh` 被 rc.3 接受并实际装载 | 不变，且受门保护 |
| 10 | 客户端 bundle + `dsh.client.inject` | boot graph 98 entries，插件行 `rev:"7fe67247014e"`、`inject:["@deepseek-ai/dsh-client-locale"]`；bundle 200 / 168610 B | 不变 |
| 11 | 平台模块表 / `require('@deepseek-ai/dsh-client-ui-primitives')` | `client/web`、`client/modules` 的平台导出无功能改动（`modules/src/index.ts` 仅注释） | 不变 |
| 12 | `dsh plugin add` 安装 spec 语法 | `boot/plugin-manager` 源码零 diff | 不变 |
| 13 | 认证服务（`connection.authentication`） | `host/authentication-token` 源码零 diff；token 仍只在 `GET /` 换 303 + cookie（实机复验） | 不变 |

其余真实源码改动均不涉及插件使用的契约：

- `packages/boot/app-boot/src/profile.ts`：读取 profile 时串入
  `dropRetiredBundles(... migrateCuaBundle(...))`，只迁移退役的 `@deepseek-ai/dsh-cua-bundle`；
  新增 `migrate-cua.ts` 也只处理 CUA 配置。
- `packages/core/agent-loop/src/index.ts`：废弃的 `agents` 配置类型放宽为 `unknown` 并告警，
  属于内置 agent loop 配置，不是插件调用的运行时 API。
- `packages/core/tool-registry-native/src/index.ts`：新增 `allow?: string[]` 工具名过滤配置
  （给 Chat preset 用）；`ctx.tools.setRoot` 的既有语义不变。
- `packages/client/ui-approval`、`ui-plugin-manager`、`ui-user-questions`、`ui-trajectory`、
  `ui-session-panel`：新增/调整各自的 UI 组件、槽位或折叠预算逻辑，均为**增量或局部的**
  UI 改动，不碰会话行、右键菜单、设置页、侧栏或主面板的既有挂载点。
- `packages/client/file-upload`、`ui-deliverables`、`ui-chat`、`ui-settings` 的
  其余改动都是注释/文档引用替换；`api/session-controller`、`session-projection`、
  `session-projection-cache`、`working-directory`、`host/open-in-app` 同样只有注释或文档引用。
- vendored 基础库只有 `vendor/im/adapter-lark` 四个文件有源码改动；`cordis 4.2.1`、
  `cosmokit 1.10.1`、`schemastery 3.20.1`、`loader 1.2.1` 只改各自 `package.json` 的版本号，
  没有源码变化。
- `apps/web` 只改 `package.json` 与测试（多为 `*.client.*` 改名/快照），无 shell 源码；
  `apps/desktop` 只改 scripts / tests / 文档 / packaging。rc.3 标签自带的 desktop
  app-cast 修复不进入本插件的 Web 路径。

### 浏览器半（18 项锚点，全部「不变」）

`ui-sidebar` / `ui-settings` / `ui-workspace` / `ui-context-menu` / `ui-theme` /
`client-locale` 六个包在 rc.1 → rc.3 间无功能源码变化，以下行号与 rc.1 报告一致：

- **会话右键菜单归档仍是最后一项**：`ui-workspace/src/client/session-actions/context-menus.tsx`
  `register('pin',100)` `:44`、`('rename',200)` `:52`、`('read-state',250)` `:56`
  （归档行不出）、`('fork',300)` `:68`、`('id',450)` `:76`、`('archive',600)` `:81`
  （`separatorBefore:true, afterContent:true` `:86`）。插件的「重命名 → 分叉会话 → 归档」
  有序子序列仍命中。
- **行锚点**：`ui-workspace/src/client/rows/Rows.tsx:677` `span.rowActions`、`:678`
  `renderFactorySlot('contextMenu.button', …)`；`ui-context-menu` 的
  `data-context-menu-trigger`、`MenuRow` 的 `itemWrap`/`role="separator"`/
  `role="menuitem"`/`span.shortcut` 均未变。
- **设置页**：`ui-settings-general/src/client/SettingsRoot.tsx:77` `role="dialog" aria-modal`、
  `:95` `span.navIcon`（`aria-hidden`）、`:97` `navIcon(row.id)` 兜底、`:100` `span.navLabel`；
  `settings.section.icon` 槽仍在。
- **侧栏面板**：`ui-sidebar/src/client/PanelIcon.tsx:11` `renderSlot('sidebar.panellist', …)`、
  `SidebarRoot.tsx:395` `nav.panelList` 不变；工作区行 `.headerActions` 仍是垃圾桶挂点。
- **主面板**：`ui-layout/src/client/index.ts:77/:210` `'main': { kind: 'keyed', scope: 'root' }`；
  `AppFrame.tsx:62` `entryKey: panelId ?? 'conversation'` 不变。
- **会话模型 / UI 原语**：`SessionSummary`/`SessionListState` 只增字段；
  `getLocale().active` 不变；`ui-primitives` 的 `Input`/`Modal`/`SegmentedControl`/
  `Switch`/`Tooltip` 导出与 `IconTrashOutlineRegular` 不变。

rc.3 周期内新增或调整的客户端 UI 都落在别的组件上（见上节列表），不改变本插件的
DOM 识别与挂载点。

## 问题清单

| 严重度 | 问题 | 本轮处理 |
|---|---|---|
| 无新增 | rc.3 未引入任何需要插件修改的兼容性问题 | 无需改代码 |
| 既有（低） | 非中英界面功能失效；未迁移到 `contextMenus.register`；`settings.section.icon` 未接入 | 与 0.3.0 无关，维持现状 |
| 既有（低） | `agents.enter()` 单参 → `AgentEntry.owner` 恒 `undefined` | 判定交上游（rc.3 仍无 owner 字段） |
| 既有（中·条件） | `unarchiveSession` 钩子无 try/catch → 监听器抛错会「复原成功但仍归档」 | 插件侧已 try/catch；根治需上游加保护 |
| 既有（低） | `SessionOrigin 'rewind'` 的标题匹配回退遇重名返回 null | 运行时边界；fiber 捕获路径不受影响 |

## 本轮改动

**产品代码（`lib/`、`client/`、`package.json` 的运行依赖与 `engines`）零改动。**
仅更新支持面文档：新增本报告，`README.md` / `README.en.md` / `DEVELOPING.md`
把支持面上界写到 `0.3.0-rc.3`，并在 `CHANGELOG.md` 的未发布段记录本次核查。

## 实机证据（2026-12-17，端口 3103）

隔离 profile：`.probe/030/home/profiles/web`（rc.1 时建立的 profile，依赖
`"dsh-session-purge": "file:D:/dsh-session-purge"` 的 junction 指向当前工作树
`0.5.11`，bundles 仍为 `dsh-base`/`dsh-web-app`/`dsh-session-purge`）。
用全局已装 `@deepseek-ai/dsh@0.3.0-rc.3` 的 `lib/bin.js` 启动：
`--profile web --no-open --port 3103 --host 127.0.0.1`，输出
`dsh web: http://127.0.0.1:3103/?token=…`。

认证与端点：

| 请求 | 结果 |
|---|---|
| `GET /?token=…`（无 cookie） | **303** + `set-cookie: dsh-auth-<hash>`（`HttpOnly; SameSite=Strict`） |
| 带 cookie `GET /session-purge/state` | **200**，`persistence:true`，sessions 9，trash 0，held 0 |
| 无 cookie `GET /session-purge/state` | 401 |
| `PUT /session-purge/state` | 405 |
| 跨源 `POST /session-purge/empty`（`Origin: https://evil.example`，带 cookie） | 403 `forbidden`（Host 认证层先于插件） |
| `POST /session-purge/trash`（fixture `session-0c3de1d1-5e92-4a75-afca-534cee0b0af7`） | 200，`mode:"trashed"`，trashId `t-20261217T071647-ba95cd`，name null |
| trash 后 `GET /session-purge/state` | 200，trashCount 1，sessions 8，persistence true |
| `POST /session-purge/restore`（同一 sessionId） | 200，`restoredTo` 回到 `…\\home\\sessions\\--D-deepseek-harness-.playwright-mcp-ws--\\session-0c3de…`，`wasArchived:false`，`cwdMissing:false` |
| `POST /session-purge/empty`（无 `confirm`） | 400，`{"ok":false,"code":"bad-request","error":"confirm must be true"}` |
| `POST /session-purge/sweep`（`{}`） | 200，`{"ok":true,"removed":0,"failed":[],"reason":"manual"}` |

客户端装载（解析首页内联 `globalThis["__DSH_BOOT__"]`）：

- **98 entries**（rc.1 时 94，新增来自 0.3.0 线新增客户端插件），boot `rev:"fad5a902b4d7"`，
  `release:{"version":"0.3.0-rc.3","commit":"4dc8703"}`，batches 3。
- 插件行：`id:"dsh-session-purge"`，`rev:"7fe67247014e"`，
  `inject:["@deepseek-ai/dsh-client-locale"]`，
  `url:"plugins/??dsh-session-purge/client.js&rev=7fe67247014e"`；locale 依赖边解析成功。
- 插件 bundle：带 cookie `GET /plugins/??dsh-session-purge/client.js&rev=7fe67247014e` →
  200、**168610 B**；与本地 `client/client.js`（168536 B）逐字节比对，服务端内容 = 本地
  全文 + 74 B 的 `;\n//# sourceMappingURL=??dsh-session-purge/client.js.map&rev=…\n`；
  SHA256 `F4228F2C24821D290F08D6BAC4CF97AEDCA79A132DFFB855E8F84B4704EA24E4`
  （与 rc.1 核查时一致，因为插件代码未变）。

回归测试（本机逐文件进程内直跑）：

- `node tools/client-bin.test.mjs` → 46 pass；`node tools/helpers.test.mjs` → 55 pass；
  `node tools/trash.test.mjs` → 34 pass（合计 **135**，全过）。
- 测试结束后已停止 3103 隔离实例；`git diff --check` 空。

## 取证局限

- 浏览器 DOM 行为未实跑（本机沙箱阻止 spawn Chromium/Playwright）；菜单注入、设置图标、
  面板渲染仍是「源码逐锚点 + 服务端 boot graph」证据，与之前各轮同一限制。
- `dsh plugin add` 未在这个沙箱实跑（pnpm store lock 不可写），仍用手写 profile +
  `file:` 依赖绕过；`install-spec.ts` 源码零 diff。
- 本轮实跑的端点覆盖 state / trash / restore / empty 的缺参校验 / sweep；带
  `confirm:true` 的永久清空、`wasArchived:true` 的 restore、jobs owner 过滤与本机
  smoke 端到端未重跑。相关端点代码未变（既有 rc.1 证据仍适用），smoke 脚本仍受嵌套
  spawn 的 EPERM 限制。

## 复现命令

```sh
# 差异规模（读标签，不读工作树）
cd <deepseek-harness>
git diff --shortstat dsh-v0.3.0-rc.1..dsh-v0.3.0-rc.3        # 4269 files, +26090/-58207
git rev-list --count dsh-v0.3.0-rc.1..dsh-v0.3.0-rc.3       # 166
git diff --shortstat dsh-v0.3.0-rc.1..dsh-v0.3.0-rc.2       # 4112 files, 104 commits
git diff --shortstat dsh-v0.3.0-rc.2..dsh-v0.3.0-rc.3       # 713 files, 62 commits
git diff --name-status dsh-v0.3.0-rc.1..dsh-v0.3.0-rc.3 -- \
  packages/host packages/session packages/core packages/workspace packages/boot packages/api packages/client

# 隔离实机（复用 .probe/030 的 profile；依赖 file:D:/dsh-session-purge 的 junction）
cd <本仓库>
DSH_HOME='D:\dsh-session-purge\.probe\030\home' \
  node '<已安装 dsh>/lib/bin.js' --profile web --no-open --port 3103 --host 127.0.0.1
# 浏览器打开输出的 /?token=… URL，再 GET /session-purge/state（应 200）
```

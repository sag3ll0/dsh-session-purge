# dsh-session-purge × DSH 0.4.0-rc.1 兼容性核查

日期：2026-12-27
插件：`dsh-session-purge@0.5.11` 工作树（本轮修改 Host 代码、版本范围、测试与文档）
目标 DSH：已安装的 `@deepseek-ai/dsh@0.4.0-rc.1`
基线：上一份核查的 `0.3.0-rc.3`
取证方式：已安装包源码逐项复核 + 导入真实 `dsh-session-persistence-jsonl` 后端实跑 +
四个测试文件进程内直跑。

## 结论

rc.1 对浏览器半没有新增的确定性 DOM 阻断（中文 / 英文界面）；但 Host 半有数处旧假设已经
不成立，本轮已按 rc.1 契约修正：

1. `engines.dsh` 的旧上界 `<0.4.0-0` 会把 `0.4.0-rc.1` 明确挡在门外，已扩为
   `>=0.2.0-rc.2 <0.5.0-0`。
2. `sessionPersistence.locate()` 已不是公开的持久层契约；rc.1 的列表快照直接带
   `location`。插件改为优先读 `snapshot.location.path`，仅对旧后端回退到 `locate()`。
3. 工作区成员关系不再能从会话的 `cwd` 反推：同一目录可以对应多个工作区。回收站元数据升级为
   schema 2，移入时记录 `resolveBySession(sessionId).id`，复原时优先按 ID 挂回原工作区；
   旧条目的 `cwd` 推断只作兼容回退，未归属或原工作区已删除时不再猜一个工作区挂上去。
4. 永久删除驻留的归档会话时，要先调用 `archiveSession(sessionId)` 清理归档登记，再移除仍在
   `list()` 中的原始日志；旧顺序会留下悬空的归档 ID。
5. `agents.enter()` 已是单参 API。失败回滚不再读取已删除的 `AgentEntry.owner`，只传
   `agent`；多传的第二参在 rc.1 没有意义。

对应实现集中在 `lib/index.js` 的 `removeSessionLog()`、`trashSession()`、`purgeEntry()`、
`restoreEntry()`、`parseEntry()` 与 Host 失败回滚路径；`client/client.js` 本轮未改。

## Host 契约复核

| 契约 | rc.1 取证 | 本轮判定 |
|---|---|---|
| 版本门 / `engines.dsh` | 运行的 `@deepseek-ai/dsh` 包版本为 `0.4.0-rc.1`；旧范围排除整个 0.4.0 线 | **已修正**，上界扩到 `<0.5.0-0`，并有精确范围断言 |
| `sessionPersistence` 列表快照 | 运行时快照键为 `header, formatStatus, revision, sizeBytes, location`；`location` 含 `kind:'jsonl'` 与真实日志 `path`；`locate()` 在公开抽象上已不可依赖 | **已修正**，公开字段优先、旧私有方法仅回退 |
| 会话格式与落盘路径 | 真实 rc.1 后端拒绝 `create({version:3})`（`SessionFormatError: encodeCurrent requires Session format v4`），v4 正常创建、列出、读取 | 插件的日志名正则与目录定位仍覆盖 v4；验收夹具改为优先创建 v4、旧后端回退 v3 |
| `workspaceRegistry` 归属与复原 | rc.1 提供 `resolveBySession()`、`get(id)`；成员不再与 `cwd` 一一对应 | **已修正**，删除前记工作区 ID，复原按 ID 归位；未归属 / 已删工作区无归属 |
| `archiveSession` / 永久删除顺序 | 归档登记在会话仍在 `list()` 时清理；先移日志会让归档 ID 悬空 | **已修正**，先归档、后移除日志，并有调用顺序回归用例 |
| `agents.enter()` 与失败回滚 | rc.1 为单参 `enter(agent)`，`AgentEntry` 不再有 `owner` | **已修正**，回滚只传一个参数 |
| `sessions` / Agent 内部拆解 | 仍依赖 `store`、`detachEntered`、`agent.phase.kind`、`agent.scope.dispose()` 等运行时内部面 | 维持原有受控降级；不把内部面冒充公开契约 |
| `ctx.get('dshHomePath')` | 仍是函数式路径提供者 | 不变 |
| 插件路由、认证、bundle 与版本信息 | 本轮未改 `client/client.js` 和路由形状；未重跑完整 Web 启动 | 无源码级阻断证据，未实机验证 |

## 浏览器半复核（源码，中文 / 英文）

- **主面板与侧栏**：`main` 仍是 root 作用域 keyed slot；`layout.selectPanel()` 对未注册 ID
  仍抛错，插件同时注册入口和页面、失败回滚的做法仍成立。
- **会话行**：`SessionNodeItem` 的 `node` / `onOpen` / `onRenameRequest` props 和行“…”按钮的
  aria-label 形状不变，插件按 fiber 找行与 `aria-label` 识别的路径仍命中。
- **会话菜单**：仍是 `div[role="menu"]`，内置项仍是 `button[role="menuitem"]`，新增的阅读状态项
  位于重命名与分叉之间；插件用“重命名 → 分叉 → 归档”的有序子序列匹配，允许额外项，仍命中
  中文 / 英文菜单及“取消归档”归档态。
- **设置页**：设置导航仍为 `[role="dialog"] nav button`，图标 `span.navIcon` 与
  `span.navLabel` 结构不变；插件的选择器与 `::before` 替换仍可工作。
- **工作区头部**：宽 / 窄侧栏的 `.headerActions` 及“视图选项 / 添加工作区”等标签仍在。rc.1
  新增 `sidebar.workspaces.header.action` 官方槽与第二个 `.headerActionList`，但它只在有插件
  注册该槽时渲染，不会挤掉本插件现有挂点，因此本轮不迁移，保留窄栏能力。
- **既有非阻断缺口**：插件自带文案与菜单 / 头部锚点只支持中文和英文，`ja / es / fr / de /
  ru / pt` 下会退回中文或匹配不到标签。此问题在 rc.3 已存在，不是 rc.1 升级引入，本轮不扩大
  产品行为。

## 本轮改动与测试

- `package.json`：`engines.dsh` → `>=0.2.0-rc.2 <0.5.0-0`。
- `lib/index.js`：`snapshot.location` 优先；schema 2 记录 `workspaceId` 并按 ID 复原；驻留归档
  会话永久删除的顺序修正；Agent 回滚单参。
- `tools/trash.test.mjs`：rc.1 无 `locate()` 持久层夹具、真实 `location` 优先级、旧后端回退、
  共享 cwd 工作区选择、schema 1 旧条目迁移、无归属 / 已删工作区、归档顺序与单参回滚回归。
- `tools/helpers.test.mjs`：更新版本范围与工作区字段描述断言。
- `tools/repro-delete.mjs`：去掉测试桩的 `locate()` 依赖，接受 v4 / v3 后端，并用真实
  `snapshot.location.path` 验证删除的是副本、真实日志未动。
- `tools/repro-trash.mjs`：测试桩同样只暴露 `list()` 与 `location`。

验证结果（2026-12-27，本机）：

| 项目 | 结果 |
|---|---|
| `node tools/helpers.test.mjs` | 56 项全过 |
| `node tools/trash.test.mjs` | 40 项全过 |
| `node tools/client-bin.test.mjs` | 46 项全过（静态逻辑桩，不是 DOM 渲染） |
| `node tools/pack-report.test.mjs` | 6 项全过 |
| `node tools/repro-delete.mjs` | 真实 rc.1 JSONL v4 后端通过：副本日志删除、目录消失、`list()` 不再列出、真实日志未动 |
| `node tools/repro-trash.mjs` | 真实 rc.1 JSONL v4 后端通过：移入 → 逐字节复原 → 永久清除 → 过期清扫，真实日志未动 |

合计 148 项进程内测试通过。`npm test` 由 Node 测试运行器再 spawn 子进程，本机对子进程的
限制报 `spawn EPERM`，因此上表是逐文件直接执行的结果。

## 取证局限

- 未启动隔离的完整 `dsh web`，未重跑 HTTP 路由、认证、版本门启动与浏览器端到端 smoke；
  本轮对后端的实测来自真实安装的 rc.1 JSONL 持久层模块。
- 浏览器半结论来自已安装包源码与插件调用点逐项对照，没有真实 Chromium / DOM 执行；CSS
  主题变量未逐项核对。未发现与菜单或布局相关的变更证据，因此不列为已确认破坏。
- 仍保留对上游私有运行时拆解面的兼容降级；这些不是 rc.1 新增问题，但未来继续升级时应优先
  迁移到官方生命周期接口。

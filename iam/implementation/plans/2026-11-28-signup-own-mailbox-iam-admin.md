# IAM 管理端注册管理三页 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在 iam-manage-web 里做出「注册管理」目录下的三个治理页——平台设置、注册邀请码、邮箱开通——接上 IAM 后端已经做好的 7 条管理接口。

**Architecture:** iam-manage-web 是挂 base-manage-web 底座壳的插件，每个治理页是 `src/plugin.ts` 里的一条路由，列表用底座的 `ProTable`，弹窗和表单用 Element Plus。后端接口（计划 1 已做完、已评审）：`GET/PUT /manage/platform-settings[/{key}]`、`GET/POST /manage/register-invites`、`POST /manage/register-invites/{id}/revoke`、`GET /manage/mailbox-open-requests`、`POST /manage/mailbox-open-requests/{id}/cancel`。两个列表是游标分页加服务端状态筛选，沿用现有页面的「首屏 20 条 + 全部查看」做法，抽成一个小钩子两页共用；页面上的取值、文案换算和校验放在能脱离页面测试的纯函数模块里。

**Tech Stack:** Vue 3.4 `<script setup lang="ts">`、vue-router 4、Element Plus 2.8、base-manage-web 的 `ProTable` / `useCursorAll` / `createIamFetch`、Vite 5、vitest 2（jsdom，真实 ElementPlus + ProTable 挂载）。

**Spec:** `iam/tech/自家邮箱注册与登录即注册设计.md`（v0.3，已批准）5.2「管理接口」与第 8 节；`iam/tech/注册与登录流程.md` 第 6 节（邮箱开通记录怎么用）、第 8 节（门禁与开关）；`iam/implementation/plans/2026-11-27-signup-own-mailbox-iam-backend.md` 任务 9、10（接口、权限码和注册清单）。契约原文：ppb-iam 仓 `contracts-iam/proto/manage.proto` 第 1010 行起。

## Global Constraints

- 工作区：ppb-iam 的隔离检出 `/Users/pipi-ban/Desktop/code/vscode/ppb-iam-ws/signup-own-mailbox`，分支 `feat/signup-own-mailbox`（计划 1、4 已在这条分支上，接着做）。下文路径相对 `iam-manage-web/`。
- 命令（Node 在 `~/.nvm/versions/node/v24.21.0/bin`）：`npm run typecheck`、`npm test`（vitest run）、`npm run build`。基线：typecheck 通过，39 个测试文件 287 个用例全过，build 通过（2026-11-28 量的）。依赖已 `npm ci`；`node_modules/base-manage-web` 链到 `ppb-iam-ws/ppb-base`，它指向 ppb-base 的主检出，别的会话在里面有没提交的改动——动手前把基线重跑一遍，基线红了先弄清是不是底座那边的改动造成的。
- **视觉**：沿用现有治理页的口径——页面自己不带布局壳（底座 AdminShell 提供），列表用底座 `ProTable`，弹窗表单用 Element Plus，白底 EP 默认观感，不引入新的配色、字体和表格皮肤。写操作的按钮按 `canGov(写码)` 判定：没权限就禁用，并在 `title` 里写明需要哪个权限码（服务端终裁 IAM-3004）。
- **文案**：中文，口语化；按钮写清楚会发生什么（「保存设置」「签发邀请码」「撤销」「取消开通」）；同一个动作全程一个叫法；错误要说明出了什么事、该怎么改。
- **路由**：三条路由的 path 和 name 与服务端注册清单逐字一致（`service-iam/internal/platformadmin/registry/catalog.go`，版本 `2026.11.27-1`）：`/iam/settings` = `iam.settings`「平台设置」，`/iam/register-invites` = `iam.register-invites`「注册邀请码」，`/iam/mailbox-open-requests` = `iam.mailbox-open-requests`「邮箱开通」。菜单来自服务端 `/manage/context`，前端路由对上就出现在导航里，不做前端虚拟菜单。
- **数值参数一律字符串**：契约里 count / max_uses / valid_days / status / state 都是字符串；`invite_id`、`user_id`、`creator_admin_id` 是雪花号的十进制字符串，前端不做 `Number()` 转换。
- 提交用 conventional commits，中文标题，末尾一行 `Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>`。只提交，不推送，不合并。

## Review Focus

1. **两项设置一起保存，第一项存上了、第二项被拒。** 页面要如实说明哪一项没存上；存上的那一项刷新前不能再显示成「没保存」，没存上的修改要留在表单里。任务 3 `TestSettingsPartialSaveFailure`。
2. **白名单输入里混着空格、大小写不一、重复域名、中文逗号、空行，或者有一行不是域名。** 合法的部分规范化后保存，保存后页面显示的和存进去的一致；不合法的行要指出是第几行、内容是什么。任务 3 `normalizeDomainList` 的用例和 `TestSettingsWhitelistProblemPointsToLine`。
3. **签发出来的邀请码明文只出现一次。** 结果弹窗点遮罩、按 ESC 都不能关；复制失败要提示手动选中复制；关闭之前提醒「关闭后不可再取」。任务 4 `TestInvitesResultDialogDoesNotCloseAccidentally`、`TestInvitesCopyFailureIsReported`。
4. **撤销邀请码、取消开通是写操作。** 连点两下只发一次请求；对方状态已经变了（404 IAM-1007）时提示刷新，不报内部错误；没有写码的人看得到列表，按钮禁用并说明原因。任务 4 `TestInvitesRevokeDoubleClickSendsOnce`、`TestInvitesRevokeAlreadyChangedSaysRefresh`；任务 5 `TestMailboxCancelDoubleClickSendsOnce`、`TestMailboxNoManagePermissionDisablesCancel`。
5. **服务端还是旧版本（没有这些接口）。** 三页各自显示一句看得懂的提示和重试入口，不是空白页，也不是「服务内部错误」。任务 3 `TestSettingsOldServerSaysUpgrade`、任务 4 `TestInvitesOldServerSaysUpgrade`、任务 5 `TestMailboxOldServerSaysUpgrade`。

---

### Task 1: 接口模块

**Files:**
- Create: `src/api/register-admin.ts`
- Create: `src/api/register-admin.test.ts`
- Modify: `src/api/fetch-contract.test.ts`（文件头注释里的「四份模块」改成五份）

**Interfaces:**
- Produces（都在 `/iam/api/v1/manage` 下；请求面用 `createIamFetch({ base, copy: MANAGE_COPY })`，写法和 `src/api/security.ts` 一样）:
  - `interface PlatformSettingItem { key: string; value: string }`
  - `fetchPlatformSettings(): Promise<{ items: PlatformSettingItem[] }>` —— `GET /platform-settings`
  - `updatePlatformSetting(key: string, value: string): Promise<OkResponse>` —— `PUT /platform-settings/{key}`，体 `{value}`（空串 = 清空，回到缺省）
  - `interface RegisterInviteItem { invite_id: string; invite_status: number; max_use_count: number; used_count: number; expires_at: string; bound_email: string; remark: string; creator_admin_id: string; create_time: string }`
  - `type RegisterInviteStatus = '' | '1' | '2' | '3'`（空 = 全部；1 有效、2 已撤销、3 已用完）
  - `fetchRegisterInvites(query?: { status?: RegisterInviteStatus; cursor?: string; limit?: number }): Promise<CursorPage<RegisterInviteItem>>` —— `GET /register-invites?status=&cursor=&limit=`（没给的参数不出现；`limit` 缺省 20）
  - `interface CreateRegisterInvitesInput { count: string; max_uses?: string; valid_days?: string; bound_email?: string; remark?: string }`
  - `createRegisterInvites(input: CreateRegisterInvitesInput): Promise<{ codes: string[] }>` —— `POST /register-invites`
  - `revokeRegisterInvite(inviteId: string): Promise<OkResponse>` —— `POST /register-invites/{invite_id}/revoke`（无请求体）
  - `interface MailboxOpenRequestItem { request_id: string; user_id: string; address: string; request_state: number; requested_at: string; opened_at: string; last_failure: string; attempt_count: number }`
  - `type MailboxOpenState = '' | '1' | '2' | '3'`（空 = 全部；1 待开通、2 已开通、3 已取消）
  - `fetchMailboxOpenRequests(query?: { state?: MailboxOpenState; cursor?: string; limit?: number }): Promise<CursorPage<MailboxOpenRequestItem>>`
  - `cancelMailboxOpenRequest(requestId: string): Promise<OkResponse>` —— `POST /mailbox-open-requests/{request_id}/cancel`
- `CursorPage<T>`、`OkResponse`、`MANAGE_COPY` 从 `@/api/manage` 取。

- [ ] **Step 1: 写线格式测试**（桩全局 `fetch`，断言 URL、方法、请求头、请求体，写法同 `src/api/fetch-contract.test.ts`）

```ts
describe('register-admin 线格式', () => {
  it('GET /iam/api/v1/manage/platform-settings（不带查询串）', async () => {})
  it('PUT /iam/api/v1/manage/platform-settings/register.enabled，体 {value}', async () => {})   // 体是 JSON.stringify({ value: 'false' })
  it('GET /register-invites：没给参数时只有 ?limit=20', async () => {})                      // '/iam/api/v1/manage/register-invites?limit=20'
  it('GET /register-invites?status=2&cursor=c9&limit=40（status 在前）', async () => {})
  it('POST /register-invites：数值参数都是字符串，没给的可选项不出现在体里', async () => {})
  it('POST /register-invites/{id}/revoke 不带请求体', async () => {})                         // headers undefined、body undefined
  it('GET /mailbox-open-requests?state=1&limit=20', async () => {})
  it('POST /mailbox-open-requests/{id}/cancel 不带请求体', async () => {})
  it('403 IAM-3004 抛 IamApiError，文案取 MANAGE_COPY', async () => {})
})
```

- [ ] **Step 2: 跑测试确认失败** —— Run: `npm test -- src/api/register-admin.test.ts` Expected: FAIL（模块不存在）。
- [ ] **Step 3: 实现 `src/api/register-admin.ts`**（文件头注释写明契约出处 `contracts-iam/proto/manage.proto`「注册管理」一节；列表查询串用底座的 `cursorQuery`，`status` / `state` 有值时拼在它前面）
- [ ] **Step 4: 跑测试确认通过，再跑全量** —— Run: `npm test && npm run typecheck` Expected: 全过。
- [ ] **Step 5: Commit** `git add iam-manage-web/src/api` / `git commit -m "feat(iam-manage-web): 注册管理的接口模块"`

### Task 2: 权限码与三条路由

**Files:**
- Modify: `src/governance-perms.ts`（`IAM_PERMS` 加 6 个码）
- Modify: `src/plugin.ts`（`buildRoutes()` 末尾加 3 条）
- Modify: `src/plugin.test.ts`、`src/governance-perms.test.ts`
- Modify: `src/plugin-manifest.ts`（注释里的「13 治理页」改成 16）

**Interfaces:**
- Produces:
  - `IAM_PERMS.settingsRead = 'iam.settings.read'`、`settingsUpdate = 'iam.settings.update'`、`registerInviteRead = 'iam.register.invite.read'`、`registerInviteManage = 'iam.register.invite.manage'`、`mailboxOpenRead = 'iam.register.mailbox.read'`、`mailboxOpenManage = 'iam.register.mailbox.manage'`（与 `catalog.go` 第 154 到 159 行逐字一致）
  - 路由（顺序、path、name、标题、读码）:
    - `page('/iam/settings', 'iam.settings', '平台设置', IAM_PERMS.settingsRead, () => import('./views/RegisterSettingsView.vue'))`
    - `page('/iam/register-invites', 'iam.register-invites', '注册邀请码', IAM_PERMS.registerInviteRead, () => import('./views/RegisterInvitesView.vue'))`
    - `page('/iam/mailbox-open-requests', 'iam.mailbox-open-requests', '邮箱开通', IAM_PERMS.mailboxOpenRead, () => import('./views/MailboxOpenRequestsView.vue'))`

- [ ] **Step 1: 改 `plugin.test.ts`、`governance-perms.test.ts`，先让它红**
  - `plugin.test.ts`：现有断言 `paths.slice(6)` 钉死了后 7 条，改成 `paths.slice(6, 13)`；新增断言 `paths.slice(13)` 等于三条新路由，`names.slice(13)` 等于 `['iam.settings', 'iam.register-invites', 'iam.mailbox-open-requests']`；新增一条用例「注册管理三条路由：meta 读码是 catalog 的码，beforeEnter 放行持码者」。
  - `governance-perms.test.ts`：`toMatchObject` 里加 6 个码。
- [ ] **Step 2: 跑测试确认失败** —— Run: `npm test -- src/plugin.test.ts src/governance-perms.test.ts` Expected: FAIL。
- [ ] **Step 3: 实现**（视图文件这个任务里还没有：`plugin.ts` 里三条路由的动态 import 指向还不存在的文件，vitest 不加载它们，typecheck 会报找不到模块——所以 Step 3 同时放三个空的占位视图文件，各只有 `<script setup lang="ts"></script><template><div /></template>` 和一行注释，任务 3 到 5 逐个填实）
- [ ] **Step 4: 跑测试、typecheck、build 确认通过** —— Run: `npm test && npm run typecheck && npm run build` Expected: 全过。
- [ ] **Step 5: Commit** `git add iam-manage-web/src` / `git commit -m "feat(iam-manage-web): 注册管理三页的权限码与路由"`

### Task 3: 平台设置页

**Files:**
- Create: `src/register-settings.ts`（纯函数：表单初值、取值换算、白名单规范化、改动比对）
- Create: `src/register-settings.test.ts`
- Modify: `src/views/RegisterSettingsView.vue`（占位填实）
- Create: `src/views/RegisterSettingsView.test.ts`

**Interfaces:**
- Consumes: 任务 1 的 `fetchPlatformSettings` / `updatePlatformSetting`；`canGov` / `IAM_PERMS`。
- Produces（`src/register-settings.ts`）:
  - `type SettingKind = 'register-switch' | 'domain-list' | 'text'`
  - `interface SettingSpec { key: string; label: string; description: string; kind: SettingKind; defaultHint: string }`
  - `PLATFORM_SETTINGS: SettingSpec[]` —— 眼下登记的两个键：
    - `register.enabled`「注册开关」，`defaultHint: '没配置过，按缺省：开放'`
    - `register.email_domain_whitelist`「外部邮箱域名白名单」，`defaultHint: '没配置过，按缺省：不限制'`
  - `interface SettingRow { spec: SettingSpec; stored: string; draft: string }`（`stored` 是服务端当前的值；`draft` 是表单里的值：开关是 `'open' | 'invite'`，名单是一行一个域名的文本，其余是原样文本）
  - `toRows(items: PlatformSettingItem[]): SettingRow[]` —— 登记过的键按 `PLATFORM_SETTINGS` 的顺序在前；接口回来了没登记的键排在后面，`kind` 用 `text`、标签用键名，不藏起来
  - `registerOpen(stored: string): boolean` —— 空或不是 `"false"` 都算开
  - `toDraft(kind: SettingKind, stored: string): string` —— 名单 `"a.com,b.com"` → `"a.com\nb.com"`
  - `normalizeDomainList(text: string): { value: string; problem: string }` —— 按换行和中英文逗号拆，去空白、转小写、去重，逗号连接；有不是域名的行时 `value` 为空串、`problem` 形如「第 3 行不是域名：not a domain」；全空 → `{ value: '', problem: '' }`
  - `rowProblem(row: SettingRow): string` —— 这一行当前能不能存（名单行调用 `normalizeDomainList`）
  - `changes(rows: SettingRow[]): Array<{ key: string; label: string; value: string }>` —— 生效值和存着的值不同的行；开关「开放」对应存 `"true"`、「凭邀请码」对应存 `"false"`；没配置过（`stored` 为空）且选了「开放」不算改动
- 视图行为:
  - 一个 `ElCard`，每个设置一行：标签、说明、没配置过时的 `ElTag`（`defaultHint`）、控件（开关是两个 `ElRadio`：「开放：谁都能注册」「凭邀请码：只有持邀请码的人能注册」；名单是 `ElInput type="textarea"`，占位「每行一个域名，或用逗号分隔」；没登记的键是普通 `ElInput`）。
  - 底部：`ElAlert`（成功或失败）、「保存设置」（主按钮，没有 `iam.settings.update` 时禁用，`title="需 iam.settings.update（IAM-3004）"`；没有改动或有没填对的行时也禁用）、「放弃修改」（有改动时才出现）。
  - 保存：对 `changes()` 里的每一项依次调 `updatePlatformSetting`。全部成功 → 「已保存，立即生效」，表单回到刚存的状态。有失败 → 失败提示形如「「外部邮箱域名白名单」没有保存成功：<原因>；「注册开关」已保存」，存上的行更新 `stored`，没存上的行保留 `draft`。
  - 读失败 → `ElAlert` 错误 +「重试」。`IamApiError.status === 404` → 文案「当前 IAM 服务还没有平台设置这个功能，请升级服务后再试」。
  - 保存时按钮禁用、文字「保存中…」。

- [ ] **Step 1: 写纯函数的失败测试**（`src/register-settings.test.ts`）

```ts
describe('register-settings', () => {
  it('registerOpen：空、true 都算开，只有 false 算关', () => {})
  it('normalizeDomainList：空格、大小写、重复、中英文逗号、空行都规范化', () => {
    // ' Corp.Example , corp.example\n\ncorp.example，a.b' → { value: 'corp.example,a.b', problem: '' }
  })
  it('normalizeDomainList：不是域名的行指出是第几行', () => {
    // 'a.com\nnot a domain\nb.com' → { value: '', problem: '第 2 行不是域名：not a domain' }
  })
  it('toRows：登记过的键在前、没见过的键排在后面当纯文本', () => {})
  it('changes：只有生效值变了的行；没配置过且选「开放」不算改动', () => {})
})
```

- [ ] **Step 2: 跑测试确认失败** —— Run: `npm test -- src/register-settings.test.ts` Expected: FAIL。
- [ ] **Step 3: 实现 `src/register-settings.ts`**
- [ ] **Step 4: 写视图的失败测试**（`src/views/RegisterSettingsView.test.ts`；mock `@/api/register-admin` 和 `@/manage-session`，挂真实 ElementPlus，写法同 `SessionsView.test.ts`）

```ts
describe('平台设置页', () => {
  it('首屏取数；没配置过的设置显示缺省说明；没有改动时「保存设置」禁用', async () => {})
  it('把注册开关改成凭邀请码并保存：PUT register.enabled = "false"，提示已保存', async () => {})
  it('白名单规范化后保存；保存后表单显示的是存进去的值', async () => {})
  it('TestSettingsWhitelistProblemPointsToLine：有一行不是域名时不能保存，提示里指出第几行', async () => {})
  it('TestSettingsPartialSaveFailure：第一项存上、第二项被拒——如实说明，没存上的修改还在', async () => {})
  it('没有 iam.settings.update：保存按钮禁用并说明原因', async () => {})
  it('TestSettingsOldServerSaysUpgrade：接口 404 时提示升级服务和重试', async () => {})
  it('加载失败显示错误，点重试会再取一次', async () => {})
})
```

- [ ] **Step 5: 跑测试确认失败** —— Run: `npm test -- src/views/RegisterSettingsView.test.ts` Expected: FAIL。
- [ ] **Step 6: 实现 `src/views/RegisterSettingsView.vue`**
- [ ] **Step 7: 跑测试、typecheck、build** —— Run: `npm test && npm run typecheck && npm run build` Expected: 全过。
- [ ] **Step 8: Commit** `git add iam-manage-web/src` / `git commit -m "feat(iam-manage-web): 平台设置页"`

### Task 4: 注册邀请码页

**Files:**
- Create: `src/register-invites.ts`（状态换算、签发表单的范围和缺省）+ `src/register-invites.test.ts`
- Create: `src/use-filtered-cursor-list.ts`（游标列表 + 服务端状态筛选，任务 5 也用）+ `src/use-filtered-cursor-list.test.ts`
- Modify: `src/views/RegisterInvitesView.vue`（占位填实）
- Create: `src/views/RegisterInvitesView.test.ts`

**Interfaces:**
- Consumes: 任务 1 的四个邀请码接口；底座 `useCursorAll`、`ProTable`。
- Produces（`src/register-invites.ts`）:
  - `const INVITE_LIMITS = { count: 1, countMax: 100, maxUses: 1, maxUsesMax: 1000, validDays: 7, validDaysMax: 90 } as const`（前三个不带 `Max` 的是缺省值）
  - `function inviteStatus(item: RegisterInviteItem, now: Date = new Date()): { text: string; type: 'success' | 'info' | 'danger' }` —— 状态 2「已撤销」（danger）、3「已用完」（info）；状态 1 且 `expires_at` 非空并早于 `now` →「已过期」（info），否则「有效」（success）
  - `function issueInput(form: { count: number; maxUses: number; validDays: number; boundEmail: string; remark: string }): CreateRegisterInvitesInput` —— 数值转字符串，去掉首尾空白的 `boundEmail` / `remark` 为空时不带
- Produces（`src/use-filtered-cursor-list.ts`）:
  - `useFilteredCursorList<T>(fetcher: (filter: string, cursor: string, limit: number) => Promise<CursorPage<T>>, options: { notFoundHint: string })` 回 `{ filter, items, pageItems, total, page, pageSize, loading, error, loadedAll, loadingAll, setFilter, loadFirst, reload, onPageChange, onPageSizeChange }`
    - `notFoundHint`：取数遇到 404（服务端还是旧版本、没有这个接口）时 `error` 用这句话，各页自己写；其他失败的 `error` 是 `IamApiError.message`，不是 `IamApiError` 时是「加载失败，请稍后再试」
    - `filter` 是服务端状态筛选（空串 = 全部）；`setFilter(next)` 改筛选、回第 1 页、按当前模式重拉
    - `reload()`：「全部查看」过就重拉全量，否则重拉首屏（查询、重试、写操作成功后共用）
    - `loadingAll` 是「全部查看」自己的进行中状态
  - 内部用底座 `useCursorAll`；`pageItems` 是 `items` 按页切片的 computed（保持引用稳定）。
- 视图行为:
  - `ProTable`：`:selectable="false"`（没有批量操作，不要勾选列）；筛选条一个下拉「状态」（全部 / 有效 / 已撤销 / 已用完 → `status` 空串、1、2、3，查询时走服务端）；工具栏里「签发邀请码」（主按钮，没有 `iam.register.invite.manage` 时禁用并说明）和「全部查看」。
  - 列：邀请码编号（`invite_id`）、状态（`ElTag`，文字取 `inviteStatus()`）、使用情况（`used_count / max_use_count`）、有效期至（`fmtDateTime`，空 → 「长期有效」）、绑定邮箱（空 → 「不限」）、备注（两行截断）、签发人（`creator_admin_id`）、签发时间。
  - 行操作「撤销」：只出现在状态 1 的行上；没有写码时禁用并说明。点了弹确认框（`ElDialog`，照 `SessionsView.vue` 的写法）：「撤销后这枚邀请码不能再使用。已经用它注册的账号不受影响。」确认 → `revokeRegisterInvite(id)` → 成功提示 + 重拉列表；404 IAM-1007 → 框里提示「这枚邀请码已经不能撤销（可能已经撤销或用完），请刷新后重试」；其他失败显示原因；请求进行中按钮禁用、连点不再发。
  - 「签发邀请码」弹窗（`ElDialog` + `ElForm`）：数量、可用次数、有效天数（`ElInputNumber`，范围取 `INVITE_LIMITS`）、绑定邮箱、备注。确认 → `createRegisterInvites(issueInput(form))` → 关掉表单、打开结果弹窗。
  - 结果弹窗：标题「邀请码已签发（只显示这一次）」；说明「请立即复制并妥善保管。关闭后不能再查看，服务端只保存摘要。」；一枚一行；「复制全部」（`navigator.clipboard`，成功提示「已复制」，失败提示「复制失败，请手动选中文本复制」）；「我已保存，关闭」。弹窗设 `:close-on-click-modal="false"`、`:close-on-press-escape="false"`、`:show-close="false"`——只能点「我已保存，关闭」。关闭后重拉列表。
  - 读失败 → `ProTable` 的 `error` 面（有重试）；404 → 「当前 IAM 服务还没有注册邀请码这个功能，请升级服务后再试」。

- [ ] **Step 1: 写纯函数和钩子的失败测试**

```ts
describe('register-invites', () => {
  it('inviteStatus：有效 / 已撤销 / 已用完 / 已过期', () => {})
  it('issueInput：数值转字符串，空的可选项不带', () => {})
})
describe('useFilteredCursorList', () => {
  it('首屏带当前筛选取数；setFilter 回第 1 页重拉', async () => {})
  it('全部查看之后再改筛选：重拉的仍是全量', async () => {})
  it('pageItems 是本地切片，同一页连续读两次引用相同', async () => {})
})
```

- [ ] **Step 2: 跑测试确认失败** —— Run: `npm test -- src/register-invites.test.ts src/use-filtered-cursor-list.test.ts` Expected: FAIL。
- [ ] **Step 3: 实现 `src/register-invites.ts`、`src/use-filtered-cursor-list.ts`**
- [ ] **Step 4: 写视图的失败测试**（mock `@/api/register-admin`、`@/manage-session`）

```ts
describe('注册邀请码页', () => {
  it('首屏取数；四种状态的标签；「撤销」只出现在有效的行上', async () => {})
  it('按状态查询走服务端：fetch 收到 { status: "2" }', async () => {})
  it('签发：表单缺省值提交 { count: "1", max_uses: "1", valid_days: "7" }，结果弹窗列出明文', async () => {})
  it('TestInvitesResultDialogDoesNotCloseAccidentally：结果弹窗不能点遮罩或按 ESC 关闭', async () => {})
  it('TestInvitesCopyFailureIsReported：剪贴板不可用时提示手动复制', async () => {})
  it('结果弹窗关闭后重拉列表，明文从页面上消失', async () => {})
  it('TestInvitesRevokeDoubleClickSendsOnce：连点两下确认只发一次撤销', async () => {})
  it('TestInvitesRevokeAlreadyChangedSaysRefresh：404 IAM-1007 提示刷新后重试', async () => {})
  it('没有写码：签发和撤销都禁用并说明原因', async () => {})
  it('TestInvitesOldServerSaysUpgrade：接口 404 时提示升级服务', async () => {})
})
```

- [ ] **Step 5: 跑测试确认失败** —— Run: `npm test -- src/views/RegisterInvitesView.test.ts` Expected: FAIL。
- [ ] **Step 6: 实现 `src/views/RegisterInvitesView.vue`**
- [ ] **Step 7: 跑测试、typecheck、build** —— Run: `npm test && npm run typecheck && npm run build` Expected: 全过。
- [ ] **Step 8: Commit** `git add iam-manage-web/src` / `git commit -m "feat(iam-manage-web): 注册邀请码页"`

### Task 5: 邮箱开通页

**Files:**
- Modify: `src/views/MailboxOpenRequestsView.vue`（占位填实）
- Create: `src/views/MailboxOpenRequestsView.test.ts`

**Interfaces:**
- Consumes: 任务 1 的两个邮箱开通接口；任务 4 的 `useFilteredCursorList`。
- Produces（视图内的换算，不另起模块）: 状态 1「待开通」（`warning`）、2「已开通」（`success`）、3「已取消」（`info`）。
- 视图行为:
  - `ProTable`：`:selectable="false"`；筛选条「状态」（全部 / 待开通 / 已开通 / 已取消 → `state` 空串、1、2、3，查询走服务端）；工具栏「全部查看」。
  - 列：邮箱地址、用户编号（`user_id`）、状态（`ElTag`）、申请时间、开通时间（空 → 「—」）、尝试次数、最近一次失败原因（空 → 「—」，两行截断）。
  - 行操作「取消开通」：只出现在状态 1 的行上；没有 `iam.register.mailbox.manage` 时禁用并说明。确认框文案：「取消后这个地址不会再被自动开通。确实需要这个邮箱时，请按管理员开邮箱的流程另开一个地址。」→ `cancelMailboxOpenRequest(request_id)` → 成功提示 + 重拉；404 IAM-1007 → 「这条记录已经不是待开通了，请刷新后重试」；进行中禁用、连点只发一次。
  - 读失败 → `ProTable` 的 `error` 面；404 → 「当前 IAM 服务还没有邮箱开通记录这个功能，请升级服务后再试」。

- [ ] **Step 1: 写视图的失败测试**

```ts
describe('邮箱开通页', () => {
  it('首屏取数；三种状态的标签；「取消开通」只出现在待开通的行上', async () => {})
  it('按状态查询走服务端：fetch 收到 { state: "1" }', async () => {})
  it('TestMailboxCancelDoubleClickSendsOnce：确认取消只发一次请求，成功后重拉', async () => {})
  it('对方已经不是待开通（404 IAM-1007）：提示刷新后重试', async () => {})
  it('TestMailboxNoManagePermissionDisablesCancel：没有写码时取消按钮禁用并说明原因', async () => {})
  it('TestMailboxOldServerSaysUpgrade：接口 404 时提示升级服务', async () => {})
})
```

- [ ] **Step 2: 跑测试确认失败** —— Run: `npm test -- src/views/MailboxOpenRequestsView.test.ts` Expected: FAIL。
- [ ] **Step 3: 实现 `src/views/MailboxOpenRequestsView.vue`**
- [ ] **Step 4: 跑测试、typecheck、build** —— Run: `npm test && npm run typecheck && npm run build` Expected: 全过。
- [ ] **Step 5: Commit** `git add iam-manage-web/src` / `git commit -m "feat(iam-manage-web): 邮箱开通页"`

### Task 6: 在真实页面里走一遍

单测走的是 jsdom。这一步起一套只供验收的小环境，在真浏览器里把三页各走一遍，看截图。环境全部是一次性的，放在 `/tmp` 下（做法同 IAM 前台那份计划的验收）：

- 用这条分支的 IAM 服务，临时 SQLite 配置，端口换成不占用的（18107 / 18117），验证码只记日志。先 `go run ./cmd/migrate -config <验收配置> -seed-platform` 把注册清单种进去（菜单和权限码来自服务端），再建一个用户并用 `-init-super-admin <user_id>` 提成超管。
- iam-manage-web 的开发服务器从 worktree 起，端口 18241，`/iam/api` 直接代理到 18117（不经过网关）。配置另存一份在 `/tmp`，不动仓库里的 `vite.config.ts`。

要看的页面（1280×800 和 1024×768 各一遍）：`/iam/settings`、`/iam/register-invites`、`/iam/mailbox-open-requests`，以及签发弹窗和结果弹窗。

要走的流程：登录底座 → 左侧导航里出现「注册管理」和三页 → 平台设置：关开关、填白名单、保存、刷新后还在 → 注册邀请码：签发 2 枚 → 列表出现 → 撤销其中一枚 → 用另一枚在 IAM 前台完成一次注册（开关关着时）→ 邮箱开通：列表里有刚才注册产生的记录。

验收标准：截图里没有横向滚动条、文字不被截断；没有管理权限的账号看得到列表、写按钮是禁用的；控制台没有报错。看着不对的回到任务 3 到 5 改，改完重跑测试。

- [ ] **Step 1: 起环境**（脚本写在 `/tmp`，不入库）
- [ ] **Step 2: 逐页截图并逐张看**
- [ ] **Step 3: 记下要改的地方，改掉，重跑 `npm test && npm run typecheck && npm run build`**
- [ ] **Step 4: 停掉环境，清掉 `/tmp` 下的东西**

### Task 7: 文档

**Files:**
- Modify: `iam-manage-web/README.md`（页面清单加三页，数据源写对应的接口）
- Modify（在 ppb-docs 的隔离检出 `ppb-docs-ws/signup-own-mailbox`，分支 `docs/signup-own-mailbox`）: `iam/tech/自家邮箱注册与登录即注册设计.md`（实施状态那一段）、`iam/tech/注册与登录流程.md`（第 6 节末尾那句「由管理员在 IAM 管理端『邮箱开通』页取消」后面补一句页面在哪）、`iam/ac/需求追踪矩阵.md`

- [ ] **Step 1: `iam-manage-web/README.md`**：页面清单表格加三行。
- [ ] **Step 2: 设计文档**：实施状态改成「IAM 后端、IAM 前台、IAM 管理端已实现，剩聊天服务与网关、邮箱系统」。
- [ ] **Step 3: Commit** `git add iam-manage-web/README.md` / `git commit -m "docs(iam-manage-web): 注册管理三页的页面说明"`；ppb-docs 那边单独提交 `docs(iam): IAM 管理端注册管理三页的说明`。

---

## 本计划做完后的状态

IAM 管理端有了注册管理三页。在这台机器上看效果要从这条分支起 IAM 服务并种注册清单（线上栈还是 main 的代码，新接口和新菜单都不存在）。平台设置页现在就能用；注册邀请码页签发的码可以用在验证码登录的邀请码步和自家邮箱向导的邀请码步上；邮箱开通页眼下是空的——要等邮箱系统的内部接口上线才会有记录。

## 留给后面的话

- **开关和白名单先别动**：聊天服务的邀请发码和接受邀请还没带 `via_org_invitation`（计划 2）。在那之前关注册开关，聊天里受邀的新人也要邀请码；配白名单会把名单外域名的受邀人拒掉。页面上的说明只写了它自己管的事，没有替聊天服务作保证。
- 邀请码「过期」不是一个状态：服务端只记有效 / 已撤销 / 已用完，过期是按 `expires_at` 在页面上算的。

## 实施记录（2026-11-28）

执行方式：在本会话里逐任务自己做（executing-plans），每个任务先写失败的测试再实现；7 个任务做完后派了一个全新上下文的评审者审整条计划的改动，按评审意见集中修了一轮。

### 提交

ppb-iam 分支 `feat/signup-own-mailbox`（接在 IAM 前台那批提交后面，未合并、未推送）：

- 5640632 注册管理的接口模块（任务 1）
- 6317d88 注册管理三页的权限码与路由（任务 2）
- bfe2032 平台设置页（任务 3）
- bbdbeb6 注册邀请码页（任务 4）
- 1c978a2 邮箱开通页（任务 5）
- f817aa1 真浏览器验收后的修复（任务 6）
- a72e508 README（任务 7）
- 4466a33 评审修复（见「评审结论」）

文档在 ppb-docs 分支 `docs/signup-own-mailbox`。收尾检查：`iam-manage-web` 下 `npm test` 46 个文件 360 个用例全过，`npm run typecheck`、`npm run build` 通过；`service-iam` 下 build、vet、test 25 个包全过。真浏览器验收的截图在 `/tmp/ppb-iam-verify/shots-final/iam-manage/`（重启会没）。

### 实施时偏离计划的地方（都记在案）

**接口与路由**

1. **没有参数的 POST 也带一个空对象体。** 计划写的是撤销邀请码、取消开通「不带请求体」。真浏览器里对着真服务走撤销时回了 400「请求参数非法」：服务端把请求体当 JSON 对象、再把路径上的编号并进去，不带体时编号绑不上。单测把接口模块整个换成了桩，测不出来。同仓已有的会话撤销、解除 GitHub 绑定都是带体发的。
2. `plugin-exports.test.ts` 也跟着改了（计划没列）：它把治理页数钉在 13，还要求读码形如 `iam.<域>.read`；注册管理的读码带一层分组（`iam.register.invite.read`）。
3. `fetch-contract.test.ts` 的文件头注释没按计划改：那段注释说的是那个文件自己覆盖的四份老模块，新模块的线格式在它自己的测试文件里。

**平台设置页**

4. 保存成功后不重新取数，直接把表单里对应的那一行改成存进去的值。后端存的和页面发的是同一个规范化结果，少一次请求，也不会因为取数失败把刚存上的显示成没保存。两个键的规则前后端一致，所以不会出现页面显示和库里存的不一样。
5. 第一次读取时显示一行「正在读取平台设置…」，没有用 `v-loading` 指令。
6. 填得不合法的名单行不进「改动清单」，不是进了清单再拦。已经存着名单时用户添了一行不是域名的，规范化结果是空的，不拦的话会被当成「把名单清空」存回去。做变异测试时发现原来那条用例盖不住这个情形，补了一条。

**注册邀请码页**

7. 「游标列表 + 服务端筛选」的钩子多导出一个 `loadAll`，工具栏的「全部查看」要用（计划的接口清单里漏了）。
8. 「撤销」也出现在「已过期」的行上：服务端只记有效 / 已撤销 / 已用完，过期的记录仍然是「有效」，能撤销。筛选里的「有效」同样含已过期，下拉文案写成「有效（含已过期）」。
9. 签发表单的数字框拦小数（EP 的数字框会把清空的值落回最小值、把越界的值夹回范围，小数不拦）。
10. **「签发人」不占一列，放进撤销的确认框**（「签发人 … · 签发于 …」）。2026-11-28 在真浏览器里量过：1280 宽的屏幕上表格 1020 宽，「操作」列占 150，其余各列超过 868 就会有格子被截断；18 位的签发人编号要 165 宽，和其余列放不下。底座的列设置不认「默认收起」的列，做不到「默认收起、需要时打开」。完整的签发记录在审计管理页。**1280 宽的屏幕上列表里看不到签发人，要的话屏幕宽了可以加回来。**
11. **签发和到期两个时间并在「时间」一列两行**（计划是两列）。
12. 计划清单之外补了 7 条用例（签发表单可改数量、邮箱、备注；签发被拒留在表单；复制全部的内容；「全部查看」；小数拦截等）。

**两个列表页**

13. 不显示勾选列。这两页没有批量操作，勾选框只会让人以为能批量撤销；同仓的登录记录页（纯只读）也是这么做的。会话、令牌等页保留勾选列，和它们看起来不完全一致。

**邮箱开通页**

14. **「最近一次失败原因」放在地址下面、「尝试次数」放在状态下面**（计划是各自一列）。同样是 1280 宽放不下；管理员看这页最想知道的是「哪个地址没开成、为什么」，这两项不该横向滚动才看得到。

**真浏览器验收（任务 6）**

15. 用 playwright-core 驱动本机 Chrome（这台机器没有 chromium-cli）。环境：这条分支的 IAM（临时 SQLite、端口 18107 / 18117、验证码只记日志）加 `cmd/migrate -seed-platform`（菜单和权限码来自服务端）；两个账号，一个是超管（`-init-super-admin`），一个给内置的只读角色 `iam_auditor`；iam-manage-web 用临时 vite 配置起在 18241，`/iam/api` 直接代理到 IAM。
16. `/tmp` 下的验收环境清掉了，只留截图。

**文档（任务 7）**

17. README 里新起一节「注册管理」，没有往旧的那张页面表里加三行：那张表是 T12 接线时的清单（路径还是 `/users`、`/roles` 这种不带 `/iam` 前缀的旧写法），往里加行只会更乱。整份 README 重写不在这次范围，前半部分仍然是过时的。
18. README 里写了一条「开关和白名单先别动」：聊天服务那一批上线之前关注册开关、配白名单会把聊天里受邀的人拦住，这是管理员现在就踩得到的坑。聊天服务那一批上线后这句要删。
19. 《注册与登录流程》第 6 节除了补邮箱开通页在哪，顺手补了一句开关、白名单和邀请码分别在哪一页改。

### 评审结论

没有 Critical。Important 1 条，已修：

1. **两个列表在服务端是按编号升序给的（最早的在前），新签发的邀请码、新登记的待开通记录沉在最后一页。** 根因在服务端：这两个列表和「邮箱系统对账用的待开通扫描」共用同一个查询，升序对扫描合理、对管理页不合理；管理端的注释写成了「降序」，真浏览器验收用的是空库所以没撞上。修法是后端改序，不是前端补提示——管理页上管理员要找的就是刚签发的、刚登记的；前端只拿得到游标，倒序只能靠「全部查看」翻到底。现在：注册邀请码列表改成编号降序；邮箱开通记录给管理面新加 `ListNewestFirst`，对账用的 `ListPending` 保持升序；契约注释写明顺序和游标含义。

评审者列了 11 条 Minor，都没有影响功能，留给以后决定：

- **边角状态**：取数进行中改筛选会静默失效（筛选值变了、列表没重拉）；今天走得到的只有一种——「全部查看」在拉的时候确认撤销或取消，成功后的重拉被吞掉，那一行还显示有效，要手动刷新。
- **口径一致**：注册邀请码页没有像 OAuth 客户端页那样标 `noCache: true`——结果弹窗开着时按浏览器返回再回来，弹窗和明文原样在（弹窗本来就没关，不是泄漏）。
- **输入预检**：三处服务端会拒、页面却先放行的输入只看得到「请求参数非法」——绑定邮箱填了多个地址、备注超过 255 字、白名单超过 512 字节（约 50 个域名）。
- **无障碍**：平台设置页的单选组、名单输入框没有 `aria-label` 挂到行标签上；复制结果的提示没有 `role="status"`。
- **小处**：「开放：谁都能注册」在配了白名单时不准确，可改成「开放：不要求邀请码」；撤销 / 取消时只看 404 就当成「对方状态变了」，不看错误码是不是 IAM-1007（眼下走不到）；平台设置页有两条选不中任何元素的样式；测试里有一处注释和一个从没被消费的 mockResolvedValueOnce 与实现相反。
- **截断**：邮箱开通页地址列超过 33 个字符会被截成省略号（悬停有全文）；邀请码页绑定邮箱、备注的同类截断。
- **可以加的**：「签发人 <编号>」放进邀请码「时间」格的 title；结果弹窗开着时的 `beforeunload` 提醒；http 源上剪贴板不可用时的 `execCommand` 兜底（OAuth 页也没有）；`fetch-contract.test.ts` 文件头的「四份」改成五份。
- **计划层面**：权限提示只放在禁用按钮的 `title` 上（计划明文要求）——禁用按钮不可聚焦，键盘和触屏用户拿不到原因，可以在工具栏旁多渲染一句可见说明。要不要改请用户定。

评审者明确不下判断、由实施者定的几件：

- 分页区「共 N 条」是已加载条数不是服务端总数——底座既定口径，所有治理页一致，保持。
- 两个管理员同时改同一项设置，后写覆盖、没有版本校验——契约和设计都没提，属服务端设计，这一期不改。
- 撤销确认框里的签发人是 18 位编号不是名字——契约只回 `creator_admin_id`，前端无从换算。
- 「已过期」按管理员浏览器的时钟算——纯展示，使用时服务端终裁。
- 列表取数遇到 401（会话过期）的后续处理——底座壳的职责，各页一致。
- 新页没开 `columnSettings`（用户级列偏好）——计划没要求，同仓治理页也都没开。
- 弹窗固定 520 / 560px 在 520 以下视口的表现——管理台按 1024 起验收。
- `governance-perms.ts` 文件头的旧路径、README 前半部分过时、构建的 index chunk 超 1 MB 警告——都是这次改动之前就有的，不在本计划的范围。

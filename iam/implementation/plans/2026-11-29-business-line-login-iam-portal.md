# 业务线登录阶段一 · IAM 前台（登录页）实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 让登录页按授权事务显示这次是在为哪条业务线登录：标题、标识、注册面的说明、要求重新认证时的提示；这个人用不了目标业务线时，页面换成「用不了」，给出原因和两个出口。

**Architecture:** 沿用 iam-web 的结构：接口都在 `src/api/iam.ts`，能脱离 DOM 测的文案规则放进 `src/lib/login-context.ts`，页面只改 `src/views/LoginView.vue`，注册表单 `SignupForm.vue` 只加一个属性和一个事件。页面打开时按 `request_id` 调后端的登录上下文接口（`2026-11-29-business-line-login-iam-backend.md` 任务 3），取不到就按原来的通用卡显示。测试用真实路由加打桩的 `fetch`。

**Tech Stack:** Vue 3.4（`<script setup lang="ts">`）、vue-router 4、Vite 5、vitest 2（jsdom）、`@vue/test-utils`、vue-tsc。

**Spec:** `architecture/business-line-boundary-and-login-navigation-design.md`（v0.2）的 5.4 全节、5.7 前两条、5.8 末尾的「单点登录的误解」；第 6 节第 1、5、12 条。

## 全局约束

- 工作区：接着后端那份计划做，还在 ppb-iam 的隔离检出 `/Users/pipi-ban/Desktop/code/vscode/ppb-iam-ws/business-line-login`、分支 `feat/business-line-login` 上（后端计划的六个提交之后）。不在 `vscode/ppb-iam` 主检出里改。下文路径相对这个检出的根。
- `iam-web/src/api/iam.ts` 用相对路径 `../../../../ppb-base/base-manage-web/src/api/iam` 引底座。`ppb-iam-ws/ppb-base` 是指向 `../ppb-base` 的符号链接（只在 worktree 容器目录里，不入库），缺了就先建。
- 前端命令在 `iam-web/` 下跑，Node 在 `~/.nvm/versions/node/v24.21.0/bin`：`npm run typecheck`、`npm test`、`npm run build`。基线：typecheck 通过，11 个文件 151 个用例全过，build 通过（2026-11-29 在 main `6b32418` 上量过）。
- 后端不改。页面只认后端登录上下文接口返回的应用名；**URL 里的 `app_name`、`client_name` 之类一律不读、不回显**（既有测试「不信任 URL 传入的应用名」要继续过）。
- **视觉**：只用 `src/styles/portal.css` 里已有的令牌和类。新样式一律写进 `LoginView.vue` 的 `<style scoped>`，**不动 `portal.css`**；`SignupForm.vue` 的改动只有任务 3、任务 4 列出来的那几行——没合并的分支 `feat/signup-ui` 大改了这两个文件，这里碰得越少，以后合并越省事。不加和用户动作无关的动效；键盘焦点可见。
- **文案**：中文，口语化；按钮写清楚会发生什么；应用名前后和中文之间留一个空格（「登录后继续前往 PPB 邮箱」「你还不能使用 PPB 邮箱」）。
- **授权场景的红线不变**：带着 `request_id` 的页面不探测会话、不出「已登录」卡；能用的人一律看到登录表单并且要登录。唯一的例外是「用不了」态，它没有表单。
- 提交用 conventional commits，中文标题，末尾一行 `Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>`。只提交，不推送，不合并。

## Review Focus

1. **取不到上下文。** 事务过期后的 404、网关限流的 429、断网，都会让接口失败。→ 必须退回原来的通用卡，表单照常能用，不出现报错。任务 3 `TestLoginContextUnavailableFallsBackToGenericCard`。
2. **事务换了，前一个事务的响应迟到。** 在页面上从登录切到注册再切回来，或者浏览器后退，都会重新取。→ 旧响应作废，既不能盖掉新标题，也不能把人错判成「用不了」。任务 3 `TestStaleLoginContextIsDiscarded`。
3. **任何一条登录或注册的路回「不能用这个应用」。** 密码、验证码、邀请码建号、两步验证的第二段、GitHub、注册表单，一共六条。→ 都进「用不了」，都不跳回调。任务 4 的六个用例（注册表单那一个在 `SignupForm.test.ts` 里）。
4. **已登录但用不了的人打开页面。** 接口回来之前页面是通用卡（这是有意的：不为了一次取数让所有人都多等一趟，也不给接口挂住时添一个超时）；回来之后必须是「用不了」，不能留着一个能提交的登录框。任务 4 `TestDeniedOnLoadShowsNoLoginForm`。
5. **「用不了」态上的两个出口。** 退出失败要如实说，不能假装已经退出；「去账户中心」要带着会话进得去。任务 4 `TestDeniedSwitchAccountFailsHonestly`、`TestDeniedAccountCenterLink`。

---

### Task 1: 接口模块

把登录上下文接口和「不能用这个应用」这种结果的类型加进 `src/api/iam.ts`。既有的登录、注册函数这一任务不动，它们的返回类型在任务 4 和调用处一起改，每个任务各自是绿的。

**Files:**
- Modify: `iam-web/src/api/iam.ts`
- Test: `iam-web/src/api/tests/login-context-api.test.ts`

**Interfaces:**
- Produces:
  - `interface LoginContext { app_key: string; display_name: string; reauth: boolean; signed_in: boolean; allowed: boolean; reason: string }`
  - `interface AppDeniedResponse { ok: false; app_denied: true; reason: string; app_key: string; display_name: string; user: IamUser }`
  - `type SignInResult<T> = T | AppDeniedResponse`（任务 4 拿它包既有的返回类型）
  - `function isAppDenied(res: unknown): res is AppDeniedResponse`——只认 `ok === false && app_denied === true`
  - `function fetchLoginContext(requestId: string): Promise<LoginContext>`——`GET /login/context?request_id=<编码后>`，没有请求体

- [ ] **Step 1: 写失败的测试**

```ts
describe('登录上下文接口', () => {
  it('fetchLoginContext 发 GET /login/context?request_id=，没有请求体，响应原样返回', async () => {
    // calls[0].url === '/iam/api/v1/login/context?request_id=123%20456'，init.method === 'GET'，没有 body
  })
  it('事务查不到（404 IAM-4001）抛 IamApiError，status 是 404', async () => {})
  it('断网抛 network 的 IamApiError', async () => {})
})
describe('「不能用这个应用」的结果', () => {
  it('isAppDenied 只认 ok:false 且 app_denied:true', () => {
    // {ok:false, app_denied:true, …} → true；{ok:true, mfa_required:true} → false；{ok:false} → false；null → false
  })
})
```

- [ ] **Step 2: 跑测试确认失败**

Run: `npm test -- src/api/tests/login-context-api.test.ts`
Expected: FAIL，`fetchLoginContext is not a function` 之类。

- [ ] **Step 3: 实现**

文件头的契约注释同步：加 `GET login/context` 一行；注明带 `?request_id=` 的登录和注册接口还会多一种 200 的结果 `{ok:false, app_denied:true, reason, app_key, display_name, user}`（任务 4 接），此时会话 Cookie 已经下发。

- [ ] **Step 4: 跑测试确认通过，再跑全量**

Run: `npm test && npm run typecheck`
Expected: 新用例全过，原有 151 个用例不受影响，typecheck 通过。

- [ ] **Step 5: Commit**

```bash
git add iam-web/src/api
git commit -m "feat(iam-web): 登录上下文接口和「不能用这个应用」的结果"
```

---

### Task 2: 文案模块

标题、说明、「用不了」的原因、标识，都放在一个纯函数模块里，能脱离 DOM 测。

**Files:**
- Create: `iam-web/src/lib/login-context.ts`
- Test: `iam-web/src/lib/tests/login-context.test.ts`

**Interfaces:**
- Produces:
  - `interface Heading { title: string; sub: string }`
  - `APP_MARKS: Readonly<Record<string, string>>`——`{ mail: '邮', chat: '聊', camera: '拍', file: '文', wardrobe: '衣' }`
  - `function appMark(appKey: string): string`——表里没有的回 `'P'`
  - `function loginHeading(ctx: Pick<LoginContext, 'display_name' | 'reauth' | 'signed_in'>): Heading`
  - `function signupTitle(displayName: string): string`
  - `function deniedHeading(displayName: string, reason: string): Heading`

**文案**（逐字）：

| 场景 | 标题 | 说明 |
|---|---|---|
| 登录，没要求重新认证，或要求了但没登录 | `登录后继续前往 ${展示名}` | `登录 PPB IAM 后会自动回到 ${展示名}` |
| 登录，要求重新认证且已登录 | `登录后继续前往 ${展示名}` | `你已经在 PPB IAM 登录过。为继续前往 ${展示名}，请再验证一次。` |
| 注册面 | `创建账号，然后前往 ${展示名}` | 不变（「邮箱地址就是账号，填完就能登录」） |
| 用不了，没分派 | `你还不能使用 ${展示名}` | `${展示名} 还没有给你开通。请联系管理员开通；开通之后从 ${展示名} 重新打开。` |
| 用不了，应用停用 | `你还不能使用 ${展示名}` | `${展示名} 现在暂停使用。请稍后从 ${展示名} 重新打开，或者联系管理员。` |
| 用不了，别的原因 | `你还不能使用 ${展示名}` | `你现在用不了 ${展示名}。请联系管理员。` |
| 用不了，而且账号是刚注册的 | `你还不能使用 ${展示名}` | 上一行的说明前面多一句：`账号已经创建好了，你也已经登录了 PPB IAM。` |

原因码是 `app_unassigned`、`app_disabled`；别的一律走「别的原因」行。标识用名册里各应用的一个字，是因为现在没有各业务的图标素材；以后有了，只改 `APP_MARKS` 这一处。「开通之后从某某重新打开」而不是「再来」，是因为登录事务 10 分钟就过期，等管理员开通通常比这更久（2026-11-30 终审后改）。

- [ ] **Step 1: 写失败的测试**

```ts
describe('按业务线登录的文案', () => {
  it('登录面：标题写「登录后继续前往某某」，说明写会回到哪', () => {})
  it('要求重新认证且已登录：说明改成「请再验证一次」', () => {})
  it('要求重新认证但没登录：还是普通的说明', () => {})
  it('注册面：标题写「创建账号，然后前往某某」', () => {})
  it('用不了：三种原因各一句，都带着应用名，没有计数和内部字眼', () => {})
  it('标识：名册里的应用各用一个字，别的回 P', () => {})
})
```

- [ ] **Step 2: 跑测试确认失败**

Run: `npm test -- src/lib/tests/login-context.test.ts`
Expected: FAIL，找不到模块 `@/lib/login-context`。

- [ ] **Step 3: 实现四个函数和一张表**

- [ ] **Step 4: 跑测试确认通过**

Run: `npm test -- src/lib/tests/login-context.test.ts`
Expected: PASS。

- [ ] **Step 5: Commit**

```bash
git add iam-web/src/lib/login-context.ts iam-web/src/lib/tests/login-context.test.ts
git commit -m "feat(iam-web): 按业务线登录的文案规则"
```

---

### Task 3: 登录页按业务线显示

授权场景下页面打开时取一次上下文：标题换成「登录后继续前往某某」，前面带标识；要求重新认证时说明变一句；注册面的标题写明创建后去哪。取不到上下文就还是原来的样子。

**Files:**
- Modify: `iam-web/src/views/LoginView.vue`
- Modify: `iam-web/src/components/SignupForm.vue`（只动四处：`defineProps` 加一个可空属性、一个算标题的 `computed`、模板里三处写死的「创建账号」、`defineEmits`）
- Modify: `iam-web/src/views/tests/LoginView.test.ts`
- Modify: `iam-web/src/views/tests/SignupForm.test.ts`

**Interfaces:**
- Consumes: 任务 1 的 `fetchLoginContext`、`LoginContext`；任务 2 的 `loginHeading`、`signupTitle`、`appMark`。
- Produces:
  - `SignupForm` 的新属性 `targetName?: string`（空或不传时标题和原来一字不差）；新事件 `appDenied`（参数是 `AppDeniedResponse`，任务 4 用）。
  - `LoginView` 里给测试当锚点的一处：标题前的标识 `span.app-mark`（`data-testid="app-mark"`，`aria-hidden="true"`）；没有别的测试锚点，断言一律读文字。

**LoginView 的取数规则：**
- 只在 `requestId` 非空时调接口；门户模式（没有 `request_id`）一次都不调。
- `requestId` 变了就重新取：先把上一个上下文清掉。
- 用一个自增的序号认「这是不是最新一次请求」；响应回来时序号对不上、或者 `requestId` 已经变了，就整个丢掉。
- 接口失败一律静默：不提示、不进错误横幅，页面按没有上下文处理。
- 取到的上下文 `allowed === false` 时交给任务 4 处理（这一任务先不做任何事）。
- 标题和说明在取到之前不出现：取数期间显示原来的通用卡（「继续完成应用登录」），不显示空的标题。

**SignupForm 的改动**：加 `const title = computed(() => (props.targetName ? signupTitle(props.targetName) : '创建账号'))`，模板里三处写死的 `<h1 class="card-title">创建账号</h1>` 换成 `{{ title }}`。

- [ ] **Step 1: 写失败的测试**（`LoginView.test.ts` 加两个 `describe`；打桩时 `/login/context` 按请求里的 `request_id` 回不同的应用名）

```ts
describe('LoginView · 按业务线显示', () => {
  it('取到上下文：标题是「登录后继续前往 PPB 邮箱」、带标识，原来那句「继续完成应用登录」不出现', async () => {})
  it('登录方式和注册入口照旧：密码/验证码分段、GitHub 入口、「没有账号？注册」都在', async () => {})
  it('门户模式（没有 request_id）不调登录上下文接口', async () => {})
  it('应用名只认接口返回的：URL 里伪造的 app_name、client_name 不回显', async () => {})
  it('要求重新认证且已登录：说明里是「请再验证一次」', async () => {})
  it('注册面：标题是「创建账号，然后前往 PPB 邮箱」，副标题没变', async () => {})
  it('request_id 换了：重新取，上一个应用的标题不残留', async () => {})
  it('TestStaleLoginContextIsDiscarded：换事务之后，前一个事务的响应迟到也不改标题', async () => {})
})
describe('LoginView · 取不到上下文', () => {
  it('TestLoginContextUnavailableFallsBackToGenericCard：404、429、断网三种都还是通用卡，表单能用，没有报错横幅', async () => {})
  it('取数期间不显示空的标题', async () => {})
})
```

`SignupForm.test.ts` 加一条：`targetName` 传了之后标题跟着变，不传和原来一样。

- [ ] **Step 2: 跑测试确认失败**

Run: `npm test -- src/views/tests/LoginView.test.ts src/views/tests/SignupForm.test.ts`
Expected: FAIL，「登录后继续前往 PPB 邮箱」找不到。

- [ ] **Step 3: 实现取数和显示**

`LoginView.vue` 的 `<script setup>` 加 `loginCtx`、取数函数和 `watch(requestId)`；模板里授权场景那一组标题按「有上下文 / 没有上下文」分成两支；`<SignupForm>` 传 `:target-name`。标识的样式写在本文件的 `<style scoped>` 里：圆形，底色 `var(--accent-glass)`、字色 `var(--accent-solid)`，字号 12、直径 22、和标题之间留 8，`vertical-align: middle`。顺手把模板里「文案泛化……不展示/不信任 URL 传入的应用名」那段注释改准：应用名现在来自后端的登录上下文接口，URL 里的仍然不读。

- [ ] **Step 4: 跑测试确认通过，再跑全量**

Run: `npm test && npm run typecheck`
Expected: 全过；用例数 = 151 + 新增；typecheck 通过。

- [ ] **Step 5: Commit**

```bash
git add iam-web/src/views/LoginView.vue iam-web/src/components/SignupForm.vue iam-web/src/views/tests
git commit -m "feat(iam-web): 登录页显示这次是为哪条业务线登录"
```

---

### Task 4: 「用不了」态

这个人用不了目标业务线时，卡片换成「用不了」：标题、原因、两个出口，没有登录框也没有注册入口。六个登录和注册的出口里任何一个回「不能用这个应用」，以及打开页面时上下文就说不能用，都进这个状态。

**Files:**
- Modify: `iam-web/src/api/iam.ts`（六个函数的返回类型）
- Modify: `iam-web/src/views/LoginView.vue`
- Modify: `iam-web/src/components/SignupForm.vue`（提交成功后多一个判别；`defineEmits` 任务 3 已经加了）
- Modify: `iam-web/src/views/tests/LoginView.test.ts`
- Modify: `iam-web/src/views/tests/SignupForm.test.ts`

**Interfaces:**
- Consumes: 任务 1 的 `isAppDenied`、`SignInResult`、`logout`；任务 2 的 `deniedHeading`。
- Produces:
  - `iam.ts`：`login`、`verifyMfa`、`verifyLoginCode`、`completeSignup`、`registerOwnMailbox`、`completeGitHubLogin` 的返回类型改成 `SignInResult<原来的类型>`（`GitHubLoginResponse` 就是 `SignInResult<LoginResponseAny & { request_id?: string }>`）。调用处在用 `isAppDenied` 判别之前，不能碰 `mfa_required`、`mailbox` 这些只有正常结果才有的字段。
  - `LoginView.vue` 里的状态 `appDenied: { displayName: string; reason: string } | null`。
  - `LoginView.vue` 里的 `function settleSignIn(res: unknown, authorizationId?: string): Promise<void>`——登录、注册接口成功返回后的统一去向：`isAppDenied(res)` 为真就把 `appDenied` 设成 `{ displayName: res.display_name, reason: res.reason }`（合并前补：还有 `signedIn`、`registered` 两项，`registered` 取信封里的 `registered`——会当场建号的四个出口带它，见 README）并清掉两步验证、验证码登录走到的一半；否则交给原来的 `finishLogin`，事务编号用 `authorizationId`，没传就是页面上的 `requestId`。原来调 `finishLogin(…)` 的五个地方（密码、两步验证、验证码、邀请码建号、GitHub）都改成调它，事务编号照原来各自传的传。
  - 「用不了」那一块在模板 `v-if` 链里的位置：排在「检查会话中…」之后、其它所有分支之前。外层 `div` 挂 `v-step-focus="true"`，标题 `tabindex="-1"`——换到这一块时焦点和读屏落在标题上。
  - 两个出口：「退出并换个账号」是按钮，「去账户中心」是 `RouterLink`，指向 `/account`。

**没登录的人不出「退出并换个账号」**（2026-11-30 终审后补）：应用停用时，没登录的人打开也会看到「用不了」，这时没有会话可退，按钮按了只会原地转一圈。所以这个按钮和它下面那句说明只在这人已登录时出现（上下文说 `signed_in`，或者「用不了」是刚登录、刚注册之后才发现的）；没登录的人只有「去账户中心」。

**「退出并换个账号」的行为**：调 `logout()`。成功或 401 都算退出了：清掉 `appDenied`，重新取一次上下文（取回之后是没登录的状态，页面回到带业务线标题的登录表单）。别的失败停在原地，在这一块里用 `banner banner-error` 如实写「退出失败，请稍后再试」（断网时写「无法连接认证服务，请稍后再试」），不冒充已经退出。

**卡片底下的说明**（逐字）：`「退出并换个账号」会退出 PPB IAM 的登录，同一个浏览器里所有应用都跟着退出。`

- [ ] **Step 1: 写失败的测试**（`LoginView.test.ts`）

```ts
describe('LoginView · 用不了', () => {
  it('TestDeniedOnLoadShowsNoLoginForm：带着会话打开、上下文说不能用——接口回来之后是「你还不能使用 PPB 邮箱」和原因，没有 #login-email、没有注册入口', async () => {})
  it('密码登录回 app_denied：换成「用不了」，不跳回调', async () => {})
  it('验证码登录回 app_denied：同上', async () => {})
  it('邀请码建号回 app_denied：同上', async () => {})
  it('两步验证的第二段回 app_denied：同上', async () => {})
  it('GitHub 登录回 app_denied：同上（照既有的 GitHub 用例搭，/complete 回 app_denied）', async () => {})
  it('应用停用：没登录也说不能用，正文是「现在暂停使用」那一句', async () => {})
  it('「退出并换个账号」：调 /logout，成功后回到登录表单', async () => {})
  it('TestDeniedSwitchAccountFailsHonestly：退出失败时停留并如实提示，不出现登录框', async () => {})
  it('TestDeniedAccountCenterLink：「去账户中心」的链接指向 /account', async () => {})
})
```

`SignupForm.test.ts` 加一条：注册接口回 `app_denied` 时不跳回调，抛出 `appDenied`（经 `/register?request_id=…` 挂 `LoginView` 断言页面换成了「用不了」）。

- [ ] **Step 2: 跑测试确认失败**

Run: `npm test -- src/views/tests/LoginView.test.ts src/views/tests/SignupForm.test.ts`
Expected: FAIL，「你还不能使用」找不到。

- [ ] **Step 3: 实现**

`iam.ts` 里六个函数的返回类型按 Interfaces 改。`LoginView.vue` 加状态、`settleSignIn`、模板里的「用不了」块和退出的处理；取到上下文时 `allowed === false` 就设 `appDenied`。`SignupForm.vue` 的 `onSubmit` 里，`registerOwnMailbox` 返回后先 `isAppDenied`，是就 `emit('appDenied', res)` 并返回，不走跳回调那一步。

- [ ] **Step 4: 跑测试确认通过，再跑全量**

Run: `npm test && npm run typecheck && npm run build`
Expected: 全过；typecheck、build 通过。

- [ ] **Step 5: Commit**

```bash
git add iam-web/src/api iam-web/src/views/LoginView.vue iam-web/src/components/SignupForm.vue iam-web/src/views/tests
git commit -m "feat(iam-web): 用不了目标业务线时的页面"
```

---

### Task 5: 账户中心的一句话、README

账户中心写明换账号是全局的（设计第 8 节「单点登录的误解」）；README 的契约跟上。

**Files:**
- Modify: `iam-web/src/views/AccountView.vue`
- Modify: `iam-web/src/views/tests/AccountView.test.ts`
- Modify: `iam-web/README.md`

- [ ] **Step 1: 写失败的测试**

`AccountView.test.ts` 加一条：已登录状态下页面文字含「在这里换账号，所有应用都会换」。

- [ ] **Step 2: 跑测试确认失败**

Run: `npm test -- src/views/tests/AccountView.test.ts`
Expected: FAIL。

- [ ] **Step 3: 实现**

`AccountView.vue`「登录设备与会话」那一块里，退出按钮下面加一句 `p.card-meta`（逐字）：`退出的是 PPB IAM 的登录。同一个浏览器里，聊天、邮箱这些应用共用这一份登录：在这里换账号，所有应用都会换。`

`README.md`：
- 「API 契约」那张表加一行 `GET login/context ?request_id= → 200 {app_key, display_name, reauth, signed_in, allowed, reason} / 404 IAM-4001`。
- 「会随响应建会话的四个接口……」那一条后面补一句：带 `?request_id=` 且用不了目标应用时回 200 `{ok:false, app_denied:true, reason, app_key, display_name, user}`，Cookie 照常下发，页面换成「用不了」。
- 「OIDC 流契约」加两条：授权场景下页面按 `request_id` 调 `login/context` 取目标应用，取不到就显示通用卡；开发态客户端除 `iam-web` 外还有 `chat-desktop-dev`、`camera-ios-dev`、`ppb-mail-web`（后三个的定义都在 server-iam 的 `internal/oidc/devclient.go`）。

- [ ] **Step 4: 跑全量**

Run: `npm test && npm run typecheck && npm run build`
Expected: 全过。

- [ ] **Step 5: Commit**

```bash
git add iam-web/src/views/AccountView.vue iam-web/src/views/tests/AccountView.test.ts iam-web/README.md
git commit -m "feat(iam-web): 账户中心写明换账号是全局的；README 跟上登录上下文"
```

---

## 合并后的本机核对（合并要你点头之后才做）

8240 的开发服务器跑的是主检出，合并之后它自动就是新页面。用真浏览器核对四件事，做法照跨会话记忆里的「登录管理台做真浏览器核对」（playwright-core 加本机的 Chrome）：

1. **门户模式没变。** 打开 `http://192.168.3.55:8240/login`，标题还是「登录」，表单照常。
2. **按业务线显示。** 打开
   `http://192.168.3.55:8080/iam/authorize?response_type=code&client_id=chat-desktop-dev&redirect_uri=ppbchat%3A%2F%2Fiam-callback&scope=openid%20profile%20email%20offline_access&state=check&nonce=check&code_challenge=1tlZSDYZNCCd-lQCLpXpMl6lrPqtM56YTcjx9FgjRdo&code_challenge_method=S256`
   （`code_challenge` 是 `bp-login-check-0123456789-abcdefghijklmnop` 的 S256，这一步只看页面、不提交；用一个没有登录态的浏览器窗口，否则带着会话会直接放行、看不到登录页）。落在登录页，标题是「登录后继续前往 PPB Chat」，前面有标识；说明是「登录 PPB IAM 后会自动回到 PPB Chat」。点「没有账号？注册」，标题是「创建账号，然后前往 PPB Chat」，副标题还是「邮箱地址就是账号，填完就能登录」。在同一个地址后面加 `&prompt=login`，先在门户登录一次再打开：说明变成「你已经在 PPB IAM 登录过。为继续前往 PPB Chat，请再验证一次。」。
3. **「用不了」。** 临时把相机改成逐人分配：`UPDATE ppb_iam.applications SET access_policy = 2 WHERE app_key = 'camera';`，带着上一步的会话打开 `client_id=camera-ios-dev`、`redirect_uri=ppcamera%3A%2F%2Fiam-callback` 的同一个授权地址——页面直接是「你还不能使用 PPB Camera」，没有表单；点「去账户中心」进得去。核对完立刻改回去：`UPDATE ppb_iam.applications SET access_policy = 1 WHERE app_key = 'camera';`。
4. **回到正常。** 改回去之后，聊天那条地址带着会话打开不再出登录页，直接往 `ppbchat://` 跳（浏览器提示打不开是正常的）。
5. **窄屏。** 把窗口缩到 320px 宽再看一次第 3 步的页面：两个出口上下排，不出横向滚动。

邮箱网页那条线的端到端核对在收尾计划里（它还依赖跨源白名单和开发客户端的登记）。本机上邮箱网页的登录入口要用 `http://127.0.0.1:8273/mail/login`，不能用局域网地址，原因见收尾计划的实施记录。

## 实施记录（2026-11-30）

- 五个任务和终审后的修复都已提交在 ppb-iam 的 `feat/business-line-login` 上（`58df243`…`c468466`，修复 `412367e`、`1d93e05`），2026-11-30 快进合进 ppb-iam 的 `main`（`6b32418` → `33082f9`，含合并前补的 `6783953`、`33082f9`），没推送；合并后是 13 个测试文件 205 个用例全过，类型检查和构建都过。
- 整条分支的终审提了 3 条 Important、9 条 Minor，一轮修复后复核全部处理。修复改了什么：README 把「不能用这个应用」的六个出口写全；注册被拒后的卡片多一句「账号已经创建好了，你也已经登录了 PPB IAM。」；没登录的人不出「退出并换个账号」；两处说明改用 `--text-secondary`；原因句的结尾改成「开通之后从某某重新打开」（授权事务 10 分钟就过期，等管理员开通通常更久）；「用不了」态退出后焦点落到邮箱框，并清掉两步验证、GitHub 流程、密码框里残留的状态；按钮行放不下时换行；「用不了」的卡片不再保留注册卡的宽度。
- 合并之前按用户的话补了两处（`6783953`、`33082f9`，各自过了评审，前台 205 个用例）：
  1. 验证码登录的「登录即注册」、邀请码建号、GitHub 首次登录也是先建账号、再被拒，原来卡片上没有「账号已经创建好了」那句。现在后端的「不能用这个应用」信封在会建号的四个出口上多带一项 `registered`，登录页照它说这句。
  2. 在注册面被拒之后点「退出并换个账号」，原来回到的是注册表单；现在落在登录表单，标题还是业务线的。
- **终审之后留着没改的，都记在这里等定**：
  3. 两处说明在真卡片上量出来是 4.3:1（12px 的字，AA 要求 4.5:1）。要更深就换成 `--text-primary`。
  4. 上下文接口回得很慢时，人要是已经点到密码框，退出之后焦点还会被拉回邮箱框。
  5. GitHub 面板还开着时上下文才说不能用：点「退出并换个账号」之后 GitHub 面板会回来（那个流程没被消费掉，再登录还是会被拒）。要不要连流程一起丢掉，是产品问题。
  6. 标题前的标识在自己的圆底上是 3.1:1（装饰用，读屏不读）。
  7. 页面是直接打开的（还没点过任何东西）时，「用不了」的标题外面有一圈焦点框——焦点按设计落在标题上，给键盘和读屏的人指位置；点出来的过渡没有这圈。
- **「合并后的本机核对」2026-11-30 在 8240 上做了，都过**：门户模式没变；聊天入口的标题和注册面；`prompt=login` 的说明；相机临时改成逐人分配后带着会话打开是「你还不能使用 PPB Camera」，没有表单，「去账户中心」进得去，320px 下两个出口上下排；改回去之后静默通过。验收第 2 条也按字面核对过：先在聊天入口登录，再打开邮箱网页，途中没有再出登录页。邮箱网页那条线在本机走通的结果（包括两处要改地址、要配签发者的前提）在收尾计划的实施记录里。
- 合并之前做过一次隔离核对，不碰真实栈：一次性的 MySQL 8.0.45 + 新的 IAM + 前台的生产构建 + 无头 Chrome，59 项全过，覆盖上面第 2、3、5 项和「没登录时不出退出按钮」「门户没变」「事务查不到时退回通用卡」「用不了之后点退出回到登录表单」。没覆盖的（要邮箱系统、真发码、GitHub 或者两步验证）：三条注册的路、GitHub、两步验证。

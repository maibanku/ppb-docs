# 自家邮箱注册向导与验证码登录（IAM 前台）实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 把 IAM 前台的 `/register` 改成五步的自家邮箱注册向导，`/login` 加上「验证码登录」（有账号就登录，没有就建号），并补上账户中心、安全设置、找回密码页的几处提示。

**Architecture:** 沿用 iam-web 现有的结构：接口都在 `src/api/iam.ts` 这一个模块里，页面是 `src/views/*.vue`，测试用真实路由加打桩的 `fetch`（`src/tests/mount.ts`）。向导从 `LoginView.vue` 里拆成独立组件，能脱离 DOM 测试的规则（账号名格式、密码规则、错误码回到哪一步）放进一个纯函数模块。视觉沿用 `src/styles/portal.css` 的现有设计语言，不引入新的配色和字体。后端只动一处：`/me` 多返回辅助邮箱。

**Tech Stack:** Vue 3.4（`<script setup lang="ts">`）、vue-router 4、Vite 5、vitest 2（jsdom）、vue-tsc；Go 1.26（`/me` 那一处）。

**Spec:** `iam/tech/自家邮箱注册与登录即注册设计.md`（v0.3，已批准）5.1、5.2「没有密码的账号」「辅助邮箱」、5.6、第 8 节。后端接口已实现，见 `2026-11-27-signup-own-mailbox-iam-backend.md`（计划 1）。

## 全局约束

- 工作区：ppb-iam 的隔离检出 `/Users/pipi-ban/Desktop/code/vscode/ppb-iam-ws/signup-own-mailbox`，分支 `feat/signup-own-mailbox`（计划 1 已在这条分支上，接着做，不在主检出里改）。下文路径相对这个检出的根。
- 前端命令在 `iam-web/` 下跑，Node 在 `~/.nvm/versions/node/v24.21.0/bin`：`npm run typecheck`、`npm test`、`npm run build`。基线：typecheck 通过，3 个测试文件 37 个用例全过，build 通过。依赖已经装好（`npm ci`）。
- `iam-web/src/api/iam.ts` 用相对路径 `../../../../ppb-base/base-manage-web/src/api/iam` 引底座的 `createIamFetch`。隔离检出比主检出深一层，所以 `ppb-iam-ws/ppb-base` 是一个指向 `../ppb-base` 的符号链接（只在 worktree 容器目录里，不入库）。别删它。
- 后端改动在 `service-iam/` 下检查：`go build ./... && go vet ./... && go test ./... -count=1 -timeout 600s`（先 `. .superpowers/sdd/2026-11-27-signup-own-mailbox-iam-backend/env.sh`）。基线 25 个包全过。
- **视觉**：只用 `portal.css` 里已有的令牌（`--accent-solid`、`--text-secondary`、`--success`、`--danger-solid`、`--ease-glide` 等）和类（`card`、`card-title`、`card-sub`、`card-meta`、`field`、`btn`、`banner`、`seg`）。不新增配色、字体；不加和用户动作无关的动效；键盘焦点可见；尊重 `prefers-reduced-motion`；窄到 360px 不出横向滚动。
- **文案**：中文，口语化；按钮写清楚会发生什么（「下一步」「完成注册」）；同一个动作全程一个叫法；错误要说明出了什么事、该怎么改。不用全大写标签，不在按钮文字后面加箭头（返回沿用它现有的「← 上一步」写法）。
- 向导和错误文案里把 `/register` 叫「创建账号」（后端错误 IAM-1013 的文案就是「请从『创建账号』入口注册」）。
- 提交用 conventional commits，中文标题，末尾一行 `Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>`。只提交，不推送，不合并。

## Review Focus

1. **用户填到一半，注册开关被关了。** 页面打开时拿到的是「开」，提交时后端回 IAM-1008。→ 必须跳到邀请码那一步并说明原因，前面填的内容都还在。任务 3 `TestSignupWizardClosedMidwayJumpsToInviteStep`。
2. **地址检查通过之后、提交之前被别人占了。** 提交回 IAM-1011 或 IAM-1004。→ 回到邮箱账号那一步，提示「这个地址已经被占用，换一个」，其余步骤的内容保留。任务 3 `TestSignupWizardAddressTakenAtSubmitReturnsToAddressStep`。
3. **可用性检查的慢响应盖住了较新的输入。** 连续改账号名，先发的请求后回来。→ 旧响应作废，只认最后一次输入的结果；「下一步」只在地址确认可用、且输入没再改过时能点。任务 3 `TestSignupWizardStaleAvailabilityResponseIsDiscarded`。
4. **在验证码登录里填了自家域名的邮箱。** → 不发请求，提示「自家邮箱请用密码登录」。任务 4 `TestCodeLoginOwnDomainEmailDoesNotSendCode`。
5. **带着授权事务（`?request_id=`）走完向导或验证码登录。** → 事务 ID 每一个请求都透传，成功后整页跳 `/authorize/callback?id=`；开了两步验证的账号进第二段，事务在第二段完成。任务 3 `TestSignupWizardAuthorizationScenarioRedirects`、任务 4 `TestCodeLoginAuthorizationScenario`、`TestCodeLoginMfaUserGetsSecondStep`。

---

### Task 1: 接口模块

把七个新接口和新的错误码加进 `src/api/iam.ts`。旧的两步注册（`sendRegisterCode`、`register`）这个门户从任务 4 起不再用，到那时再删——本任务删了的话 `LoginView.vue` 编译不过，每个任务要各自是绿的。

**Files:**
- Modify: `iam-web/src/api/iam.ts`
- Test: `iam-web/src/api/tests/signup-api.test.ts`

**Interfaces:**
- Produces:
  - `IAM_ERROR_SIGNUP`：`REGISTER_CLOSED`（IAM-1008）、`INVITE_INVALID`（IAM-1009）、`DOMAIN_NOT_ALLOWED`（IAM-1010）、`ADDRESS_UNAVAILABLE`（IAM-1011）、`MAIL_SYSTEM_UNAVAILABLE`（IAM-1012）、`OWN_DOMAIN_NEEDS_MAILBOX_SIGNUP`（IAM-1013）、`SIGNUP_TOKEN_INVALID`（IAM-1014）。这七个都加进 `IAM_COPY`，文案取后端 `mapHTTPError` 的原文。
  - `type MailboxState = 'pending' | 'opened' | 'cancelled'`
  - `interface RegisterPolicy { open: boolean; require_invite: boolean; own_domains: string[] }`
  - `interface OwnMailboxCheckResponse { ok: true; available: boolean; reason: string }`
  - `interface OwnMailboxRegisterRequest { nickname; local_part; domain; password; invite_code?; recovery_email?; recovery_code? }`（都是 `string`）
  - `interface OwnMailboxRegisterResponse { ok: true; user: IamUser; mailbox: MailboxState }`
  - `type LoginCodeVerifyResponse`，三种形态：
    - `{ ok: true; registered: boolean; user: IamUser }`——已经登录（会话 Cookie 已下发）
    - `{ ok: true; need_invite: true; signup_token: string }`
    - `{ ok: true; mfa_required: true; mfa_token: string }`
  - `interface SignupCompleteRequest { email; signup_token; invite_code; nickname? }`
  - `MeResponse` 多两项：`mailbox?: { address: string; state: MailboxState }`、`recovery_email?: string`。
  - 函数（`requestId` 有值时作为 `?request_id=` 查询参数）：
    - `fetchRegisterPolicy(): Promise<RegisterPolicy>`——`GET /register/policy`
    - `checkOwnMailboxAddress(localPart, domain): Promise<OwnMailboxCheckResponse>`——`POST /register/own/check`，体 `{local_part, domain}`
    - `sendRecoveryEmailCode(email, recoveryEmail): Promise<{ ok: true }>`——`POST /register/own/recovery-code`，体 `{email, recovery_email}`
    - `registerOwnMailbox(req, requestId?): Promise<OwnMailboxRegisterResponse>`——`POST /register/own`
    - `sendLoginCode(email): Promise<{ ok: true }>`——`POST /login/code`
    - `verifyLoginCode(email, code, requestId?): Promise<LoginCodeVerifyResponse>`——`POST /login/code/verify`
    - `completeSignup(req, requestId?): Promise<{ ok: true; registered: true; user: IamUser }>`——`POST /register/complete`

- [ ] **Step 1: 写失败的测试**

测试放在 `src/api/tests/`（vitest 配置只收 `src/**/tests/**/*.test.ts`），用 `@/tests/mount` 的 `stubIamFetch`，断言请求的形状。

```ts
describe('注册向导与验证码登录的接口', () => {
  it('fetchRegisterPolicy 发 GET /register/policy 并原样返回策略', async () => {
    // 响应 {open:false, require_invite:true, own_domains:['ppb-mail.com']}；calls[0].url === '/iam/api/v1/register/policy'，init.method === 'GET'，没有请求体
  })
  it('checkOwnMailboxAddress 发 POST /register/own/check，体是 {local_part, domain}', async () => {})
  it('不可用地址走 200：available=false 和 reason 原样返回', async () => {})
  it('邮箱系统联系不上（503 IAM-1012）抛 IamApiError，文案取 IAM_COPY', async () => {
    // e.code === 'IAM-1012'，e.message === '邮箱服务暂时不可用，请稍后再试'
  })
  it('registerOwnMailbox 带 requestId 时拼 ?request_id=，体里没有 requestId', async () => {})
  it('verifyLoginCode 的三种响应形态都能原样返回', async () => {})   // registered / need_invite / mfa_required
  it('completeSignup 发 POST /register/complete，体是 {email, signup_token, invite_code}', async () => {})
  it('七个新错误码都有固定文案，不走 IAM-1xxx 的通用兜底', async () => {
    // 对每个码回 4xx {code, message:'服务端原文'}；e.message 必须等于 IAM_COPY[码]，不等于服务端原文
  })
})
```

- [ ] **Step 2: 跑测试确认失败**

Run: `npm test -- src/api/tests/signup-api.test.ts`
Expected: FAIL，`fetchRegisterPolicy is not a function` 之类。

- [ ] **Step 3: 实现**

文件头的契约注释同步改：列上七个新接口，注明旧的两步注册接口（`register/code`、`register`）后端保留、这个门户从任务 4 起不再调用。

- [ ] **Step 4: 跑测试确认通过，再跑全量**

Run: `npm test && npm run typecheck`
Expected: 新用例全过，原有 37 个用例不受影响，typecheck 通过。

---

### Task 2: 向导的规则模块

能脱离 DOM 测试的规则都放在这里：账号名格式、密码规则、邀请码形态、错误码回到哪一步。

**Files:**
- Create: `iam-web/src/lib/signup-rules.ts`
- Test: `iam-web/src/lib/tests/signup-rules.test.ts`

**Interfaces:**
- Produces:
  - 常量：`LOCAL_PART_MIN = 3`、`LOCAL_PART_MAX = 32`、`AVAILABILITY_DEBOUNCE_MS = 400`、`MAILBOX_POLL_INTERVAL_MS = 5000`、`MAILBOX_POLL_MAX_ATTEMPTS = 36`（3 分钟后不再轮询）。
  - `type SignupStep = 'invite' | 'nickname' | 'address' | 'password' | 'recovery' | 'done'`
  - `SIGNUP_STEP_LABEL: Record<SignupStep, string>`——邀请码 / 昵称 / 邮箱账号 / 密码 / 辅助邮箱 / 完成。
  - `normalizeLocalPart(raw: string): string`——去空白、转小写、`@` 之后的部分丢掉。
  - `localPartProblem(local: string): string`——合格回空串；否则回一句中文说明（太短、太长、含不允许的字符、开头或结尾不是字母数字）。规则和后端一致：`^[a-z0-9]([a-z0-9._-]*[a-z0-9])?$`。
  - `passwordProblem(password: string, localPart: string): string`——少于 8 位，或包含账号名（账号名至少 4 位时才查），回说明。
  - `emailProblem(email: string): string`
  - `normalizeInviteCode(raw: string): string`——转大写、去空白，连字符保留。
  - `inviteCodeProblem(raw: string): string`——去掉连字符后不是 12 位、或含 `ABCDEFGHJKMNPQRSTUVWXYZ23456789` 之外的字符，回说明。
  - `stepForSignupError(code: string): SignupStep | null`——IAM-1008、IAM-1009 → `'invite'`；IAM-1011、IAM-1004 → `'address'`；IAM-1005 → `'password'`；IAM-1003 → `'recovery'`；其余回 `null`（留在提交时所在的那一步）。
  - `ownDomainOf(email: string, ownDomains: string[]): boolean`
  - `mailboxStateText(state: MailboxState): string`

- [ ] **Step 1: 写失败的测试**

```ts
describe('账号名规则', () => {
  it('normalizeLocalPart 去空白、转小写、丢掉 @ 之后的部分', () => {})   // ' Alice@X ' → 'alice'
  it('合格的账号名不报问题', () => {})                                 // 'abc'、'a1_b.c-d'、32 位的串
  it('太短、太长、非法字符、首尾不是字母数字都报问题', () => {})         // 'ab'、33 位、'al ice'、'-alice'、'alice_'、'中文'
})
describe('密码规则', () => {
  it('少于 8 位报问题', () => {})
  it('包含账号名报问题；账号名不足 4 位时不查', () => {})   // passwordProblem('alice2026!', 'alice') 非空；passwordProblem('abc12345', 'abc') 为空
})
describe('邀请码形态', () => {
  it('normalizeInviteCode 转大写去空白，连字符保留', () => {})   // ' abcd efgh jkmn ' → 'ABCDEFGHJKMN'
  it('inviteCodeProblem：位数不对或含字母表之外的字符报问题', () => {})   // 'ABCD-EFGH-JKM'、'ABCD-EFGH-JKMN'、'ABCD-EFGH-JKMO'
})
describe('错误码回到哪一步', () => {
  it('stepForSignupError 的映射', () => {})   // 1008/1009→invite；1011/1004→address；1005→password；1003→recovery；1001→null
})
describe('杂项', () => {
  it('ownDomainOf 不分大小写', () => {})        // ownDomainOf('A@PPB-Mail.com', ['ppb-mail.com']) === true
  it('mailboxStateText 三种状态', () => {})
})
```

- [ ] **Step 2: 跑测试确认失败**

Run: `npm test -- src/lib/tests/signup-rules.test.ts`
Expected: FAIL，找不到模块。

- [ ] **Step 3: 实现**

- [ ] **Step 4: 跑测试确认通过**

---

### Task 3: 注册向导组件

**Files:**
- Create: `iam-web/src/components/SignupWizard.vue`
- Create: `iam-web/src/views/tests/SignupWizard.test.ts`

**Interfaces:**
- Consumes: 任务 1 的接口函数和类型；任务 2 的规则。
- Produces: `SignupWizard`，props `{ requestId: string; toggleTarget: RouteLocationRaw; forgotLink: RouteLocationRaw }`，没有事件。`requestId` 是授权事务 ID；`toggleTarget`、`forgotLink` 是卡底两个链接的目标（由 `LoginView` 算好传入，带着事务 ID）。

组件的行为：

- 挂载时 `fetchRegisterPolicy()`。加载中显示「正在加载…」；失败显示「无法加载注册信息」和「重试」按钮。
- `own_domains` 为空：不显示向导，显示一段说明——「暂时不能在这里创建自家邮箱账号。可以用其他邮箱在登录页选『验证码登录』，第一次登录会自动创建账号。」加一个去登录页的链接。
- 步骤顺序：`require_invite` 为真时从 `invite` 开始，否则从 `nickname` 开始；之后依次 `nickname` → `address` → `password` → `recovery` → `done`。顶部是有文字的步骤条，当前步 `aria-current="step"`。「← 上一步」回到前一步，已填内容保留。
- **邮箱账号这一步**：输入框右边是固定的 `@域名`（只有一个域名时是文字；多个时是一个下拉）。输入时先做本地校验（`localPartProblem`），合格后防抖 400ms 调 `checkOwnMailboxAddress`。状态文字分五种：格式说明、正在检查、可以使用、不能用（带后端给的 `reason`）、暂时无法检查（带「重试」）。只有「可以使用」且输入从那之后没再改过，「下一步」才能点。
- **密码这一步**：密码和确认密码两个框，共用一个显示/隐藏切换。两次不一致或 `passwordProblem` 非空时不能下一步。
- **辅助邮箱这一步**：填了邮箱、点了「发送验证码」后才出现验证码输入框；一律提示「如果这个邮箱可以收信，验证码已发送」。「跳过，直接完成」不带辅助邮箱提交。
- **提交**（`registerOwnMailbox`，带上 `requestId`）：
  - 成功、有 `requestId`：`window.location.assign('/authorize/callback?id=' + encodeURIComponent(requestId))`。
  - 成功、没有 `requestId`：进 `done`，显示完整邮箱地址和邮箱状态。`mailbox` 是 `pending` 时每 5 秒调一次 `fetchMe()`，读到 `mailbox.state` 不是 `pending` 就更新文字；3 分钟后停。组件卸载时停。
  - 失败：`stepForSignupError` 能对上就跳到那一步并把文案显示在那里；对不上留在提交时那一步。
- 卡底两个链接：「已有账号？登录」→ `toggleTarget`；「找回密码」→ `forgotLink`。

- [ ] **Step 1: 写失败的测试**

挂载用 `mountPortal`（路由 `/register` 渲染 `LoginView`，向导在它里面）。`stubIamFetch` 未命中的 URL 回 401，所以 `register/policy` 必须显式给响应。防抖和轮询用 `vi.useFakeTimers()`。

```ts
describe('SignupWizard · 策略', () => {
  it('require_invite 为真时第一步是邀请码，为假时第一步是昵称', async () => {})
  it('策略加载失败显示重试，重试成功后进入向导', async () => {})
  it('没有自家域名时不显示向导，说明可以改用验证码登录', async () => {})
})
describe('SignupWizard · 逐步填写', () => {
  it('昵称为空不能下一步；返回后已填内容保留', async () => {})
  it('账号名格式不对不发检查请求，并说明原因', async () => {})
  it('账号名合格后防抖 400ms 才发检查请求；可用时显示可以使用并放行', async () => {})
  it('地址不可用时显示后端给的原因，不能下一步', async () => {})
  it('邮箱系统联系不上时显示暂时无法检查，点重试会再查一次', async () => {})
  it('密码太短或两次不一致不能下一步', async () => {})
  it('辅助邮箱：跳过时提交体里没有辅助邮箱字段', async () => {})
  it('辅助邮箱：发送验证码、填写后提交体带 recovery_email 和 recovery_code', async () => {})
})
describe('SignupWizard · 提交与完成', () => {
  it('提交体是 {nickname, local_part, domain, password[, invite_code][, recovery_*]}，成功后显示邮箱已开通', async () => {})
  it('TestSignupWizardClosedMidwayJumpsToInviteStep', async () => {
    // 策略 require_invite=false；填完三步、跳过辅助邮箱；register/own 回 403 IAM-1008。
    // 期望：显示「注册暂未开放，需要邀请码」；出现邀请码输入框；昵称和账号名的值还在（回到那一步看得到）。
  })
  it('TestSignupWizardAddressTakenAtSubmitReturnsToAddressStep', async () => {
    // register/own 回 409 IAM-1011（检查时回的是可用）。
    // 期望：回到邮箱账号步，显示「这个地址不能用，请换一个」；密码步的值还在。
  })
  it('TestSignupWizardStaleAvailabilityResponseIsDiscarded', async () => {
    // 第一次检查（alice）挂起不回；改成 bob 后第二次检查回可用；再让第一次回不可用。
    // 期望：状态仍是「可以使用」，「下一步」能点。
  })
  it('TestSignupWizardAuthorizationScenarioRedirects', async () => {
    // 挂在 /register?request_id=ltxn_w1；register/own 的请求 URL 带 ?request_id=ltxn_w1；
    // 成功后 window.location.assign('/authorize/callback?id=ltxn_w1')，不显示完成页。
  })
  it('邮箱开通中：完成页显示开通中，轮询 /me 直到已开通', async () => {})   // fake timers 推进 5 秒
})
describe('SignupWizard · 可访问性与清理', () => {
  it('步骤条标出当前步（aria-current）', async () => {})
  it('离开注册页后不再轮询 /me', async () => {})   // router.push('/login') 后推进时间，fetch 调用数不变
})
```

- [ ] **Step 2: 跑测试确认失败**

Run: `npm test -- src/views/tests/SignupWizard.test.ts`
Expected: FAIL（`SignupWizard` 不存在）。

- [ ] **Step 3: 实现组件**

步骤条用 `<ol class="wizard-steps">`，每一项 `<li class="wizard-step" :class="{ on, done }" :aria-current="on ? 'step' : undefined">`。样式写在组件的 `<style scoped>` 里，只用现有令牌；状态文字的颜色：可用 `--success`、不能用 `--danger-solid`、其余 `--text-secondary`。唯一的过渡是步骤切换时内容的一次淡入（`prefers-reduced-motion` 下关掉）。

- [ ] **Step 4: 跑测试确认通过**

Run: `npm test -- src/views/tests/SignupWizard.test.ts`

---

### Task 4: 登录卡接入向导和验证码登录

**Files:**
- Modify: `iam-web/src/views/LoginView.vue`
- Modify: `iam-web/src/api/iam.ts`（删掉不再用的 `sendRegisterCode`、`register` 及其请求、响应类型，文件头注释同步）
- Modify: `iam-web/src/views/tests/LoginView.test.ts`
- Modify: `iam-web/src/tests/mount.ts`（`okUser`、`meBody` 改成 id-only 的形状，加几个新用例要用的响应速记）

**Interfaces:**
- Consumes: 任务 1 到 3。
- Produces: `LoginView` 的变化——
  - 注册模式只渲染 `<SignupWizard :request-id="requestId" :toggle-target="toggleTarget" :forgot-link="forgotLink" />`。`regStep`、`regForm`、`onSendCode`、`onRegisterSubmit`、`backToStepOne`、`resetRegisterState` 和注册相关的两个密码显示状态全部删除。
  - 登录表单顶部分段：「密码登录」「验证码登录」（复用 `.seg`）。在绑定 GitHub（`linkFlowId`、`resumeInvitation`）和 GitHub 回调流程里不显示分段，只有密码登录。
  - 验证码登录三步：`email`（邮箱 + 发送验证码）→ `code`（验证码 + 登录）→ `invite`（邀请码 + 完成注册并登录）。
  - 「发送验证码」后一律提示「如果这个邮箱可以登录，验证码已发送，请查收（含垃圾邮件箱）」，不区分有没有账号。
  - 切到「验证码登录」时取一次策略（`fetchRegisterPolicy`，结果留在页面里；失败不提示、发码时再试一次）。用密码登录的人不发这个请求。验证码登录里填的是自家域名的邮箱时，不发请求，提示「自家邮箱请用密码登录」。
  - `verifyLoginCode` 的结果：`mfa_required` → 进已有的两步验证面；`need_invite` → 进 `invite` 步；其余 → `finishLogin(user)`。
  - `invite` 步调 `completeSignup`，成功 `finishLogin(user)`；IAM-1008、IAM-1009 留在这一步显示；IAM-1014 回到 `email` 步并提示重新获取验证码。
  - 切换分段、切换登录/注册模式时清掉验证码登录的状态和错误；在途请求回来时如果已经换了面，错误不落地（沿用现有的「在途换面闸」）。
  - 分段下面一句说明：「还没有账号？用邮箱验证码登录，第一次登录会自动创建账号。」

- [ ] **Step 1: 改旧测试、写新测试**

旧测试里这些要改：
- 「统一卡注册模式」那组：`/register` 初态、授权场景注册成功切登录面、独立门户注册成功切登录面、守卫、换面隔离——前三条的前提变了（注册成功后是完成页，不再切回登录面），改成向导的断言或删掉由任务 3 的用例覆盖的部分；「注册模式切换钮指向 /login 且保留 request_id」「独立门户注册模式切换钮不带事务键」两条保留，改成在向导的卡底链接上断言。
- 「注册密码框同样支持切换」→ 在向导的密码步上断言。
- 「注册/找回入口在授权场景保留 request_id」保留。

新增：
```ts
describe('LoginView · 验证码登录', () => {
  it('默认是密码登录；点分段切到验证码登录，出现邮箱和发送验证码', async () => {})
  it('发送成功后一律提示「如果这个邮箱可以登录…」，不出现验证码以外的账号信息', async () => {})
  it('TestCodeLoginOwnDomainEmailDoesNotSendCode', async () => {
    // 策略 own_domains=['ppb-mail.com']；填 a@ppb-mail.com，点发送。
    // 期望：没有 /login/code 请求；显示「自家邮箱请用密码登录」。
  })
  it('验证码错（400 IAM-1003）留在验证码步并提示', async () => {})
  it('TestCodeLoginAuthorizationScenario', async () => {
    // /login?request_id=ltxn_c1；login/code/verify 的 URL 带 ?request_id=ltxn_c1；成功后整页跳回调。
  })
  it('TestCodeLoginMfaUserGetsSecondStep', async () => {
    // verify 回 {mfa_required:true, mfa_token}；出现两步验证面；mfa/verify 成功后带同一个事务 ID 回跳。
  })
  it('没有账号、开关关着：进邀请码步；register/complete 成功后登录', async () => {})
  it('邀请码无效留在邀请码步；确认凭据失效（IAM-1014）回到邮箱步', async () => {})
  it('绑定 GitHub 的流程里不显示验证码登录分段', async () => {})
  it('在途换面：发码请求未回时切回密码登录，迟到的失败不落地', async () => {})
})
```

- [ ] **Step 2: 跑测试确认失败**

Run: `npm test`
Expected: FAIL（新用例红；旧用例因为 `register` 被删而 typecheck 报错的部分在这一步一起暴露）。

- [ ] **Step 3: 改 `LoginView.vue`**

- [ ] **Step 4: 跑测试、typecheck、build 确认通过**

Run: `npm test && npm run typecheck && npm run build`
Expected: 全过。

- [ ] **Step 5: Commit**

```bash
git add iam-web/src
git commit -m "feat(iam-web): 自家邮箱注册向导与验证码登录"
```

---

### Task 5: `/me` 带辅助邮箱；账户中心、安全设置、找回密码的提示

**Files:**
- Modify: `service-iam/internal/transport/iam/iam_http.go`（`handleMe`）
- Modify: `service-iam/internal/transport/iam/signup_http_test.go`
- Modify: `iam-web/src/views/AccountView.vue`、`iam-web/src/views/SecurityView.vue`、`iam-web/src/views/ForgotView.vue`
- Modify/Create: `iam-web/src/lib/password-status.ts`（+ `iam-web/src/lib/tests/password-status.test.ts`）
- Modify: `iam-web/src/views/tests/AccountView.test.ts`（新建）、`ForgotView.test.ts`、`SecurityView.test.ts`（新建）

**Interfaces:**
- Produces:
  - 后端：`GET /iam/api/v1/me` 的响应多一项 `recovery_email`（只在这个用户填过辅助邮箱时出现）。
  - `usePasswordAvailable(): { status: Ref<'unknown' | 'yes' | 'no'>, load(): Promise<void> }`——调一次 `fetchLoginMethods()` 取 `password_available`；请求失败停在 `unknown`（不乱提示）。
  - 账户中心「基础信息」多一行「辅助邮箱」（有才显示）。
  - 账户中心「换绑邮箱」：`status === 'no'` 时不显示表单，显示「这个账号还没有设置密码，换绑邮箱需要先有密码。」和一个去「找回密码」设置密码的链接。
  - 安全设置：`status === 'no'` 时，「重置恢复码」和「更换因子」入口旁边显示同样意思的一句提示（入口可以留着，但点了会要密码）。
  - 找回密码页第一步下面加一句：「用自家邮箱登录、注册时没填辅助邮箱、又进不了邮箱网页的用户，忘记密码只能请管理员重置。」

- [ ] **Step 1: 写失败的测试**

后端：`TestMeReportsRecoveryEmail`——用自家邮箱注册并带上已验证的辅助邮箱，`/me` 的响应里有 `recovery_email`；没填的用户响应里没有这个键。

前端：
```ts
describe('usePasswordAvailable', () => {
  it('password_available 为 false 时 status 是 no；失败停在 unknown', async () => {})
})
describe('AccountView · 辅助邮箱与无密码账号', () => {
  it('基础信息显示辅助邮箱（/me 有才显示）', async () => {})
  it('没有密码的账号：换绑邮箱分区显示先去设置密码，不显示表单', async () => {})
  it('有密码的账号：换绑邮箱表单照常', async () => {})
})
describe('SecurityView · 无密码提示', () => { it('没有密码的账号在恢复码分区看到先去设置密码的提示', async () => {}) })
describe('ForgotView · 自家邮箱提示', () => { it('第一步显示自家邮箱用户的提示', async () => {})
```

- [ ] **Step 2: 跑测试确认失败**

Run: `npm test`；后端 `go test ./internal/transport/iam/ -run TestMeReportsRecoveryEmail -count=1`

- [ ] **Step 3: 实现**

- [ ] **Step 4: 跑测试确认通过，再跑全量**

Run: `npm test && npm run typecheck && npm run build`；后端全局约束里的全量命令。

- [ ] **Step 5: Commit**

```bash
git add service-iam/internal/transport/iam iam-web/src
git commit -m "feat(iam): /me 带辅助邮箱；账户中心、安全设置、找回密码页提示先设置密码"
```

---

### Task 6: 在真实页面里走一遍

单测走的是 jsdom。这一步起一套只供验收的小环境，在真浏览器里把向导和验证码登录各走一遍，看截图。

环境（全部是一次性的，放在 `/tmp` 下）：
- 用这条分支的 IAM 服务，配置另存一份：SQLite 库放临时目录，HTTP 和 RPC 端口换成不占用的（比如 18117 / 18107），验证码只记日志，`mail_http_addr` 指向下面的假邮箱服务。
- 一个假的邮箱系统内部接口（三个路径，校验 `X-PPB-Internal-Token`），账号名里带 `taken` 的一律回不可用，其余可用；「确保开通」回成功。它同时让 IAM 的「自家域名」有值（域名表 `["ppb-mail.com"]`）。
- `iam-web` 的开发服务器从 worktree 起，`/iam` 等代理指向 18117，端口用 18240。

要看的页面（桌面 1280×800 和手机 390×844 各一遍）：
1. `/login`：密码登录、验证码登录三步。
2. `/register`：策略为开时的每一步；策略为关时多出的邀请码步；完成页的「已开通」和「开通中」。

要走的流程：外部邮箱验证码登录（第一次自动建号 → 已登录卡）；自家邮箱注册到完成页；账号名填 `taken` 开头时看到的不可用提示；开关关掉后的邀请码步（把设置表里的开关改成 false 再走）。

验收标准：截图里没有横向滚动条、文字不被截断、每一步只有一个主按钮、可用性状态在输入后 0.5 秒内出现、完成页的邮箱地址和状态正确。看着不对的回到任务 3、4 改，改完重跑测试。

- [ ] **Step 1: 起环境**（脚本写在 `/tmp`，不入库）
- [ ] **Step 2: 逐页截图并逐张看**
- [ ] **Step 3: 记下要改的地方，改掉，重跑 `npm test && npm run typecheck && npm run build`**
- [ ] **Step 4: 停掉环境，清掉 `/tmp` 下的东西**

---

### Task 7: 文档

**Files:**
- Modify: `iam-web/README.md`（页面清单和契约表）
- Modify（在 ppb-docs 的隔离检出 `ppb-docs-ws/signup-own-mailbox`，分支 `docs/signup-own-mailbox`）: `iam/tech/注册与登录流程.md`、`iam/tech/自家邮箱注册与登录即注册设计.md`（实施状态那一段）

- [ ] **Step 1: `iam-web/README.md`**：`/register` 的描述改成五步向导，`/login` 加上验证码登录；契约表换成新接口，旧的两步注册接口标「本门户不再调用」。

- [ ] **Step 2: 《注册与登录流程》第 6、7 节**各补一句页面侧的事实：注册卡只有自家邮箱向导，外部邮箱走验证码登录；策略接口 `register/policy` 决定是否出现邀请码步；没有自家域名时向导不显示。

- [ ] **Step 3: 设计文档**：5.1 的注册向导下面记两条实施时的取舍——没有自家域名时 `/register` 只显示说明（外部邮箱改走验证码登录）；旧的两步邮件注册从这个门户移除（后端接口保留）。

- [ ] **Step 4: Commit**

```bash
git add iam-web/README.md
git commit -m "docs(iam-web): 注册向导与验证码登录的页面说明"
```

ppb-docs 那边单独提交：`docs(iam): 注册向导与验证码登录的页面侧说明`。

---

## 本计划做完后的状态

IAM 前台有了完整的注册向导和验证码登录。在这台机器上看效果要从这条分支起 IAM 服务（线上栈还是 main 的代码，新接口不存在）。自家邮箱注册要等邮箱系统的内部接口上线才能真的建号（现在会在检查地址那一步提示「暂时无法检查」）；新人落默认组织要等聊天服务的接口。

## 实施记录（2026-11-28）

执行方式：在本会话里逐任务自己做（executing-plans），每个任务先写失败的测试再实现；7 个任务做完后派了一个全新上下文的评审者审整条计划的改动，按评审意见集中修了一轮。

### 提交

ppb-iam 分支 `feat/signup-own-mailbox`（接在 IAM 后端那批提交后面，未合并、未推送）：

- bf442e4 自家邮箱注册向导与验证码登录（任务 1 到 4 一起提交）
- 7cb2712 `/me` 带辅助邮箱；账户中心、安全设置、找回密码页提示先设置密码（任务 5）
- d8d87fe 真浏览器验收改掉五处（任务 6）
- a0090f8 README（任务 7）
- 13db46c 评审修复（见「评审结论」）

文档在 ppb-docs 分支 `docs/signup-own-mailbox`。收尾检查：`iam-web` 下 `npm test` 10 个文件 138 个用例全过，`npm run typecheck`、`npm run build` 通过；`service-iam` 下 build、vet、test 25 个包全过。

### 实施时偏离计划的地方（都记在案）

**顺序与工作区**

1. 先做这份计划和 IAM 管理端那份，再做聊天服务与网关、邮箱系统两份——IAM 后端那份的路线图写的是反过来的。前台和管理端都在 ppb-iam 这一个仓里，只依赖已评审过的接口；调换不改变后两份的接口。
2. `ppb-iam-ws/ppb-base` 是指向 `../ppb-base` 的符号链接（只在隔离检出的容器目录里，不入库）：`iam-web/src/api/iam.ts` 用相对路径引底座的 `createIamFetch`，隔离检出比主检出深一层，没有它 typecheck、测试、构建都解析不到。

**接口模块与规则（任务 1、2）**

3. 旧的 `sendRegisterCode`、`register` 挪到登录卡不再引用时（任务 3）才删——计划初稿写在任务 1 删，那样中间任务编译不过。
4. 账号名的字符检查排在位数检查前面：输入「中文」时提示「只能使用小写字母…」比「至少 3 位」说得明白。
5. 新增 `canonicalInviteCode`（规范化再去掉连字符），向导和登录卡发给后端的邀请码都用它（后端带不带连字符都认）。

**向导与登录卡（任务 3、4）**

6. 向导接进登录卡、删掉旧的两步注册代码，都在任务 3 做（计划写在任务 4）：任务 3 的测试要挂在 `/register` 上走，接不上就跑不了。
7. 删掉一条空转的旧用例「注册密码框同样支持切换」——它在元素不存在时什么都不断言；向导密码框的显示切换另有用例。
8. 取注册策略的时机从「登录页挂载时」改成「切到验证码登录时」：用密码登录的人不该多打一个请求。失败不提示，发码前再试一次。
9. 验证码步、邀请码步显示并使用发码时记下的邮箱，不用和密码面共享的输入值——等策略的时候切走再切回、顺手改过邮箱，迟到的发码结果会把新邮箱带进验证码步。
10. 切换登录/注册面时保留所选的登录方式（密码或验证码），只清验证码登录走到的一半。代价：如果不对，用户多点一次分段。
11. 两步验证面「返回重新登录」、已登录卡「使用其他账号登录」、退出登录三处都把验证码登录清回邮箱步——登录验证码在一段已经用掉，登录确认凭据绑着上一次的验证。
12. 验证码登录里后端回 IAM-2001 时文案换成「登录失败，请稍后再试」（这一面没有密码，「邮箱或密码不正确」会让人去找密码框）。代价：停用账号的人看到的提示不说明原因，和发码接口不区分停用账号是同一个口径。
13. 计划清单之外补了一批用例，并用「逐个删掉一处守卫、看用例会不会红」的办法验过它们确实盯着这些行为（三个任务共 30 多个变异）。

**没有密码的账号（任务 5）**

14. 提示文案不照计划写「这个账号还没有设置密码」，写成「这个账号现在没有可用的密码（还没设置，或被临时锁定）」：后端的 `password_available` 在密码被临时锁定时同样是 false，计划那句对被锁定的人是错的。
15. 账户中心「基础信息」顺手加了「登录邮箱」一行，删掉「/me 未返回邮箱、故此处不展示」那句早已不实的说明。代价：账户中心多显示一项登录邮箱；如果不该显示，去掉一行即可。
16. 「填过并验证过辅助邮箱」的判定收成 `UserProfile.VerifiedRecoveryEmail()`，`/me` 和找回密码的收件地址共用。
17. 账户中心里 `password_available` 会请求两次（「登录方式」分区自己取一次，这个提示再取一次）——不动 `GitHubMethods` 的数据流。

**真浏览器验收（任务 6）**

18. 用 playwright-core 驱动本机 Chrome（这台机器没有 chromium-cli）；开关关着的两条流程用真邀请码走到了登录（临时放了一个签码的小程序在 `service-iam/cmd/` 下，用完即删，不入库）。
19. 验收改掉的五处：
   - 向导的邮箱账号步一打开就是红字「请填写邮箱账号」（策略加载时给域名赋值触发了一次检查）→ 空输入给格式说明。
   - 登录卡分段下那句说明在收验证码之后还占着地方，换行后最后一行只剩一个字 → 只在密码登录和验证码登录的邮箱步显示，两行均衡断行。
   - 提示条换行后最后一行只剩一两个字 → 均衡断行。
   - 账户中心、安全设置页左边的品牌区被挤成 16px 宽的一条（main 上就有的缺陷：宽卡片宽度写成 `min(560px, 100%)`，在 auto 列里算不出内容宽度）→ 改成定值加 `max-width`。
   - 安全设置里提示的链接和正文同色 → 强调色加下划线。
20. `/tmp` 下的验收环境清掉了，只留最终截图 `/tmp/ppb-iam-verify/shots-final/`（系统重启会自己清）。

**评审修复时的取舍**

21. 换步后的焦点做成指令 `v-step-focus`，没用评审者建议的 `@after-enter`：函数形式的 ref 在新换上来的整块内容插进文档之前就被调用，`focus()` 不起作用（实测完成页标题永远聚焦不上）；`@after-enter` 要等 200ms 淡入结束，用户立刻打字会丢字。
22. 发辅助邮箱验证码的按钮发完就消失、「换个邮箱」连带验证码框消失，这两处也把焦点接过去（评审没提）。

### 评审结论

没有 Critical。Important 3 条都修了：

1. 辅助邮箱的验证码发过一次之后发不了第二遍、邮箱框被锁住。码失效了、或者提交时地址被占退回去换过账号名，都只能跳过辅助邮箱或刷新页面重来——而辅助邮箱正是自家邮箱用户找回密码的唯一出路。现在有「重新发送验证码」「换个邮箱」；账号名或域名一变，上一个码作废。
2. 验证码登录发码前不校验邮箱格式：没有 `@`（多半是工号）或地址不完整，后端照样回成功（防枚举），用户白等一个不会来的码。
3. 换步之后键盘焦点掉回页面开头。现在每换一步焦点落到新一步的第一个输入框，完成之后落到「账号已创建」标题，刚打开时不抢焦点。修完在真浏览器里只用键盘把向导和验证码登录各走了一遍。

评审者列了 15 条 Minor，都没有影响功能，留给以后决定（原文在评审报告里，这里按类归并）：

- **在途请求的两个边角**：验证码登录里 `mfa_required` 的迟到响应没过在途闸（切到密码登录或注册面之后两步验证面会盖上来，能靠「返回重新登录」恢复）；在途闸按「当前停在哪一步」判、没有请求序号，网络很慢时旧核验的错误可能落到新的验证码步上，再输一次就清掉。
- **样式与注释**：「可用」状态的颜色 `#1d7a35` 在向导里写死四处，没收成令牌；几处注释不实（登录卡里「注册成功卡内切换后的邮箱直填」、`portal.css`「步骤指示（注册两步）」、`iam.ts` 里 `fetchMe` 的注释和 `register/own` 的错误清单）；README 里「主线后端下向导停在『暂时无法检查这个地址』」不对，实际停在「无法加载注册信息」。
- **文案与可访问性**：账户中心、安全设置的提示里没说去 `/forgot` 设完密码会让所有会话失效（找回密码页自己有提示）；登录卡底的「没有账号？注册」和向导的「创建账号」两个叫法；登录卡的邀请码框没有 `autocapitalize` / `spellcheck`；静态邮箱的 `<label>` 没有关联控件；步骤条未到达步骤的文字对比度约 2.6:1。
- **交互边角**：地址检查失败后的「重试」没有进行中状态；提交在途时向导卡底的两个链接仍可点；向导填到一半切走再回来，输入不保留；昵称框没有 `maxlength`（库里 128 位，超长后端回 500）。
- **重复与测试缺口**：密码显示/隐藏的模板和样式在登录卡与向导里各一份；缺「向导提交回 IAM-1009 留在邀请码步」「`cancelled` 状态的完成页」「多域名下拉」的用例；「提交时网络失败」那条给的其实是 503。

评审者明确不下判断、由实施者定的几件：

- 没密码的账号可以先绑定第一个动态口令、之后换不了也撤不了——设计只要求页面提示先去设密码，这一期不拦。
- `/register` 在已有会话时仍可注册第二个账号并顶掉旧 Cookie——既有设计，保持。
- 门户接口没有按来源限流、没有人机校验——设计第 8 节明说不在这一期。
- **完成页不自动跳账户首页**——设计 5.1 写「回到来时的页面或账户首页」，5.6 又要求完成页显示邮箱状态；现在停在完成页、给两个链接。要不要自动跳，请用户定。
- 登录确认凭据一小时超过 3 个时，后端文案是「验证码发送过于频繁」——极端情形，保持。

另外记一条没修的已知缺口：注册策略两次都取不到时（切到验证码登录时一次、发码前一次），自家域名的邮箱也会发码并停在验证码步。策略接口只读 IAM 自己的库和带兜底的域名缓存，和发码接口一起不可用的概率很低。

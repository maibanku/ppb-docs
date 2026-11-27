# 自家邮箱注册与登录即注册 · IAM 后端 实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在 service-iam 里落地注册策略（开关进字典）、邀请码、自家邮箱注册、验证码登录与登录即注册，以及配套的管理面接口。

**Architecture:** 沿用 IAM 现有的分层：GORM 仓储 → 服务层 → 两种面（匿名 HTTP 面 `/iam/api/v1/*`；Kitex RPC 面）。新功能各起小仓储，不往 50 个方法的 `AccountRepo` 里加。注册门禁放在服务层，五条建号来路都过它。邮箱系统和聊天系统通过端口接入，本计划用假实现和 `httptest` 测，真实对接在后面的计划里。

**Tech Stack:** Go 1.26、GORM（内存 SQLite 测试 / MySQL 目标态）、golang-migrate、Kitex v0.16.3 桩（contracts-iam 旁挂模块）、buf 1.74.0 + protoc-gen-go v1.34.2。

**Spec:** `ppb-docs/iam/tech/自家邮箱注册与登录即注册设计.md`（v0.3，已批准）

## 全局约束

- 工作区是 ppb-iam 的隔离检出：`/Users/pipi-ban/Desktop/code/vscode/ppb-iam-ws/signup-own-mailbox`，分支 `feat/signup-own-mailbox`，从 `main`（`b5eca6a`）拉出。下文路径都相对这个检出的根。**不要在 `vscode/ppb-iam` 主检出里改代码**：那是别的会话在用的工作区。
- Go 工具链：`export PATH=/Users/pipi-ban/sdk/go1.26.0/bin:/Users/pipi-ban/go/bin:$PATH`、`GOWORK=off`、`GOPRIVATE='github.com/maibanku/*,github.com/ppbchat/*'`、`GOPROXY=https://goproxy.cn,direct`。生成的工具在 `$HOME/go/bin`（`kitex`、`buf`、`protoc-gen-go`、`protoc-gen-go-grpc`）。
- 每个任务的收尾检查，在 `service-iam/` 下：`go build ./... && go vet ./... && go test ./... -timeout 600s`。基线是 20 个包 ok、0 失败。**`go test` 必须带 `-timeout`**：本机 Go 1.26 里 HTTP 处理协程的空指针不被 recover，会挂死。
- Kitex 的测试不能用 bufconn，要用真实的 `127.0.0.1:0`；走 HTTP 面回环的测试要设 `PPB_INTERNAL_RPC_TOKEN`。
- 表结构按现行代码口径：模型嵌 `shared.BaseModel`（主键 + 三个公共列），**不加 `*_biz_key`、不加 `deleted_time`**。列名至少两个单词的 snake_case。
- 新增错误码（HTTP 文案 / gRPC code）：
  - `IAM-1008` 注册暂未开放，需要邀请码 / `PermissionDenied`
  - `IAM-1009` 邀请码无效或已失效 / `InvalidArgument`
  - `IAM-1010` 邮箱域名不在开放名单 / `PermissionDenied`
  - `IAM-1011` 这个邮箱地址不能用 / `AlreadyExists`
  - `IAM-1012` 邮箱服务暂时不可用，请稍后再试 / `Unavailable`
  - `IAM-1013` 自家域名的邮箱请从「创建账号」入口注册 / `FailedPrecondition`
  - `IAM-1014` 登录确认已失效，请重新获取验证码 / `InvalidArgument`
- 审计动作码：`iam.platform.setting.updated`、`iam.register_invite.issued`、`iam.register_invite.revoked`、`iam.mailbox_open_request.cancelled`、`iam.user.registered`（带 `channel`）、`iam.user.login`（验证码登录带 `method: "email_code"`）。
- 设置键（字典里登记的键）：`register.enabled`（值 `true`/`false`，没有这一行或值不是 `false` 都算开）、`register.email_domain_whitelist`（逗号分隔的小写域名，空是不限）。
- 邮箱系统内部接口的约定（邮箱系统那份计划照此实现）：请求头 `X-PPB-Internal-Token: <PPB_INTERNAL_RPC_TOKEN>`，JSON 体，用户标识用十进制字符串。
  - `GET /internal/v1/mail/domains` → `{"domains":["ppb-mail.com"]}`
  - `POST /internal/v1/mail/addresses/check`，体 `{"address":"a@ppb-mail.com"}` → `{"available":true}` 或 `{"available":false,"reason":"…"}`
  - `POST /internal/v1/mail/accounts`，体 `{"user_id":"123","address":"a@ppb-mail.com"}` → `{"status":"opened"}`
- 提交用 conventional commits，中文标题，末尾一行 `Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>`。只提交，不推送，不合并。

## Review Focus

1. **开关在填表过程中被关掉。** 提交那一刻必须按「关」处理，不能只信页面拿到的策略。→ 任务 2 `TestGateClosedEvaluatedAtSubmit`。
2. **地址在「检查可用」和「提交」之间被别人占了。** 提交要再核对一次，核对不过就不建号。→ 任务 5 `TestRegisterOwnMailboxRechecksAddressAtSubmit`。
3. **用验证码登录接口探账号、或绕过邀请码。** 工号、自家域名、没注册的邮箱一律回成功；新账号在开关关闭时拿不到会话。→ 任务 6 的三个 `TestLoginCode…` 用例。
4. **邀请码或登录确认被重放。** 同一个邀请码第二次核销、同一个 `signup_token` 第二次建号都要被拒，且不留半截账号。→ 任务 3 `TestValidateActiveSingleUse`、任务 6 `TestSignupTokenSingleUse`。
5. **辅助邮箱填成自家域名的地址。** 自家邮箱要登录平台才看得到，把找回密码的验证码寄进去是死胡同；发码之前就拒掉（`ErrInvalidInput`，不区分原因，不暴露任何账号是否已注册）。→ 任务 5 `TestRegisterOwnMailboxRejectsOwnDomainRecoveryEmail`。

---

### Task 1: 全局设置表 `user_setting`（开关进字典）

把《字段字典》里定义了但从没建出来的全局设置表落地，注册开关和域名白名单是最早的两个键。

**Files:**
- Create: `service-iam/internal/setting/model/setting_model.go`
- Create: `service-iam/internal/setting/setting_repo.go`
- Create: `service-iam/internal/setting/setting_service.go`
- Create: `service-iam/internal/setting/setting_repo_test.go`
- Create: `service-iam/internal/setting/setting_service_test.go`
- Create: `service-iam/internal/dbmigrate/migrations/000004_user_setting.up.sql`
- Create: `service-iam/internal/dbmigrate/migrations/000004_user_setting.down.sql`
- Modify: `service-iam/internal/dbmigrate/migrate.go`（`migrateOrder`、`schemaChecks`）
- Modify: `service-iam/internal/dbmigrate/migrate_test.go`

**Interfaces:**
- Produces:
  - `settingmodel.UserSetting`：表名 `user_setting`；`SettingKey string`（列 `setting_key`，`size:128`，`uniqueIndex:uk_user_setting_setting_key`）、`SettingValue *string`（列 `setting_value`，`size:4096`）。
  - `setting.KeyRegisterEnabled`、`setting.KeyRegisterEmailWhitelist`（`string` 常量，值见全局约束）。
  - `setting.ErrKeyInvalid`、`setting.ErrValueInvalid`、`setting.ErrValueTooLong`（`error`）。
  - `setting.Repo` 接口：`Get(key string) (*settingmodel.UserSetting, error)`（未命中回 `gorm.ErrRecordNotFound`）；`UpsertWithAudit(key string, value *string, ev *audit.AuditEvent) error`（一个事务；`value == nil` 表示删掉该键的行。**物理删除**：`setting_key` 上有唯一键，留一条软删行会挡住以后再写这个键；改动历史在审计表里）。
  - `setting.NewService(repo Repo, now func() time.Time) *Service`
  - `(*Service).RegisterEnabled() bool`、`(*Service).RegisterEmailWhitelist() []string`、`(*Service).Get(key string) (string, error)`、`(*Service).Set(actor, key, value string) error`、`(*Service).Keys() []string`、`(*Service).ListActive() ([]settingmodel.UserSetting, error)`

- [ ] **Step 1: 写失败的仓储测试**

照 `internal/preference/preference_repo_test.go` 的搭法（`db.Open(":memory:")` 加 `dbmigrate.Migrate`）。`TestSettingRepoUpsertInsertUpdateSoftDelete`：插入 `register.enabled=false` 后 `Get` 读到 `false`；再 `UpsertWithAudit(…, "true", audit.BuildAudit("iam.platform.setting.updated", "1", "success", "platform_setting", "register.enabled"))` 后读到 `true` 且 `audit_events` 多一行；`value` 传 `nil` 后 `Get` 回 `gorm.ErrRecordNotFound`。

- [ ] **Step 2: 写失败的服务测试和迁移测试**

```go
func TestSettingDefaults_OpenAndUnrestricted(t *testing.T) // 空表：RegisterEnabled()==true，RegisterEmailWhitelist() 为空
func TestSettingRegisterEnabledOnlyFalseCloses(t *testing.T)  // "false"→false；"TRUE"、"0"、"no" → true
func TestSettingWhitelistNormalized(t *testing.T)              // " QQ.com, gmail. com ,,Gmail.COM" → {"qq.com","gmail.com"}
func TestSettingSetRejectsBadInput(t *testing.T)               // 未知键→ErrKeyInvalid；enabled="maybe"→ErrValueInvalid；白名单 "qq"→ErrValueInvalid；值长 513→ErrValueTooLong
func TestSettingSetEmptyValueRestoresDefault(t *testing.T)      // 设成 false 再设成 ""：开关回到开；审计表两行
func TestMigrateMemorySQLite_HasUserSetting(t *testing.T)      // Migrate 后 VerifySchema 通过；同键插两行报唯一键错误
```

- [ ] **Step 3: 跑测试确认失败**

Run: `go test ./internal/setting/ ./internal/dbmigrate/ -count=1 -timeout 120s`
Expected: FAIL，编译错误「undefined: settingmodel」之类。

- [ ] **Step 4: 实现模型、仓储、服务**

服务层的校验规则：键必须在白名单里；值最长 512；`register.enabled` 只接受 `true`、`false`（不分大小写）；白名单每一项转小写、去空白、去重，且匹配 `^[a-z0-9]([a-z0-9-]*[a-z0-9])?(\.[a-z0-9]([a-z0-9-]*[a-z0-9])?)+$`。`Set` 在一个事务里写值和审计，审计动作码 `iam.platform.setting.updated`，details `{"key":…,"value":…}`。

- [ ] **Step 5: 登记迁移和结构校验**

`migrateOrder` 在 `&preferencemodel.UserPreference{}` 后面加 `&settingmodel.UserSetting{}`；`schemaChecks` 加一项，列 `SettingKey`、`SettingValue`，索引 `uk_user_setting_setting_key`。MySQL 增量脚本的写法照 `000001_baseline.up.sql` 里 `user_preference` 那一段（列类型、时间精度、排序规则一致），`down` 是 `DROP TABLE IF EXISTS user_setting;`。

- [ ] **Step 6: 跑测试确认通过，再跑全量**

Run: `go test ./internal/setting/ ./internal/dbmigrate/ -count=1 -timeout 120s`，然后全局约束里的全量命令。
Expected: PASS；全量 20 个包 ok。

- [ ] **Step 7: Commit**

```bash
git add service-iam/internal/setting service-iam/internal/dbmigrate
git commit -m "feat(iam): 全局设置表 user_setting 与注册开关、域名白名单两个键"
```

---

### Task 2: 注册门禁

把开关、白名单、自家域名、邀请码的判定放进 `AccountService`，现有的发码和注册都过它。行为缺省不变：没装门禁时等于全开、不限。

**Files:**
- Create: `service-iam/internal/account/service/account_gate.go`
- Create: `service-iam/internal/account/service/account_gate_test.go`
- Modify: `service-iam/internal/account/service/account_register.go`（`IssueRegisterCode`、`RegisterWithCode`、`RegisterRows` 的使用）
- Modify: `service-iam/internal/user/repo/user_repo.go`（`RegisterRows` 加 `ExtraTx`）
- Modify: `service-iam/internal/transport/iam/iam_kitex.go`（`RegisterWithCode` 透传新字段；`mapErr` 加新码）
- Modify: `service-iam/internal/transport/iam/iam_http.go`（`mapHTTPError` 加新码）
- Modify: `service-iam/internal/federation/login.go`（开关关闭时不建新号）

**Interfaces:**
- Consumes: 任务 1 的 `(*setting.Service).RegisterEnabled()`、`RegisterEmailWhitelist()`。
- Produces:
  - 错误：`account.ErrRegisterClosed`（IAM-1008）、`account.ErrInviteInvalid`（IAM-1009）、`account.ErrEmailDomainNotAllowed`（IAM-1010）、`account.ErrOwnDomainNeedsMailboxSignup`（IAM-1013）。
  - `account.RegisterGate` 接口：`RegisterEnabled() bool`；`RegisterEmailWhitelist() []string`；`OwnMailDomains() ([]string, error)`（小写）。
  - `account.InviteGate` 接口：`ValidateForSignup(code, email string) (inviteID uint64, err error)`。
  - `(*AccountService).SetRegisterGate(gate RegisterGate, invites InviteGate)`。两个参数都可以是 `nil`。
  - `(*AccountService).RegisterOpen() bool`
  - `(*AccountService).CheckRegisterGate(email, inviteCode string, viaOrgInvitation bool) (inviteID uint64, err error)`
  - `account.RegisterOptions{Email, Password, Code, Nickname, InviteCode string; ViaOrgInvitation bool}`
  - `(*AccountService).RegisterWithCodeOpts(opts RegisterOptions) (userID uint64, err error)`。原来的 `RegisterWithCode(rawEmail, password, code, nickname)` 保留，改成调它。
  - `userrepo.RegisterRows.ExtraTx func(tx *gorm.DB, userID uint64) error`：`RegisterTx` 在写入各行之后、提交之前调用。
  - `(*AccountService).RegisterWithCodeOpts` 的审计 `iam.user.registered` 带 details `{"identity_type":"email","identity_value":…,"channel":"email_code"}`，有邀请码时再加 `"invite_id"`。

**门禁的规则**（`CheckRegisterGate`，按顺序）：
1. `viaOrgInvitation` 为真：直接放行（返回 `0, nil`）。
2. 取邮箱域名（最后一个 `@` 之后，转小写）。向门禁取自家域名；**取失败按「没有自家域名」处理**，不因此拒绝。
3. 域名是自家域名：`ErrOwnDomainNeedsMailboxSignup`。
4. 白名单不为空且域名不在其中：`ErrEmailDomainNotAllowed`。
5. 开关是开的：返回 `0, nil`。
6. 没给邀请码：`ErrRegisterClosed`。给了：`ValidateForSignup` 出错回 `ErrInviteInvalid`，否则返回邀请码编号。

`IssueRegisterCode` 只做第 2 到第 4 步（发码时不查开关）。核销邀请码发生在建号事务里（`ExtraTx` 里调任务 3 的 `ConsumeTx`），挑战校验不过时不核销。

**Interfaces（RPC 面）:** `iam_kitex.go` 的 `RegisterWithCode` 把 `req.GetViaOrgInvitation()` 传进去（proto 字段在任务 9 加；本任务先传 `false`，任务 9 改）。

- [ ] **Step 1: 写失败的测试**

测试里用两个假对象：`fakeGate{open bool, whitelist []string, own []string, ownErr error}` 和 `fakeInvites{valid map[string]uint64; consumed []uint64}`（`ValidateForSignup` 命中 `valid` 时登记编号，`ExtraTx` 里对 `consumed` 去重追加）。

```go
func TestGateDefaultsOpenUnrestricted(t *testing.T)            // 不装门禁：注册成功，行为同今天
func TestGateClosedWithoutInviteRejects(t *testing.T)         // ErrRegisterClosed；user 表没有新行
func TestGateClosedWithValidInviteRegisters(t *testing.T)      // 注册成功；fakeInvites.consumed == []uint64{7}
func TestGateClosedWithBadInviteKeepsChallenge(t *testing.T)   // ErrInviteInvalid；没有用户；同一个验证码换对的邀请码还能注册成功
func TestGateClosedEvaluatedAtSubmit(t *testing.T)             // 发码时开关是开的；发完把 fakeGate.open 改成 false；不带邀请码注册 → ErrRegisterClosed
func TestGateWhitelistBlocksOtherDomains(t *testing.T)         // 白名单 {"qq.com"}：a@gmail.com → ErrEmailDomainNotAllowed；a@qq.com 通过
func TestGateOwnDomainRejectedOnEmailCodePaths(t *testing.T)   // 自家 {"ppb-mail.com"}：IssueRegisterCode 和 RegisterWithCodeOpts 对 a@ppb-mail.com 都回 ErrOwnDomainNeedsMailboxSignup，假邮箱没收到验证码
func TestGateViaOrgInvitationSkipsGate(t *testing.T)           // 开关关、白名单只有 qq.com；ViaOrgInvitation=true，a@gmail.com 注册成功
func TestGateOwnDomainLookupFailureAllowsExternalMail(t *testing.T) // OwnMailDomains 回错误；外部邮箱照常注册
```

- [ ] **Step 2: 跑测试确认失败**

Run: `go test ./internal/account/service/ -run 'TestGate' -count=1 -timeout 120s`
Expected: FAIL，编译错误。

- [ ] **Step 3: 实现门禁、选项和错误映射**

`mapHTTPError` 和 `mapErr` 各加四个分支（码和文案见全局约束）。第三方登录开户：`federation` 的建号入口在开关关闭时返回它已有的「不允许首次开户」错误（和 `AllowRegistration=false` 时同一个）。

- [ ] **Step 4: 跑测试确认通过，再跑全量**

Run: 全局约束里的全量命令。
Expected: PASS；20 个包 ok。

- [ ] **Step 5: Commit**

```bash
git add service-iam/internal/account service-iam/internal/user/repo/user_repo.go service-iam/internal/transport/iam/iam_kitex.go service-iam/internal/transport/iam/iam_http.go service-iam/internal/federation
git commit -m "feat(iam): 注册门禁进服务层——开关、域名白名单、自家域名、邀请码"
```

---

### Task 3: 邀请码

**Files:**
- Create: `service-iam/internal/registerinvite/model/invite_model.go`
- Create: `service-iam/internal/registerinvite/invite_code.go`
- Create: `service-iam/internal/registerinvite/invite_repo.go`
- Create: `service-iam/internal/registerinvite/invite_service.go`
- Create: `service-iam/internal/registerinvite/invite_service_test.go`
- Create: `service-iam/internal/dbmigrate/migrations/000005_register_invites.up.sql`、`.down.sql`
- Modify: `service-iam/internal/dbmigrate/migrate.go`、`migrate_test.go`

**Interfaces:**
- Produces:
  - `invitemodel.RegisterInvite`：表名 `register_invites`。列：`register_invite_id`、三个公共列、`invite_code_digest`（`size:128`，`uniqueIndex:uk_register_invites_code_digest`）、`invite_status`（1 有效 / 2 已撤销 / 3 已用完）、`max_use_count`、`used_count`、`expires_at`（可空）、`bound_email`（可空，`size:254`）、`creator_admin_id`、`remark`（可空，`size:255`）。
  - `registerinvite.NormalizeCode(raw string) (string, error)`：去掉连字符和空白、转大写；不是 12 位、或含字母表 `ABCDEFGHJKMNPQRSTUVWXYZ23456789` 之外的字符，回错。
  - `registerinvite.NewService(repo Repo, hmacSecret string, now func() time.Time) *Service`。`*Service` 实现任务 2 的 `account.InviteGate`。
  - `registerinvite.IssueInput{Count int; MaxUses int32; ValidFor time.Duration; BoundEmail string; Remark string; CreatorAdminID uint64}`
  - `(*Service).Issue(in IssueInput) (codes []string, items []invitemodel.RegisterInvite, err error)`：明文码只在这里出现一次。
  - `(*Service).ValidateForSignup(code, email string) (uint64, error)`、`(*Service).Revoke(id uint64) error`、`(*Service).List(status *int8, afterID uint64, limit int) ([]invitemodel.RegisterInvite, error)`、`(*Service).ConsumeTx(tx *gorm.DB, id uint64) error`。
  - 常量：`DefaultMaxUses int32 = 1`、`DefaultTTL = 7 * 24 * time.Hour`、`MaxBatch = 100`、`MaxUsesLimit int32 = 1000`、`MaxTTL = 90 * 24 * time.Hour`、`guessLimit = 5`、`guessWindow = 10 * time.Minute`。
- 摘要算法：`shared.HMACDigest(secret, "register-invite", 规范化后的码)`。库里不存明文。
- `ConsumeTx` 是一条带条件的更新：`used_count + 1`，条件含 `invite_status = 1`、`used_count < max_use_count`、没过期；用完置状态 3；影响行数不是 1 就回 `ErrInviteInvalid`。
- 猜码限制：进程内计数，按邮箱记；`guessWindow` 内连续错 `guessLimit` 次后，即使码对也回错。核销成功或窗口过去清零。

- [ ] **Step 1: 写失败的测试**

```go
func TestNormalizeCode(t *testing.T)                         // "abcd-efgh-jkmn"→"ABCDEFGHJKMN"；11 位→错；含 O→错
func TestIssueStoresDigestNotPlaintext(t *testing.T)         // 每个明文码规范化后算摘要，等于库里对应行；过期时间 = now + ValidFor
func TestValidateActiveSingleUse(t *testing.T)               // 校验通过；ConsumeTx 成功；第二次 ConsumeTx → ErrInviteInvalid，状态为「已用完」
func TestValidateRejectsExpiredRevokedAndBoundElsewhere(t *testing.T)
func TestValidateGuessLimitFires(t *testing.T)               // 同一邮箱连错 5 次；第 6 次用正确的码也被拒；换个邮箱用正确的码能过
func TestIssueRejectsOutOfRangeInput(t *testing.T)           // Count 0 或 101、MaxUses 1001、ValidFor 91 天、BoundEmail 不是邮箱
```

- [ ] **Step 2: 跑测试确认失败**

Run: `go test ./internal/registerinvite/ -count=1 -timeout 120s`
Expected: FAIL，目录不存在。

- [ ] **Step 3: 实现模型、仓储、服务**

签发时先生成再插库；撞唯一键就重新生成（最多重试 3 次）。签发和撤销各记一条审计（`iam.register_invite.issued` 的 details 带 `count`、`max_uses`、`expires`；`iam.register_invite.revoked` 的 target 是邀请码编号）。

- [ ] **Step 4: 登记迁移和结构校验**

同任务 1 的做法：`migrateOrder`、`schemaChecks`（列 `CodeDigest`、`InviteStatus`、`UsedCount`；索引 `uk_register_invites_code_digest`）、`000005` 的 up 和 down。

- [ ] **Step 5: 跑测试确认通过，再跑全量**

- [ ] **Step 6: Commit**

```bash
git add service-iam/internal/registerinvite service-iam/internal/dbmigrate
git commit -m "feat(iam): 注册邀请码——签发、校验、事务内核销、猜码限制"
```

---

### Task 4: 邮箱开通记录和用户资料新列

**Files:**
- Create: `service-iam/internal/mailboxrequest/model/request_model.go`
- Create: `service-iam/internal/mailboxrequest/request_repo.go`
- Create: `service-iam/internal/mailboxrequest/request_repo_test.go`
- Modify: `service-iam/internal/user/model/user_profile_model.go`
- Create: `service-iam/internal/dbmigrate/migrations/000006_mailbox_open_requests_and_profile.up.sql`、`.down.sql`
- Modify: `service-iam/internal/dbmigrate/migrate.go`、`migrate_test.go`

**Interfaces:**
- Produces:
  - `mailboxrequest.MailboxOpenRequest`：表名 `mailbox_open_requests`。列：`mailbox_open_request_id`、三个公共列、`user_id`（`uniqueIndex:uk_mailbox_open_requests_user_id`）、`local_part`（`size:64`）、`domain_name`（`size:253`）、`request_state`（1 待开通 / 2 已开通 / 3 已取消）、`requested_at`、`opened_at`（可空）、`last_failure`（可空，`size:255`）、`attempt_count`。状态常量 `StatePending`、`StateOpened`、`StateCancelled`。
  - `mailboxrequest.Repo` 接口：
    - `Create(req *mailboxrequest.MailboxOpenRequest) error`
    - `GetByUserID(userID uint64) (*mailboxrequest.MailboxOpenRequest, error)`
    - `MarkOpened(userID uint64, now time.Time) error`（只有待开通的能改成已开通）
    - `RecordAttempt(userID uint64, now time.Time, failure string) error`（`attempt_count + 1`，写 `last_failure`）
    - `ListPending(afterID uint64, limit int) ([]mailboxrequest.MailboxOpenRequest, error)`（按 `requested_at` 升序）
    - `List(state *int8, afterID uint64, limit int) ([]mailboxrequest.MailboxOpenRequest, error)`
    - `Cancel(id uint64, now time.Time) error`（只有待开通的能取消）
  - `mailboxrequest.NewRepo(db *gorm.DB) Repo`
  - `usermodel.UserProfile` 加三个字段：`RecoveryEmail *string`（列 `recovery_email`，`size:254`）、`RecoveryEmailVerifiedAt *time.Time`（列 `recovery_email_verified_at`）、`DefaultOrgJoinState int8`（列 `default_org_join_state`，`not null;default:0`）。
  - 状态常量：`usermodel.DefaultOrgJoinNone int8 = 0`（不适用：管理员开的号、组织邀请进来的号）、`DefaultOrgJoinPending = 1`（自助注册出来的，待落位）、`DefaultOrgJoinJoined = 2`（已落位）。**只凭一个时间列区分不出「待办」和「不适用」**，所以用状态列：钩子只对「待落位」的人补位，不会把管理员开的号顺手拉进默认组织。

- [ ] **Step 1: 写失败的测试**

```go
func TestRequestRepoLifecycle(t *testing.T)   // Create→GetByUserID 读到待开通；RecordAttempt 后 attempt_count=1 且 last_failure 有值；MarkOpened 后状态为已开通、opened_at 非空；再 MarkOpened 或 Cancel 都回 ErrNotPending
func TestRequestRepoListPendingOrder(t *testing.T) // 三条待开通按 requested_at 升序；已开通的不出现；分页 afterID 生效
func TestMigrateMemorySQLite_ProfileNewColumns(t *testing.T) // VerifySchema 通过；建一行用户资料后三列可读可写
```

- [ ] **Step 2: 跑测试确认失败**

Run: `go test ./internal/mailboxrequest/ ./internal/dbmigrate/ -count=1 -timeout 120s`

- [ ] **Step 3: 实现模型和仓储；登记迁移和结构校验**

MySQL 脚本两段：建 `mailbox_open_requests` 表；`ALTER TABLE user_setting` 不涉及——这里是 `ALTER TABLE user_profile ADD COLUMN recovery_email …, ADD COLUMN recovery_email_verified_at …, ADD COLUMN default_org_join_state …`。`down` 先删列再删表。`schemaChecks`：新表的列 `LocalPart`、`DomainName`、`RequestState`，索引 `uk_mailbox_open_requests_user_id`；`UserProfile` 那一项的列里加三个新字段。

- [ ] **Step 4: 跑测试确认通过，再跑全量**

- [ ] **Step 5: Commit**

```bash
git add service-iam/internal/mailboxrequest service-iam/internal/user/model/user_profile_model.go service-iam/internal/dbmigrate
git commit -m "feat(iam): 邮箱开通记录表与用户资料的辅助邮箱、默认组织落位状态列"
```

---

### Task 5: 自家邮箱注册的服务与邮箱系统客户端

**Files:**
- Create: `service-iam/internal/account/service/account_own_mailbox.go`
- Create: `service-iam/internal/account/service/account_own_mailbox_test.go`
- Create: `service-iam/internal/signup/ports.go`
- Create: `service-iam/internal/signup/signup_service.go`
- Create: `service-iam/internal/signup/signup_service_test.go`
- Create: `service-iam/internal/signup/mailclient.go`
- Create: `service-iam/internal/signup/mailclient_test.go`
- Create: `service-iam/internal/signup/domain_cache.go`
- Create: `service-iam/internal/signup/domain_cache_test.go`
- Modify: `service-iam/internal/user/repo/user_registration_repo.go`（`ProvisionRows` 加 `ExtraTx`）
- Modify: `service-iam/internal/transport/iam/iam_http.go`、`iam_kitex.go`（错误映射加 IAM-1011、IAM-1012）

**Interfaces:**
- Consumes: 任务 1 到 4 的全部产出。
- Produces:
  - 账号层（`account` 包）：
    - `account.ErrMailAddressUnavailable`（IAM-1011）、`account.ErrMailSystemUnavailable`（IAM-1012）。
    - `account.OwnMailboxRegistration{Nickname, Email, Password string; OnUserCreated func(tx *gorm.DB, userID uint64) error}`
    - `(*AccountService).RegisterOwnMailbox(in OwnMailboxRegistration) (userID uint64, err error)`：不带挑战的建号事务。邮箱身份直接记为已验证；建密码凭证；审计 `iam.user.registered` 的 details 带 `channel: "own_mailbox"`；`OnUserCreated` 在事务里、各行写完之后调用。
    - `(*AccountService).IssueRecoveryEmailCode(recoveryEmail, loginEmail string) error`：验证码用途 `credentialmodel.ChallengePurposeRecoveryEmail`（`= 7`），摘要前缀 `"recovery-email"`，作用域绑 `loginEmail`。
    - `(*AccountService).CheckRecoveryEmailCode(recoveryEmail, loginEmail, code string) (challengeID uint64, err error)`：只核不消费。
    - `userrepo.ProvisionRows.ExtraTx`：同任务 2 的 `RegisterRows.ExtraTx`。
  - 端口（`signup` 包）：
    ```go
    type MailboxGateway interface {
        OwnDomains(ctx context.Context) ([]string, error)
        CheckAddress(ctx context.Context, address string) error // 可用回 nil；占用回 account.ErrMailAddressUnavailable；联系不上回 account.ErrMailSystemUnavailable
        EnsureMailbox(ctx context.Context, userID uint64, address string) error
    }
    type OrgJoiner interface {
        JoinDefaultOrgIfNeverMember(ctx context.Context, userID uint64, nickname string) error
    }
    ```
  - `signup.NewService(accounts AccountGateway, requests mailboxrequest.Repo, invites InviteConsumer, mail MailboxGateway, org OrgJoiner, profiles ProfileReader, now func() time.Time) *Service`。`AccountGateway`、`InviteConsumer`、`ProfileReader` 是 `signup` 包里定义的最小接口，由 `*account.AccountService`、`*registerinvite.Service`、`*userrepo.AccountRepoGorm` 满足。
  - `signup.OwnMailboxInput{Nickname, LocalPart, Domain, Password, InviteCode, RecoveryEmail, RecoveryCode string}`、`signup.Result{UserID, SecurityVersion uint64; Nickname string; MailboxState int8}`。
  - `(*Service).RegisterOwnMailbox(ctx, in OwnMailboxInput) (*Result, error)`、`(*Service).Policy(ctx) (Policy, error)`、`(*Service).CheckAddress(ctx, localPart, domain string) error`。
  - 没有定时重试：设计 5.2 / 5.3 定的是邮箱系统的对账每一轮来 IAM 取「待开通」的记录（任务 9 的两个内部接口），IAM 这边不另起补办组件。
  - `signup.Policy{RegisterOpen, RequireInvite bool; OwnDomains []string}`。
  - `signup.NewMailClient(addr, token string) *MailClient`，`*MailClient` 实现 `MailboxGateway`。`addr` 是 `host:port`；为空时三个方法都回 `account.ErrMailSystemUnavailable`。每个请求超时 2 秒。
  - `signup.NewDomainCache(g MailboxGateway, now func() time.Time) *DomainCache`，`*DomainCache` 实现 `OwnDomains`：每 60 秒向邮箱系统取一次；取失败时回上一次成功的列表且不报错；从没成功过回空列表。
  - `signup.NewOwnDomainsGate(settings *setting.Service, domains *DomainCache) account.RegisterGate`：把设置服务和域名缓存拼成任务 2 的 `RegisterGate`。

**`RegisterOwnMailbox` 的顺序**（设计 5.2）：
1. 账号名和域名校验：域必须在自家域名里，否则 `account.ErrInvalidInput`。
2. 门禁：`accounts.CheckRegisterGate(email, in.InviteCode, false)`。
3. 问邮箱系统这个地址能不能用：先查库里的「已开通 / 已取消」记录防重放，再调 `mail.CheckAddress`。不可用或联系不上就回对应错误，到这一步为止没有写过任何东西。
4. 辅助邮箱：填了的话，域名不能是自家域名（`account.ErrInvalidInput`，发码之前就拒），然后核验证码。它是不是别人的登录邮箱不管：一个人拿自己的工作邮箱给第二个账号当辅助邮箱是正当的，拿这个去拒反而多出一个不用控制邮箱就能探「某邮箱注册过没有」的口子。
5. 调 `accounts.RegisterOwnMailbox`，`OnUserCreated` 里做四件事：核销邀请码（门禁返回了编号时）；把辅助邮箱和验证时间写到资料行；建一条「待开通」的邮箱开通记录。
6. 调 `mail.EnsureMailbox`：成功把记录改成「已开通」；失败记一次尝试和失败原因，不回滚账号。
7. 资料的 `default_org_join_state` 在建号事务里就写「待落位」；调 `org.JoinDefaultOrgIfNeverMember`（`org` 为 nil 时跳过）：成功改成「已落位」；失败不回滚、也不报错，留给成员登录时的钩子（任务 8）。

- [ ] **Step 1: 写失败的邮箱客户端测试**

用 `httptest.NewServer` 起一个假邮箱服务，断言请求头 `X-PPB-Internal-Token` 和请求体。

```go
func TestMailClientOwnDomains(t *testing.T)
func TestMailClientCheckAddressAvailableAndTaken(t *testing.T) // {"available":false} → ErrMailAddressUnavailable
func TestMailClientUnreachableIsMailSystemUnavailable(t *testing.T) // 服务关掉、回 500、回不是 JSON，三种都是 ErrMailSystemUnavailable
func TestMailClientEnsureMailboxSendsUserIDAsDecimalString(t *testing.T)
func TestMailClientEmptyAddrUnavailable(t *testing.T)
func TestDomainCacheFallsBackToLastKnown(t *testing.T)        // 第一次成功；之后失败两次仍回第一次的列表；过了 60 秒再取
```

- [ ] **Step 2: 写失败的注册服务测试**

假对象：`fakeMail`（记录调用顺序和每次的结果）、`fakeOrg`、`fakeInvites`；账号和仓储用内存 SQLite 的真实现。

```go
func TestRegisterOwnMailboxHappyPath(t *testing.T)              // 用户、已验证的邮箱身份、密码凭证都在；记录为已开通；审计 details 的 channel 是 own_mailbox
func TestRegisterOwnMailboxRejectsForeignDomain(t *testing.T)    // 域不在自家域名 → ErrInvalidInput；fakeMail 一次都没被调
func TestRegisterOwnMailboxRechecksAddressAtSubmit(t *testing.T) // fakeMail.CheckAddress 第一次成功、第二次回占用；第二次调用后的注册 → ErrMailAddressUnavailable；没有用户、没有记录
func TestRegisterOwnMailboxMailUnreachableCreatesNothing(t *testing.T)
func TestRegisterOwnMailboxEnsureFailureLeavesPending(t *testing.T) // 账号建成；记录待开通、attempt_count=1、last_failure 有值；Result.MailboxState 是待开通
func TestRegisterOwnMailboxClosedRequiresInvite(t *testing.T)     // 开关关：不带邀请码 → ErrRegisterClosed，fakeMail 没被调；带有效邀请码成功且邀请码被核销
func TestRegisterOwnMailboxRejectsOwnDomainRecoveryEmail(t *testing.T) // 自家域名的辅助邮箱：ErrInvalidInput，假邮箱没收到验证码，没有用户
func TestRegisterOwnMailboxRecoveryCodeVerifiedAndStored(t *testing.T) // 验证码对：资料里辅助邮箱和验证时间都有；验证码错：ErrChallengeInvalid，没有用户
func TestRegisterOwnMailboxJoinsDefaultOrgOrStaysPending(t *testing.T)  // fakeOrg 成功：default_org_join_state 是「已落位」；fakeOrg 失败：账号照样建成，状态是「待落位」
```

- [ ] **Step 3: 跑测试确认失败**

Run: `go test ./internal/signup/ ./internal/account/service/ -run 'MailClient|DomainCache|RegisterOwnMailbox|RecoveryEmail' -count=1 -timeout 180s`

- [ ] **Step 4: 实现 `account_own_mailbox.go`、`ports.go`、`signup_service.go`、`mailclient.go`、`domain_cache.go`**

邮箱客户端的三个方法对应全局约束里的三个内部接口。`CheckAddress` 只认 `200` 加 `available: true`。

- [ ] **Step 5: 跑测试确认通过，再跑全量**

- [ ] **Step 6: Commit**

```bash
git add service-iam/internal/signup service-iam/internal/account service-iam/internal/user/repo/user_registration_repo.go service-iam/internal/transport/iam/iam_http.go service-iam/internal/transport/iam/iam_kitex.go
git commit -m "feat(iam): 自家邮箱注册服务与邮箱系统内部客户端"
```

---

### Task 6: 验证码登录、登录即注册、匿名接口

**Files:**
- Create: `service-iam/internal/account/service/account_code_login.go`
- Create: `service-iam/internal/account/service/account_code_login_test.go`
- Create: `service-iam/internal/transport/iam/signup_http.go`
- Create: `service-iam/internal/transport/iam/signup_http_test.go`
- Modify: `service-iam/internal/credential/model/identity_model.go`（加 `ChallengePurposeSignupToken int8 = 6`）
- Modify: `service-iam/internal/transport/iam/iam_http.go`（从 `handleLogin` 抽出建会话的几步；错误映射加 IAM-1014）
- Modify: `service-iam/internal/user/repo/user_repo.go`（`ProvisionRows` 允许没有密码凭证；审计带 details）

**Interfaces:**
- Produces（账号层）:
  - `account.LoginCodeResult{UserID, SecurityVersion uint64; SignupToken string}`。
  - `(*AccountService).IssueLoginCode(rawEmail string) error`：没有 `@`、或是自家域名的地址，回 `nil` 但不发码（不泄露）。
  - `(*AccountService).VerifyLoginCode(rawEmail, code string) (*LoginCodeResult, error)`：核销一个用途为 `ChallengePurposeLogin`（`= 2`，已定义、未使用）、前缀 `"login"` 的挑战。
    - 账号已有且正常：`UserID`、`SecurityVersion` 有值。
    - 账号被停用或身份不可用：`ErrInvalidCredentials`。
    - 没有账号、开关开着：当场建号（没有密码凭证，昵称取邮箱 `@` 前面那段），审计 `channel: "login_code"`。
    - 没有账号、开关关着：建一行用途为 `ChallengePurposeSignupToken`、前缀 `"signup-token"`、10 分钟有效、只能试 1 次的挑战，把随机串当 `SignupToken` 返回。
  - `(*AccountService).RegisterByLoginCode(rawEmail, signupToken, inviteCode, nickname string) (uint64, error)`：核 `signup_token` 挑战；同一个事务里核销挑战、建号（没有密码凭证）、核销邀请码。
  - `account.ErrSignupTokenInvalid`（IAM-1014）。
- Produces（HTTP 面）: `iam.SignupHTTPHandler`。
  - `iam.NewSignupHTTPHandler(accounts *account.AccountService, signup *signup.Service, sessionSvc *session.SessionService, m *mfa.MFAService, o *oidc.Storage) *SignupHTTPHandler`
  - `(*SignupHTTPHandler).Register(mux *http.ServeMux)`
  - `(*IamHTTPHandler).establishSession(w http.ResponseWriter, r *http.Request, userID, securityVersion uint64) (*session.SessionInfo, error)`：`handleLogin` 改成调它；行为不变。
- 路由和请求、响应（出错走 `writeMappedError`；成功是裸 JSON，和现有的注册、登录接口一样；带 `?request_id=` 时完成授权事务）：

  | 方法 路径 | 请求体 | 成功响应 |
  |---|---|---|
  | `GET /iam/api/v1/register/policy` | — | `{"open":bool,"require_invite":bool,"own_domains":[…]}` |
  | `POST /iam/api/v1/register/own/check` | `{"local_part","domain"}` | `{"ok":true,"available":bool,"reason":""}` |
  | `POST /iam/api/v1/register/own/recovery-code` | `{"email","recovery_email"}` | `{"ok":true}` |
  | `POST /iam/api/v1/register/own` | `{"nickname","local_part","domain","password","invite_code","recovery_email","recovery_code"}` | `{"ok":true,"user":{"user_id","nickname"},"mailbox":"opened"\|"pending"}`，外加会话 Cookie |
  | `POST /iam/api/v1/login/code` | `{"email"}` | `{"ok":true}`（**一律成功**：没注册、自家域名、工号、限流、投递失败都回 200，口径同 `password/forgot`——回 429 等于告诉对方「这个邮箱发过码」） |
  | `POST /iam/api/v1/login/code/verify` | `{"email","code"}` | 已有账号：`{"ok":true,"registered":false,"user":{…}}` 加 Cookie；当场建号：`{"ok":true,"registered":true,"user":{…}}` 加 Cookie；要邀请码：`{"ok":true,"need_invite":true,"signup_token":"…"}`；开了两步验证：`{"ok":true,"mfa_required":true,"mfa_token":"…"}`。`registered` 的含义是「这一次调用新建了账号」 |
  | `POST /iam/api/v1/register/complete` | `{"email","signup_token","invite_code","nickname"}`（`nickname` 可省，缺省取邮箱 `@` 前面那段） | `{"ok":true,"registered":true,"user":{…}}` 加 Cookie |

  `register/own` 不做两步验证的分流（新账号没有因子）。

  `GET /iam/api/v1/me` 的响应多一项 `mailbox`（只对有「应开通邮箱」记录的用户出现）：`{"address":"a@ppb-mail.com","state":"pending|opened|cancelled"}`。完成页显示「开通中」时要靠它自动刷新（设计 5.6）。`IamHTTPHandler` 加 `SetMailboxStateReader(MailboxStateReader)`，接口 `MailboxStateOf(userID uint64) (address string, state int8, ok bool, err error)`；没装时不输出这一项，响应和今天逐字相同。`register/own/check` 的 `reason` 在不可用时原样带上邮箱系统给的 `reason`。

- [ ] **Step 1: 写失败的账号层测试**

```go
func TestIssueLoginCodeSkipsNonEmailAndOwnDomain(t *testing.T)    // "w0001"、"a@ppb-mail.com"：不报错，假邮箱没收到
func TestVerifyLoginCodeExistingUserLogsIn(t *testing.T)
func TestVerifyLoginCodeNewUserOpenAutoRegisters(t *testing.T)    // 建了号；没有密码凭证；昵称是 "alice"；审计 channel 是 login_code
func TestVerifyLoginCodeNewUserClosedReturnsSignupToken(t *testing.T) // 没建号；SignupToken 非空
func TestSignupTokenSingleUse(t *testing.T)                      // RegisterByLoginCode 成功一次；同一个 token 再来一次 → ErrSignupTokenInvalid；库里只有一个用户
func TestSignupTokenWrongEmailOrInviteRejected(t *testing.T)     // 换一个邮箱用这个 token、或带错的邀请码 → 被拒；没有用户
func TestVerifyLoginCodeBadOrReplayedCode(t *testing.T)          // 错码 → ErrChallengeInvalid；同一个码第二次用 → ErrChallengeInvalid
```

- [ ] **Step 2: 写失败的接口测试**

搭法照 `internal/transport/iam/federation_http_test.go` 的开头（临时 SQLite、`dbmigrate.Migrate`、`VerifySchema`、假邮箱），请求用 `httptest.NewRequest` 打到同一个 `http.ServeMux`。

```go
func TestSignupPolicyEndpoint(t *testing.T)                              // 开关关：{"open":false,"require_invite":true,"own_domains":["ppb-mail.com"]}
func TestOwnMailboxSignupLogsInAndReportsMailbox(t *testing.T)           // Cookie 里有会话；带 Cookie 打 /iam/api/v1/me 回刚建的 user_id；mailbox 是 "opened"
func TestOwnMailboxSignupMailFailureReportsPending(t *testing.T)
func TestOwnMailboxSignupBadInputCodes(t *testing.T)                     // 外域 → 1001；地址被占 → 1011；邮箱系统联系不上 → 1012；开关关没邀请码 → 1008
func TestLoginCodeAlwaysOk(t *testing.T)                                // 没注册的外部邮箱、自家域名、工号：三种都 200 {"ok":true}
func TestLoginCodeVerifyMfaUserGetsMfaToken(t *testing.T)
func TestLoginCodeVerifySetsCookieAndMeWorks(t *testing.T)
func TestLoginCodeCompleteWithInviteSetsCookie(t *testing.T)
```

- [ ] **Step 3: 跑测试确认失败**

Run: `go test ./internal/account/service/ ./internal/transport/iam/ -run 'LoginCode|SignupToken|SignupPolicy|OwnMailbox' -count=1 -timeout 300s`

- [ ] **Step 4: 实现账号层和接口**

建号时复用 `userrepo` 的建行函数。`signup_token` 的摘要：`shared.HMACDigest(secret, "signup-token", email, token)`。`register/own` 的响应里 `mailbox` 取 `Result.MailboxState`。

- [ ] **Step 5: 跑测试确认通过，再跑全量**

- [ ] **Step 6: Commit**

```bash
git add service-iam/internal/account service-iam/internal/transport/iam/signup_http.go service-iam/internal/transport/iam/signup_http_test.go service-iam/internal/transport/iam/iam_http.go service-iam/internal/credential service-iam/internal/user/repo
git commit -m "feat(iam): 验证码登录、登录即注册与自家邮箱注册的匿名接口"
```

---

### Task 7: 没有密码的账号设第一个密码、辅助邮箱找回

**Files:**
- Modify: `service-iam/internal/account/service/account_password_reset.go`
- Modify: `service-iam/internal/account/service/account_password_reset_test.go`

**Interfaces:**
- Consumes: `(*AccountService).RegisterGate.OwnMailDomains()`；`AccountRepo.FindProfileByUserID`。
- Produces:
  - `ResetPassword`：没有密码凭证时，只要登录邮箱身份已验证就允许（去掉「必须同时持有第三方身份」这一条）；身份没验证仍然回 `ErrChallengeInvalid`。
  - `IssuePasswordResetCode`：账号的登录邮箱是自家域名、且资料里有已验证的辅助邮箱时，验证码寄到辅助邮箱；其余照旧寄到登录邮箱。挑战的目标（`DeliveryTarget`）始终是登录邮箱，所以 `ResetPassword(email, code, …)` 的签名不变。

- [ ] **Step 1: 写失败的测试**

```go
func TestResetPasswordFirstPasswordWithoutExternalIdentity(t *testing.T) // 已验证的邮箱、没有凭证、没有第三方身份：成功；凭证版本是 1
func TestResetPasswordUnverifiedIdentityStillRejected(t *testing.T)
func TestResetCodeGoesToVerifiedRecoveryEmailForOwnDomainUser(t *testing.T)  // 假邮箱收件的地址是辅助邮箱；用这个码配合登录邮箱能改密
func TestResetCodeStaysOnLoginEmailOtherwise(t *testing.T)                  // 外部邮箱账号、没填辅助邮箱、辅助邮箱没验证：三种都寄登录邮箱
```

- [ ] **Step 2: 跑测试确认失败**

Run: `go test ./internal/account/service/ -run 'ResetPasswordFirstPassword|ResetPasswordUnverified|ResetCode' -count=1 -timeout 120s`

- [ ] **Step 3: 实现**

- [ ] **Step 4: 跑测试确认通过，再跑全量**

- [ ] **Step 5: Commit**

```bash
git add service-iam/internal/account
git commit -m "feat(iam): 无密码账号可设第一个密码；自家邮箱用户的找回验证码寄辅助邮箱"
```

---

### Task 8: 成员登录的「缺成员资格」钩子

**Files:**
- Modify: `service-iam/internal/memberauth/member_auth.go`
- Modify: `service-iam/internal/memberauth/member_oidc_exchange.go`
- Modify: `service-iam/internal/memberauth/member_auth_test.go`（或同目录新测试文件）

**Interfaces:**
- Produces:
  - `memberauth.MissingMembershipHook func(ctx context.Context, userID uint64) (joined bool, err error)`
  - `(*MemberAuth).SetMissingMembershipHook(hook MissingMembershipHook)`、`(*MemberOIDCExchange).SetMissingMembershipHook(hook MissingMembershipHook)`。
  - 两处列成员资格的地方（成员登录的第一段、OIDC 换凭证）：发现没有状态正常的成员资格、且装了钩子时，先调钩子；钩子回 `true` 就重新列一次再决定 `NeedOrg`。钩子出错只记日志，照原来的结果回。

- [ ] **Step 1: 写失败的测试**

假的组织源第一次列出来是空的、第二次有一条正常的。

```go
func TestMemberLoginHookJoinsThenListsOrg(t *testing.T)       // 装了回 true 的钩子：响应里 orgs 有一条、needOrg 是 false、selectToken 非空
func TestMemberLoginHookErrorIsIgnored(t *testing.T)         // 钩子回错误：和没装钩子时一模一样
func TestMemberLoginWithoutHookUnchanged(t *testing.T)
func TestOIDCExchangeHookJoinsThenListsOrg(t *testing.T)
```

- [ ] **Step 2: 跑测试确认失败**

Run: `go test ./internal/memberauth/ -run 'Hook' -count=1 -timeout 120s`

- [ ] **Step 3: 实现**

- [ ] **Step 4: 跑测试确认通过，再跑全量**

- [ ] **Step 5: Commit**

```bash
git add service-iam/internal/memberauth
git commit -m "feat(iam): 成员登录缺成员资格时的可选补位钩子"
```

---

### Task 9: 契约与管理面接口（设置、邀请码、邮箱开通记录）

加管理面的 7 个接口和 1 个内部接口。工序固定，照做；每一步都有检查。

**Files:**
- Modify: `contracts-iam/proto/manage.proto`、`contracts-iam/proto/iam.proto`
- Modify（生成）: `contracts-iam/gen/go/iam/manage.pb.go`、`iam.pb.go` 及对应的 `*_grpc.pb.go`
- Modify: `contracts-iam/kitexstubs/iam/manage.pb.go`、`iam.pb.go`（别名行和本地接口）
- Modify（生成）: `contracts-iam/kitexstubs/iam/manageservice/{client,server,manageservice}.go`、`iamservice/{client,server,iamservice}.go`
- Modify: `contracts-iam/kitexstubs/go.mod`、`service-iam/go.mod`（本地 replace 桥）
- Create: `service-iam/internal/transport/iam/manage_kitex_signup.go`
- Create: `service-iam/internal/transport/iam/manage_kitex_signup_test.go`
- Modify: `service-iam/internal/transport/iam/manage_kitex.go`（处理器加依赖的入口）、`iam_kitex.go`（`RegisterWithCode` 透传、新内部接口、错误映射）
- Modify: `service-iam/api/iam-manage-http.json`、`service-iam/api/contracts_test.go`

**Interfaces:**
- Consumes: 任务 1 的 `setting.Service`、任务 3 的 `registerinvite.Service`、任务 4 的 `mailboxrequest.Repo`。
- Produces（proto，`iam.ManageService`；数值型参数一律 proto `string`，回执型用 `ManageAck`）:
  - `GetManagePlatformSettings(GetManagePlatformSettingsReq) returns (GetManagePlatformSettingsResp)`：`items` 里每项 `key`、value。
  - `UpdateManagePlatformSetting(UpdateManagePlatformSettingReq{key, value}) returns (ManageAck)`
  - `CreateManageRegisterInvites(CreateManageRegisterInvitesReq{count, max_uses, valid_days, bound_email, remark}) returns (CreateManageRegisterInvitesResp{base, codes[]})`
  - `ListManageRegisterInvites(ListManageRegisterInvitesReq{status, cursor, limit}) returns (ListManageRegisterInvitesResp{base, items[], next_cursor})`；`ManageRegisterInviteItem{invite_id, invite_status, max_use_count, used_count, expires_at, bound_email, remark, creator_admin_id, create_time}`
  - `RevokeManageRegisterInvite(RevokeManageRegisterInviteReq{invite_id}) returns (ManageAck)`
  - `ListManageMailboxOpenRequests(ListManageMailboxOpenRequestsReq{state, cursor, limit}) returns (ListManageMailboxOpenRequestsResp{base, items[], next_cursor})`；`ManageMailboxOpenRequestItem{request_id, user_id, address, request_state, requested_at, opened_at, last_failure, attempt_count}`
  - `CancelManageMailboxOpenRequest(CancelManageMailboxOpenRequestReq{request_id}) returns (ManageAck)`
- Produces（proto，`iam.IamService`；三个都是内部凭据门禁的服务间数据面，不挂供给面 actor）:
  - `RegisterWithCodeRequest` 加 `bool via_org_invitation = 5;`
  - `CheckRegisteredEmails(CheckRegisteredEmailsRequest{emails[]}) returns (CheckRegisteredEmailsResponse{base, owners map<string,string>})`：给邮箱系统分配地址前做反查用，只读。**值是归属人的 user_id 十进制串，没注册的邮箱不出现在 map 里**——回布尔值不行：邮箱系统给自家邮箱注册的用户开邮箱时，地址本来就是这个用户自己的登录邮箱，只有知道归属人才能判出「是别人的」。
  - `ListPendingMailboxOpenRequests(ListPendingMailboxOpenRequestsReq{cursor, limit}) returns (…Resp{base, items[], next_cursor})`；`PendingMailboxOpenRequestItem{request_id, user_id, address}`。邮箱系统的对账每一轮来取（设计 5.2、5.3）。
  - `ReportMailboxOpenResult(ReportMailboxOpenResultReq{request_id, opened bool, failure}) returns (ManageAck)`：办成回告（记录转「已开通」），失败带回原因（记一次尝试）。
- Produces（处理器）:
  - `(*ManageHandler).SetSignupAdmin(settings *setting.Service, invites *registerinvite.Service, requests mailboxrequest.Repo, auditSaver AuditSaver)`；`AuditSaver` 是 `SaveAudit(ev *audit.AuditEvent) error`。
  - 7 个管理面 RPC 方法，各自先过 `requireGoverned(operatorID, authSessionID, "<权限码>")`。权限码：设置读写 `iam.settings.read`、`iam.settings.update`；邀请码 `iam.register.invite.manage`；邮箱开通记录 `iam.register.mailbox.read`、`iam.register.mailbox.manage`。
  - `(*IamServiceHandler).CheckRegisteredEmails`、`ListPendingMailboxOpenRequests`、`ReportMailboxOpenResult`（内部凭据门禁，沿用服务已有的中间件链）。`IamServiceHandler` 加 `SetMailboxLedger(mailboxrequest.Repo)`；没装时后两个一律 `FailedPrecondition`。
- 契约 JSON 新增 7 条路由（都在 `/api/v1/manage/` 下，`policy.kind` 一律 `self`）：
  - `GET /api/v1/manage/platform-settings` → `GetManagePlatformSettings`
  - `PUT /api/v1/manage/platform-settings/{key}` → `UpdateManagePlatformSetting`
  - `POST /api/v1/manage/register-invites` → `CreateManageRegisterInvites`
  - `GET /api/v1/manage/register-invites` → `ListManageRegisterInvites`（查询串 `status`、`cursor`、`limit`）
  - `POST /api/v1/manage/register-invites/{invite_id}/revoke` → `RevokeManageRegisterInvite`
  - `GET /api/v1/manage/mailbox-open-requests` → `ListManageMailboxOpenRequests`
  - `POST /api/v1/manage/mailbox-open-requests/{request_id}/cancel` → `CancelManageMailboxOpenRequest`

- [ ] **Step 1: 开本地 replace 桥，确认基线还是绿的**

`contracts-iam/kitexstubs/go.mod` 加 `replace github.com/maibanku/ppb-iam/contracts-iam => ../`；`service-iam/go.mod` 加 `replace github.com/maibanku/ppb-iam/contracts-iam => ../../contracts-iam` 和 `replace github.com/maibanku/ppb-iam/contracts-iam/kitexstubs => ../../contracts-iam/kitexstubs`。然后 `go mod tidy`，跑全量。
Expected: 20 个包 ok。桥只存在于这条分支，发 tag 的时候撤。

- [ ] **Step 2: 改 proto 并生成消息**

在 `contracts-iam/` 下：`buf generate --path proto/iam.proto --path proto/iamx.proto --path proto/admincompat.proto --path proto/manage.proto`。
检查：`git status --short` 里 `gen/go/iam/` 下只有 `iam` 和 `manage` 两组文件变了；`buf breaking . --against main` 无输出。

- [ ] **Step 3: 别名层补类型和接口方法**

`kitexstubs/iam/manage.pb.go`、`iam.pb.go`：新消息各加一行 `type X = contracts.X`（照文件头的说明，Req、Resp 在前，嵌套类型在后）；本地接口 `ManageService` 加 7 个方法，`IamService` 加 `CheckRegisteredEmails`。

- [ ] **Step 4: 重生两个服务组**

这套命令在本机验证过：对现有的 `manageservice` 和 `iamservice`，生成结果和已提交的文件逐字节一致。

```bash
cd contracts-iam
T=$(mktemp -d) && mkdir -p "$T/proto" "$T/_vendor" "$T/kitexstubs"
cp _vendor/* "$T/_vendor/" && cp kitexstubs/go.mod kitexstubs/go.sum "$T/kitexstubs/"
for f in iam iamx admincompat manage; do
  sed 's#option go_package = "github.com/maibanku/ppb-iam/contracts-iam/gen/go/iam#option go_package = "github.com/maibanku/ppb-iam/contracts-iam/kitexstubs/iam#' "proto/$f.proto" > "$T/proto/$f.proto"
done
( cd "$T/kitexstubs" && kitex -module github.com/maibanku/ppb-iam/contracts-iam/kitexstubs -type protobuf -service ManageService -gen-path . -I ../proto -I ../_vendor ../proto/manage.proto )
( cd "$T/kitexstubs" && kitex -module github.com/maibanku/ppb-iam/contracts-iam/kitexstubs -type protobuf -service IamService -gen-path . -I ../proto -I ../_vendor ../proto/iam.proto )
cp "$T/kitexstubs/iam/manageservice/"*.go kitexstubs/iam/manageservice/
cp "$T/kitexstubs/iam/iamservice/"*.go kitexstubs/iam/iamservice/
rm -rf "$T"
```

检查：`git status --short` 里 `kitexstubs/iam/` 下只有这两个服务组的六个文件变了，外加两个别名文件；`admincompatservice`、`iamaccountbridge` 没动。**不要带 `-use`**，带了就不出服务组。**不要提交生成出来的 `iam/*.pb.go` 和脚手架**（它们在临时目录里，没拷回来）。

- [ ] **Step 5: 写失败的处理器测试**

照 `manage_kitex_test.go` 里现有的读面测试的搭法（`mountManageContractForTest`、`doManageJSON`）。

```go
func TestManageSignupRPC_AccessGate(t *testing.T)                   // 没有对应权限码的管理员：7 个方法都回 IAM-3004
func TestManagePlatformSettingsRoundTrip(t *testing.T)             // 读出来两项且是缺省；改 register.enabled 为 false 后读到 false；写 "maybe" 回 IAM-1001
func TestManageRegisterInvitesLifecycle(t *testing.T)              // 建 2 个：响应里有 2 个明文码；列表里摘要列不含明文；撤销一个后列表状态为 2；再撤销回错
func TestManageMailboxOpenRequests(t *testing.T)                   // 列表分页；取消一个待开通的；已开通的取消回错
func TestCheckRegisteredEmails(t *testing.T)                      // 两个邮箱一个注册过：owners 是 {"a@x.com":"<user_id>"}，b@x.com 不在 map 里
func TestMailboxOpenRequestsReconcileRPCs(t *testing.T)               // 列表只出待开通、按申请时间升序；回告成功后记录转已开通、再回告无效；回告失败 attempt_count 加 1
```

- [ ] **Step 6: 跑测试确认失败**

Run: `go test ./internal/transport/iam/ -run 'ManageSignupRPC|ManagePlatformSettings|ManageRegisterInvites|ManageMailboxOpenRequests|CheckRegisteredEmails|MailboxOpenRequestsReconcileRPCs' -count=1 -timeout 300s`
Expected: 编译就不过（处理器没实现新方法）。

- [ ] **Step 7: 实现处理器，加契约路由，透传新字段**

`iam_kitex.go` 的 `RegisterWithCode` 改成传 `req.GetViaOrgInvitation()`。`contracts_test.go` 里写死的数按实际改：路由数、回执型路由数。`iam-manage-http.json` 的 7 条路由照 `GrantManageAssignment` 那条的写法。

- [ ] **Step 8: 跑测试确认通过，再跑全量；`cd contracts-iam && go build ./... && (cd kitexstubs && go build ./...)`**

- [ ] **Step 9: Commit**

```bash
git add contracts-iam service-iam
git commit -m "feat(iam): 注册设置、邀请码、邮箱开通记录的管理面接口与登录邮箱反查接口"
```

---

### Task 10: 权限码、菜单和路由准入登记

**Files:**
- Modify: `service-iam/internal/platformadmin/registry/catalog.go`
- Modify: `service-iam/internal/platformadmin/registry/catalog_test.go`（及写死数量的相关测试）
- Modify: `api/policies/user.yaml`（仓库根下，不在 `service-iam/` 里）
- Modify: `api/policies/README.md`

**Interfaces:**
- Produces（注册清单，`iamDomain()`）:
  - 权限码 5 个：`iam.settings.read`「平台设置读取」、`iam.settings.update`「平台设置写入」、`iam.register.invite.manage`「注册邀请码管理」、`iam.register.mailbox.read`「邮箱开通记录读取」、`iam.register.mailbox.manage`「邮箱开通记录管理」。
  - 菜单：目录 `iam.register`「注册管理」（挂在根 `iam` 下，`SortOrder` 排在「应用接入」之后）；页面 `iam.settings`「平台设置」`RouteKey "/iam/settings"`；页面 `iam.register-invites`「注册邀请码」`RouteKey "/iam/register-invites"`，下面按钮 `iam.register-invites.manage`「创建 / 撤销」；页面 `iam.mailbox-open-requests`「邮箱开通」`RouteKey "/iam/mailbox-open-requests"`，下面按钮 `iam.mailbox-open-requests.cancel`「取消开通」。
  - `iam_admin` 角色的 `MenuKeys` 加上面全部；`iam_auditor` 只加三个页面的读权限。
  - `CatalogVersion` 改成 `"2026.11.27-1"`。
- Produces（路由准入，`api/policies/user.yaml`，写法照 `user.PostRegister`）: 7 条新匿名接口各一条，键名 `user.GetRegisterPolicy`、`user.PostRegisterOwnCheck`、`user.PostRegisterOwnRecoveryCode`、`user.PostRegisterOwn`、`user.PostLoginCode`、`user.PostLoginCodeVerify`、`user.PostRegisterComplete`。

- [ ] **Step 1: 写失败的测试**

在注册清单的测试里加：

```go
func TestIamRegisterCatalog(t *testing.T)   // 5 个权限码都在；三个页面的 PermissionCodes 各自正确；iam_admin 能看到全部、iam_auditor 看不到两个按钮；-seed-platform 跑两遍，第二遍报告没有变化
```

- [ ] **Step 2: 跑测试确认失败**

Run: `go test ./internal/platformadmin/... -run TestIamRegisterCatalog -count=1 -timeout 120s`

- [ ] **Step 3: 改注册清单和策略清单；改掉写死数量的旧测试**

- [ ] **Step 4: 跑测试确认通过，再跑全量**

- [ ] **Step 5: Commit**

```bash
git add service-iam/internal/platformadmin api/policies
git commit -m "feat(iam): 注册管理的权限码、菜单与匿名接口准入登记"
```

---

### Task 11: 启动装配

把前面各任务的服务接进进程：门禁、注册接口、邮箱客户端、成员登录钩子。

**Files:**
- Create: `service-iam/cmd/server/signup_wiring.go`
- Create: `service-iam/cmd/server/signup_wiring_test.go`
- Modify: `service-iam/cmd/server/boot_wire.go`
- Modify: `service-iam/cmd/server/boot_wire_test.go`

**Interfaces:**
- Consumes: 任务 5 到 9 的全部产出。
- Produces:
  - `signupWiring(cfg *config.Config, db *gorm.DB, accounts *account.AccountService, accountRepo userrepo.AccountRepo, memberAuth *memberauth.MemberAuth, oidcExchange *memberauth.MemberOIDCExchange, orgJoiner signup.OrgJoiner) (*signup.Service, error)`：建设置服务、邀请码服务、邮箱客户端（`cfg.MailHTTPAddr`、`internalauth.Token`）、域名缓存、注册服务；调 `accounts.SetRegisterGate(...)`；给两个成员登录处理器装钩子（钩子里只对 `default_org_join_state` 是「待落位」的用户调 `orgJoiner`，成功后改成「已落位」）。`orgJoiner` 可为 nil：落默认组织的聊天服务内部接口在计划 2 才有，那之前传 nil，钩子不装、注册时也不调。
  - `buildComponents` 里：调 `signupWiring`；把注册服务交给 `iamHTTP` 和 `SignupHTTPHandler`，`SignupHTTPHandler.Register(mux)`。

- [ ] **Step 1: 写失败的测试**

```go
func TestSignupWiringSetsGate(t *testing.T)                 // 装配后 accounts.RegisterOpen() 反映设置表里的值
func TestSignupWiringHookOnlyForPendingUsers(t *testing.T)      // 成员登录的钩子对「待落位」的用户调了 orgJoiner 并改成「已落位」；对「不适用」「已落位」的没调；orgJoiner 为 nil 时钩子不装
func TestBuildComponents_HasSignupHTTPRoutes(t *testing.T)      // 整机装配后 /iam/api/v1/register/policy 可达
```

- [ ] **Step 2: 跑测试确认失败**

Run: `go test ./cmd/server/ -run 'Signup' -count=1 -timeout 180s`

- [ ] **Step 3: 实现**

- [ ] **Step 4: 跑测试确认通过，再跑全量**

- [ ] **Step 5: Commit**

```bash
git add service-iam/cmd/server
git commit -m "feat(iam): 注册相关服务的启动装配与成员登录补位钩子"
```

---

### Task 12: 同步字典和文档

项目规矩：定案后同步 schema、字段字典、验收。这份计划落了三张新表、三个新列，文档要跟上。ppb-docs 是另一个仓，主检出里有别的会话没提交的改动，**在它自己的隔离检出里做**：`git -C /Users/pipi-ban/Desktop/code/vscode/ppb-docs worktree add -b docs/signup-own-mailbox /Users/pipi-ban/Desktop/code/vscode/ppb-docs-ws/signup-own-mailbox main`，再把设计文档（现在还是主检出里没跟踪的文件）拷进去一起提交。

**Files:**
- Modify（在 ppb-docs 的隔离检出里）: `iam/tech/sql/schema.sql`、`iam/tech/字段字典.md`、`iam/tech/数据模型.md`、`iam/tech/注册与登录流程.md`
- Add: `iam/tech/自家邮箱注册与登录即注册设计.md`、`iam/implementation/plans/2026-11-27-signup-own-mailbox-iam-backend.md`（这份计划自己）

- [ ] **Step 1: 核对并修订 `user_setting` 一节**

`schema.sql` 第 750 行起和《字段字典》里的 `ppb_iam.user_setting` 还带着 `user_setting_biz_key` 列，`schema.sql` 里还多一个 `deleted_time` 列；这两样在 IAM 现行的表里都已经删干净了。照实现改：去掉这两列和 `uk_biz_key`；`setting_key` 的唯一键名改成 `uk_user_setting_setting_key`；`pref_key` 那类同类旧列不在本任务范围。

- [ ] **Step 2: 补三张新表和三个新列**

`schema.sql` 的 `ppb_iam` 段加 `register_invites`、`mailbox_open_requests` 两张表（DDL 取自 `000005`、`000006` 的 up 脚本），`user_profile` 加三列。《字段字典》加对应的三个小节，表头说明各写一句用途。两个键 `register.enabled`、`register.email_domain_whitelist` 的含义、取值、缺省值写进《数据模型》里 `user_setting` 那一段下面。

- [ ] **Step 3: 更新《注册与登录流程》**

加三小节：自家邮箱注册（五步、建号事务里写的行、邮箱开通记录）、验证码登录与登录即注册（三种结果）、注册门禁（五条来路各自怎么套用）。

- [ ] **Step 4: 自查**

`git diff --stat` 只涉及上面列的文件；`check_docs.py` 之类的文档检查脚本如果在 `iam/implementation/tests/` 下，跑一遍。

- [ ] **Step 5: Commit（在 ppb-docs 的分支上）**

```bash
git add iam/tech iam/implementation/plans
git commit -m "docs(iam): 自家邮箱注册的设计与实施计划；字典补 user_setting、register_invites、mailbox_open_requests"
```

---

## 后面四份计划的范围

每份都要前一份的接口落定之后再写细节。

| 顺序 | 计划 | 仓 | 内容 |
|---|---|---|---|
| 2 | 聊天服务与网关 | ppb-chat、ppb-gateway、ppb-base | 聊天服务加「只在从没有过成员资格时落位默认组织」的内部接口（改 contracts-im 的 proto 和 kitexstubs）；删掉聊天服务里的注册门禁和两个设置键，聊天管理端「平台设置」页只留最低客户端版本；组织邀请接受调 IAM 时带 `via_org_invitation`；网关限流路径表加 7 条新的匿名接口；重生成路由表和策略聚合 |
| 3 | 邮箱系统接入 | ppb-mail | 三个内部接口（取可用域名、查地址、确保开通）；分配地址前用 IAM 的 `CheckRegisteredEmails` 反查归属人；对账每一轮经 `ListPendingMailboxOpenRequests` 取待开通记录、办完经 `ReportMailboxOpenResult` 回告；装配 |
| 4 | IAM 前台 | ppb-iam | 登录卡加「验证码登录」；注册卡改五步向导；接口模块；改 `LoginView.test.ts` |
| 5 | IAM 管理端 | ppb-iam | 「平台设置」「注册邀请码」「邮箱开通」三个页面 |
| 收尾 | 发版 | 各仓 | 发 contracts-iam 和 kitexstubs 的新 tag、撤本地 replace 桥、抬版本、推送——每一步都要用户点头 |

本计划做完后的状态：IAM 后端有了全部能力；邮箱系统还没上线内部接口，所以自家邮箱注册在提交那一步会被拒（回「邮箱服务暂时不可用」）；验证码登录可用，但自家域名的判定这时只靠 IAM 配置里的静态兜底 `register_own_mail_domains`（没配就是空的，自家地址会被当外部邮箱发码）；新人落默认组织要等计划 2（那之前注册出来的人停在「待落位」，聊天服务接口上线后第一次成员登录时补上）；两个 replace 桥还在分支上。实施结果见文末「实施记录」。

## 实施记录（2026-11-28）

执行方式：在本会话里逐任务自己做（executing-plans），每个任务先写失败的测试再实现；12 个任务做完后派了一个全新上下文的评审者审整条分支，按评审意见集中修了一轮。

### 提交

- ppb-iam 分支 `feat/signup-own-mailbox`（从 main `b5eca6a` 拉出，未合并、未推送），一个任务一个提交：c4a7134（任务 1）、62e96b5（2）、9bf59f5（3）、e059897（4）、1649ebe（5）、d8e5d5d（6）、3113e1b（7）、416a9ad（8）、b94f1c5（9）、cf390ae（10）、5bfdcb5（11）；评审后的修复 a11b9b6、62bd488。任务 12 的文档在 ppb-docs 分支 `docs/signup-own-mailbox`（671b0a0 起）。
- 收尾检查：`service-iam` 下 build、vet、test 25 个包全过；contracts-iam 和 kitexstubs 编译、vet 通过；buf 和 kitex 的生成重跑无差异。

### 实施时偏离计划的地方（都记在案）

1. 没有定时补办组件。设计 5.2、5.3 定的是邮箱系统的对账每一轮来 IAM 取待开通记录，计划初稿写成了 IAM 自己定时重试。改回设计：IAM 多出 `ListPendingMailboxOpenRequests`、`ReportMailboxOpenResult` 两个内部接口，邮箱系统那侧在计划 3 做。
2. 资料表用状态列 `default_org_join_state`（0 不适用 / 1 待落位 / 2 已落位），不是时间列。管理员开的号、组织邀请进来的号不落默认组织，只有自助注册出来的才落；一个时间列分不出「待办」和「不适用」。
3. `CheckRegisteredEmails` 回「邮箱 → 归属人编号」，不是布尔值。邮箱系统给自家邮箱注册的用户开邮箱时，地址就是他自己的登录邮箱，只有知道归属人才判得出「是别人的」。
4. 辅助邮箱不限制「不能是别人的登录邮箱」（计划初稿有，设计没有）。拿它去拒会多出一个不用控制邮箱就能探「某邮箱注册过没有」的口子。
5. 权限码 6 个，不是 5 个：邀请码拆成读码 `iam.register.invite.read` 和写码 `iam.register.invite.manage`，审计只读角色能看列表、不能签发和撤销；平台设置页补了「保存设置」按钮承载写码。
6. 邮件验证码注册里，邀请码在验证码核过之后才核对；猜码次数按邮箱和按来源地址各计一份。
7. 设置清空是物理删除该行：`setting_key` 上有唯一键，留一条软删行会挡住以后再写这个键。
8. 组织邀请来路免外部邮箱白名单。设计门禁表只写了免开关、免邀请码；今天的邀请链不查白名单，只免开关的话，IAM 一配白名单，邀请白名单外域名的新人就会被拒。为此给 `IssueRegisterCodeRequest` 也加了 `via_org_invitation`。
9. 新配置 `register_own_mail_domains`：没接邮箱系统、或启动后还没取到过它的域名表时，把这些域名当自家域名（只拦不发码）。评审指出邮箱系统的接口上线前「自家域名」这道门是空的；这条不是回归（main 上今天对自家地址同样发码），但补上兜底更稳。开发配置里填了 `ppb-mail.com`，生产模板留空待填。
10. 调聊天服务落默认组织限时 2 秒（注册时和成员登录补位两处）。设计明写了「限时 2 秒」，初稿漏了，评审补上。
11. 按来源地址计的猜码次数，只认反向代理带过来的客户端地址（`X-Real-IP` 优先，其次 `X-Forwarded-For` 的最后一段）；都不带就不按来源计，**不退回连接对端的地址**。IAM 的用户流量都经网关进来，而网关今天不转发客户端地址（实测：网关的反向代理会剥掉客户端自带的 XFF、自己又不设），退回连接对端等于所有用户共用一个计数桶，一个人连错 5 次就能让全体用户 10 分钟内用不了邀请码。接口级测试复现过这个现象。代价是网关改造之前按来源的限制不生效，按邮箱的限制照常。

### 评审结论

没有 Critical。Important 4 条都修了：登录验证码和辅助邮箱验证码的邮件文案（用途没在模板表登记，拼成「验证码验证码」）、完成注册那条路的邀请码没按来源计猜码次数、自家域名兜底、组织邀请与白名单。另外把两处 Minor 提到一起修了：设置表读缺行打 error 日志、调聊天服务没有超时。评审还怀疑请求来源地址取 X-Forwarded-For 的第一段可以伪造。核实下来比可伪造更糟，见上面第 11 条：第一版修复（取最后一段、取不到退回连接对端）基于一个实测不成立的前提，又用第二个提交改掉。

没修、留给以后决定的 Minor（都不影响功能）：

- 同地址并发提交时，败者拿到 500（内部错误）而不是 409「已注册」。原子性没问题，败者整单回滚。
- 自家域名缓存在去问邮箱系统时持锁，邮箱系统挂掉时并发的调用方要排队等一次 2 秒超时。
- `ManageHandler` 里存的审计写入器没人用（审计都由各仓储在同事务里写）。
- 回告开通结果里有一处用 `!=` 比较错误而不是 `errors.Is`。
- `account.RegisterOwnMailbox` 自己不过门禁，靠上层 `signup.Service` 核；今天只有这一个调用方。
- 验证码登录在「开关关着、没有账号」的分支里，存登录确认凭据和消费验证码是两个事务；后者失败会留一行没发出去的凭据，占额度。
- 登录验证码对停用账号不发信，响应时间可区分「已注册且正常」。和既有的找回密码同一类，不超出既有泄露面。
- 按来源计的猜码上限和按邮箱一样是 5。网关带上可信的来源地址之后，一个办公室共用一个出口地址时，一个人连错 5 次会让全办公室 10 分钟内用不了邀请码。要不要把按来源的上限放宽，待定。

### 后面四份计划要知道的

- **发版顺序**（契约要先发 tag）：contracts-im 的新接口（聊天服务落默认组织）在 ppb-chat 仓；contracts-iam 的新字段和 RPC 在 ppb-iam 仓。ppb-chat 要用新的 contracts-iam，ppb-iam 要用新的 contracts-im，ppb-mail 要用新的 contracts-iam。两个仓各带一条发布前本地 replace 桥，合并前要发 tag、抬版本、删桥。
- **聊天服务**（计划 2）：给受邀邮箱发验证码的 `InvitationSendCode` 要带 `IssueRegisterCodeRequest.via_org_invitation`，接受邀请的 `AcceptInvitation` 要带 `RegisterWithCodeRequest.via_org_invitation`。在这两个标记传过去之前，不能关注册开关、不能在 IAM 里配域名白名单。
- **网关**（计划 2）有两件要一起做，都已对着代码和实验核实：
  1. 网关转发时不带客户端地址。反向代理用的是带 `Rewrite` 的写法，Go 在这种写法下会剥掉客户端自带的 `X-Forwarded-For`、`X-Forwarded-Proto` 等转发头，网关的 `Rewrite`（`transparentUpstream`）只调了 `SetURL`、没调 `SetXForwarded`，所以 IAM 收不到 XFF；`X-Real-IP` 网关不设、客户端自带的会原样透传。要让 IAM 按来源计猜码次数生效，网关要在转发时写入可信的 `X-Real-IP`。
  2. 网关自己的限流按 `c.ClientIP()` 计数。`gin.New()` 没有设可信代理，gin v1.10.0 缺省信任所有代理，`ClientIP()` 取到的是 XFF 最左边一段——客户端自带 `X-Forwarded-For` 就能换一个计数桶。网关现有的登录限流因此可以被绕过，给新接口加限流路径表也要先把这个修掉（设可信代理，或只认网关自己对端的地址并写进 `X-Real-IP`）。
- **IAM 前台**（计划 4）用到的新接口：`register/policy`、`register/own/check`、`register/own/recovery-code`、`register/own`、`login/code`、`login/code/verify`、`register/complete`；`/me` 多一项 `mailbox`。没设密码的账号做不了要再认证的操作，页面要引导先去设密码。
- **IAM 管理端**（计划 5）：7 条路由在 `/api/v1/manage/` 下——platform-settings、register-invites、mailbox-open-requests。

# 业务线登录阶段一（名册、准入、登录上下文）· IAM 后端 实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 落地设计阶段一里 IAM 后端的部分：名册加登录页展示名并更正准入取值，准入判定收成一处、所有会发出授权码的出口都走它，新增按授权事务取登录上下文的接口，注册审计记下来自哪个应用，登记邮箱网页的开发客户端。

**Architecture:** 沿用 IAM 现有的分层：GORM 模型 → `oidc.Storage`（授权事务）→ 匿名 HTTP 面 `/iam/api/v1/*`（`internal/transport/iam`）。准入判定只有一处实现，挂在「完成授权事务」那一步里，所以静默通过和每一种登录、注册成功后的出口都自动经过它；登录上下文接口复用同一套装载。名册的改动走 golang-migrate（MySQL）和模型字段（SQLite），管理台目录的声明同步改。

**Tech Stack:** Go 1.26、GORM（内存 SQLite 测试 / MySQL 目标态）、golang-migrate、zitadel/oidc v3、`net/http` 的 `ServeMux`。

**Spec:** `architecture/business-line-boundary-and-login-navigation-design.md`（v0.2）的 5.2、5.4「怎么区分是哪条业务线」「准入」「『用不了』的样子」、5.5、5.7，以及第 6 节第 3、4、5、12 条。

## 全局约束

- 工作区是 ppb-iam 的隔离检出：`/Users/pipi-ban/Desktop/code/vscode/ppb-iam-ws/business-line-login`，分支 `feat/business-line-login`，从 `main`（`6b32418`）拉出（执行时用 superpowers:using-git-worktrees 建）。下文路径都相对这个检出的根。**不要在 `vscode/ppb-iam` 主检出里改代码。**
- Go 工具链：`export PATH=/Users/pipi-ban/sdk/go1.26.0/bin:/Users/pipi-ban/go/bin:$PATH`、`GOWORK=off`、`GOPRIVATE='github.com/maibanku/*,github.com/ppbchat/*'`、`GOPROXY=https://goproxy.cn,direct`。
- 每个任务的收尾检查，在 `service-iam/` 下：`go build ./... && go vet ./... && go test ./... -count=1 -timeout 900s`。基线是 25 个包 ok、0 失败（2026-11-29 在 main `6b32418` 上量过）。**`go test` 必须带 `-timeout`。** 单跑一个包：`go test ./internal/oidc/ -count=1 -timeout 120s`。
- 匿名接口写在 `internal/transport/iam`：成功是裸 JSON，出错是 `{code,message}`，方法不符回 405 `IAM-1001`（现成的 `methodAllowed`）。新接口的契约同时写进所在文件头部的端点清单注释。
- 模型嵌 `shared.BaseModel`，列名 snake_case，**不加 `*_biz_key`、不加 `deleted_time`**。
- MySQL 迁移是 `internal/dbmigrate/migrations/0000NN_<名字>.up.sql` 和 `.down.sql`（现在最大是 000006）；SQLite 靠模型字段 AutoMigrate。新列要登记进 `migrate.go` 的 `schemaChecks`，这样 MySQL 上脚本没跑时服务拒起。迁移脚本写成双方言都能执行的语句（不加 `AFTER`、不用逗号连多条 `ADD COLUMN`），测试里在 SQLite 上真跑一遍。
- **名册的取值**（`applications` 表；展示名是登录页上「登录后继续前往某某」里的那个名字）：

  | app_key | 登录页展示名 `display_name` | 准入 `access_policy` |
  |---|---|---|
  | chat | `PPB Chat` | 公开（1） |
  | camera | `PPB Camera` | 公开 |
  | mail | `PPB 邮箱` | 公开（原来是逐人分配） |
  | file | `PPB 文件` | 公开（原来是逐人分配） |
  | iam | `PPB IAM` | 公开 |
  | wardrobe | `PPB 衣橱` | 公开（新登记） |
  | base | `平台管理` | 逐人分配（2），不变 |

  表里的 `display_name` 为空时，取 `application_name` 当展示名。
- **准入不通过的原因码**：`app_disabled`（应用停用了）、`app_unassigned`（应用是逐人分配，这个人没有有效的分配）。
- **新接口的契约**：`GET /iam/api/v1/login/context?request_id=<授权事务编号>`，匿名。
  - 200：`{"app_key","display_name","reauth","signed_in","allowed","reason"}`，都是小写的 JSON 键；`app_key`、`display_name` 是字符串，`reauth`、`signed_in`、`allowed` 是布尔，`reason` 是字符串。`allowed` 为假时 `reason` 是原因码，否则是空串。响应头带 `Cache-Control: no-store`。
  - 查不到一律 404 `{code:"IAM-4001", message:"记录不存在"}`，不区分是事务不存在、已用过、已过期，还是换了一个浏览器。
- **「不能用这个应用」的信封**：带 `?request_id=` 的登录、注册接口在登录成功、但这个人用不了目标应用时，仍然回 200 并照常下发会话 Cookie，正文是 `{"ok":false,"app_denied":true,"reason","app_key","display_name","user":{"user_id","nickname"}}`。会当场建号的四个出口（自家邮箱注册、验证码登录的「登录即注册」、邀请码建号、GitHub 首次登录）在这份正文里多一项 `registered`：这一次调用是不是新建了账号，登录页据此多说一句「账号已经创建好了，你也已经登录了 PPB IAM。」；别的出口没有这一项（合并前补的，2026-11-30）。
- 注册审计 `iam.user.registered` 的 details（和外寄事件的载荷）多一项 `app_key`：注册请求带着授权事务、且查得到目标应用时才写，值是那个应用的 `app_key`。
- 提交用 conventional commits，中文标题，末尾一行 `Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>`。只提交，不推送，不合并。

## Review Focus

1. **应用在用户打开登录页之后被改成逐人分配或被停用。** 这个人密码没错，登录要成功，但不能发出授权码，页面要拿到明确的结果。→ 任务 2 `TestE2E_AdmissionPolicyChangedAfterAuthorize`。
2. **分配记录带着已经过去的截止时间，或者被停用了。** 要视同没分配，不能因为库里有一行就放行。→ 任务 2 `TestAdmitAssignedAppRequiresActiveAssignment`。
3. **一个应用把人拦下，连累了别的应用。** 同一个人在别的业务线上要照常登录、照常免登录通过。→ 任务 2 `TestE2E_AdmissionOtherAppUnaffected`。
4. **没登录的人拿着别人的事务编号来问上下文。** 只能拿到展示名，任何时候都不能从回答里看出「某个人能不能用」。→ 任务 3 `TestLoginContextWithoutSessionNeverReportsDenial`。
5. **迁移没跑就换上了新二进制。** 要拒起，不能带着旧的取值处处拦人。→ 任务 1 `TestApplicationRosterMigrationSQLite` 里的 `VerifySchema` 断言。

---

### Task 1: 名册——展示名、准入取值、补登记 wardrobe

应用登记表加一列登录页展示名；文件和邮箱改成公开；管理台目录的声明跟着改，并新增 wardrobe 这个只有应用行的空壳域。

**Files:**
- Modify: `service-iam/internal/oidc/model/client_model.go`（`Application`）
- Create: `service-iam/internal/dbmigrate/migrations/000007_application_roster.up.sql`
- Create: `service-iam/internal/dbmigrate/migrations/000007_application_roster.down.sql`
- Modify: `service-iam/internal/dbmigrate/migrate.go`（`schemaChecks` 里 `Application` 那一项）
- Modify: `service-iam/internal/dbmigrate/migrate_test.go`
- Modify: `service-iam/internal/oidc/devclient.go`（三个 `Ensure…DevClient` 建应用行时写展示名）
- Modify: `service-iam/internal/oidc/devclient_test.go`
- Modify: `service-iam/internal/platformadmin/registry/catalog.go`
- Modify: `service-iam/internal/platformadmin/registry/registry.go`（`ApplicationSpec`、`ensureApplications`）
- Modify: `service-iam/internal/platformadmin/registry/registry_test.go`
- Modify: `service-iam/internal/platformadmin/registry/catalog_test.go`
- Modify: `service-iam/internal/platformadmin/registry/sqlmirror_test.go`（`genApplicationEnsure`）
- Regenerate: `service-iam/docs/sql-archive/0005_platform_seed.sql`

**Interfaces:**
- Produces:
  - `oidcmodel.Application.DisplayName string`：列 `display_name`，`size:128`，`not null;default:''`。
  - `registry.ApplicationSpec.DisplayName string`。`ensureApplications` 缺行新建和软删行恢复两条路径都写它；**既有的活跃行照旧不动**（展示名和准入取值由迁移脚本改）。
  - `oidc` 包的常量：`DisplayNameIam = "PPB IAM"`、`DisplayNameChat = "PPB Chat"`、`DisplayNameCamera = "PPB Camera"`、`DisplayNameMail = "PPB 邮箱"`（任务 5 的邮箱网页客户端要用 `DisplayNameMail`）。
  - `registry.CatalogVersion = "2026.11.29-1"`，新增 `wardrobeDomain()`（`AppKey: "wardrobe"`、`Name: "衣橱"`、`DisplayName: "PPB 衣橱"`、`AccessPolicy: oidcmodel.AccessPolicyPublic`，`Permissions`、`Menus`、`Roles` 都是空切片，写法和 `baseDomain()` 一样）。

- [ ] **Step 1: 写失败的迁移测试**（`migrate_test.go`，照 `TestEmailSendLogChannelMigrationSQLite` 的回退再前滚来写）

```go
// TestApplicationRosterMigrationSQLite 迁移 000007 在 SQLite 上可执行，数据改对。
func TestApplicationRosterMigrationSQLite(t *testing.T)
// Migrate 后先执行 down（列被删），VerifySchema 的报错里要含 "column DisplayName"。
// 趁列还不存在，直插四行旧数据：chat（access_policy=1）、file（2）、base（2）、
// 一个名册里没有的 legacy-app（2，application_name 叫「旧应用」）。
// 执行 up 之后：display_name 依次是 "PPB Chat"、"PPB 文件"、"平台管理"、"旧应用"
// （最后一行证明查不到的 app_key 回落成 application_name）；
// access_policy 依次是 1、1、2、2。
```

- [ ] **Step 2: 写失败的清单测试和种子测试**

```go
// registry/catalog_test.go
func TestCatalog_RosterAccessPolicies(t *testing.T)   // chat、camera、iam、file、mail、wardrobe 都是 AccessPolicyPublic；base 是 AccessPolicyAssigned
func TestCatalog_RosterDisplayNames(t *testing.T)     // 七个 app_key 的 DisplayName 等于全局约束那张表
func TestCatalog_WardrobeIsAnEmptyShell(t *testing.T) // 域在；Permissions、Menus、Roles 长度都是 0；Catalog().Validate() 不报错
// registry/registry_test.go：改既有的两个用例
//   TestReconcile_IdempotentZeroDrift：空库首跑建出来的应用行，DisplayName 等于声明里的（testRegistry 的声明补上 DisplayName）。
//   TestReconcile_ApplicationCoexistence：dev 行建的时候给 DisplayName「dev 展示名」，首跑之后它不被动；软删行恢复后 DisplayName 等于声明。
// oidc/devclient_test.go
func TestDevClientAppsCarryDisplayName(t *testing.T)  // 三个 Ensure…DevClient 各跑一次后，iam、chat、camera 三行应用：DisplayName 是 PPB IAM、PPB Chat、PPB Camera，AccessPolicy 都是公开
```

`TestCatalog_MailDomain` 里断言 mail 是逐人分配的那一句改成公开（原因写进注释：业务线边界与登录跳转设计 5.2）。清单里如果有用例断言域的个数，按多出来的 wardrobe 改。

- [ ] **Step 3: 跑测试确认失败**

Run: `go test ./internal/dbmigrate/ ./internal/platformadmin/registry/ ./internal/oidc/ -count=1 -timeout 180s`
Expected: FAIL，编译错误 `undefined: DisplayName` 之类，或者 `TestCatalog_RosterAccessPolicies` 断言不过。

- [ ] **Step 4: 模型、迁移、结构校验**

`Application` 加 `DisplayName` 字段，放在 `ApplicationName` 后面。`schemaChecks` 里 `Application` 那一项的 `columns` 加 `"DisplayName"`。

`000007_application_roster.up.sql` 三句：加列（`varchar(128) NOT NULL DEFAULT ''`）；按 `app_key` 用 `CASE` 回填展示名，`ELSE` 分支取 `application_name`；把 `chat`、`camera`、`iam`、`file`、`mail` 五个应用的 `access_policy` 改成 1（`base` 不动）。文件头注释写明为什么改取值：准入从这一版起在所有登录来路上生效，而这五个是人人可用的业务线，旧的「逐人分配」从来没有分配记录。`down` 只有删列一句，注释写明不回退准入取值（旧版本不处处查它，公开不影响任何人）。

- [ ] **Step 5: 目录声明和种子**

`catalog.go`：`ApplicationSpec` 加 `DisplayName`；七个域的声明按全局约束的表改 `DisplayName` 和 `AccessPolicy`；`Catalog()` 的 `Domains` 末尾加 `wardrobeDomain()`；文件头按既有写法加一段 `2026.11.29-1` 的说明，`CatalogVersion` 改成新值。

`registry.go` 的 `ensureApplications`：新建时结构体带 `DisplayName`，恢复时的 `Updates` 加 `"display_name"`。函数注释补一句「既有的活跃行不动，展示名和准入取值由迁移脚本更正」。

`devclient.go`：三个 `Ensure…DevClient` 新建应用行时带 `DisplayName`，取值用新加的常量。

- [ ] **Step 6: 重生成 SQL 镜像**

`sqlmirror_test.go` 的 `genApplicationEnsure`：`INSERT` 的列表里加 `display_name`，值取 `d.Application.DisplayName`（`ON DUPLICATE KEY UPDATE` 那半句不变，仍然不碰既有行）。然后：

Run: `UPDATE_SQL_MIRROR=1 go test ./internal/platformadmin/registry/ -run TestSQLMirror_InSync -count=1 && go test ./internal/platformadmin/registry/ -count=1 -timeout 120s`
Expected: 镜像重生成；`TestSQLMirror_InSync`、`TestSQLMirror_Shape` 都 PASS。

- [ ] **Step 7: 跑测试确认通过，再跑全量**

Run: 全局约束里的全量命令。
Expected: PASS，25 个包 ok。

- [ ] **Step 8: Commit**

```bash
git add service-iam/internal service-iam/docs/sql-archive/0005_platform_seed.sql
git commit -m "feat(iam): 名册加登录页展示名，文件和邮箱改成公开，补登记衣橱"
```

---

### Task 2: 准入判定收成一处，所有出口都走它

「这个账号能不能用这个应用」只留一处实现，挂在完成授权事务的那一步。静默通过、密码、验证码、自家邮箱注册、邀请码建号、两步验证、GitHub，七个出口全都经过它。被拦下时登录照常成功，接口回「不能用这个应用」。

**Files:**
- Create: `service-iam/internal/oidc/admission.go`
- Create: `service-iam/internal/oidc/admission_test.go`
- Modify: `service-iam/internal/oidc/federation.go`
- Modify: `service-iam/internal/oidc/authrequest.go`（`completeTx`）
- Create: `service-iam/internal/transport/iam/app_denied.go`
- Modify: `service-iam/internal/transport/iam/iam_http.go`（`establishSession`、`handleLogin`、`handleMFAVerify`、文件头注释）
- Modify: `service-iam/internal/transport/iam/signup_http.go`（`handleOwnRegister`、`finishLogin`、文件头注释）
- Modify: `service-iam/internal/transport/iam/federation_http.go`（`signIn`、`finishFederatedSignIn`）
- Create: `service-iam/internal/transport/iam/iam_http_admission_test.go`
- Modify: `service-iam/internal/transport/iam/signup_http_test.go`
- Modify: `service-iam/internal/transport/iam/federation_http_test.go`

**Interfaces:**
- Consumes: 任务 1 的 `Application.DisplayName`。
- Produces（都在 `oidc` 包）:
  - 常量 `DenyAppDisabled = "app_disabled"`、`DenyAppUnassigned = "app_unassigned"`。
  - `type AppDeniedError struct { AppKey, DisplayName, Reason string }`，实现 `error`。
  - `func admitTx(tx *gorm.DB, oauthClientID, userID uint64) (denied *AppDeniedError, err error)`——**准入判定的唯一实现**。按客户端找到应用：应用停用回 `DenyAppDisabled`；公开回 `nil`；逐人分配时查 `application_assignments` 里这个人 `assignment_status` 为有效、`valid_until` 为空或将晚于现在、未软删的行，有一行就放行，没有回 `DenyAppUnassigned`。客户端或应用找不到回普通 `error`。
  - `func (s *Storage) openTxnApplication(ctx context.Context, txnID string) (txn *oidcmodel.LoginTransaction, client *oidcmodel.OAuthClient, app *oidcmodel.Application, err error)`——装载没消费、没过期的事务，校验浏览器绑定，解析它所属的客户端（须启用）和应用（只要是没删的；停用与否由调用方判）。这是从 `federationApplication` 里拆出来的，原来那两个 Federation 方法改用它，语义不变（应用停用时仍回 `error`）。
  - `completeTx` 在 `lockAuthorizationUser` 和装载客户端之后、消费事务之前调 `admitTx`；被拒就原样返回 `*AppDeniedError`，事务不消费、不写授权行。
- Produces（`transport/iam` 包）:
  - `func (h *IamHTTPHandler) establishSession(w http.ResponseWriter, r *http.Request, userID, securityVersion uint64) (sess *sessionmodel.AuthSession, denied *oidc.AppDeniedError, err error)`。`err` 为 `nil`时会话已建、Cookie 已下发；`denied` 非 `nil` 表示授权事务没有完成。
  - `func writeAppDenied(w http.ResponseWriter, denied *oidc.AppDeniedError, userID uint64, nickname string)`——按全局约束的信封回 200。

**各出口怎么接：**

- `handleLogin`、`signup_http.go` 的 `handleOwnRegister` 和 `finishLogin`：`establishSession` 回了 `denied` 就 `writeAppDenied`，否则照旧。
- `handleMFAVerify`：建会话、写 Cookie 之后完成事务，`errors.As` 出 `*oidc.AppDeniedError` 就 `writeAppDenied`，Cookie 留着。
- `federation_http.go`：`signIn` 和 `finishFederatedSignIn` 开头的 `checkFederationAccess` 去掉（`signIn` 里连 MFA 令牌之前的那一次也不查了，统一到完成事务那一步判）；`finishFederatedSignIn` 里完成事务回 `*AppDeniedError` 时 `writeAppDenied`、**不撤销刚建的会话**，下发 Cookie 和 `RecordSignIn` 照常做；其它完成失败照旧撤销并回 `federation.ErrFlowExpired`。`checkFederationAccess` 本身留着，绑定流程的 `confirmBinding` 还在用，它的行为不变。

- [ ] **Step 1: 写失败的存储层测试**（`admission_test.go`，用 `newTestStorage`、`testUserWithSession`、`authReqFixture`、`cookieCtx`）

```go
func TestAdmitPublicAppAllowsEveryone(t *testing.T)                    // app iam 公开：denied 为 nil
func TestAdmitAssignedAppRequiresActiveAssignment(t *testing.T)        // 改成逐人分配后：没分配 → Reason==DenyAppUnassigned；
                                                                      // 插一行有效分配 → 放行；
                                                                      // valid_until 是过去、assignment_status=2 → 仍然拒
func TestAdmitDisabledAppDenied(t *testing.T)                          // application_status=2 → Reason==DenyAppDisabled，AppKey=="iam"，DisplayName=="PPB IAM"
func TestCompleteAuthRequestDoesNotConsumeWhenDenied(t *testing.T)     // 逐人分配下 CompleteAuthRequest 回 *AppDeniedError；
                                                                      // 事务的 consumed_at 仍是 NULL，oauth_grants 没有这个用户的行
func TestCookieSessionCompletionDeniedWhenUnassigned(t *testing.T)     // CompleteAuthRequestWithCookieSession 同样回 *AppDeniedError，事务没消费
func TestFederationEntriesKeepOldSemantics(t *testing.T)               // FederationAccessAllowed：公开 true、逐人无分配 (false, nil)、应用停用 (false, 非 nil error)；
                                                                      // FederationRegistrationPolicy：逐人分配的应用回 false
```

- [ ] **Step 2: 写失败的出口测试**

`iam_http_admission_test.go`（回环 e2e，用 `startE2E`）。先加三个小助手，后面的用例都靠它们：`newAuthorizeRequest(t, extra url.Values) string`（带 jar 里的 Cookie 请求 `/authorize`，断言 302 到登录页，返回 Location 里的 `request_id`；**jar 里有会话的用例要在 `extra` 里带 `prompt=login`**，否则会静默通过、看不到登录页）、`setApp(t, appKey string, updates map[string]any)`（改这一行的 `access_policy`、`application_status` 之类）、`assignApp(t, appKey string, userID uint64)`。

```go
func TestE2E_AdmissionPasswordLoginDeniedForUnassignedApp(t *testing.T)  // app iam 改逐人分配；注册用户；带 request_id 密码登录：
                                                                        // 200，app_denied==true，reason=="app_unassigned"，display_name=="PPB IAM"，app_key=="iam"；
                                                                        // 响应有会话 Cookie，拿它 GET /me 是 200；
                                                                        // GET /authorize/callback?id= 不发码（302 的 Location 里没有 code）
func TestE2E_AdmissionMFASecondStepDenied(t *testing.T)                   // 绑了 TOTP 的用户（先登录、mfaEnroll）：用 prompt=login 起事务，
                                                                        // 一段回 mfa_token，二段 mfa/verify 回 app_denied
func TestE2E_AdmissionSilentSSOFallsBackToLoginPageWhenUnassigned(t *testing.T) // 已登录 + 逐人分配：/authorize 302 到登录页，不是 /authorize/callback
func TestE2E_AdmissionAssignedUserPasses(t *testing.T)                    // 给用户分派之后：静默通过出码可兑换；prompt=login 下密码登录也回到回调
func TestE2E_AdmissionPolicyChangedAfterAuthorize(t *testing.T)           // 先起事务、后改成逐人分配，再登录 → app_denied（判定发生在完成事务那一刻，不是打开登录页那一刻）
func TestE2E_AdmissionOtherAppUnaffected(t *testing.T)                    // app iam 被拦时，同一个人对 chat-desktop-dev（先调 oidc.EnsureChatDesktopDevClient，
                                                                        // 回调用 oidc.ChatDesktopRedirectURI）的授权照常静默通过
func TestE2E_AdmissionDisabledAppDenied(t *testing.T)                     // application_status 改成 2：静默通过落到登录页；登录回 app_denied、reason=="app_disabled"
```

`signup_http_test.go`：`signupHTTPEnv` 加一个字段 `oidcStore *oidc.Storage`（构造函数里存下来），加助手 `newAppRequest(t) string`（`oidc.EnsureDevTestClient` 之后用 `CreateAuthRequest` 给 `DevTestClientID` 起一笔事务；zitadel 的包按本目录惯例起别名 `protocol`）。

```go
func TestSignupEndpointsReportAppDenied(t *testing.T)   // 表驱动，app iam 逐人分配：
                                                       // register/own?request_id=（新用户）和 login/code/verify?request_id=（已有用户）都回 200、app_denied==true；
                                                       // 响应有会话 Cookie，/me 是 200；事务的 consumed_at 为空
```

`federation_http_test.go`：在 `TestGitHubFederationLifecycle`「An assigned application can require an existing IAM identity」那一段的后面加一段：`githubID` 改回 `"102030405060708090"`（已经绑了 IAM 账号），`newApplicationRequest()` 起事务，`start` 带 `request_id`，`callback`，`complete`——断言 200、正文含 `"app_denied":true` 和 `"reason":"app_unassigned"`、响应里有 `session.SessionCookieName`，`oidcStore.AuthRequestByID` 的结果 `Done()` 为假。

- [ ] **Step 3: 跑测试确认失败**

Run: `go test ./internal/oidc/ ./internal/transport/iam/ -count=1 -timeout 300s`
Expected: FAIL，编译错误 `undefined: admitTx` 之类。

- [ ] **Step 4: 实现存储层**

`admission.go` 放常量、`AppDeniedError`、`openTxnApplication`、`admitTx`。`federation.go` 的两个方法改成调 `openTxnApplication` 再判应用状态。`authrequest.go` 的 `completeTx` 按 Interfaces 里说的位置调 `admitTx`。

- [ ] **Step 5: 实现出口**

`app_denied.go` 放 `writeAppDenied`。三个 handler 文件按「各出口怎么接」改，文件头的端点清单补上 `app_denied` 这一种结果。

- [ ] **Step 6: 跑测试确认通过，再跑全量**

Run: `go test ./internal/oidc/ ./internal/transport/iam/ -count=1 -timeout 300s`，然后全局约束里的全量命令。
Expected: PASS；既有的 `TestE2E_ExpiredTransactionCurrentBehavior`、`TestGitHubFederationLifecycle` 不受影响；全量 25 个包 ok。

- [ ] **Step 7: Commit**

```bash
git add service-iam/internal/oidc service-iam/internal/transport/iam
git commit -m "feat(iam): 准入判定收成一处，所有会发出授权码的出口都走它"
```

---

### Task 3: 登录上下文接口，事务记下「要求重新认证」

登录页打开时按事务取这次登录的上下文：目标应用叫什么、是不是要求重新认证、带着会话来的人能不能用。顺手把「要求重新认证」记在事务上，接口才答得出来。

**Files:**
- Modify: `service-iam/internal/oidc/model/session_model.go`（`LoginTransaction`）
- Create: `service-iam/internal/dbmigrate/migrations/000008_login_transaction_reauth.up.sql`
- Create: `service-iam/internal/dbmigrate/migrations/000008_login_transaction_reauth.down.sql`
- Modify: `service-iam/internal/dbmigrate/migrate.go`（`schemaChecks` 里 `LoginTransaction` 那一项）
- Modify: `service-iam/internal/dbmigrate/migrate_test.go`
- Modify: `service-iam/internal/oidc/authrequest.go`（`CreateAuthRequest`）
- Create: `service-iam/internal/oidc/login_context.go`
- Create: `service-iam/internal/oidc/login_context_test.go`
- Modify: `service-iam/internal/transport/iam/iam_http.go`（`Register`、`handleLoginContext`、文件头注释）
- Create: `service-iam/internal/transport/iam/iam_http_login_context_test.go`
- Modify: `api/policies/user.yaml`

**Interfaces:**
- Consumes: 任务 2 的 `openTxnApplication`、`admitTx`、`DenyApp*`。
- Produces（`oidc` 包）:
  - `oidcmodel.LoginTransaction.ReauthRequested int8`：列 `reauth_requested`，`not null;default:0`。`CreateAuthRequest` 在请求带 `prompt=login` 或带 `max_age` 时写 1。
  - `func activeSessionByDigest(tx *gorm.DB, digest []byte, now time.Time) (*sessionmodel.AuthSession, error)`——从 `CompleteAuthRequestWithCookieSession` 里拆出来的会话有效性校验（撤销、绝对过期、空闲过期、用户停用、`security_version` 漂移一律回错），两处共用。
  - `type LoginContext struct { AppKey, DisplayName string; Reauth, SignedIn, Allowed bool; Reason string }`
  - `var ErrLoginContextNotFound = errors.New("login context not found")`
  - `func (s *Storage) LoginContext(ctx context.Context, txnID string) (*LoginContext, error)`
- `LoginContext` 的规则：
  1. `openTxnApplication` 出错（事务查不到、已消费、已过期、浏览器绑定不符、客户端不存在或已停用）一律回 `ErrLoginContextNotFound`。
  2. `DisplayName` 为空时取 `ApplicationName`。
  3. 请求带着有效会话：`SignedIn = true`，再按任务 2 的 `admitTx` 填 `Allowed` 和 `Reason`。
  4. 请求没有有效会话：`SignedIn = false`。应用停用时 `Allowed = false`、`Reason = DenyAppDisabled`（这件事和是谁无关，谁来都一样）；其余情况 `Allowed = true`、`Reason = ""`——没登录的人不能从回答里看出「某个人能不能用」。
- Produces（`transport/iam` 包）: `func (h *IamHTTPHandler) handleLoginContext(w http.ResponseWriter, r *http.Request)`，`Register` 里挂到 `/iam/api/v1/login/context`。`request_id` 为空、`h.oidc` 为 `nil`、`LoginContext` 回错，都按全局约束回 404。
- Produces（治理数据）: `api/policies/user.yaml` 按字母序加一条 `user.GetLoginContext`：`class: anonymous`、`owner: identity-team`、`timeout: upstream-default`、`rate_limit: lookup-ip-burst`、`audit: none`、`status: active`。ppb-base 里聚合出来的那份清单要等 ppb-iam 合并之后再更正，免得主干上「聚合和各源一致」的对拍变红，这件事写在收尾计划里。

- [ ] **Step 1: 写失败的迁移测试**（`migrate_test.go`）

```go
func TestLoginTransactionReauthMigrationSQLite(t *testing.T)   // 照 TestEmailSendLogChannelMigrationSQLite：down 之后 VerifySchema 报 "column ReauthRequested"；
                                                              // up 之后列回来，先用旧结构插的一行读出来是 0
```

- [ ] **Step 2: 写失败的存储层测试**（`login_context_test.go`）

```go
func TestLoginContextReturnsAppAndReauth(t *testing.T)            // 普通事务：AppKey=="iam"、DisplayName=="PPB IAM"、Reauth==false；
                                                                 // prompt=login 和 max_age=0 起的事务 Reauth==true
func TestLoginContextNotFoundIsUniform(t *testing.T)              // 表驱动，都回 ErrLoginContextNotFound：编号不是十进制、库里没有、
                                                                 // consumed_at 非空、expires_at 已过、换一个 UA 来问
func TestLoginContextWithoutSessionNeverReportsDenial(t *testing.T) // app iam 逐人分配、请求不带 Cookie 或带一个无效 Cookie：
                                                                 // SignedIn==false、Allowed==true、Reason==""
func TestLoginContextSignedInReportsAdmission(t *testing.T)       // 带有效 Cookie（cookieCtx("test-cookie-value", "")）：SignedIn==true；
                                                                 // 逐人分配没分派 → Allowed==false、Reason==DenyAppUnassigned；分派后 → true；应用停用 → DenyAppDisabled
func TestLoginContextDisplayNameFallsBackToApplicationName(t *testing.T)   // 把 display_name 清空后，DisplayName 等于 application_name
```

- [ ] **Step 3: 写失败的接口测试**（`iam_http_login_context_test.go`，回环 e2e）

```go
func TestE2E_LoginContextEndpoint(t *testing.T)   // 起一笔事务，GET /iam/api/v1/login/context?request_id=…：
                                                 // 200；六个键的值是 app_key=="iam"、display_name=="PPB IAM"、reauth==false、
                                                 // signed_in==false、allowed==true、reason==""；响应头 Cache-Control 是 no-store
func TestE2E_LoginContextWithSessionAndReauth(t *testing.T)   // 登录之后用 prompt=login 起事务再问：signed_in==true、reauth==true、allowed==true
func TestE2E_LoginContextNotFound(t *testing.T)               // 编号不存在、换一个 UA、事务完成后（登录成功以后再问）→ 都是 404 IAM-4001
func TestE2E_LoginContextMethodNotAllowed(t *testing.T)       // POST → 405 IAM-1001
```

- [ ] **Step 4: 跑测试确认失败**

Run: `go test ./internal/dbmigrate/ ./internal/oidc/ ./internal/transport/iam/ -run 'LoginContext|Reauth' -count=1 -timeout 300s`
Expected: FAIL，编译错误 `undefined: LoginContext` 之类。

- [ ] **Step 5: 实现模型、迁移、存储层**

`000008` 的 up 是一句加列（`tinyint NOT NULL DEFAULT '0'`），down 是一句删列。`schemaChecks` 里 `LoginTransaction` 的 `columns` 加 `"ReauthRequested"`。`login_context.go` 按 Interfaces 里的规则实现，会话有效性校验拆成 `activeSessionByDigest`。

- [ ] **Step 6: 实现 handler，登记治理清单**

`iam_http.go` 加 `handleLoginContext` 和路由，文件头的端点清单加一行。`api/policies/user.yaml` 加 `user.GetLoginContext`。

- [ ] **Step 7: 跑测试确认通过，再跑全量**

Run: `go test ./internal/dbmigrate/ ./internal/oidc/ ./internal/transport/iam/ -count=1 -timeout 300s`，然后全局约束里的全量命令。
Expected: PASS；全量 25 个包 ok。

- [ ] **Step 8: Commit**

```bash
git add service-iam/internal api/policies/user.yaml
git commit -m "feat(iam): 按授权事务取登录上下文的接口；事务记下是否要求重新认证"
```

---

### Task 4: 注册审计记下来自哪个应用

从某条业务线进来注册的人，审计 `iam.user.registered` 里记下是哪个应用。只用来查。

**Files:**
- Modify: `service-iam/internal/account/service/account_register.go`（`RegisterOptions`、`RegisterWithCodeOpts` 里组装审计的那一处）
- Modify: `service-iam/internal/account/service/account_own_mailbox.go`（`OwnMailboxRegistration`、`RegisterOwnMailbox`）
- Modify: `service-iam/internal/account/service/account_code_login.go`（`VerifyLoginCode`、`RegisterByLoginCode`，和它们共用、真正调 `registrationEvent` 的 `createPasswordless`）
- Modify: `service-iam/internal/account/service/account_own_mailbox_test.go`
- Modify: `service-iam/internal/signup/signup_service.go`（`OwnMailboxInput`、`RegisterOwnMailbox`）
- Modify: `service-iam/internal/transport/iam/signup_http.go`
- Modify: `service-iam/internal/transport/iam/signup_http_test.go`
- Modify: `service-iam/internal/oidc/login_context.go`

**Interfaces:**
- Produces:
  - `account.RegisterOptions.SignupAppKey string`、`account.OwnMailboxRegistration.SignupAppKey string`、`signup.OwnMailboxInput.SignupAppKey string`。`registrationEvent` 现成的 `extra` 参数传 `{"app_key": …}`；值为空就不传，details 里没有这个键。
  - `func (s *AccountService) VerifyLoginCodeFrom(rawEmail, code, signupAppKey string) (*LoginCodeResult, error)`；原来的 `VerifyLoginCode(rawEmail, code)` 保留，等于用空串调它。
  - `func (s *AccountService) RegisterByLoginCodeFrom(rawEmail, signupToken, inviteCode, sourceKey, nickname, signupAppKey string) (*CreatedAccount, error)`；原来的 `RegisterByLoginCode` 保留，同样用空串调它。
  - `func (s *Storage) SignupAppKey(ctx context.Context, txnID string) string`——事务的目标应用的 `app_key`；`txnID` 为空、查不到、浏览器绑定不符，一律回空串，**不回错**（审计的补充项不能让注册失败）。
  - `func (h *IamHTTPHandler) signupAppKey(r *http.Request) string`——取查询串里的 `request_id` 去问上面这个；`h.oidc` 为 `nil` 时回空串。
- `signup_http.go` 的三个注册出口（`handleOwnRegister`、`handleLoginCodeVerify`、`handleRegisterComplete`）在建号之前先取好 `app_key`，传进去。聊天服务经 RPC 调的 `RegisterWithCode` 和 IAM 前台旧的两步注册接口不带事务，不传。

- [ ] **Step 1: 写失败的测试**

```go
// account/service/account_own_mailbox_test.go
func TestRegisterAuditCarriesSignupAppKey(t *testing.T)   // SignupAppKey=="chat"：audit_events 里 iam.user.registered 那一行的 details 含 `"app_key":"chat"`；
                                                        // 传空串时 details 里没有 app_key 这个键
// transport/iam/signup_http_test.go
func TestSignupHTTPAuditRecordsTargetApp(t *testing.T)    // 给 chat-desktop-dev 起一笔事务（oidc.EnsureChatDesktopDevClient 之后，redirect_uri 用
                                                        // oidc.ChatDesktopRedirectURI），register/own?request_id= 注册成功：
                                                        // iam.user.registered 的 details 含 `"app_key":"chat"`、`"channel":"own_mailbox"`；
                                                        // 不带 request_id 再注册一个：details 里没有 app_key
```

- [ ] **Step 2: 跑测试确认失败**

Run: `go test ./internal/account/service/ ./internal/transport/iam/ -run 'SignupAppKey|AuditRecordsTargetApp' -count=1 -timeout 300s`
Expected: FAIL，编译错误 `undefined: SignupAppKey` 之类。

- [ ] **Step 3: 实现**

按 Interfaces。`createPasswordless` 多一个 `signupAppKey` 参数，它里面那处 `registrationEvent(…, nil)` 改成带上 `extra`；`VerifyLoginCode`、`RegisterByLoginCode` 各自的新变体只是多传这一个参数。

- [ ] **Step 4: 跑测试确认通过，再跑全量**

Run: `go test ./internal/account/service/ ./internal/signup/ ./internal/transport/iam/ -count=1 -timeout 300s`，然后全局约束里的全量命令。
Expected: PASS；全量 25 个包 ok。

- [ ] **Step 5: Commit**

```bash
git add service-iam/internal
git commit -m "feat(iam): 注册审计记下来自哪个应用"
```

---

### Task 5: 邮箱网页的开发客户端

把邮箱网页客户端 `ppb-mail-web` 登记进开发态的客户端种子，本机才能走通「邮箱网页 → IAM 登录页 → 回到邮箱」。只在签发者是 `http://` 的开发态生效，红线同另外三个开发客户端。

**Files:**
- Modify: `service-iam/internal/oidc/devclient.go`
- Modify: `service-iam/internal/oidc/devclient_test.go`
- Modify: `service-iam/cmd/server/boot_wire.go`（`issuerIsHTTP` 那一段）

**Interfaces:**
- Consumes: 任务 1 的 `DisplayNameMail`。
- Produces（`oidc` 包）:
  - 常量 `MailWebDevClientID = "ppb-mail-web"`、`MailWebAppKey = "mail"`、`MailWebAppName = "邮箱"`、`MailWebDefaultRedirectURI = "http://127.0.0.1:8273/mail/auth/callback"`、`MailWebDevRedirectsEnv = "IAM_DEV_MAIL_WEB_REDIRECT_URIS"`。
  - `func MailWebDevRedirectURIs(extra string) []string`——把逗号分隔的 `extra` 去空白、去空项、去重，接在缺省那一条后面。
  - `func EnsureMailWebDevClient(db *gorm.DB, redirectURIs []string) error`——幂等。`mail` 应用行不存在时建（公开、展示名 `DisplayNameMail`），存在就不动；客户端是公开客户端、强制 PKCE、scope `openid profile email offline_access`；每个回调地址缺一行补一行，多的不删。
  - `cmd/server/boot_wire.go`：`issuerIsHTTP` 里跟着另外三个调用 `oidc.EnsureMailWebDevClient(db.GORM, oidc.MailWebDevRedirectURIs(os.Getenv(oidc.MailWebDevRedirectsEnv)))`。额外的回调地址从环境变量来，是因为用局域网地址访问开发机时回调的地址随机器而变；`start-all.sh` 那边的缺省值在收尾计划里。

- [ ] **Step 1: 写失败的测试**（`devclient_test.go`）

```go
func TestMailWebDevRedirectURIs(t *testing.T)                  // "" → 只有缺省那条；" http://192.0.2.10:8273/mail/auth/callback , ,http://127.0.0.1:8273/mail/auth/callback "
                                                              // → 缺省、192.0.2.10 两条（第三项和缺省重复，去掉）
func TestEnsureMailWebDevClientIdempotent(t *testing.T)       // 跑两遍：应用、客户端各一行，回调一行；再带一个新地址跑一遍，回调变两行、别的不变；
                                                              // 先直插一行 mail 应用（准入逐人分配、名字自定）再跑：这一行的名称和准入不动，只补客户端和回调
func TestMailWebClientWebRedirectFlow(t *testing.T)           // 照 TestChatDesktopClientSchemeFlow：用 ppb-mail-web 和缺省回调走一遍授权事务 → 完成 → 出码
```

- [ ] **Step 2: 跑测试确认失败**

Run: `go test ./internal/oidc/ -run 'MailWeb' -count=1 -timeout 120s`
Expected: FAIL，编译错误 `undefined: EnsureMailWebDevClient` 之类。

- [ ] **Step 3: 实现，接进启动装配**

按 Interfaces。`devclient.go` 文件头的红线注释对第四个客户端同样成立，不用另写。

- [ ] **Step 4: 跑测试确认通过，再跑全量**

Run: `go test ./internal/oidc/ ./cmd/server/ -count=1 -timeout 180s`，然后全局约束里的全量命令。
Expected: PASS；全量 25 个包 ok。

- [ ] **Step 5: Commit**

```bash
git add service-iam/internal/oidc service-iam/cmd/server
git commit -m "feat(iam): 邮箱网页的开发客户端"
```

---

### Task 6: 同步字典和文档

项目规矩：定案后同步 schema、字段字典、流程文档。这份计划加了两个列、一个接口、一种登录结果。ppb-docs 是另一个仓，主检出里有别的会话没提交的改动，**在它自己的隔离检出里做**：`git -C /Users/pipi-ban/Desktop/code/vscode/ppb-docs worktree add -b docs/business-line-login /Users/pipi-ban/Desktop/code/vscode/ppb-docs-ws/business-line-login main`。

**Files:**
- Modify（在 ppb-docs 的隔离检出里）: `iam/tech/sql/schema.sql`、`iam/tech/字段字典.md`、`iam/tech/注册与登录流程.md`
- Add（从主检出里还没跟踪的文件拷进来）: `architecture/business-line-boundary-and-login-navigation-design.md`、`iam/implementation/plans/2026-11-29-business-line-login-iam-backend.md`（这份计划自己）、`2026-11-29-business-line-login-iam-portal.md`、`2026-11-29-business-line-login-gateway-base.md`

- [ ] **Step 1: 补两个列**

`schema.sql` 里 `applications`（第 217 行起）加 `display_name`，`login_transactions`（第 373 行起）加 `reauth_requested`，类型和缺省值照两个 up 脚本。《字段字典》加对应的两条，各写一句用途。

- [ ] **Step 2: 更新《注册与登录流程》**

加第 9 节「按业务线登录：登录上下文与准入」：登录上下文接口的六个字段和「查不到一律 404」；准入从这一版起在所有会发出授权码的出口生效，取值以应用登记表为准；`app_denied` 信封和两个原因码；注册审计的 `app_key`。接口的写法照第 6、7 节的体例。

- [ ] **Step 3: 自查**

`git diff --stat` 只涉及上面列的文件；ppb-docs 里如果有文档检查脚本，跑一遍。

- [ ] **Step 4: Commit（在 ppb-docs 的分支上）**

```bash
git add architecture/business-line-boundary-and-login-navigation-design.md iam/tech iam/implementation/plans
git commit -m "docs(iam): 业务线边界与登录跳转设计、阶段一的三份实施计划；字典补 display_name、reauth_requested"
```

---

## 本计划做完之后

- ppb-iam 分支 `feat/business-line-login` 上五个提交，没合并、没推送；文档在 ppb-docs 分支 `docs/business-line-login` 上。前台和收尾两份计划的范围见 `2026-11-29-business-line-login-iam-portal.md`、`2026-11-29-business-line-login-gateway-base.md`。
- **本机开发库在合并后第一次跑 `start-all.sh` 时会被改**：加两个列，文件和邮箱改成公开，补一行 wardrobe。跑之前先备份 `ppb_iam`（收尾计划的任务 5 里有命令）。
- **两处行为跟着变了，汇报里要说**：管理台里停用一个应用域，从这一版起真的会把这条业务线的登录挡住（以前只影响 GitHub 那一条路和菜单）；某个环境里如果这五个应用还有人留着「逐人分配」的取值，迁移会把它们改成公开。
- **终审之后补的四条上线注意（2026-11-30）**：
  - 用 SQLite 起步态的开发库要重建：迁移脚本里的数据更正（把 file、mail 等改成公开、回填展示名）只在 MySQL 上跑，SQLite 靠 AutoMigrate 只加列、不改数据。一个还留着旧取值的 SQLite 库换上新二进制后，门户和聊天的登录会因为「逐人分配而没分配」被全部拦下，也没有东西会替它改回来。
  - 前台那份计划要和后端同一个版本上线：旧门户不认识「不能用这个应用」这种结果，会照常跳回回调、看到的是一个笼统的失败。现在各业务线都是公开，不会碰到；一旦把某个应用改成逐人分配或停用就会碰到。
  - 网关的限流在收尾计划里：在那之前，登录上下文接口在 IAM 可达的地方是不限流的。公开上线之前先把收尾计划的网关那一项做掉。
  - 用刷新令牌换新访问令牌时也过准入，不通过就作废那一族刷新令牌（终审后补的，设计 v0.2.1 的 5.4）：一个应用临时停用再恢复之后，它的客户端要重新登录一次。
- 合并的顺序有两条硬约束：准入处处生效和名册取值更正在同一个版本里（任务 1、2 在同一条分支上，天然满足）；ppb-base 的策略聚合要在 ppb-iam 合并之后（收尾计划里写了）。
- **实施记录（2026-11-30）**：六个任务和终审后的修复都已提交（`859ab54`…`caeaaab`，之后分支上只有前台的提交；合并前又补了一处 `6783953`——信封里加 `registered`，见上面「不能用这个应用」的信封），整条分支的终审提了 4 条 Important，一轮修复后复核全部处理。合并之前做过一次隔离彩排，不碰真实栈：迁移 6 → 8 在一次性的 MySQL 8.0.45 上（和本机 `ppb-mysql` 同一个镜像、同样的启动参数）从旧二进制建的库开始跑通——展示名全部回填，chat、file、iam、mail 从逐人分配改成公开（相机原本就是公开），`base` 不动，补上 wardrobe；重复执行不变；回退（手工跑两个 down 文件、`migrate-iam -force 6`）之后再升级也通。新二进制对着这个库起得来，浏览器把登录、被拒、刷新令牌被拒都走了一遍。本机开发库里的实际取值没看（那要读真实库），所以「哪几个应用会从逐人分配变成公开」是按旧种子推出来的。
- **2026-11-30 已合进 main**（`6b32418` → `33082f9`，快进，没推送）。本机开发库当天迁移到版本 8：文件和邮箱从逐人分配变成公开（聊天、相机、认证中心原本就是公开），补上 wardrobe，分配表原来是空的、没有受影响的分配。

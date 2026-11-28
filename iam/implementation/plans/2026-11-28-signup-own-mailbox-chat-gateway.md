# 注册改造·聊天服务与网关 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 把注册门禁从聊天服务手里交还给 IAM（聊天服务删掉自己的开关和白名单、组织邀请带上免门禁标记），给 IAM 一个「只在从没有过成员资格时落位默认组织」的接口并接上，网关给新匿名接口限流、开始转发可信的客户端地址。

**Architecture:** 四个仓各改各的，靠契约对齐。ppb-chat：`contracts-im` 的 `OrgCompatService` 加一个内部 RPC，聊天服务实现它、给组织邀请链带上 `via_org_invitation`、删掉本地的注册门禁；管理端「平台设置」页只留最低客户端版本。ppb-gateway：限流路径表加 IAM 的匿名接口（地址检查单独一档），可信代理三态配置，配了才往上游写 `X-Real-IP`。ppb-base：开发配置加可信代理一项，重跑策略聚合。ppb-iam：把「落默认组织」的接口接到聊天服务上（现在传的是 nil，新人停在待落位）。

**Tech Stack:** Go 1.26、Kitex（contracts-im 的 kitexstubs 旁挂模块，kitex v0.16.3）、buf（protoc-gen-go v1.34.2）、GORM、gin（网关）、Vue 3 + Element Plus（chat-manage-web）。

**Spec:** `iam/tech/自家邮箱注册与登录即注册设计.md`（v0.3，已批准）5.2「门禁」「新人怎么进默认组织」、5.4「网关和登记」、5.5「聊天服务」、5.7「上线前置条件」；`iam/tech/注册与登录流程.md` 第 8 节；`iam/implementation/plans/2026-11-27-signup-own-mailbox-iam-backend.md` 文末「后面四份计划要知道的」。

## Global Constraints

- **一律在隔离检出里做，不碰各仓的主检出**（ppb-chat、ppb-base 里有别的会话没提交的改动）：
  - ppb-chat：`/Users/pipi-ban/Desktop/code/vscode/ppb-chat-ws/signup-own-mailbox`，分支 `feat/signup-own-mailbox`，从 main `0bec93b5` 拉出。
  - ppb-gateway：`/Users/pipi-ban/Desktop/code/vscode/ppb-gateway-ws/signup-own-mailbox`，分支 `feat/signup-own-mailbox`，从 main `bd84d81` 拉出。
  - ppb-base：`/Users/pipi-ban/Desktop/code/vscode/ppb-base-ws/signup-own-mailbox`，分支 `feat/signup-own-mailbox`，从 main `c42731a` 拉出。
  - ppb-iam：接着用 `/Users/pipi-ban/Desktop/code/vscode/ppb-iam-ws/signup-own-mailbox`（分支 `feat/signup-own-mailbox`，已有计划 1、4、5 的提交）。
- **隔离检出的容器目录里建三个符号链接（不入库）**：`ppb-chat-ws/ppb-base -> ../ppb-base`（chat-manage-web 用 `file:../../ppb-base/base-manage-web` 引底座）；`ppb-chat-ws/contracts-iam -> ../ppb-iam-ws/signup-own-mailbox/contracts-iam`；`ppb-iam-ws/contracts-im -> ../ppb-chat-ws/signup-own-mailbox/contracts-im`。后两个是给下面说的开发期 replace 桥用的——`service-im/`、`service-iam/` 的 go.mod 在检出的第二层，所以跨仓那几条写的是 `../../`（到容器目录那一层），本仓的 `../contracts-im` 就是检出根下真的那个模块目录。
- **跨仓的开发期 replace 桥**（两个仓互相要用对方的新契约，tag 还没发）：
  - `ppb-chat/service-im/go.mod` 加四条：`github.com/maibanku/ppb-chat/contracts-im => ../contracts-im`、`github.com/maibanku/ppb-chat/contracts-im/kitexstubs => ../contracts-im/kitexstubs`（任务 1 就要加——处理器要实现的新方法在没发版的契约里）；`github.com/maibanku/ppb-iam/contracts-iam => ../../contracts-iam`、`github.com/maibanku/ppb-iam/contracts-iam/kitexstubs => ../../contracts-iam/kitexstubs`（任务 2 加）。
  - `ppb-iam/service-iam/go.mod` 加两条：`github.com/maibanku/ppb-chat/contracts-im => ../../contracts-im`、`github.com/maibanku/ppb-chat/contracts-im/kitexstubs => ../../contracts-im/kitexstubs`（任务 7 加；已有的两条 contracts-iam 桥是计划 1 留下的）。
  - 桥只在这两条分支上；合并前要发 tag、抬版本、删桥——每一步都要用户点头，不在本计划里做。
- **Go 环境**：`. /Users/pipi-ban/Desktop/code/vscode/ppb-iam-ws/signup-own-mailbox/.superpowers/sdd/2026-11-27-signup-own-mailbox-iam-backend/env.sh` 会把 go1.26、buf、kitex 放进 PATH 并设 `GOWORK=off`、`GOPRIVATE`、`GOPROXY`，但它最后会 `cd` 到 iam 的检出——source 之后自己 `cd` 到要去的仓。前端 Node 在 `~/.nvm/versions/node/v24.21.0/bin`。
- **每个仓的检查命令**（动手前先各跑一遍拿基线，数字记进执行账本）：
  - ppb-chat：`contracts-im` 和 `contracts-im/kitexstubs` 下 `go build ./... && go vet ./...`；`service-im` 下 `go build ./... && go vet ./... && go test ./... -count=1 -timeout 600s`；`chat-manage-web` 下 `npm ci && npm run typecheck && npm test && npm run build`。
  - ppb-gateway：`service-gateway` 下 `go build ./... && go vet ./... && go test ./... -count=1`。
  - ppb-base：`tools/gen-routes` 下 `go test ./...`。
  - ppb-iam：`service-iam` 下 `go build ./... && go vet ./... && go test ./... -count=1 -timeout 600s`（基线 25 个包全过）。
- **生成件不手改**：`contracts-im/gen/go/im/*.pb.go` 用 buf 生成（在 `contracts-im/` 下 `buf generate --path proto/im.proto --path proto/orgcompat.proto`）；Kitex 服务组 `contracts-im/kitexstubs/im/orgcompatservice/{client,server,orgcompatservice}.go` 用 kitex v0.16.3 重生（做法同 ppb-iam 计划任务 9：临时目录里把 proto 的 `go_package` 改写到 kitexstubs 路径再 `kitex -module github.com/maibanku/ppb-chat/contracts-im/kitexstubs -type protobuf -service OrgCompatService -gen-path . -I ../proto -I ../_vendor ../proto/orgcompat.proto`，只拷回这一个服务组的三个文件）。动手前先用没改过的 proto 重生一遍，确认和提交在册的逐字节一致。别名层 `contracts-im/kitexstubs/im/orgcompat.pb.go` 是手写的：新消息各加一行 `type X = contracts.X`，接口 `OrgCompatService` 加一个方法。
- **提交**用 conventional commits，中文标题，末尾一行 `Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>`。只提交，不推送，不合并，不发 tag。
- 不要动用户没授权的东西：ppb-iam 的 `feat/bridge-retire-manage-token`、ppb-chat 的 3 个旧 stash、ppb-base 的旧 stash。

## Review Focus

1. **组织邀请来的新人，注册开关关着、邮箱也不在白名单里。** 发码和接受邀请两步都要成功——聊天服务调 IAM 时带上 `via_org_invitation`，漏带任何一步新人都会被 IAM 拒。任务 2 `TestInvitationChainCarriesOrgInvitationFlag`。
2. **被移出组织的人再次登录。** IAM 在成员登录时补位，这个人从前有过成员资格（离职行、被删的行）：不能被拉回组织，也不能报错卡住登录。任务 1 `TestJoinDefaultOrgNeverRevivesRemovedMember`。
3. **同一个新人被并发调两次落位**（IAM 注册时一次、紧接着成员登录补位一次）。只能有一行成员资格，两次都成功。任务 1 `TestJoinDefaultOrgConcurrentCallsOneRow`。
4. **客户端伪造来源地址。** 带着假的 `X-Forwarded-For` 和 `X-Real-IP` 打网关：配了可信代理之后，限流桶按真实地址算、转发给上游的 `X-Real-IP` 是真实地址；没配可信代理时，行为和现在逐字节一样。任务 5 `TestTrustedProxiesOverwriteClientHeaders`、`TestLegacyConfigLeavesHeadersUntouched`。
5. **地址检查是边输入边查的。** 不能被登录那一档的 15 次/分钟卡住（同一出口多个人同时注册时更不能），但也不能完全不限——它能探出一个地址有没有被占用。任务 5 `TestAddressCheckHasItsOwnBucket`。
6. **聊天服务里原来设着「注册关」或白名单的库。** 升级后聊天服务不再读这两个键：值要先抄到 IAM，否则开关等于被悄悄打开。这是上线顺序问题，代码保证不了，写进文档（任务 9）并在任务 3 的提交说明里写明。
7. **IAM 调聊天服务落位超时或聊天服务没起来。** 注册和登录都要照常成功，新人停在待落位，下一次登录再补。任务 7 `TestOrgJoinerFailureKeepsSignupWorking`。

---

### Task 1: 聊天服务加「新人落默认组织」的内部接口

契约和实现在同一个提交里（契约加了方法、服务端不实现的话 `service-im` 编译不过）。

**Files:**
- Modify: `contracts-im/proto/orgcompat.proto`
- Modify: `service-im/go.mod`、`service-im/go.sum`（本仓 contracts-im 和 kitexstubs 两条开发期 replace 桥）
- Modify（生成）: `contracts-im/gen/go/im/orgcompat.pb.go`、`contracts-im/kitexstubs/im/orgcompatservice/{client,server,orgcompatservice}.go`
- Modify（手写）: `contracts-im/kitexstubs/im/orgcompat.pb.go`
- Create: `service-im/internal/chatorg/join_default_org.go`
- Modify: `service-im/internal/transport/im/org_compat_kitex.go`（`OrgCompatHandler` 加方法）
- Test: `service-im/internal/chatorg/join_default_org_test.go`、`service-im/internal/transport/im/join_default_org_bufconn_test.go`

**Interfaces:**
- Produces（契约，加在 `OrgCompatService` 末尾 `Register` 之后）:
  ```proto
  // 新人落默认组织（IAM 在自助注册后、以及成员登录补位时调用；只带内部凭据，
  // 不进 AdminMethodPerms）：只在这个人从来没有过默认组织的成员资格时建一条
  // active 成员行。已经是在册成员、或者从前有过成员资格（离职、被移出）都不动——
  // 现有的 Register 落位会复活离职行，不能用在登录路径上。
  rpc JoinDefaultOrgIfNeverMember(JoinDefaultOrgIfNeverMemberReq) returns (JoinDefaultOrgIfNeverMemberResp);

  message JoinDefaultOrgIfNeverMemberReq {
    string userId = 1;   // IAM 用户 id 十进制串
    string nickname = 2; // 组织内昵称（可空）
  }

  message JoinDefaultOrgIfNeverMemberResp {
    common.BaseResp base = 1;
    bool joined = 2;        // true=调用之后是在册成员（本次新建，或本来就在册）；false=从前有过成员资格，没有动
    string memberId = 3;    // 成员 id 十进制串（joined=false 时空串）
    string workspaceId = 4; // 默认组织 id 十进制串
  }
  ```
- Produces（`chatorg`）:
  - `type JoinResult struct { Workspace *domain.ChatWorkspace; Membership *domain.ChatMembership; Joined bool; Created bool }`（`Joined=false` 时 `Membership` 为 nil；`Created` 表示本次调用新建了成员行）
  - `func (s *Service) JoinDefaultOrgIfNeverMember(userID uint64, nickname, actorKey string) (*JoinResult, *BizError)`：
    1. `userID == 0` → `ErrParam`。
    2. 解析默认组织：和开放注册同一个口径（最小 id 的 active 组织，一个都没有就自举「PPB Chat」）。
    3. 这个人在这个组织里**任何状态、删没删**的成员行都算「有过成员资格」：一行都没有才走 `CreateMembershipDirect`（`Source: "default_org_join"`、`ActorType: user`、昵称带上）；并发撞唯一键按「已经有了」处理，不算错。
    4. 回调用后的状态：有没删的、不是离职的行 → `Joined=true`；否则（只有离职行或已删的行）→ `Joined=false`，什么都不动。
- Produces（处理器）: `func (h *OrgCompatHandler) JoinDefaultOrgIfNeverMember(ctx, req *im.JoinDefaultOrgIfNeverMemberReq) (*im.JoinDefaultOrgIfNeverMemberResp, error)`——`userId` 不是非零十进制串 → `CHORG-6001`（`chatorg.ErrParam`）；审计的 actor 键用这个用户自己的 id。

- [ ] **Step 1: 基线对拍**——在临时目录用没改过的 proto 重生一遍 OrgCompatService 服务组，和提交在册的三个文件 `diff`，Expected: 逐字节一致（不一致就先停下弄清 kitex 版本和参数，不要带着差异往下做）。
- [ ] **Step 2: 写 `chatorg` 的失败测试**（夹具写法同 `register_test.go`：`newTestService`、`clearWorkspaces`）
  ```go
  func TestJoinDefaultOrgCreatesMembershipForNewcomer(t *testing.T)   // 没有过成员行：建 active 行、昵称写入、Created=true、Joined=true、审计 chat.member.created 的 source 是 default_org_join
  func TestJoinDefaultOrgIsIdempotentForMember(t *testing.T)          // 已是在册成员：不新建、不改行，Joined=true、Created=false
  func TestJoinDefaultOrgNeverRevivesRemovedMember(t *testing.T)      // 离职行、已删的行各一种：不建、不改，Joined=false、Membership=nil
  func TestJoinDefaultOrgConcurrentCallsOneRow(t *testing.T)          // 20 个 goroutine 同时调：恰好一行，全部 Joined=true
  func TestJoinDefaultOrgBootstrapsWorkspaceLikeRegister(t *testing.T) // 空库：自举默认组织；缺省组织解析和 EnsureRegisterMembership 一致
  func TestJoinDefaultOrgRejectsZeroUser(t *testing.T)
  ```
  Run: `cd service-im && go test ./internal/chatorg/ -run TestJoinDefaultOrg -count=1` Expected: FAIL（函数不存在）。
- [ ] **Step 3: 实现 `chatorg/join_default_org.go`**；跑测试到绿。
- [ ] **Step 4: 改契约并生成**：proto 加 RPC 和两个消息；`buf generate`；重生服务组；别名层加两行别名和接口方法。Run: `cd contracts-im && go build ./... && go vet ./... && cd kitexstubs && go build ./... && go vet ./...` Expected: 通过。
- [ ] **Step 5: 写处理器的失败测试**（bufconn，夹具同 `register_bufconn_test.go` 的 `newProvisionEnv`）
  ```go
  func TestJoinDefaultOrgRPCCreatesMembership(t *testing.T)  // 调 env.c.JoinDefaultOrgIfNeverMember → joined=true、memberId/workspaceId 是十进制串、库里一行
  func TestJoinDefaultOrgRPCRemainsNotRevived(t *testing.T)  // 离职后再调 → joined=false、memberId 空串、库里还是离职
  func TestJoinDefaultOrgRPCBadUserID(t *testing.T)         // userId 传 "abc"/"0"/空 → CHORG-6001
  ```
  Run: `cd service-im && go test ./internal/transport/im/ -run TestJoinDefaultOrgRPC -count=1` Expected: FAIL（编译不过：`OrgCompatHandler` 没有这个方法）。
- [ ] **Step 6: 实现处理器**；`cd service-im && go build ./... && go vet ./... && go test ./... -count=1 -timeout 600s` Expected: 全过。
- [ ] **Step 7: Commit**（ppb-chat）`git add contracts-im service-im` / `git commit -m "feat(im): 新人落默认组织的内部接口——只在从没有过成员资格时落位"`

### Task 2: 组织邀请调 IAM 时带上免门禁标记

**Files:**
- Modify: `service-im/go.mod`（另外两条 replace 桥）、`service-im/go.sum`
- Modify: `service-im/internal/client/grpc/iam/iam_provision.go`
- Modify: `service-im/internal/transport/im/org_compat_kitex.go`（`InvitationSendCode`、`AcceptInvitation`、`RegisterSendCode`、`Register` 四个调用点）
- Test: `service-im/internal/client/grpc/iam/iam_provision_context_test.go`（或同目录新文件）、`service-im/internal/transport/im/member_provision_bufconn_test.go`（`fakeIAM` 记录标记）、`service-im/internal/transport/im/invitation_gate_bufconn_test.go`（新建）

**Interfaces:**
- Consumes: IAM 分支的 `contracts-iam`——`IssueRegisterCodeRequest.via_org_invitation`（字段 2）、`RegisterWithCodeRequest.via_org_invitation`（字段 5）。
- Produces:
  - `func (c *IAMAccountClient) IssueRegisterCode(ctx context.Context, email string, viaOrgInvitation bool) *chatorg.BizError`
  - `func (c *IAMAccountClient) RegisterWithCode(ctx context.Context, email, password, code, nickname string, viaOrgInvitation bool) (userID uint64, bizErr *chatorg.BizError)`
  - 调用点：`InvitationSendCode`、`AcceptInvitation` 传 `true`；`RegisterSendCode`、`Register` 传 `false`。
  - `fakeIAM`（测试夹具）加两个字段记录最近一次请求里的标记，并可注入「没带标记就拒」的行为（回 IAM-1008）。

- [ ] **Step 1: 加另外两条 replace 桥**（指向 IAM 分支的 contracts-iam），Run: `cd service-im && go build ./...` Expected: 通过（桥指向的目录里有 `via_org_invitation` 字段）。
- [ ] **Step 2: 写失败测试**
  - 客户端层：`TestIssueRegisterCodeCarriesOrgInvitationFlag`、`TestRegisterWithCodeCarriesOrgInvitationFlag`——假来源记下请求，断言 `GetViaOrgInvitation()`。
  - 处理器层（`fakeIAM` 设成「没带标记回 IAM-1008」）：
    ```go
    func TestInvitationChainCarriesOrgInvitationFlag(t *testing.T)  // 发码 → 接受邀请（新号开箱）两步都成功；fakeIAM 记到的两个标记都是 true
    func TestOpenRegisterDoesNotCarryTheFlag(t *testing.T)           // 开放注册的发码和注册：标记都是 false（门禁由 IAM 判）
    ```
  Run: `cd service-im && go test ./internal/client/grpc/iam/ ./internal/transport/im/ -run 'CarriesOrgInvitation|DoesNotCarryTheFlag' -count=1` Expected: FAIL。
- [ ] **Step 3: 实现**；跑这两个包到绿，再 `go build ./... && go vet ./... && go test ./... -count=1 -timeout 600s` Expected: 全过。
- [ ] **Step 4: Commit**（ppb-chat）`git add service-im/go.mod service-im/go.sum service-im` / `git commit -m "fix(im): 组织邀请调 IAM 发码和注册时带上免门禁标记"`

### Task 3: 删掉聊天服务里的注册门禁和两个设置键

**Files:**
- Modify: `service-im/internal/domain/chat_platform_setting.go`（去两个键常量，注释同步）
- Modify: `service-im/internal/chatorg/platform_setting.go`（白名单只留 `min_client_version`；删 `RegisterEnabled`、`emailInWhitelist`、`EmailAllowedForRegister`）
- Modify: `service-im/internal/transport/im/org_compat_kitex.go`（删 `registerGate` 和两个调用点）
- Modify: `service-im/api/manage-http.json`（`/api/v1/manage/settings` 两条的说明文字如有「三键」「注册开关」字样一并改）
- Test: `service-im/internal/chatorg/platform_setting_test.go`（重写）、`service-im/internal/transport/im/register_bufconn_test.go`（`TestRegisterGatePlatformSetting` 换掉）、`service-im/internal/transport/im/user_compat_admin_batch1_bufconn_test.go`（涉及两个键的断言）

**Interfaces:**
- Produces:
  - `platformSettingWhitelist`、`PlatformSettingKeys()` 只剩 `domain.PlatformKeyMinClientVersion`；另外两个键再来读写 → `CHORG-6010`（白名单外键）。
  - 开放注册接口 `RegisterSendCode` / `Register` 不再自己判开关和白名单：冷却、查重、调 IAM 的顺序不变，门禁的错误码来自 IAM（`IAM-1008` 注册暂未开放、`IAM-1010` 域名不在开放名单、`IAM-1013` 自家域名），经 `iamErrToManage` 原样透传。
  - `REG-4030`、`REG-4031` 两个码不再出现。

- [ ] **Step 1: 改测试，先让它红**
  - `platform_setting_test.go`：`TestPlatformSettingBasics` 改用 `min_client_version`；新增 `TestRegisterKeysAreNoLongerKnown`（读写 `register.enabled`、`register.email_domain_whitelist` 都回 `CHORG-6010`）；删 `TestRegisterEmailWhitelist`。
  - `register_bufconn_test.go`：`TestRegisterGatePlatformSetting` 换成 `TestRegisterNoLocalGateIAMDecides`——`fakeIAM` 发码回 IAM-1008 时，`RegisterSendCode` 的 BaseResp 就是 `IAM-1008`，不再是 `REG-4030`；`fakeIAM` 正常时发码成功（哪怕库里还留着 `register.enabled=false` 的旧数据行）。
  Run: `cd service-im && go test ./internal/chatorg/ ./internal/transport/im/ -run 'PlatformSetting|RegisterKeys|NoLocalGate' -count=1` Expected: FAIL。
- [ ] **Step 2: 实现**；跑全量 Expected: 全过。
- [ ] **Step 3: Commit**（ppb-chat）`git add service-im` / `git commit -m "refactor(im): 删掉聊天服务自己的注册门禁和两个设置键——门禁归 IAM"`（提交说明里写明：升级前要把这两个键的现值抄到 IAM，见文档《注册与登录流程》第 8 节）

### Task 4: 聊天管理端「平台设置」页只留最低客户端版本

**Files:**
- Modify: `chat-manage-web/src/api/ops/settings.ts`、`chat-manage-web/src/views/ops/SettingsView.vue`、`chat-manage-web/src/views/ops/SettingsView.test.ts`

**Interfaces:**
- Produces: `SETTING_KEY_META` 只剩 `min_client_version`；页面只剩一行「最低客户端版本」（保存前确认、保存后刷新的写法不变）；页面顶部一句说明：「注册开关和外部邮箱域名白名单改到 IAM 管理端「注册管理 → 平台设置」里设置，聊天服务不再单独保存。」`DEFAULT_HINT` 去掉两个键。
- 注意：ppb-chat 主检出里的 `SettingsView.vue` 有别的会话没提交的改动（去掉玻璃主题那一批）。本任务只在隔离检出里改；合并时两边都会动这个文件，汇报时点出来。

- [ ] **Step 1: 改测试**（mock 的 `SETTING_KEY_META` 只留一键；用例：`加载回显`、`保存文本键`、`v-perm`；新增 `页面说明指向 IAM 管理端`）；Run: `npm test -- src/views/ops/SettingsView.test.ts` Expected: FAIL。
- [ ] **Step 2: 实现**；`npm run typecheck && npm test && npm run build` Expected: 全过。
- [ ] **Step 3: Commit**（ppb-chat）`git add chat-manage-web/src` / `git commit -m "refactor(chat-manage-web): 平台设置页只留最低客户端版本"`

### Task 5: 网关——限流路径表和可信代理

**Files:**
- Modify: `service-gateway/internal/middleware/login_ratelimit.go`
- Modify: `service-gateway/internal/config/gateway_config.go`（`ServerConfig` 加 `TrustedProxies`）
- Modify: `service-gateway/boot_wire.go`（`buildTransparentShell`）
- Test: `service-gateway/internal/middleware/login_ratelimit_test.go`、`service-gateway/internal/config/gateway_config_test.go`（三态解析；文件名以现有的为准）、`service-gateway/boot_wire_client_ip_test.go`（新建）

**Interfaces:**
- Produces（限流）:
  - `loginRLProtected` 加 5 条登录类：`/iam/api/v1/login/code`、`/iam/api/v1/login/code/verify`、`/iam/api/v1/register/complete`、`/iam/api/v1/register/own`、`/iam/api/v1/register/own/recovery-code`（和现有的在同一个计数桶里，每 IP 每分钟 15 次不变）。
  - 新的一档给边输入边查的接口：`func NewLookupRateLimiter() *LoginRateLimiter`——保护 `lookupRLProtected = {"/iam/api/v1/register/own/check"}`，每 IP 每分钟 `lookupRLMax = 60` 次，窗口同 `loginRLWindow`，超限回同一个 429 信封。`LoginRateLimiter` 的结构改成带自己的路径表和上限（现有的 `NewLoginRateLimiter()` 行为不变）。
- Produces（可信代理）:
  - 配置 `server.trusted_proxies`：`*[]string`——没写这个键（nil）= 现状；`[]` = 不信任任何转发头；写了地址或网段 = 只信任这些代理发来的 `X-Forwarded-For`。
  - 写了之后（nil 以外）：`buildTransparentShell` 里 `r.SetTrustedProxies(*cfg.Server.TrustedProxies)`；转给上游之前把客户端自带的 `X-Real-IP` 换成 `c.ClientIP()`（先删后设）。没写：不设可信代理、不动任何请求头，行为和现在逐字节一样。
  - 只影响走透明代理的请求（`NoRoute` 那一段）；静态托管和 `/ping` 不变。
- IAM 分支的 `api/policies/user.yaml`：`user.PostRegisterOwnCheck` 的 `rate_limit` 改成 `lookup-ip-burst`，文件头加一行词表说明（`none` / `login-ip-burst` / `lookup-ip-burst` 各是什么）。这一处改在 ppb-iam，和任务 7 一起提交。

- [ ] **Step 1: 写限流的失败测试**
  ```go
  func TestLoginRateLimitCoversIAMAnonymousPosts(t *testing.T)  // 5 条路径各打到第 16 次 → 429；GET /iam/api/v1/register/policy 不受限
  func TestAddressCheckHasItsOwnBucket(t *testing.T)             // 地址检查打满 15 次之后登录类仍然放行；地址检查到第 61 次才 429
  ```
  Run: `cd service-gateway && go test ./internal/middleware/ -count=1` Expected: FAIL。
- [ ] **Step 2: 实现限流**；跑到绿。
- [ ] **Step 3: 写可信代理的失败测试**
  ```go
  // 配置解析
  func TestTrustedProxiesTriState(t *testing.T)              // 没写 → nil；[] → 非 nil 的空切片；列表 → 原样
  // 外壳行为（假上游把收到的 X-Real-IP / X-Forwarded-For 回显出来）
  func TestTrustedProxiesOverwriteClientHeaders(t *testing.T) // trusted_proxies: []：带假 XFF 和假 X-Real-IP 的请求 → 上游收到的 X-Real-IP 是客户端的真实地址、没有 XFF
  func TestTrustedProxyChainKeepsRealClient(t *testing.T)    // trusted_proxies: [127.0.0.1]：XFF "1.2.3.4, 5.6.7.8" → 上游收到 X-Real-IP = 5.6.7.8（最后一个不是可信代理的那一跳）
  func TestLegacyConfigLeavesHeadersUntouched(t *testing.T)   // 没写：上游收到的 X-Real-IP 和客户端发来的一样（原样透传），没有 XFF（Rewrite 模式下 Go 会剥掉客户端带来的 X-Forwarded-*）——和现状逐字节一样
  func TestSpoofedForwardedForCannotEscapeLoginRateLimit(t *testing.T) // trusted_proxies: []：每次换一个假 XFF 打登录接口，第 16 次 429
  ```
  Run: `cd service-gateway && go test ./internal/config/ ./ -run 'TrustedProx|LegacyConfig|SpoofedForwarded' -count=1` Expected: FAIL。
- [ ] **Step 4: 实现可信代理**；`go build ./... && go vet ./... && go test ./... -count=1` Expected: 全过。
- [ ] **Step 5: Commit**（ppb-gateway，两个提交：限流一个、可信代理一个）

### Task 6: 底座——开发配置和策略聚合

**Files (ppb-base):**
- Modify: `deploy/config/gateway.yaml`（`server:` 下加 `trusted_proxies: []`，带注释）
- Modify（生成）: `deploy/config/api-policies/user.yaml`（从 IAM 分支重新聚合）

- [ ] **Step 1**: `gateway.yaml` 加配置；注释写明三态含义、生产要填前置代理的地址。
- [ ] **Step 2**: `PPB_IAM_DIR=/Users/pipi-ban/Desktop/code/vscode/ppb-iam-ws/signup-own-mailbox bash deploy/scripts/aggregate-api-policies.sh`；Run: `git status --short deploy/config/api-policies/` Expected: 只有 `user.yaml` 变化，内容等于 IAM 分支的 `api/policies/user.yaml`（任务 7 提交之后再跑一遍，把 `lookup-ip-burst` 那一处带上）。
- [ ] **Step 3**: `cd tools/gen-routes && go test ./...` Expected: 全过（兄弟仓不可达时跨仓对拍会跳过，属预期）。
- [ ] **Step 4: Commit**（ppb-base）`git add deploy/config` / `git commit -m "chore(deploy): 网关开发配置加可信代理；策略聚合跟上 IAM 的注册接口"`（提交说明里写明：要等 ppb-iam 的分支合并之后再合并，否则主干上「聚合和五个源一致」的测试会红）

### Task 7: IAM 把「落默认组织」接上聊天服务

**Files (ppb-iam):**
- Modify: `service-iam/go.mod`（两条 contracts-im 的 replace 桥）、`service-iam/go.sum`
- Modify: `service-iam/cmd/server/im_outbound.go`（`imOutbound` 加 `orgJoiner`；Kitex 和 grpc-go 两个薄包各加 `JoinDefaultOrgIfNeverMember`）
- Modify: `service-iam/cmd/server/boot_wire.go`（`signupDeps{… orgJoiner: imDeps.orgJoiner}`，去掉「orgJoiner 传 nil」的注释）
- Modify: `service-iam/cmd/server/signup_wiring.go`（文件头注释同步）
- Modify: `service-iam/api/policies/user.yaml`（任务 5 说的那一处）
- Test: `service-iam/cmd/server/im_outbound_test.go`、`service-iam/cmd/server/signup_wiring_test.go`

**Interfaces:**
- Consumes: `signup.OrgJoiner`（`internal/signup/ports.go`，已有）、任务 1 的 RPC。
- Produces:
  - `imOutbound.orgJoiner signup.OrgJoiner`——两路薄包都把 `userId` 格式化成十进制串、带上昵称去调；传输错误原样回；`Base.BizCode` 非空回 `error`（带码和文案）。
  - 装配后 `signupWiring` 拿到的不再是 nil：自家邮箱注册、验证码登录建号的人会落进默认组织，资料上的落位状态由待落位改成已落位（`signup.Service` 里已有的逻辑，没变）。

- [ ] **Step 1: 加两条 replace 桥**（指向聊天分支的 contracts-im）；Run: `cd service-iam && go build ./...` Expected: 通过（桥指向的目录里有 `JoinDefaultOrgIfNeverMember`）。
- [ ] **Step 2: 写失败测试**
  ```go
  func TestKitexOrgJoinerSendsUserIDAndNickname(t *testing.T)   // 假 Kitex 服务端收到 userId 十进制串和昵称；成功 → nil
  func TestOrgJoinerReportsBizError(t *testing.T)               // 服务端回 BizCode → error 里有这个码
  func TestSignupWiringGetsOrgJoiner(t *testing.T)              // newIMOutbound 的产物装配进 signupDeps 后，signupWiring 收到的 orgJoiner 不是 nil
  func TestOrgJoinerFailureKeepsSignupWorking(t *testing.T)     // 聊天服务回错 / 超时：注册照常成功，资料停在待落位（signup 包里已有同类用例就复用，只补装配这一层）
  ```
  Run: `cd service-iam && go test ./cmd/server/ -run 'OrgJoiner' -count=1` Expected: FAIL。
- [ ] **Step 3: 实现**；`go build ./... && go vet ./... && go test ./... -count=1 -timeout 600s` Expected: 25 个包全过。
- [ ] **Step 4: Commit**（ppb-iam）`git add service-iam` / `git commit -m "feat(iam): 自助注册的新人落进聊天默认组织"`；回到任务 6 的 Step 2 重跑聚合并提交到 ppb-base。

### Task 8: 两个真服务走一遍

起一套一次性的环境（放 `/tmp`，不入库）：这条分支的聊天服务（临时 SQLite，RPC 和 HTTP 换成不占用的端口，比如 18102 / 18112）和这条分支的 IAM（临时 SQLite，18107 / 18117，验证码只记日志，`grpc_dependencies.im_service.address` 指向聊天服务，假邮箱服务同计划 5 的验收）。

要走的流程：
1. 自家邮箱注册一个人（经 IAM 的 `POST /iam/api/v1/register/own`）→ 聊天服务的库里多一行 active 成员、在默认组织里；IAM 这个人资料的落位状态是「已落位」。
2. 外部邮箱第一次验证码登录（自动建号）→ 同样落进默认组织。
3. 把这个人改成离职，再触发一次补位（直接调聊天服务的 RPC，或再注册一个号后用 SQL 造一条离职行再走成员登录的补位钩子）→ 不被拉回。
4. 聊天服务的开放注册接口（`POST /api/v1/user/register/send-code`）在 IAM 开关关着时回的是 IAM 的码。
5. 网关（这条分支的二进制，`trusted_proxies: []`）架在前面：带假 `X-Real-IP` 打 IAM，IAM 日志里按来源计的键是真实地址；地址检查打 60 次以上回 429、登录不受影响。

看着不对的回到前面的任务改，改完重跑各仓的检查。

- [ ] **Step 1: 起环境**（脚本写在 `/tmp`）
- [ ] **Step 2: 走流程、记录证据**（SQL 查询结果、`curl` 的响应）
- [ ] **Step 3: 停掉环境，清掉 `/tmp` 下的东西**

### Task 9: 文档

**Files:**
- Modify（ppb-docs，分支 `docs/signup-own-mailbox`）: `iam/tech/注册与登录流程.md`（第 8 节门禁表、上线顺序：聊天服务升级前先把两个键的现值抄到 IAM；网关要配可信代理）、`iam/tech/自家邮箱注册与登录即注册设计.md`（实施状态）
- Modify（各仓 README，只改和这次改动有关的句子）: `ppb-gateway` 的配置说明、`ppb-chat/service-im/README.md`

- [ ] **Step 1–3: 改文档并各自提交**（ppb-docs `docs(iam): 注册门禁归 IAM 之后的上线顺序`）

---

## 本计划做完后的状态

新人会自动进聊天的默认组织（之前停在待落位）；组织邀请不再受注册开关和白名单影响，所以从这一批上线起，关注册开关、配白名单都是安全的；网关给新的匿名接口限流，配了可信代理之后 IAM 的「按来源计猜码次数」才生效。

**上线顺序（错了会出行为变化）：**
1. 发 tag：contracts-im 和 kitexstubs 的新版本（ppb-chat 仓）、contracts-iam 的新 tag（ppb-iam 仓，计划 1 就欠着）；ppb-chat 和 ppb-iam 抬版本、删开发期 replace 桥。
2. IAM 先上（开关缺省开、不配白名单，行为和上线前一致）。
3. 聊天服务升级**之前**，把它库里 `chat_platform_setting` 两个键的现值抄到 IAM 管理端「注册管理 → 平台设置」；升级之后聊天服务不再读它们。旧的两行数据可以留着不管（读不到了），也可以删。
4. ppb-base 的策略聚合提交在 ppb-iam 分支合并之后合并。
5. 网关：生产配置的 `server.trusted_proxies` 填前置代理的地址。不填的话行为和现在一样——IAM 按来源计的猜码限制不生效，网关自己的限流仍然可以被伪造的 `X-Forwarded-For` 绕过。
6. 残余风险：IAM 的 HTTP 口如果绕过网关直接可达，带着假的 `X-Real-IP` 打它仍然能换一个计数桶（按邮箱的那一份限制照常生效）。IAM 的端口不该对外暴露。

## 留给后面的话

- 聊天服务的开放注册接口（`/api/v1/user/register*`）现在没有客户端在用；设计说要不要下线另行决定，这次没动。
- ppb-base 的接口盘点工具（`tools/endpoint-audit`）里 IAM 的手写清单早就和代码对不上了（路径和行号都是旧的），这次不补。

## 实施记录（2026-11-28）

执行方式：同一个会话里逐任务做，每个行为先写失败的测试再实现；最后由一个全新上下文的评审者通读五个仓的改动。都只提交在各自的分支 `feat/signup-own-mailbox` 上，**没合并、没推送**。

### 提交

| 仓 | 范围 | 提交 |
|---|---|---|
| ppb-chat | `0bec93b5..f65c3f23` | `ecae8360` 新人落默认组织的内部接口 · `b68507f7` 组织邀请带免门禁标记 · `564603d5` 删聊天自己的注册门禁和两个设置键 · `9279acbd` 管理端平台设置页只留最低客户端版本 · `f65c3f23` README |
| ppb-gateway | `bd84d81..06ba9ad` | `bbfbf47` 限流两档 · `bf28b61` 可信代理 · `041587a` 文档 · `06ba9ad` 评审修复（列表模式不再信 `X-Real-IP`、没配时启动提醒） |
| ppb-base | `c42731a..9d8bc2c` | `3912866` 开发配置和策略聚合 · `9a3d4f2` 聚合跟上 `lookup-ip-burst` · `9d8bc2c` 配置注释同步 |
| ppb-iam | `4466a33..735de2e` | `735de2e` 注册服务接上聊天服务的落位接口 |
| ppb-docs | `fcb558c` 本计划 · `49d86c4` 上线说明 · `d831ae2` 评审后的上线说明 · 本记录 | |

检查：聊天服务 24 个包、网关 5 个包、IAM 25 个包、底座 `tools/gen-routes`（跨仓对拍全部真跑、没有跳过）全过；聊天管理端 typecheck、96 个用例、build 通过。另外用四个仓的真二进制搭了一套一次性环境走了一遍（经网关注册 → 聊天库里多一行默认组织的 active 成员；被移出组织的人再次登录不被拉回；聊天服务的开放注册接口回 IAM 的码；地址检查第 61 次 429；配了可信代理之后伪造来源地址换不了计数桶，没配可以），以及新 IAM 对旧聊天服务（注册和登录照常，新人停在待落位）。

### 评审结论

Critical 0 / Important 1 / Minor 8，另有 11 条评审者列为「不下判断」。Important 和两条按影响重新定级的文档问题都修了；Minor 留着 4 条没修。

修了的：

1. **可信代理写成列表时，限流仍然信客户端自带的 `X-Real-IP`。** gin 缺省的来源头是 `[X-Forwarded-For, X-Real-IP]`，前置代理没带 XFF 时就退而信后者。实测换着伪造 `X-Real-IP` 第 16 次照样放行。修法：设了可信代理之后把来源头收成只有 `X-Forwarded-For`（网关 `06ba9ad`）。同时把文档的前提写清：**前置代理必须改写 `X-Forwarded-For`**，不改写的话全体用户共用代理那一个桶。
2. **上线步骤里「抄值」的时机和「IAM 先上之后不要关开关」打架。** 改成同一个变更窗口：先把聊天服务的全部实例升级完，紧接着在 IAM 里设开关和白名单；并写明聊天服务不得先于 IAM 上线。
3. **`trusted_proxies:` 写了键却留空解析成「没写」。** 启动时加一条提醒，文档注明要表达「不信任任何代理」必须写 `[]`。
4. 文档里「不填的后果」说得过头（前置代理改写 `X-Real-IP` 的话 IAM 其实拿得到地址）、设计文档第 3 节还写着「门禁在聊天服务」——都改准了。

### 替用户做的判断（偏离或细化了计划的地方）

- `joined=false`（这个人从前有过成员资格，聊天服务没动）在 IAM 这边**算成功**：资料状态记成已落位，不再每次登录重试。否则这样的人每次登录都会再调一次聊天服务，永远不会停。
- `buildTransparentShell` 改成回 `(*gin.Engine, error)`：可信代理写错时拒绝启动，而不是带着一半的配置跑。
- 请求头改写只放在透明分派那一段（`NoRoute`），静态托管和 `/ping` 一字不动。
- 网关自己的配置模板和开发默认值里，`trusted_proxies` 只写注释、不写键：模板不替部署方做选择（写 `[]` 会让每一个前面有代理的部署全体共用一个桶）。
- 网关没配可信代理时**不**用用例钉住「限流仍可绕过」，也不钉住「IAM 原有的登录接口不受限」——那两个是既有缺口，钉住会让以后修它们时看起来像回归。
- 聊天服务里「从来没有成员资格」只看默认组织；多加了两条用例：别的组织里的行不算、这个内部接口不带内部凭据调不到。
- 假 IAM 按 server-iam 真实的门禁语义仿真（发码查白名单不查开关，注册两者都查），没有照计划里「没带标记一律回 IAM-1008」——那个码真 IAM 在发码时根本不回。
- 「开放注册不带标记」那条用例在实现之前就是绿的，它是反向对照（把任一调用点改成带标记，它变红）。
- 自举默认组织的审计带上来源（`open_register` / `default_org_join`），不然登录路径触发的自举会被记成一次开放注册。
- 平台设置页删到只剩一行后，原来「保存开关」的确认流程没有东西可挂，一并删了；根节点那一行故意没动（主检出里别的会话正在改同一行，合并时不会冲突）。
- IAM 这边多加了一条整机装配后的端到端用例（经 HTTP 注册 → 聊天服务收到这个人的编号和昵称 → 状态已落位）：计划里的用例只证明到装配函数，证明不了 `boot_wire` 真的把落位面传了进去。判「钩子装上了」用的是反射读 `memberauth` 的未导出字段，没有为测试给产品代码加访问器。
- Kitex 发现那一路在没有 etcd 的机器上只验了装配（把解析器指向一个没人听的端口），调用本身由回环用例覆盖。
- 聚合策略清单时四个兄弟仓的路径都要覆盖（计划只说了一个）；在 `ppb-base-ws/` 下建了指向各仓的符号链接，让跨仓对拍真的跑而不是跳过。
- 开发期的本地 replace 桥一共五处（比计划多一处）：`ppb-chat/contracts-im/kitexstubs/go.mod` 也要一条——别名层引用了没发版的类型，这个模块单独编译时得指向同仓目录。
- 任务编号、错误码之类的小出入：处理器的参数错误用的是 `CHORG-9001`（计划写成了 `CHORG-6001`）；`TestBatch1ResolvePlatformSettings` 的键数从 3 改成 1（计划没列这个文件）。

### 没修的 Minor

- 落默认组织的「先查后建」不在同一个事务里：两个调用之间管理员恰好把刚建的行离职，会走一次复活。窗口是毫秒级，还要恰好有人在那一刻操作。
- `signup_wiring.go` 里有一段注释和它要说明的函数之间隔了空行（只是注释位置）。
- 新加的 proto 字段写的是 `userId`，同一文件里开放注册那几个消息用的是 `user_id`。Go 字段名不受影响；发 tag 之前想统一的话要改了重生成。
- 测试夹具里的假 IAM 用业务码回错，真 IAM 的发码和注册用的是 gRPC 状态错误；两种形状产品代码都处理，状态错误那一条有别的用例覆盖，真形状只有已经拆掉的走查环境跑过。
- `service-im` 里的 `TestCoalesceBurst` 计时抖动（单独跑 20 次挂 1 次），和这次改动无关。

### 评审者不下判断、我来裁定的

- 验证码登录建号时不落组织，第一次成员登录时才落：计划 1 定的，对用户是同一次登录里完成。**成立。**
- 资料状态对「从前有过成员资格」的人显示已落位，字面上不真：设计 5.2 明确写了。**成立。**
- 「默认组织」取最小 id 的 active 组织而不是固定的「PPB Chat」：开放注册的既有口径。**成立。**
- 地址检查 60 次/分钟/IP 仍然能探出某个自家地址有没有被占：设计本来就要向导显示「已被占用」，数字是设计定的。**成立**，代价是这个额度内可以被枚举。
- 登录类 15 次/分钟/IP 和成员登录两步链共用一个桶：设计定的数字，旧路径原本如此。**成立**，代价是同一出口一分钟里很多人登录会撞 429。
- 限流按路径字面匹配：我另做了探针——双斜杠、`.` 段、百分号编码的字母都会被限；多一个斜杠、带分号、带空格、`%2f` 能过限流器，但 IAM 只登记了精确路径，这些到 IAM 都是 404。这五条接口上**利用不了**；聊天服务自己的 HTTP 面是既有情况，没测。
- **按来源计的邀请码锁死现在真的会生效**：网关配了可信代理之后，同一个出口（比如一个公司网络）的人共用一个按来源的桶，一个人连错 5 次，这个出口 10 分钟内正确的邀请码也会被拒。这是设计定的（按来源地址和按邮箱各计），已写进《注册与登录流程》第 8 节。**成立，但要让用户知道这个后果。**
- 旧聊天服务对未知方法回的 gRPC 码是 `Canceled` 而不是 `Unimplemented`：旧版本的行为，IAM 这边一律按落位失败处理。**成立。**
- `service-im` 启动时 `redis.addr` 为空会 panic：主干既有，不在本计划里。**没修，已告诉用户。**
- `TestCoalesceBurst` 抖动、网关两个文件原有的 gofmt 漂移：既有。**没动。**
- IAM 原有的 `/iam/api/v1/login`、`/register`、`/register/code`、`/password/*` 仍然没有网关限流：设计里明说的既有缺口，这一期只加新接口。**没动，已告诉用户。**

### 遗留

- 五处本地 replace 桥都要等 `contracts-im`、`contracts-iam`（和各自的 `kitexstubs`）发了新 tag 再删；在那之前两个服务仓谁都编不过对方已发布的版本。
- 真二进制走查没覆盖 Kitex 发现那一路（这台机器没有 etcd）。
- 这台机器上 IAM、聊天服务、网关跑的仍是主干的旧代码，没有换成分支上的。

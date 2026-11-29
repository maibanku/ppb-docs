# 业务线登录阶段一 · 收尾（网关限流、底座名册与开发配置、本机走通）实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 把阶段一收口：登录上下文接口在网关上按来源地址限流；底座的应用清单补上 mail 和 wardrobe；本机开发栈接通邮箱网页的登录；最后在本机用真浏览器把阶段一的四条验收走一遍。

**Architecture:** 网关和底座各在自己的仓里改，互不依赖。网关只动限流中间件的一张路径表和「数哪些方法」；底座动应用清单、IAM 的开发配置、`start-all.sh` 的一个环境变量，以及（等 ppb-iam 合并之后）策略聚合的产物。本机走通排在最后，前面三个仓都合并之后做，那时 8240、8273 上跑的就是新代码。

**Tech Stack:** Go 1.26、gin（网关）；Vue 3 + vitest（底座）；bash、MySQL 8、真浏览器（playwright-core 加本机 Chrome）。

**Spec:** `architecture/business-line-boundary-and-login-navigation-design.md`（v0.2）的 5.2 末段、5.4「怎么区分是哪条业务线」里的「匿名可调，按来源地址限流」、5.5 里网关和底座两行、5.6 的上线顺序；第 6 节第 1、2、13 条。

## 全局约束

- 三个仓的工作区，执行时都用 superpowers:using-git-worktrees 建，下文路径相对各自检出的根：
  - ppb-gateway：`/Users/pipi-ban/Desktop/code/vscode/ppb-gateway-ws/business-line-login`，分支 `feat/business-line-login`，从 `main`（`06ba9ad`）拉出。任务 1。
  - ppb-base：`/Users/pipi-ban/Desktop/code/vscode/ppb-base-ws/business-line-login`，分支 `feat/business-line-login`，从 `main`（`9d8bc2c`）拉出。任务 2 到 4。**ppb-base 的主检出里有没提交的改动，不要在那里改。**
  - ppb-mail：只有任务 5 要在主检出里放一个不入库的 `.env.local`。
- ppb-base 的检出是隔离的，底座前端解析兄弟仓靠的是相对路径，所以在容器目录 `ppb-base-ws/` 下给 `ppb-chat`、`ppb-iam`、`ppb-file`、`ppb-camera`、`ppb-mail` 各建一个指向 `../ppb-<名字>` 的符号链接（只在容器目录里，不入库），再在检出的 `base-manage-web/` 和 `platform-manage-web/` 里各跑一次 `npm ci`（后者不装的话类型检查会把 `vite` 的类型解析丢，报一串隐式 any）。
- Go 工具链：`export PATH=/Users/pipi-ban/sdk/go1.26.0/bin:/Users/pipi-ban/go/bin:$PATH`、`GOWORK=off`、`GOPRIVATE='github.com/maibanku/*,github.com/ppbchat/*'`、`GOPROXY=https://goproxy.cn,direct`。Node 在 `~/.nvm/versions/node/v24.21.0/bin`。
- 基线（2026-11-29 在各自的 main 上量过）：网关 `cd service-gateway && go build ./... && go vet ./... && go test ./... -count=1 -timeout 600s` 是 5 个包 ok；底座 `base-manage-web/` 下 `npm run typecheck` 通过、`npm test` 是 23 个文件里 294 个用例过、1 个不过——不过的那个是 `standalone-entry.test.ts`（写死了 iam 插件 13 条路由，实际是 16 条），和这份计划无关，不要去修它，也别让它变多。
- **合并顺序**（每一步合并都要用户点头）：ppb-iam 的 `feat/business-line-login`（后端和前台两份计划的提交）先合；任务 4 的策略聚合必须在它之后；任务 5 在三个仓都合并之后。
- 路由清单 `deploy/route-manifest.yaml` 这次不用动：网关把 `/iam/*` 整段透传给 IAM，新接口不需要逐条登记（`register/policy` 那一批也是这样）；清单里的服务和名册本来就是对得上的（im 对 chat，iam、file、camera、mail 各自对应，wardrobe 没有经网关的后端）。
- 提交用 conventional commits，中文标题，末尾一行 `Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>`。只提交，不推送，不合并。

## Review Focus

1. **登录上下文是 GET。** 限流器原来只数 POST，照原样加路径等于没限。→ 任务 1 `TestLoginContextGetCountsInLookupBucket`。
2. **登录那一档不能因为这次改动开始数 GET。** 登录页自己会发 GET，数进去会白白吃掉登录的额度。→ 任务 1 `TestLoginLimiterStillCountsOnlyPost`。
3. **显式配了跨源白名单，原来靠回落生效的两个回环地址就不再生效。** 门户用回环地址访问时可能读不到跨源响应。→ 任务 3 把它们写进列表，任务 5 用 `curl` 带回环的 `Origin` 核对。
4. **策略聚合先于 ppb-iam 合并就提交。** 主干上「聚合和各源一致」的对拍会变红。→ 任务 4 写明了前置条件。
5. **开发客户端的回调地址不能漏到生产。** `start-all.sh` 的缺省值只在非 prod 下设；IAM 只在签发者是 `http://` 时才读它。→ 任务 3 的写法约束，没有自动化测试，靠任务 5 开头那一步的代码走查。

---

### Task 1: 网关——登录上下文接口进限流

**Files:**
- Modify: `service-gateway/internal/middleware/login_ratelimit.go`
- Modify: `service-gateway/internal/middleware/login_ratelimit_test.go`
- Modify: `service-gateway/README.md`（「匿名面限流与客户端地址」一节）

**Interfaces:**
- Produces:
  - `LoginRateLimiter` 多一个字段 `methods map[string]bool`（这一档数哪些请求方法）。
  - `newRateLimiter(protected map[string]bool, max int, methods ...string) *LoginRateLimiter`；`NewLoginRateLimiter()` 传 `"POST"`，`NewLookupRateLimiter()` 传 `"POST"`、`"GET"`。导出的两个构造函数签名不变，`boot_wire.go` 不用改。
  - `allow`：路径不在表里、或者方法不在 `methods` 里，直接放行。
  - `lookupRLProtected` 加 `"/iam/api/v1/login/context": true`。限流档位不变：这一档每个地址每分钟 60 次，和地址检查共用计数。

- [ ] **Step 1: 写失败的测试**（`login_ratelimit_test.go`，用现成的 `postFrom`）

```go
// TestLoginContextGetCountsInLookupBucket 登录上下文是 GET，也要计数：
// 同一地址 60 次都放行，第 61 次 429；它不打进登录那一档（NewLoginRateLimiter
// 单独挂上时，这个路径发多少次 GET 都是 200）。
func TestLoginContextGetCountsInLookupBucket(t *testing.T)
// TestLoginLimiterStillCountsOnlyPost 登录那一档照旧只数 POST：
// 对 /iam/api/v1/login/code 连发 30 次 GET 都是 200，接着发 15 次 POST 也都放行。
func TestLoginLimiterStillCountsOnlyPost(t *testing.T)
```

- [ ] **Step 2: 跑测试确认失败**

Run: `cd service-gateway && go test ./internal/middleware/ -run 'LoginContextGetCounts|StillCountsOnlyPost' -count=1`
Expected: FAIL，第 61 次 GET 还是 200。

- [ ] **Step 3: 实现并改注释**

按 Interfaces。文件头和 `lookupRLProtected` 的注释改成：「地址检查和登录上下文」一档，每个地址每分钟 60 次，对 POST 和 GET 都计数；登录类那一档仍然只数 POST。

- [ ] **Step 4: 跑测试确认通过，再跑全量**

Run: 全局约束里网关的全量命令。
Expected: PASS；既有的 `TestAddressCheckHasItsOwnBucket`、`TestLoginRateLimitCoversIAMAnonymousPosts` 不受影响；5 个包 ok。

- [ ] **Step 5: README**

`service-gateway/README.md` 那一节：开头「只对写死的路径表里的 POST 计数」改成「登录类那一档只数 POST；地址检查那一档对 POST 和 GET 都计数」；表格里「地址检查」一行加上 `GET /iam/api/v1/login/context`（登录页按授权事务取目标应用的名字），说明那一段补一句它为什么要限——事务编号是按时间递增的，不限就能成批地试。

- [ ] **Step 6: Commit**

```bash
git add service-gateway/internal/middleware service-gateway/README.md
git commit -m "feat(gateway): 登录上下文接口进限流，地址检查这一档开始数 GET"
```

---

### Task 2: 底座——应用清单补上 mail 和 wardrobe

底座的应用清单是管理台应用选择器的标签来源。mail 现在靠「查不到就用键名」显示成 `mail`，wardrobe 在 IAM 那边登记之后这里也要有。

**Files:**
- Modify: `base-manage-web/src/core/app-domains.ts`
- Test: `base-manage-web/src/core/__tests__/app-domains.test.ts`

**Interfaces:**
- Produces:
  - `APP_KEYS` 末尾加 `'mail'`、`'wardrobe'`。
  - `APP_KEY_LABELS` 加 `mail: 'mail · 邮箱'`、`wardrobe: 'wardrobe · 衣橱'`。
  - 文件头注释改成：和 IAM 应用登记表（`ppb_iam.applications`）对齐，增减应用时两边一起改。

- [ ] **Step 1: 写失败的测试**

```ts
describe('应用清单', () => {
  it('和 IAM 应用登记表对得上：八个，不多不少', () => {
    // [...APP_KEYS].sort() 等于 ['base','camera','chat','file','iam','mail','platform','wardrobe'].sort()
  })
  it('每个应用都有标签，标签里不只剩键名', () => {
    // 对每个键：APP_KEY_LABELS[k] 存在，且不等于 k
  })
})
```

- [ ] **Step 2: 跑测试确认失败**

Run: `cd base-manage-web && npm test -- src/core/__tests__/app-domains.test.ts`
Expected: FAIL，`APP_KEYS` 里没有 `mail`。

- [ ] **Step 3: 实现**

- [ ] **Step 4: 跑测试确认通过，再跑全量**

Run: `cd base-manage-web && npm test && npm run typecheck`
Expected: 新用例过；仍然只有 `standalone-entry.test.ts` 那 1 个不过（295 个过）；typecheck 通过。`AdminLayout` 里用 `APP_KEY_LABELS[key] ?? key` 的地方不用改。

- [ ] **Step 5: Commit**

```bash
git add base-manage-web/src/core
git commit -m "feat(base-manage-web): 应用清单补上 mail 和 wardrobe"
```

---

### Task 3: 底座——IAM 的开发配置

邮箱网页要跨源访问签发者（取 discovery、换令牌），它的源得进 IAM 的跨源白名单；它的回调地址要登记进开发客户端，用局域网地址访问时回调的地址随机器变，所以由 `start-all.sh` 传。

**Files:**
- Modify: `deploy/config/iam.yaml`
- Modify: `deploy/scripts/start-all.sh`

**Interfaces:**
- Produces:
  - `deploy/config/iam.yaml` 的 `cors_allowed_origins` 从空列表改成四项：`http://127.0.0.1:8240`、`http://127.0.0.1:8241`、`http://127.0.0.1:8273`、`http://192.168.3.55:8273`。注释写明两件事：显式配置之后开发态不再回落到前两个的缺省值，所以它们必须留在列表里；最后一项是这台开发机的局域网地址，换机器要改。
  - `start-all.sh` 里设 `IAM_ISSUER_URL`、`IAM_LOGIN_URL` 的那个 `if [ "$APP_ENV" != "prod" ]` 块里，多设一个 `IAM_DEV_MAIL_WEB_REDIRECT_URIS`，缺省值是 `http://${LAN_IP}:8273/mail/auth/callback`（已经 export 过就不覆盖），并跟着一起 `export`。注释说明它是 IAM 开发客户端 `ppb-mail-web` 的回调地址、IAM 只在开发态读。

- [ ] **Step 1: 改两个文件**

按 Interfaces。

- [ ] **Step 2: 核对脚本和配置**

Run: `bash -n deploy/scripts/start-all.sh && rg -n 'IAM_DEV_MAIL_WEB_REDIRECT_URIS' deploy/scripts/start-all.sh`
Expected: 语法检查没有输出；`rg` 能看到赋值和 `export` 两处，都在非 prod 的条件里。

Run（在 ppb-iam 的主检出 `service-iam/` 下，只读不改）: `PPB_DEPLOY_CONFIG_DIR=/Users/pipi-ban/Desktop/code/vscode/ppb-base-ws/business-line-login/deploy/config go test ./internal/config/ -run TestDeployYamlLoadable -count=1`
Expected: PASS（改过的 `iam.yaml` 能被 IAM 的严格解析接受）。

- [ ] **Step 3: Commit**

```bash
git add deploy/config/iam.yaml deploy/scripts/start-all.sh
git commit -m "chore(deploy): IAM 跨源白名单加上邮箱网页；start-all 传邮箱网页开发客户端的回调地址"
```

---

### Task 4: 底座——策略聚合

**前置条件：ppb-iam 的 `feat/business-line-login` 已经合并进它的 main。** 没合并就先停在这里，不要做这个任务——聚合产物里会多出 `user.GetLoginContext`，而主干上的 ppb-iam 还没有这一条，`tools/gen-routes` 的对拍会红。

**Files:**
- Modify（脚本生成，不手改）: `deploy/config/api-policies/user.yaml`

- [ ] **Step 1: 跑聚合**

检出的旁边没有兄弟仓，四个目录用绝对路径指过去：

```bash
PPB_CHAT_DIR=/Users/pipi-ban/Desktop/code/vscode/ppb-chat \
PPB_IAM_DIR=/Users/pipi-ban/Desktop/code/vscode/ppb-iam \
PPB_CAMERA_DIR=/Users/pipi-ban/Desktop/code/vscode/ppb-camera \
PPB_MAIL_DIR=/Users/pipi-ban/Desktop/code/vscode/ppb-mail \
bash deploy/scripts/aggregate-api-policies.sh
```

- [ ] **Step 2: 核对差异**

Run: `git status --short && git diff`
Expected: 只有 `deploy/config/api-policies/user.yaml` 变了，diff 里只多出 `user.GetLoginContext` 一个条目（`class: anonymous`、`rate_limit: lookup-ip-burst`）。多出别的条目说明某个兄弟仓的主干上还有没聚合的改动，停下来问，不要一起提交。

- [ ] **Step 3: Commit**

```bash
git add deploy/config/api-policies
git commit -m "chore(deploy): 策略聚合跟上 IAM 的登录上下文接口"
```

---

### Task 5: 本机走通

**前置条件：ppb-iam、ppb-gateway、ppb-base 三个仓的 `feat/business-line-login` 都已经合并进各自的 main（每一步都要用户点头）。** 这一步会重起本机的 IAM 和网关，并改本机开发库。

- [ ] **Step 1: 备份开发库**

```bash
mkdir -p /tmp/bl-verify && set -a && . /Users/pipi-ban/Desktop/code/vscode/ppb-base/deploy/db.env && set +a && \
docker exec -e MYSQL_PWD="$PPB_DB_PASSWORD" ppb-mysql mysqldump -u"$PPB_DB_USER" --single-transaction ppb_iam > /tmp/bl-verify/ppb_iam-before.sql
```

Expected: `/tmp/bl-verify/ppb_iam-before.sql` 有内容。口令不打印。

- [ ] **Step 2: 走查合并后的两个脚本**

`ppb-base/deploy/scripts/start-all.sh` 和 `deploy/config/iam.yaml` 在主干上的最终内容，和任务 3 写的一致：缺省的回调地址只在非 prod 的条件里，白名单四项都在。

- [ ] **Step 3: 重起后端**

Run: `bash /Users/pipi-ban/Desktop/code/vscode/ppb-base/deploy/scripts/start-all.sh`
Expected: `migrate-iam` 跑过版本 7、8 和 `-seed-platform`；IAM 和网关因为二进制变了被换新重启；六个健康口都是 200。

Run（确认名册改对了）:
```bash
set -a && . /Users/pipi-ban/Desktop/code/vscode/ppb-base/deploy/db.env && set +a && \
docker exec -e MYSQL_PWD="$PPB_DB_PASSWORD" ppb-mysql mysql -u"$PPB_DB_USER" -t -e "SELECT app_key, access_policy, display_name FROM ppb_iam.applications WHERE deleted_flag = 0 ORDER BY app_key; SELECT client_id FROM ppb_iam.oauth_clients WHERE deleted_flag = 0; SHOW COLUMNS FROM ppb_iam.login_transactions LIKE 'reauth_requested';"
```
Expected: 七行应用，`file`、`mail` 的 `access_policy` 是 1，`wardrobe` 在，七行都有展示名（`base` 那行是「平台管理」）；客户端里有 `ppb-mail-web`；`reauth_requested` 这一列在。

- [ ] **Step 4: 邮箱网页按真实接口起**

在 `ppb-mail/ui/` 下建 `.env.local`（不入库）：

```
VITE_MAIL_API_MODE=live
VITE_ISSUER_URL=http://192.168.3.55:8080/iam
```

停掉 8273 上的 vite，按原来的办法重起（工作区根的 `rebuild-restart.sh restart` 对在跑的会跳过，所以先 `kill $(lsof -ti :8273)`）。`rebuild-restart.sh verify` 里 8273 首页是 200。

Run（跨源白名单，四项各来一次）:
```bash
for origin in http://127.0.0.1:8240 http://127.0.0.1:8241 http://127.0.0.1:8273 http://192.168.3.55:8273; do
  curl -s -o /dev/null -D - -X OPTIONS http://192.168.3.55:8080/iam/oauth/token \
    -H "Origin: $origin" -H 'Access-Control-Request-Method: POST' | grep -i '^access-control-allow-origin' | sed "s|^|$origin  |"
done
```
Expected: 四行，每行的地址和请求里的 `Origin` 一致。

- [ ] **Step 5: 真浏览器走一遍**

做法照跨会话记忆里的「登录管理台做真浏览器核对」。每一步截图留证。顺序是排好的：限流那一步会把这个地址在这一档的额度用光，所以放在最后。

1. **邮箱入口。** 打开 `http://192.168.3.55:8273/mail/login`，整页跳到 IAM 登录页：标题「登录后继续前往 PPB 邮箱」，说明「登录 PPB IAM 后会自动回到 PPB 邮箱」；密码和验证码两个分段、GitHub 入口、「没有账号？注册」都在（和门户一样）。
2. **相机入口。** 在一个没有登录态的窗口打开
   `http://192.168.3.55:8080/iam/authorize?response_type=code&client_id=camera-ios-dev&redirect_uri=ppcamera%3A%2F%2Fiam-callback&scope=openid%20profile%20email%20offline_access&state=check&nonce=check&code_challenge=1tlZSDYZNCCd-lQCLpXpMl6lrPqtM56YTcjx9FgjRdo&code_challenge_method=S256`
   （`code_challenge` 是 `bp-login-check-0123456789-abcdefghijklmnop` 的 S256，只看页面、不提交）：标题「登录后继续前往 PPB Camera」。
3. **从邮箱入口注册。** 回到第 1 步的登录页点「没有账号？注册」，标题是「创建账号，然后前往 PPB 邮箱」；填一张表单建一个新账号（账号名用 `bl-verify-<时间戳>`，辅助邮箱留空——这台机器上验证码是真发邮件的，不填就不会发）。提交后回到邮箱网页，进的是一个空邮箱。
4. **没有邮箱的账号。** 库里如果有「在默认组织里、但没有邮箱」的账号（先查库确认），用它登录邮箱网页，看到的应该是邮箱网页自己的「没有邮箱」页，不是报错页（设计的第 7 条验收）。找不到这样的账号就跳过，在实施记录里写明。
5. **静默通过。** 在第 3 步那个已登录的窗口打开
   `http://192.168.3.55:8080/iam/authorize?response_type=code&client_id=chat-desktop-dev&redirect_uri=ppbchat%3A%2F%2Fiam-callback&scope=openid%20profile%20email%20offline_access&state=check&nonce=check&code_challenge=1tlZSDYZNCCd-lQCLpXpMl6lrPqtM56YTcjx9FgjRdo&code_challenge_method=S256`
   ——不出登录页，直接往 `ppbchat://iam-callback?code=…` 跳（浏览器提示打不开是正常的）。
6. **门户没变。** 无登录态的窗口打开 `http://192.168.3.55:8240/login`，标题是「登录」。
7. **管理台没变。** 登录 `http://192.168.3.55:8250/platform/`，照常进得去，应用选择器里邮箱那一项显示「mail · 邮箱」。
8. **限流。** 最后做。对 `http://192.168.3.55:8080/iam/api/v1/login/context?request_id=1` 连发 61 次（一个循环的 `curl`，记下第一次出现 429 是第几次）：第 61 次之前一定出现 429，正文里是 `SYSTEM-4291`；在那之前都是 404。不要求恰好是第 61 次——同一地址这一分钟内在地址检查那一档发过的请求也计入这一个额度（第 3 步注册时的地址检查就是）。

- [ ] **Step 6: 收尾**

- 第 3 步建的那个账号和它的邮箱留在本机库里（和之前走查留下的那些一样，可以之后清），在汇报里列出账号名。
- 把第 5 步的结果和截图位置追加到这份计划文末的「实施记录」（ppb-docs 里的那一份）。

## 本计划做完之后

阶段一的全部内容都上了主干、本机也走通了。往外部署之前还有一条硬约束没解决：设计 5.8——会话 Cookie 只属于一个主机，按域名方案上线之前要把登录页和签发者并到同一个主机名下，或者给 Cookie 设父域；本计划所有核对都是按 IP 加端口做的。

## 实施记录（2026-11-30，任务 1–3 做完；4、5 等合并之后做）

- 任务 1–3 做完并各自过了评审，都没合并、没推送：ppb-gateway `3b0b237`；ppb-base `69412f0`、`2a2d6c1`。任务 4、5 要等三个仓的 `feat/business-line-login` 合并之后才能做。
- 任务 3 的 `iam.yaml` 用新的 IAM 二进制 `-check-config` 通过（带上 `start-all.sh` 会导出的那几个环境变量）。跨源白名单是在一份同形状的临时配置上验的：名单里的两个源都原样回显并允许带凭据，名单外的源不回任何跨源头。
- 合并之前做过一次隔离彩排，不碰真实栈，代替不了任务 5：
  - 迁移 6 → 8 在一次性的 MySQL 8.0.45 上（和本机 `ppb-mysql` 同一个镜像、同样的启动参数）从旧版本建的库开始跑通：版本表到 8，展示名全部回填，chat、file、iam、mail 从「逐人分配」改成「公开」（相机原本就是公开），`base` 不动，补上 wardrobe；重复执行不变；回退（手工跑两个 down 文件、`migrate-iam -force 6`）之后再升级也通。
  - 新的 IAM 对着这个库起得来，邮箱网页的开发客户端 `ppb-mail-web` 登记上了；浏览器从邮箱入口登录，回到了登记的回调地址并换到令牌。
- 任务 1 的网关限流没有在隔离环境里跑过（那里没有网关），靠任务 5 的第 8 步。

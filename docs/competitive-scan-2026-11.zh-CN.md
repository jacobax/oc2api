# OpenCode 网关竞品扫描（2026-11）

> 扫描时间：2026-11-10  
> 范围：GitHub 上近 30 天有提交的 OpenCode Zen/Go 网关、同源分叉和相邻项目  
> 方法：GitHub Search API 检索 + 浅克隆源码/提交记录核对；未做运行时验证  
> 本地基线：`oc2api` HEAD `58f5667`（2026-10-30），与 `jasonxu114514/opencode2api` 同源

## 1. 结论

按“收益 / 成本”排序，最值得吸收的是：

1. **官方工具名回落 + 工具历史清洗**（上游 #166）：免费层会调用 `shell`、`read`、`edit` 等官方工具，现有响应映射只还原 `clint_` 前缀的客户端工具，客户端会收到 “No such tool available: shell” 或残留 ghost call。
2. **标题请求识别与兜底**（上游 #169）：OpenCode v2 的标题请求没有 tools、消息很少；当前 shaping 会强行注入官方工具，容易被 403/429，最终没有标题。
3. **免费额度分类（Nystic 思路，已否决全局门）**：`FreeUsageLimitError` 经上游源码核实按出口 IP/网段计费，不是全局共享桶；保留出口轮换与 `Retry-After` 冷却，不做全局快速失败。
4. **SSE 保活（已落地）+ 提交后空闲看门狗**（dengyie）：长推理期间没有心跳，中间层或客户端可能掐断；本次已加入默认 15 秒、仅在事件边界注入的注释保活；上游卡死的看门狗仍未实现。
5. **配额探测 + 墙前预检 + inflight 闸门**（dengyie）：当前只有通用冷却和 `Retry-After`，没有主动探测恢复、没有全池 wall 的零上游调用拦截，也没有并发准入控制。
6. **按 Key 绑定出口 / WARP 空池降级 / 代理会话模板**（上游 #170、enhance、6Km）：多 Key 场景下出口与配额/cache 的稳定性还不够；WARP 运行时池空会让 key tier 一起 503。

本次唯一落地的竞品能力是 SSE 保活；全局额度门验证为负收益后撤销。其余条目仍需逐项实测后再决定。

## 2. 活跃项目清单

Star 数为 2026-11-10 检索值；0 star 不代表不活跃。

| 项目 | Stars | 语言 | 最近提交 | 近期重点 | 与 oc2api 的关系 |
| --- | ---: | --- | --- | --- | --- |
| [jasonxu114514/opencode2api](https://github.com/jasonxu114514/opencode2api) | 1.4k | Go | 11-05 | 按 Key 代理绑定、被动可用性、标题请求、官方工具名 | 同源代码上游，可直接跟进 |
| [dengyie/opencode2api](https://github.com/dengyie/opencode2api) | 0 | Go | 11-10 | SSE 保活、空闲看门狗、配额探测、inflight、GEO、TetherPool | 同源分叉，免费层稳定性最完整 |
| [Userluckytian/opencode2api_enhance](https://github.com/Userluckytian/opencode2api_enhance) | 26 | Go/Tauri | 11-07 | WARP 空池自动降级、通道顺序、额度可视化、模型目录新鲜度 | 外部管理器，借鉴故障处理 |
| [6Kmfi6HP/opencode2api](https://github.com/6Kmfi6HP/opencode2api) | 155 | Go | 11-09 | CLI/TLS 指纹、`launch` 子命令、环境代理、多上游 | 独立实现，借鉴产品化 |
| [12errh/zen-proxy](https://github.com/12errh/zen-proxy) | 132 | JS | 11-09 | v2 免费层门禁、身份对、工具别名、BYOK、流式 stall | v2 门禁的参考实现 |
| [Nystic-Shadow/Opencode2api](https://github.com/Nystic-Shadow/Opencode2api) | 13 | JS | 11-01 | 额度门（假设已被推翻）、出口池、按 Key 队列、通知 | 控制面参考，跳过公共代理发现 |
| [TiaraBasori/OpenCode2API](https://github.com/TiaraBasori/OpenCode2API) | 430 | JS | 11-07 | 包装本地 OpenCode runtime、逐 Key 计量持久化 | 架构相反，只借计量持久化 |
| [IMROVOID/OpenCode2API](https://github.com/IMROVOID/OpenCode2API) | 1 | TS | 11-08 | Cloudflare Worker 部署、边缘身份轮换 | 部署形态不同，暂不吸收 |
| [caozhiyuan/copilot-api](https://github.com/caozhiyuan/copilot-api) | 1.1k | TS | 11-10 | Responses WebSocket 续接、SSE 失败分类 | 相邻项目，观察 |
| [Soju06/codex-lb](https://github.com/Soju06/codex-lb) | 3.4k | Python | 11-10 | 账号配额排序、多文件 auth 导入 | 相邻项目，只借排序思路 |

## 3. 同源上游：7 个提交可直接评估

已完成同步：本地从 `58f5667` 快进到 `b296a61`（`v1.4.7`），以下 7 个提交均已并入基线。表中“本地现状”保留同步前状态，便于对照。

| 提交 | 变更 | 本地现状 | 优先级 |
| --- | --- | --- | --- |
| [`87e7983`](https://github.com/jasonxu114514/opencode2api/commit/87e7983) | 恢复官方工具名，丢弃 ghost call，清洗工具历史 | 只做 `clint_` 客户端工具双向映射 | P0 |
| [`86be64b`](https://github.com/jasonxu114514/opencode2api/commit/86be64b) | 保留 v2 标题请求；WARP 429 不重复走已试出口 | 无标题识别；WARP 会重复尝试 | P0 |
| [`079cd7b`](https://github.com/jasonxu114514/opencode2api/commit/079cd7b) | 代理健康探测改为 OpenCode 源站 | 仍探测 `cloudflare.com` | P0 |
| [`cee32f7`](https://github.com/jasonxu114514/opencode2api/commit/cee32f7) | 被动可用性跟踪，主动探测改为 opt-in | 只有主动探测 | P2 |
| [`6fbe12c`](https://github.com/jasonxu114514/opencode2api/commit/6fbe12c) | 按 Key 绑定代理，失败时 fail-closed | 轮询分配，失败即迁移 | P1 |
| [`b296a61`](https://github.com/jasonxu114514/opencode2api/commit/b296a61) | Playground 请求固定到单个 relay | 诊断链路可后续跟进 | P3 |
| `46eb13e` | 合并批次后的构建整理 | 无需单独跟进 | — |

### 3.1 官方工具名回落（#166）

免费层请求会被补上官方工具集（`shell`、`grep`、`glob`、`read`、`task` 等），模型会照着系统提示调用它们。当前 [toolshape.go](C:/Users/Administrator/Desktop/oc2api/internal/gateway/toolshape.go:180) 只把客户端工具重命名成 `clint_…`，[tools.go](C:/Users/Administrator/Desktop/oc2api/internal/protocol/tools.go:27) 的 `ToolRenames` 也只有 client↔wire 两个方向；官方名没有映射回客户端声明的 `Bash`/`Read`/`Edit`，流式改写也只还原 wire 名。

上游新增了：

- `OfficialToolCandidates`：`shell`/`bash` → `Bash`，`read` → `Read`，`edit` → `Edit`，`task`/`subagent` → `Agent` 等；
- `bindOfficialToolAliases`：只在客户端确实声明了等价工具时绑定，避免乱猜；
- `sanitizeToolHistory`：删除未声明且无等价的工具调用及其配对的 `tool_result`/`tool_call_id`/`call_id`；
- `sanitizeToolChoice`：`tool_choice` 指向被删除工具时一并丢弃；
- 流式名称拆分保护：名称还是已知 wire 名前缀时先扣住参数，解析完再发，避免半截名称泄漏。

**价值**：直接消除 Claude Code/Cline 等客户端最常见的 “No such tool available” 和后续轮次模仿 ghost call 的问题。  
**成本**：M（约 300–500 行 + 测试）。

### 3.2 标题请求（#169）

OpenCode v2 的标题请求特征很明确：没有 tools、最多 3 条消息、没有 assistant/tool 轮次、带有固定的标题提示词。当前匿名链路会无条件 [`renameAndCompleteTools`](C:/Users/Administrator/Desktop/oc2api/internal/gateway/toolshape.go:180)，给标题请求补上完整工具集，结果被免费层以 403/429 拒绝，客户端拿不到标题。

上游新增 [title.go](https://github.com/jasonxu114514/opencode2api/blob/main/internal/gateway/title.go)（约 260 行）：

- `isTitleGenerationBody` / `isTitleGenerationRequest` 识别标题请求；
- 标题请求不注入工具、不追加官方工具集；
- 重试上限降为 1，避免在标题上烧配额；
- 429 或传输失败时本地合成标题（最多 6 词/40 字符）并按原协议返回。

**价值**：会话列表不再出现空白标题，同时少烧免费额度。  
**成本**：S–M。

### 3.3 探测目标（#153）

[refresh.go](C:/Users/Administrator/Desktop/oc2api/internal/gateway/refresh.go:15) 仍用 `https://cloudflare.com/cdn-cgi/trace` 判断代理健康。一个代理能到 Cloudflare，不代表能到 OpenCode；这会留下“健康但实际不可用”的代理。上游改为探测 OpenCode 源站，只有 16 行改动。

**价值**：减少假健康代理导致的请求失败。  
**成本**：XS。

### 3.4 被动可用性（#171）

本地 [availability.go](C:/Users/Administrator/Desktop/oc2api/internal/models/availability.go) 只有主动探测结果。上游新增 `RecordPassiveObservation`：

- 2xx 立即标记可用；
- 只有明确的 `model_not_found` / `model_retired` / `unknown model` 等权威错误才禁用；
- 普通 400/403/429/5xx/超时不禁用模型；
- 新增 `models.active_probes`，默认 `false`，用真实流量代替合成探测。

**价值**：省掉每小时一次的探测请求和额度消耗；模型下架/恢复反应更快。  
**成本**：M；需要和现有主动探测、WARP 探测策略一起设计，避免两套状态互相覆盖。

### 3.5 按 Key 绑定代理（#170）

当前 [nodePool](C:/Users/Administrator/Desktop/oc2api/internal/gateway/pool.go:624) 按 `i % len(proxies)` 轮询分配；代理失败时 [`RebindProxy`](C:/Users/Administrator/Desktop/oc2api/internal/gateway/pool.go:703) 会把 Key 迁到其他出口。对“免费额度按出口 IP 记账”的场景，这会让 Key 的配额和 prompt cache 一起漂移。

上游新增 `proxy_bindings`（Key 指纹 → 代理）：

- 绑定 Key 永远走指定代理，代理不可用时 fail-closed，不迁移、不直连；
- 代理恢复后立即恢复流量；
- 配置校验会拒绝未知 Key/代理，reload 失败时保留旧运行时；
- 只影响显式绑定的 Key，未绑定 Key、匿名链路、会话亲和不变。

**价值**：多 Key、多出口部署下稳定配额与缓存命中。  
**成本**：M。

## 4. dengyie 分叉：免费层稳定性最完整

[dengyie/opencode2api](https://github.com/dengyie/opencode2api) 以本地同一基线（v1.4.6 / `58f5667`）为起点，v1.5.0–v1.6.1 补了一整套生产化能力，CHANGELOG 写得很细。

### 4.1 值得吸收

| 机制 | 关键实现 | 配置 | 价值 |
| --- | --- | --- | --- |
| SSE 保活 | `internal/protocol/keepalive.go`：单写者串行化，Chat/Responses 发 `: keepalive`，Anthropic 发 `event: ping` | `performance.heartbeat_seconds`，默认 15 | 长推理不被中间层/客户端 idle 超时掐断 |
| 提交后空闲看门狗 | 上游无输出超过阈值 → 写 `upstream_idle_timeout` 错误帧 → `OnIdle` 取消上游 | `performance.idle_timeout_seconds`，默认 0（opt-in） | 卡死流不再耗完整个请求预算 |
| 配额冷却探测 | `quotaprobe.go`：每个 quota-cooled Key 每 N 秒发一次最小真实请求；单飞，成功后立即清冷却 | `performance.quota_probe_seconds`，默认 0（opt-in） | 额度窗口重开不必等第一个真实请求来发现 |
| 墙前预检 | 匿名 lane 10 分钟内 2 次 429 且存在可用 Key → 出口 walk 限 1 次；全池 wall 时预检直接拦截 | 与 `anonymous_backoff` 配合 | wall 期间每条请求从 3 次上游调用降到 0 次 |
| inflight 闸门 | `inflight.go`：全局限并发 + 可选排队；记录 `queued_total`/`inflight_queued` | `max_inflight`（0 关闭）、`queue_wait_seconds` | 防客户端 fan-out 瞬间打光额度 |
| GEO 分类 | 区域不可用 404 时停止同层 Key 轮换 | 内置 | 少烧 Key、错误更准确 |
| 可观测性 | `key_quota_cooled`、`quota_probe_skipped`、`upstream_body_read_failed` | 日志事件 | 全池被 wall 时能立刻看见，而不是等下一个调用者踩坑 |

关键设计点：**看门狗测的是上游输出，不是下游写入**，所以 keepalive 不会重置 idle 计时；数据写入、keepalive、错误帧共用一把锁，避免 SSE 帧交错。这个细节值得直接照搬。

### 4.2 不建议直接吸收

- **TetherPool 控制面**：把每个 Zen Key 绑定到外部 IP 池的 REST 控制面，属于商业代理集成，给核心网关引入外部依赖；除非明确要做节点池托管，否则不进入主线。
- **默认开启激进预检**：dengyie 的 wall 预检依赖“匿名 429 是出口级”的假设；上线前应对当前上游行为做一次实测，先以 opt-in 方式提供。

## 5. enhance：WARP 空池降级

[opencode2api_enhance](https://github.com/Userluckytian/opencode2api_enhance) 是包在引擎外面的 Tauri 管理器，v2.0.4 记录了一个很具体的故障：

- WARP 开启但池里 `active == 0`（常见于没有可用 IPv6、出口反复被判 duplicate egress）；
- 引擎把“Key 请求必须走 WARP”判断成硬条件，拿不到出口就直接放弃整个 Key tier；
- 结果是 10 个 Key 一个都用不上，客户端全部 `503 WARP pool has no ready egress`。

本地代码有同样的失败路径：[usesWARP](C:/Users/Administrator/Desktop/oc2api/internal/gateway/warp.go:37) 只看配置和模型，不看池里有没有可用出口；[doWARPAttempt](C:/Users/Administrator/Desktop/oc2api/internal/gateway/warp.go:156) 拿不到 lease 返回 `errWARPUnavailable`；[doKeyUpstream](C:/Users/Administrator/Desktop/oc2api/internal/gateway/upstream.go:1002) 直接 `break`，最终 [gateway.go](C:/Users/Administrator/Desktop/oc2api/internal/gateway/gateway.go:360) 返回 503。

启动时确实是 fail-closed（配置启用 WARP 但无法建立出口会被拒绝），但**运行期池子被冷却/注册失败清空**时仍会出现这个 503。

**建议**：

- 增加 `warp.fallback_to_proxies`（默认 true）或运行期降级状态机；
- `Snapshot().Active == 0` 或连续 N 次 `Acquire` 失败后，标记 WARP degraded，Keyed Zen 改走配置的代理/直连；
- `/healthz` 暴露 `warp_fallback`（原因、时间、strikes），WebUI 提供“重试 WARP”；
- 降级只做一次，不自动反复重试，避免继续烧出口；
- 匿名 lane 是否也降级要单独决定：匿名免费层可能按出口 IP 限额，降级到代理不一定能成功，但至少不应让 Keyed 请求一起 503。

其他可借鉴项：

- 通道顺序（WARP 优先 / Key 优先）：本地已有 `anonymous` + `prefer`，不需要新概念；
- 429 的 `Retry-After` 可视化：本地只对 Go 订阅配额做了窗口展示，免费 Key 的 reset 时间还没有；
- 模型目录启动期“前密后疏”刷新：本地固定 300 秒，若用户反馈新模型出现慢，可加启动期 10 秒刷新 + 读时陈旧后台刷新；
- 契约测试：本地发布了“去掉 `_test.go`”的版本，长期看应至少保留配置字段/wire 形状的黄金测试。

## 6. 6Kmfi6HP：产品化与指纹

[6Kmfi6HP/opencode2api](https://github.com/6Kmfi6HP/opencode2api) 是另一套 Go 实现，近期主要在做 CLI/TLS 指纹和启动体验。

### 6.1 已有、无需重复

- uTLS / HTTP2 / TLS hello / Bun runtime 指纹：本地已有 [`httpx/bun`](C:/Users/Administrator/Desktop/oc2api/internal/httpx/bun.go) 和 [`identity`](C:/Users/Administrator/Desktop/oc2api/internal/identity/request.go)；
- 请求体 harness preamble + 官方工具 manifest：本地已有 [`opencode_prompt.go`](C:/Users/Administrator/Desktop/oc2api/internal/gateway/opencode_prompt.go:98) 和 [`toolshape.go`](C:/Users/Administrator/Desktop/oc2api/internal/gateway/toolshape.go:180)。6Km 的注释可以作为“preamble 必须完整、不能截断”的回归参考，但不是新能力。

### 6.2 值得吸收

1. **`launch claude` / `launch codex` 子命令**（`internal/app/launch*.go`，约 25 KB + 测试）
   - 启动仅监听 localhost 的代理，然后用临时环境变量/`-c` 覆盖拉起子 CLI；
   - 不修改用户 `config.json`，退出即停；
   - 支持 `--model`、`--` 透传、Claude 的 `[1m]` 后缀与 `CLAUDE_CODE_AUTO_COMPACT_WINDOW`、Codex 的 custom provider 覆盖；
   - 价值：把“配网关”变成一条命令，明显降低上手成本；成本 L，属于产品功能而非网关核心。
2. **标准环境代理 + 自定义 CA**
   - `HTTPS_PROXY` / `HTTP_PROXY` / `NO_PROXY` 优先级，`OPENCODE2API_TLS_CA_FILE` / `TLS_INSECURE`；
   - 本地只有显式 `proxies` 配置，容器/企业网络下不够顺手；成本 S。
3. **`max_tokens_cap` / `max_tokens_cap_per_model`**
   - 防止客户端请求超大 `max_tokens` 浪费额度；成本 XS。
4. **多 `upstream_base_urls` + 会话亲和**
   - 多个反代/入口按 session 粘住一个 `(baseURL, proxy)` 对，兼顾负载与 prompt cache；
   - 本地 `UpstreamConfig` 是单值，若有反代/多区域需求再做；成本 M，暂列 P2。
5. **`socks5_sticky` 的量化结论**
   - 固定出口时 prompt cache 命中约 99.8%，随机轮换约 0%；
   - 本地已有 session 亲和（`CursorFor(ids.Session)`），但建议确认代理层是否也按 session 粘住，避免“逻辑粘、出口漂”。

## 7. zen-proxy：v2 门禁的参考实现

[zen-proxy](https://github.com/12errh/zen-proxy) 是单文件 JS 实现，近期把 OpenCode v2 免费层门禁摸得很透。

### 7.1 本地已覆盖

- 完整 harness preamble + 官方工具 + `stream: true`：本地已注入；
- 会话/项目身份对：本地 `identity` 已按进程加盐，并按调用方 scope 派生；
- 工具别名：本地用 `clint_<digest>` 重命名客户端工具，思路等价；
- BYOK 升级：本地已有匿名 → Key tier 的回退。

### 7.2 值得吸收

- **“门禁看的是 system prompt，不只是 tools”**：preamble 被截断到 ~1.8 KB 或换成通用提示词都会 429。本地注入的是完整捕获文本，建议加一个字节级回归测试，防止未来编辑时截断/改写。
- **只在“确定是免费额度耗尽”时升级 BYOK**：`exhaustedFreeVerdict` 区分额度耗尽与普通 429；本地 tier 回退要避免把限流/临时 429 当成额度耗尽反复换 Key。
- **流式 stall 的诚实提示**：上游长时间无输出时给客户端明确的 stall/错误文本，而不是静默等待；与 dengyie 的 idle watchdog 是同一类能力。
- **安全审计修复**：凭据、流、配置路径的边界检查；本地可对照做一次审计，但不是新功能。

## 8. Nystic：额度门假设与按 Key 队列

[Nystic-Shadow/Opencode2api](https://github.com/Nystic-Shadow/Opencode2api) 的 `server/upstreamQuota.js` 认为 OpenCode 匿名免费层是**共享桶**：`FreeUsageLimitError` 带同一个 `Retry-After`，换出口 IP 不能恢复容量，因此命中后全局快速失败。

**该假设已被上游权威源码否定（2026-11-10 核实）**：

- 仓库 `ai4nucleome/BioMaster`（OpenCode console 镜像）分支 `v2.0-alpha1` 的 `packages/console/app/src/routes/zen/util/ipRateLimiter.ts` 按 `ip` 计数；IPv6 取前 4 段（`/64`），IPv4 精确到地址。
- `lifetimeKey = buildRateLimitKey("ip", ip)`，`dailyKey` 再带 UTC 日期；默认模型 lifetime 上限是 daily 的 7 倍，新 IP 日限额翻倍。
- 超限抛 `FreeUsageLimitError`，`Retry-After` 到次日 UTC；换出口/换 IP 即可重新获得额度，WARP 与代理轮换正是有效恢复手段。

本地在 `b296a61` 上实现过全局门并做对照测试：命中后确实把上游调用从 3 次降到 1 次，但同一网关内所有出口/Key 被一并阻断，轮换恢复失效；匿名出口与 Key 原本已按出口冷却并遵守 `Retry-After`（[pool.go](C:/Users/Administrator/Desktop/oc2api/internal/gateway/pool.go:435)），全局门没有增量收益。**结论：不吸收，已撤销。**

保留的做法：`FreeUsageLimitError` 至多做日志/指标分类；匿名出口和 Key 继续走现有 `MarkFailure` 冷却，`#pool` 节点继续换 IP；响应透传真实 429 + `Retry-After`。

`server/requestQueue.js` 还提供了按 Key 的并发上限（`maxConcurrent`、`maxPerKey`、`maxQueue`、`maxWait`），比单一全局闸门更细。可以合并进 §4 的 inflight 设计。

`server/requestQueue.js` 还提供了按 Key 的并发上限（`maxConcurrent`、`maxPerKey`、`maxQueue`、`maxWait`），比单一全局闸门更细。可以合并进 §4 的 inflight 设计。

不建议吸收：自动发现/验证公共 HTTP 代理池。法律、可靠性和声誉风险都高，且与本地 WARP + 显式代理的产品取向不一致。

## 9. Tiara：只借计量持久化

[TiaraBasori/OpenCode2API](https://github.com/TiaraBasori/OpenCode2API) 包装的是本地 `opencode serve` 运行时，不是直连 Zen HTTP，架构与本地相反，不应整体照搬。

值得看的只有：

- **逐 Key 用量持久化**：`src/usage-persistence.js` 用临时文件 + rename 原子替换，默认每 5 分钟写一次，关闭时 flush；本地 [`APIKeyUsage`](C:/Users/Administrator/Desktop/oc2api/internal/admin/api_keys.go:32) 是纯内存，重启归零。若要把“每个本地 Key 用了多少”当账本，应加持久化。
- `cached_tokens`：本地已输出，不需要。
- 原生工具透传/会话亲和：本地已有。
- 客户端断开后停止后端工作：本地靠 context 取消，建议对非流式路径再核对一次。

## 10. 相邻项目观察

- [copilot-api](https://github.com/caozhiyuan/copilot-api)：Responses WebSocket 续接、SSE 协议失败分类、token 记账、共享刷新退避。WebSocket 是战略项，工作量大；当前 HTTP SSE 已够用，暂不进入排期。
- [codex-lb](https://github.com/Soju06/codex-lb)：按状态/剩余额度排序账号、多文件 auth 导入、UA→客户端家族映射。只有“按剩余额度排序 Key”适合本地 WebUI，优先级低。
- [IMROVOID/OpenCode2API](https://github.com/IMROVOID/OpenCode2API)：Cloudflare Worker 部署 + 边缘身份轮换。与 Go/WARP 架构冲突，暂不吸收。
- `OmniRoute` 一类通用网关： provider 数量、token 压缩不是 OpenCode 免费层的核心矛盾，未验证前不建议引入。

## 11. 差距矩阵

| 能力 | 本地现状 | 竞品来源 | 建议 | 优先级 / 成本 |
| --- | --- | --- | --- | --- |
| SSE keepalive | 已落地：默认 15s，事件边界注释帧 | dengyie | 保持；Anthropic 也用 SSE 注释帧，未单独发 `event: ping` | 已完成 / — |
| 提交后 idle watchdog | 无 | dengyie | 上游静默超时 → 错误帧 + 取消上游 | P1 / M |
| 配额冷却探测 | 只有通用冷却 | dengyie | `quota_probe_seconds` + 单飞探测 + 成功清冷却 | P1 / M |
| 墙前预检 | 无 | dengyie | 经验 wall 信号 + 预检拦截；先 opt-in | P1 / M |
| inflight 闸门 | 无 | dengyie / Nystic | 全局 + 按 Key 并发、排队、429 + Retry-After | P1 / S–M |
| 官方工具名回落 | 无 | 上游 #166 | 官方名→客户端等价工具 + 历史清洗 + 流式保护 | P0 / M |
| 标题请求 | 无识别 | 上游 #169 | 跳过 shaping、限 1 次重试、429 合成标题 | P0 / S–M |
| 全局免费额度门 | 无显式分类 | Nystic | **已否决**：额度按出口 IP 计，全局门会阻断轮换恢复 | — |
| 探测目标 | `cloudflare.com` | 上游 #153 | 改探 OpenCode 源站 | P0 / XS |
| 按 Key 代理绑定 | 轮询 + 失败迁移 | 上游 #170 | `proxy_bindings` fail-closed + 校验 + 脱敏 | P1 / M |
| WARP 空池降级 | 运行期 503 | enhance | `fallback_to_proxies` + 状态机 + health 展示 | P1 / M |
| 代理会话模板 | 无 | 6Km / Nystic | SOCKS5 用户名支持 `{{session-id}}` | P1 / S |
| 被动可用性 | 仅主动探测 | 上游 #171 | 真实流量观察 + `active_probes` opt-in | P2 / M |
| 逐 Key 用量持久化 | 内存 | Tiara | 原子快照 + 定时/退出 flush | P2 / S |
| `launch` 子命令 | 无 | 6Km | localhost 代理 + 子 CLI 环境隔离 | P2 / L |
| `max_tokens` 上限 | 无 | 6Km | 全局/按模型 cap | P2 / XS |
| 多上游 base URL | 单值 | 6Km | 多入口 + session 亲和 | P3 / M |

## 12. 建议落地顺序

### Sprint 1：先修“用户能感知”的错误（1–2 天）

1. [refresh.go](C:/Users/Administrator/Desktop/oc2api/internal/gateway/refresh.go:15) 探测目标改为 OpenCode 源站。
2. 标题请求识别：不注入工具、重试上限 1、429 合成标题。
3. 官方工具名回落 + 历史清洗 + 流式名称保护。
4. `FreeUsageLimitError` 仅做分类和日志；保留出口轮换与 `Retry-After` 冷却，不设全局门。

验收：

- 代理健康状态与真实上游可达性一致；
- 标题请求不再被工具 shaping 破坏，429 时仍有标题；
- 客户端声明 `Bash`/`Read`/`Edit` 时，官方 `shell`/`read`/`edit` 能正确映射；未声明的官方调用被丢弃，且不留下孤立 tool result；
- 额度 wall 不阻断其他出口：换出口/IP 仍可恢复；429 透传真实 `Retry-After`。

### Sprint 2：免费层稳定性（3–5 天）

1. SSE keepalive 已完成（默认 `performance.stream_keepalive_seconds=15`，事件边界注入）；剩余 idle watchdog。
2. 配额冷却探测 + 墙前预检（opt-in）。
3. 全局/按 Key inflight 闸门 + 队列指标。

验收：

- 60 秒无输出的推理流仍保持连接，客户端能收到 keepalive；
- 上游卡死时在 `idle_timeout_seconds` 内收到 `upstream_idle_timeout` 并释放上游；
- quota-cooled Key 在窗口重开后由探测恢复，不必等真实请求；
- 全池 wall 时预检拦截，wall 期间上游调用数接近 0；
- `max_inflight` 打满时请求排队或返回 429 + `Retry-After`，`queued_total` 可见。

### Sprint 3：出口与配额稳定性（约 1 周）

1. `proxy_bindings` 按 Key 绑定、fail-closed。
2. WARP 运行期空池降级 + 健康状态。
3. SOCKS5 `{{session-id}}` 模板。
4. 被动可用性跟踪（可与主动探测并存，先只记录不改变路由）。

验收：

- 绑定 Key 不因代理故障迁移/直连，配置 reload 失败保留旧运行时；
- WARP 池空时 Keyed Zen 可降级到代理，health 显示 degraded，不再全 Key 503；
- 同一会话的 SOCKS5 用户名稳定展开，prompt cache 命中可观测；
- 真实流量的 2xx / 权威 model-unavailable 能更新可用性，合成探测可关闭。

### 后续（按需求）

逐 Key 用量持久化 → `max_tokens` cap → 免费 Key reset 时间展示/告警 → `launch` 子命令 → 多上游 base URL。

## 13. 不建议照搬

| 项 | 原因 |
| --- | --- |
| TetherPool 外部控制面 | 引入外部依赖和部署复杂度；核心网关应保持自包含 |
| 公共代理自动发现（Nystic） | 法律、可靠性、声誉风险；与 WARP/显式代理的产品取向冲突 |
| 包装本地 OpenCode runtime（Tiara） | 架构相反，资源占用和故障面更大 |
| Responses WebSocket（copilot-api） | 工作量大；当前 HTTP SSE 已覆盖主流客户端，先观察 Codex 生态 |
| Codex 账号 LB / 多文件 auth（codex-lb） | 上游账号模型不同，不能直接套用 |
| 通用 token 压缩（OmniRoute 类） | 与本项目主要矛盾（免费层配额/稳定性）不匹配，且缺少本地实测 |

## 14. 方法与限制

- GitHub Search API 查询：`opencode zen`、`opencode gateway`、`opencode proxy`、`opencode2api`，按 `updated` 排序，筛选近 7 天有 push 的仓库。
- 对 10 个仓库做了 `--depth 60` 浅克隆，读取 README、CHANGELOG、提交 diff 和关键源码；提交数统计为 2026-10-15 以来。
- GitHub Core API 配额在检索时耗尽，仓库元数据来自 Search API；Star 数随时间变化。
- 未对上游发起真实推理流量；但“免费额度按出口 IP/网段计”的结论已查到 OpenCode console 源码（`ipRateLimiter.ts`、`error.ts`），并据此否决了 Nystic 的全局额度门。WARP 出口级配额与 429 行为仍建议上线前实测。
- 本地基线最初为 `58f5667`（2026-10-30），现已快进到上游 `b296a61`（`v1.4.7`，2026-11-05）。

## 15. 参考链接

- 上游仓库：https://github.com/jasonxu114514/opencode2api
- 上游关键提交：
  - #166 工具名回落：https://github.com/jasonxu114514/opencode2api/commit/87e7983
  - #169 标题请求：https://github.com/jasonxu114514/opencode2api/commit/86be64b
  - #170 按 Key 代理绑定：https://github.com/jasonxu114514/opencode2api/commit/6fbe12c
  - #171 被动可用性：https://github.com/jasonxu114514/opencode2api/commit/cee32f7
  - #153 探测目标：https://github.com/jasonxu114514/opencode2api/commit/079cd7b
- dengyie 分叉：https://github.com/dengyie/opencode2api/blob/main/CHANGELOG.md
- enhance 分叉：https://github.com/Userluckytian/opencode2api_enhance/blob/main/CHANGELOG.md
- 6Kmfi6HP 实现：https://github.com/6Kmfi6HP/opencode2api
- zen-proxy：https://github.com/12errh/zen-proxy
- Nystic 额度门：https://github.com/Nystic-Shadow/Opencode2api/blob/main/server/upstreamQuota.js
- OpenCode 额度源码：https://github.com/ai4nucleome/BioMaster/blob/v2.0-alpha1/packages/console/app/src/routes/zen/util/ipRateLimiter.ts
- OpenCode 额度错误：https://github.com/ai4nucleome/BioMaster/blob/v2.0-alpha1/packages/console/app/src/routes/zen/util/error.ts
- Tiara 计量持久化：https://github.com/TiaraBasori/OpenCode2API/blob/main/src/usage-persistence.js

## 16. 本次落地与验证记录（2026-11-10）

**上游同步**

- `58f5667` → `b296a61`（`v1.4.7`），快进合并 7 个提交，25 个文件变更（+1380/−126），无冲突。
- VPS 原本已是 `v1.4.7`，同步阶段无需重新部署。

**已落地：SSE 空闲保活**

- `internal/protocol/keepalive.go`：包装 `io.Reader`，空闲超过间隔后写入 `: keepalive\n\n`。
- 只在 `\n\n` / `\r\n\r\n` 事件边界注入；半截事件期间不写入，避免破坏 `data:` 行。
- 配置项 `performance.stream_keepalive_seconds` 默认 `15`，范围 `0–86400`，`0` 关闭。
- 在 `RenameStreamReader` 之后包装，同协议转发与转码流都覆盖。

**量化结果（400ms 上游静默）**

| 场景 | 首字节延迟 | 说明 |
| --- | ---: | --- |
| 原始流 | `400.9351ms` / 复跑 `401.0714ms` | 只能等到第二个事件 |
| 保活包装流 | `51.0562ms` / 复跑 `50.5971ms` | 收到 keepalive |
| `httptest` + `ForwardStream` | `50.3783ms` | 注释帧真实刷到 HTTP 客户端 |

400ms 空闲期内观察到 7 个 keepalive；半事件测试在 200ms 内不注入，补全事件后正常交付。保活相关测试 `-count=10` 全部通过。

**验证命令结果**

- `go test ./... -count=1`：通过（`internal/protocol` 有测试，其余无测试文件）。
- `go test ./internal/protocol -run "KeepAlive|ForwardStream" -count=10`：通过。
- `go vet ./...`：通过。
- `go build -trimpath ./cmd/opencode2api`：通过，产物 20,586,496 字节。
- `go test -race`：未能运行，环境无 cgo/gcc（`-race requires cgo`），不能声称 race 已验证。

**已否决：全局免费额度快速失败**

- 对照测试确实把首次请求的上游调用从 3 次降到 1 次、第二次降到 0 次；但全局状态会同时阻断所有出口和 Key，使换 IP 恢复失效。
- 上游 `ipRateLimiter.ts` 证明额度按出口 IP/网段计，见 §8；现有 `MarkFailure` 已按出口冷却并遵守 `Retry-After`，不存在需要全局门覆盖的共享桶。
- 相关生产代码和测试已删除；工作树只保留保活。

**提交**

- `1d1aade feat(stream): keep SSE responses alive while upstream is idle`
- `a4b641c test(protocol): cover SSE keepalive timing and event boundaries`
- 上游刻意维护 test-free released tree；本 fork 保留这一个聚焦测试以锁定时序与边界。若要与上游策略完全一致，可单独 revert `a4b641c`，不影响生产代码。

**发布构建与生产部署**

- 按上游 `release.yml` 的参数重建：`go build -trimpath -ldflags="-s -w -X main.version=v1.4.7+keepalive.1"`，Linux amd64 产物 14,110,880 字节，SHA256 `3B8FB6846047FA025A81CE3B796950394538CA83523B08C77FBAE26D257900FC`。
- VPS 冒烟使用 18080 临时实例与独立配置：`/healthz` 200、`/v1/models` 200、错误 Key 401；测试后端口释放，生产 8080 未受影响。
- 2026-11-10 15:59 CST 部署：备份原二进制为 `/opt/opencode2api/opencode2api.bak-20261110-155906`，原子替换后重启；健康检查 200，版本 `v1.4.7+keepalive.1`，WARP 2 个出口活跃，目录刷新后 `status=ok`。
- 生产鉴权复核：带 `server_keys` 请求 `/v1/models` 200，无 Key 401；公网 `https://oc.fxk.us.ci/healthz` 200。
- 已推送 `main`：功能提交与本文档记录均已同步到 `origin/main`。
- 自动更新风险：`.installed_version` 仍为 `v1.4.7`，`stack-update.timer` 在远端同版本时跳过；上游发布 `v1.4.8` 后会覆盖本自定义二进制。如需长期保留保活改动，应改为从本 fork 发布或调整更新源。

## 17. 第二轮：上游 v1.4.8 同步与 UA 对齐（2026-11-17）

**上游同步**：合并 `jasonxu114514/opencode2api` 的 4 个新提交（tag `v1.4.8`）：

- `14faec7` 加固免费层重试：修复重试链上的响应体泄漏（`bufferRetryResponse`/`replaceRetryResponse`），title 请求先分类再塑形，新增 opt-in `upstream.prompt_environment`。
- `95575c5` 客户端工具改名迁入普通命名空间（`mcp_` 前缀，原 `clint_` 摘要命名过于显眼）。
- `159d7fd` Go 订阅浏览器设备 OAuth 登录（`internal/goauth`，可选功能）。
- `0d05fe9` 管理端批量代理管理 + 可选匿名访问。

合并无冲突；`go vet` / `go build` / `go test ./... -count=1` 全部通过。

**竞品扫描（第二轮）**：

- magpie `zen-free`（`magpie-community/plugins`）：最有价值的发现是它对免费层行为门的逐条记录与"UA 保持当前"策略——2026-10-26 起 Zen 免费层对旧版 User-Agent 回答 `429 FreeUsageLimitError`，其 0.1.6–0.1.15 因此全灭；0.1.19 起按官方 2.2.5 二进制逐 header 捕获，含 `b3`/`traceparent` 追踪头，并通过 `opencode.ai/update/api/latest/cli/npm` 保持版本最新。其余要点（env 块门、协议族路径、工具名拒绝清单、project id 形状）本项目均已覆盖；工具名用 `mcp_<digest>` 不透明命名天然免疫词面拒绝，无需照搬其同词改名清单。
- tekdt/9fo：429 社区网关，12 种出口；其"代理永不冷却、保持轮换"与本项目尊重 `Retry-After` 的策略相反，不采纳；30 秒请求间隔节流与"每出口并发上限"同类，仍列 P1 候选。
- 2061969365/zen-direct-v2：uTLS 复刻 Bun TLS 指纹；本项目 Bun transport 只对齐了 HTTP/1.1 头部布局。当前生产请求 200 正常，说明 v2 门未强校验 TLS 指纹，列为观察项。
- viztor/dsh-opencode-patch：session affinity / gateway origin headers / tool-schema fallback 均已实现。

**UA bump + trace 头（本次落地）**：

- 官方更新器 2026-11-17 实时查询返回 `2.3.0`；本项目 `v2ClientVersion` 自 2026-10-23 起停在 `2.1.1`（落后两个 minor）。历史证据（2026-10-26 门拒绝旧 UA）表明版本陈旧是真实风险。
- 改动：`internal/httpx/client.go` bump 到 `2.3.0`；`internal/identity` 新增 `TraceHeaders`（trace 由会话派生、span 每请求派生，B3 + W3C 两种形式，零状态）；`setV2Headers` 发送 `b3`/`traceparent`。Bun transport 将非 WebKit 已知头小写化并按字母序输出，`b3` < `traceparent` < `x-opencode-*`，与真实 fetch 布局一致，无需改 transport。
- VPS 18080 canary 验证（2026-11-17）：候选 `v1.4.8+ua.1`（SHA256 `91CA71F77BD30672851DEEF9F4C5432AE0AF9BA62CE7DAB2DF6D3EC8E37AF162`）与生产 `v1.4.7+keepalive.1` 交错 A/B，beam-free 流式请求 12 轮共 24 次：**双臂全部 200，无 429/403**；canary 侧 12 次上游命中全部 200，SSE 内容正常。旧 UA 当前同样被接受，故本次改动收益为"对齐真实客户端、消除已知风险"而非可观测的拒答率下降；候选无回归（12/12 + 测试 + vet）后提交。
- 提交后上游 tag `v1.4.8` 已存在，`.installed_version=v1.4.7` 使每日 05:17 的自动更新面临覆盖风险，按用户确认处理（见下）。

**生产部署与自动更新停用（2026-11-18 00:36 CST，用户确认后执行）**：

- 备份原二进制为 `/opt/opencode2api/opencode2api.bak-20261118-003542`（14,110,880 字节，`v1.4.7+keepalive.1`），候选经远端 SHA256 校验后原子替换并重启；健康检查 200，版本 `v1.4.8+ua.1`。
- 复核：`status=ok`、`models.status=ready`、`cache_source=live`（重启后短暂的 `degraded`/`model_catalog_stale` 属磁盘缓存，live 刷新后恢复）；WARP `ready active=2`；带 `server_keys` `/v1/models` 200、无 Key 401；端到端 beam-free 流式请求 200（`anon:200:663ms@warp:2a09:bac1:3b20::/64`）；公网 `https://oc.fxk.us.ci/healthz` 200。
- 自动更新已按用户要求停用：`systemctl disable --now stack-update.timer`（`timer_enabled=disabled`、`timer_active=inactive`、`list-timers` 为 0）；同时把 `.installed_version` 从 `v1.4.7` 改写为 `v1.4.8` 作为双重保险。若将来要恢复自动更新：`systemctl enable --now stack-update.timer`，且必须先把本 fork 的改动并入上游或改更新源，否则会覆盖自定义二进制。
- 观察项：本次重启出现一次 `graceful shutdown failed`（WebUI `127.0.0.1:8081`，`context deadline exceeded`），自 11-10 以来首次记录；服务仍正常停止与启动，无运行时影响，下次重启时复核是否复现。
- 生产当前二进制：`v1.4.8+ua.1`，14,319,776 字节，SHA256 `91CA71F77BD30672851DEEF9F4C5432AE0AF9BA62CE7DAB2DF6D3EC8E37AF162`，即第 17 节 canary 验证过的同一构建。

## 18. HTTPS 裸 IP 代理支持（参考 zcode-gateway，2026-11-18）

**需求**：用户要求支持 `https://71.43.26.234:443` 这种非域名的 https 代理（参考 `jacobax/zcode-gateway` 的代理实现）。

**参考仓库结论**（`jacobax/zcode-gateway`）：

- `upstream.go` 的 `normalizeProxyURL` 接受 `http/https/socks5/socks5h` 四种 scheme，无 scheme 时默认 `http://`，底层用 `bogdanfinn/tls-client`（`WithProxyUrl`）。
- 其 `OPERATIONS.md:509` 明确记录了同类坑：**tls-client 在代理拨号阶段校验证书，自签且无 IP SAN 的 `https://` 住宅代理直接失败；库的 `WithInsecureSkipVerify` 只作用于上游 TLS，救不了代理腿**。zcode-gateway 的解法是本地 relay 前置（`ZCODE_PROXY_URL_CLAIM=http://127.0.0.1:3129`，`contrib/relay`），由 relay 处理代理 TLS。

**本仓库现状核查**：配置层 `ValidateProxyEntry` 原本就接受 `https` scheme；Bun transport（免费流量走它）的 `dialProxy` 与 Go transport 的 `http.ProxyURL` 都实现了"TLS 连代理 + CONNECT"，但都强制校验代理证书。对用户代理实测：证书自签（`CN=YH-WIN64N4-…`，无任何 SAN），curl 严格校验失败、`--proxy-insecure` 成功——即协议层支持、证书校验卡死。

**实现（2026-11-18）**：按代理粒度的 `?tls_insecure=1` 查询参数，只跳过代理腿证书校验：

- `internal/httpx/bun_dial.go`：把非 SOCKS 的代理隧道抽为导出的 `ProxyTunnelDial`（Bun transport 与 gateway regular transport 共用），代理腿 TLS 的 `InsecureSkipVerify` 读自代理 URL 的 `tls_insecure=1`；错误保持 `*net.OpError{Op:"proxyconnect"}` 形状以兼容现有代理失败分类。
- `internal/gateway/pool.go` `transportPool`：`https` + `tls_insecure=1` 的代理改为网关自行拨代理腿（TLS skip + CONNECT），把已建好的隧道交给 `net/http`（`Proxy=nil`）——因此 regular transport 上游 TLS 依然按系统根完整校验（`http.ProxyURL` 的单一 TLS 配置会同时作用于两跳，不能用 InsecureSkipVerify 实现）。
- 与 zcode-gateway 方案的差异：无需额外本地 relay 进程；放宽范围精确到单个代理条目；上游 TLS 校验不受影响。

**验证**：

- 单测（`internal/httpx/proxy_tls_test.go`）：自签无 IP SAN 的假 CONNECT 代理——严格模式必须失败且错误可分类为 `proxyconnect`，`tls_insecure=1` 必须成功拿到隧道内容；`ProxyTunnelDial` 直连隧道可承载请求。`go vet` / `go test ./... -count=1` 全部通过。
- VPS 实测（2026-11-18，canary 18080，WARP 关闭）：
  - 阴性对照：严格形式 `https://71.43.26.234:443` → 代理 unhealthy、healthz 503、请求 503，日志 `x509: cannot validate certificate for 71.43.26.234 because it doesn't contain any IP SANs`（即改动前行为）。
  - `?tls_insecure=1`：healthz 200、`proxies healthy=1`、模型目录 `ready/live`（regular transport 经代理刷新成功）、3 次请求 `anon:429@***`（请求成功穿过隧道到达上游，429 为该出口 IP 的免费配额耗尽，与 WARP /64 的 429 同类；日志 0 个证书错误）。
- 说明：`warp.enabled=true` 时免费模型匿名流量走 WARP、不经过任何代理；要让该代理承接匿名免费流量需 `warp.enabled=false`。生产未改配置（仍 WARP+IPv6）。

## 19. 面板保存失败修复（2026-11-18）

**症状**：WebUI 面板不能保存，反复出现 `request origin does not match this server` 与 `Cannot read properties of null (reading 'children')`。

**根因一（保存 403）**：CSRF 中间件要求 Origin 的 host 与 scheme 同时匹配服务端所见（`internal/admin/auth.go`）。链路 browser → Cloudflare → cloudflared → nginx(8000) → WebUI(8081) 中，nginx 的 `proxy_set_header X-Forwarded-Proto $scheme` 把 cloudflared 传来的 `https` 覆写为 `http`（cloudflared 到 nginx 是明文 HTTP），网关因此期望 Origin scheme 为 http，而浏览器 Origin 是 `https://`——scheme 永远不匹配。Host 透传（`Host $host`）本来就正确，只有 scheme 被破坏。修复：nginx 三处 location 改为 `proxy_set_header X-Forwarded-Proto https;`（备份在 `/etc/nginx/backups/`）。

**根因二（JS null 崩溃）**：v1.4.8 把代理从配置页 chips 布局移到独立页面，`#proxies-chips` 从 index.html 移除；浏览器缓存里残留的旧版 `config.js` 保存时仍解引用 `$("#proxies-chips").children` → null 崩溃。残留的机制：Cloudflare 把 `.js`/`.css` 响应的浏览器侧 Cache-Control 改写为自身默认的 `max-age=14400`（4 小时），无视网关发出的 `no-cache`，因此每次部署后浏览器最长 4 小时仍在跑旧前端。修复两层：

- `config.js` 对缺失的 chips 容器按空处理（`7d9046d`），消除该崩溃路径。
- 静态资源 URL 按构建版本改写（`168390e`，`internal/admin/server.go` `indexHTML`）：服务端在输出 index.html 时给 4 个 CSS 与 main.js 追加 `?v=<build>`，HTML 本身不被 CF 边缘缓存（`cf-cache-status: DYNAMIC`）且保持 `no-cache`，版本一变 URL 即变，CF 与浏览器缓存都必须重新拉取——不再依赖 CF 控制台的缓存规则。

**机制验证**（同二进制本地实例 + `POST /api/config/reload` 探针）：Origin https 无 `X-Forwarded-Proto: https` → 403 `origin_failed`（精确复现用户报错）；加该头 → 200 `applied`；Origin http 直连 → 200（不受影响路径）。`go vet` / `go test ./... -count=1` 通过；`node --check config.js` 通过。

**部署（2026-11-18 01:51 CST）**：生产 `v1.4.8+webui.2`（14,336,160 字节，SHA256 `F21B6F57FBF9687D9F2B7D41DB1D8C749B19A232B51E368B431473B3DC477089`），备份 `/opt/opencode2api/opencode2api.bak-20261118-015106`。公网 `/` 已确认输出 `?v=v1.4.8_webui.2` 版本化 URL 与 `no-cache`/`DYNAMIC`；鉴权 200/401、端到端 beam-free 200（WARP /64）、`shutdown_failed` 本次重启 0 次。修正：上次误放入 `sites-enabled/` 的 nginx 备份已移至 `/etc/nginx/backups/`（server_name 冲突警告消除）。用户侧需强刷新一次（Ctrl+Shift+R）清掉浏览器里旧的 index.html 缓存，此后部署自愈。

## 20. 第三轮：上游 v1.5.0/v1.5.1 同步与同类扫描（2026-11-21）

**上游同步**：合并 3 个提交（tag `v1.5.0`/`v1.5.1`），冲突 3 处（README×2、config.js）：

- `e2b2a7c` 大重构：admin OAuth 整合（`go_auth.go`→`oauth.go`）、认证/密钥脱敏/流/传输/配置加固、四语言 README 重写、`docs/management.*.md` 四语言新增。合并后复核：`server.go` 的 indexHTML 版本化、`auth.go` 的 origin 校验均完好。
- `8f691a0` #190 客户端提示词环境隔离：新增 `client_environment.go`（405 行），环境声明在协议转换前按请求解析、去宿主目录/平台假设。
- `6575c62` #188 **新的免费层门发现**：免费层会按客户端工具顶层描述的字面措辞做匹配（指纹类拒绝）；整形时把描述中的 ASCII 空格替换为 NBSP（U+00A0）破坏匹配且幂等。参数 schema 与追加的官方工具不动。

冲突解决：`config.js` 取上游侧——上游把 kept-id 从 chips DOM 读取改为 `store.get("config")` + `removedChips` 跟踪，chips 变成纯视图，**结构性取代**了我们 7d9046d 的 stale-cache 防护；README 取上游重写版后补回两处独有内容（`stream_keepalive_seconds` 行、`tls_insecure=1` 段落，后者见 `50b0aa4`）。验证：`go vet` / `go test ./... -count=1` / `node --check` 全部通过。

**同类扫描**：

- **zen-direct-v2 v1.1.3/v1.1.4**（11-21）：v1.1.3 显式对齐 opencode2api v1.5.1（NBSP + 环境隔离，我们已随合并获得）。**v1.1.4 的发现值得吸收**：免费层 SSE 每帧把可选字段填成 `null` 而非省略（`delta.role/content/reasoning_content/tool_calls`、`finish_reason`、`logprobs` 全 null），按 OpenAI 流式规范写的解析器会把 null 当类型错误崩溃。核对本仓库：`rewriteChatFrame` 的 `map[string]any` 重序列化保留 null、renames 为空时 passthrough 原样透传——**同一崩溃类存在**。候选实现：免费模型流式帧剥离 null 值键（含 passthrough 路径），配单测；待用户确认后按"验证收益为正"流程实施。
- **dwisnulabs_opencode_proxy**（新，11-19/21，WARP 向）：cold-start false-burn/双计数、Retry-After burn-list、warm standby。其 burn 持久化设计的双计数 bug 与本仓库内存 `cooling` 映射 + `markPenalized` 单次守卫的实现不冲突（reviewed，N/A）；Retry-After 参与冷却我们已支持。
- **dsh-opencode-patch 1.10.0**：Go 配额从 models 端点读取（小改进，观察项）。
- **magpie zen-free 0.1.28**：DSH `edit`/`read`/`skill` 同词改名——本仓库 opaque digest 命名天然免疫词面拒绝，无需吸收。
- **tekdt/9fo**：仅宿主状态更新。**afree-proxy**：多账号池+额度加权调度（不同架构，参考有限）。

**维护项**：OpenCode 官方更新器版本 `2.3.0`→`2.3.2`（11-21 查询）；无紧迫证据，下次发布构建顺手 bump `v2ClientVersion`。

**null-strip 落地与部署（2026-11-22，用户确认后执行）**：

- 实现：`internal/protocol/stream.go` 新增 `NullStripStreamReader`/`StripNullValues`（递归删除对象中 null 值键；`json.Number` 保数字精确；null 数组元素保留以免位移 tool-call 索引；无 null 的帧保持原字节；非 JSON/注释/`[DONE]` 原样透传）；`gateway.go` 在免费模型 + 同协议 Chat 转发路径接入（跨协议 TranscodeStream 重建对象本就不透传 null）。UA 顺带 bump 至 `2.3.2`。
- 单测 5 项：占位剥离、无 null 帧逐字节透传、注释/非 JSON 透传、null 数组元素与大数精度、非 Chat 协议不动。调试中发现并修正两处测试自身错误（SSE 空行计入行数、夹具缺收尾 `}` 导致 `unexpected EOF`——reader 对畸形 JSON 正确透传，实现无错）。
- 提交：`a9e1881` 实现、`7e46f70` 测试、`39918ad` UA bump。
- 部署：生产 `v1.5.1+nullstrip.1`（14,512,288 字节，SHA256 `508491D75C4AADD57E7AF6050571F16FC004D8604DFDDCFCF8F5FC9B5B2C28CE`），备份 `/opt/opencode2api/opencode2api.bak-20261122-014148`。**真实流验证**：beam-free 与 big-pickle 各一次流式请求，输出帧 `:null` 计数 **0**（旧版每帧至少含 `finish_reason:null`）；鉴权 200/401、公网 200、WARP 正常（anon:200@warp）、`shutdown_failed` 0 次。
- 推送经 VPS bundle 中转（本机到 GitHub 的 DNS 污染持续，直连路由方案失效）：`969362e..39918ad`，VPS 临时凭据已清理。

## 21. 第四轮：上游 v1.5.2 同步与同类扫描（2026-12-04）

**上游同步**：合并 8 个提交（tag `v1.5.2`），冲突 3 处（gateway.go、README×2）：

- `fac8dd3` #75 **流式续传**：匿名 Chat 流被打断后可安全续传（`ForwardStreamResumable` + `gatewayStreamResumer`，把已送出的部分回答和续写指令放入新的匿名请求），默认关闭。
- `fc7744a` #196 WARP 可选匿名代理回退与退役处理（opt-in）。
- `a256090` #193 直连路由支持 IPv4/IPv6 单栈（`direct4`/`direct6`，不回退另一地址族）。
- `9b44a03` #125 碰撞安全的模型别名与模型回显（`resolveModel`/`RenameStreamModel`/`RenameResponseModel`）。
- `30d6c08` #116 日志新增可热重载的滚动文件 sink。
- `a0fbd6b` #113 `keys_direct: true` 把未绑定手动 Key 固定到直连（含模型发现与主动探测）。
- `2e938ef` #198 Zen/Go 文档 URL 迁移；`7927714` README 去赞助区。

冲突解决：gateway.go 取**组合**——本方 null-strip + 上方 `RenameStreamModel` + 本方 keepalive（顺序：RenameStreamReader → NullStrip（免费模型）→ RenameStreamModel（别名回显）→ KeepAlive）；README 取上游版后补回 `tls_insecure=1` 段落（keepalive 行已在外部自动合并）。验证：`go vet` / `go test ./... -count=1` / `node --check` 全部通过，null-strip 与 keepalive 测试在合并树上照常通过。

**同类扫描**：

- **zen-direct-v2 v1.1.5–v1.1.7**（11-22/25）三个帧质量修复值得对照本仓库协议层：
  - v1.1.5：上游**并行工具调用漏发 name** → 他们主动补 name（修整轮崩溃）。本仓库的 `streamToolRenameState` 有 name 分片重组，但 name 完全缺失的并行调用走的是 ghost-call 兜底——行为待对照验证。
  - v1.1.6：出口补 tool-call **id 不变量** + 停止下发 `unknown_tool` 帧（A/B 双策略）。本仓库未做 id 补齐，列为候选。
  - v1.1.7：断流回归测试与可诊断性转储——方法论可借鉴（我们已覆盖 null-strip，断流场景测试缺失）。
- **dwisnulabs**（12-04）：WARP 池夜间动态扩到 12–15 hop、cooldown idle hold、并发 429 burn 去重——**运行数据点**：他们实际运行 12–15 个出口的池子（我们 pool_size=4），佐证出口供给并非硬上限；作为 P1（每出口并发上限/池规模）讨论的输入，无直接吸收。
- magpie（gemini/agy/mistral 等其他插件）、dsh-opencode-patch 1.10.1（兼容性 bump）、9fo（宿主状态）：与 zen-free 无关，无需吸收。

**环境事项**：会话 scratch 被清空，GitHub token 与 VPS 密码丢失——合并已在本地完成并验证，**推送与部署待凭据重新提供后执行**。本机到 GitHub 的网络本轮已恢复直连（fetch 成功）。

**v1.5.2 部署（2026-12-04 15:18 CST，用户提供 VPS 凭据后执行）**：

- 生产 `v1.5.2+merge.1`（14,643,360 字节，SHA256 `2863D8D835BCD1D3C005F078821CE36A1497730F0F30F6FD311829A02FEEAFED`，基于 `a70c791`），备份 `/opt/opencode2api/opencode2api.bak-20261204-151856`。
- 复核：`status=ok`、`models ready/live`（108 个模型）、WARP `ready active=2`、鉴权 200/401、公网 200；面板输出 `?v=v1.5.2_merge.1` 版本化 URL；null-check：big-pickle 与 deepseek-v4.1-flash-free 各一次流式请求 `:null` 计数 **0**；端到端 `anon:200@warp:2a09:bac1:3b60::/64`。
- 观察项（间歇性确认）：本次重启 `shutdown_failed` 出现 1 次——与上次部署的 0 次交替，符合"WebUI 挂着的长连接恰逢优雅关闭窗口"的假设；仅发生在停止阶段，服务正常重启，无运行时影响，保持观察。
- 推送：本机直连恢复（GitHub DNS 污染解除），Git 凭据管理器缓存可用，`25b8f0d..a70c791` 直推成功，无需 VPS 中转。

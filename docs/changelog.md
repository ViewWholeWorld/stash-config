# 变更记录

## 2026-12-31

- 移除 4 份主配置（`Stash-static.yaml`、`Stash-multi.yaml` 的 `stash/` 与 `trial/` 同步副本）的 `dns.fallback` 与 `dns.fallback-filter`，彻底修复冷启动空订阅时的 DNS 死锁（此前非 CN 订阅/规则域名命中 `fallback-filter` 后会丢弃 `https://223.5.5.5/dns-query` 结果，转而死等经由空策略组超时的 `1.1.1.1`/`8.8.8.8` DoH）；保留 `dns.nameserver`（`1.1.1.1`、`8.8.8.8`、`223.5.5.5` DoH）、`nameserver-policy`、`default-nameserver`、`proxy-server-nameserver` 及 `IP-CIDR,223.5.5.5/32,DIRECT,no-resolve` 规则不变，无需硬编码私人订阅域名即可让 iOS 与 Apple TV 共用同一份配置。
- 权衡说明：`Stash-static.yaml` 启用 `fake-ip` 且无全局 `'*'` 过滤，代理域名由远端节点解析，几乎无副作用；`Stash-multi.yaml` 含 `fake-ip-filter: ['*']`（等效 real-IP 模式），`223.5.5.5` 在 `nameserver` 竞速中通常最快返回且结果不再被丢弃，若遇到依赖 `GEOIP,CN` 或无法按域名/SNI 嗅探的非 CN 流量，可能受到解析污染或选到次优 CDN IP。

## 2026-12-27

- 为 4 份主配置（`Stash-static.yaml`、`Stash-multi.yaml` 的 `stash/` 与 `trial/` 同步副本）的 `dns.nameserver` 补充 `https://223.5.5.5/dns-query`，避免新设备/Apple TV 冷启动空订阅时海外 DoH 死锁；保留原有 `1.1.1.1`/`8.8.8.8`、`nameserver-policy`、`default-nameserver`、`proxy-server-nameserver`、`fallback` 及 `fallback-filter` 不变，并核对 `IP-CIDR,223.5.5.5/32,DIRECT,no-resolve` 规则位于 `1.1.1.1/32`、`8.8.8.8/32` 旁可直连解析。

## 2026-12-25

- `Stash-static.yaml`（`stash/` 与 `trial/` 同步）将 `静态IP` 设为 `AI专用` 首项（顺序：`静态IP` → `台湾家宽` → `日本家宽` → `Taiwan` → `Japan` → `United States` → `Singapore`），`AI` 与 `Google` 首项仍为 `AI专用`，切一次全部联动；不改动无静态 IP 版 `Stash-multi.yaml`。
- 为 `Stash-static.yaml` 的 `台湾家宽` 与 `日本家宽` 两个 `fallback` 子组补齐 `url: http://www.gstatic.com/generate_204`（与 `airports-{1,2,3}.stoverride` 的 `benchmark-url` 一致）；经核对 Stash 官方文档 `proxy-groups` 未支持/列出 `timeout` 字段（超时由代理或 `proxy-providers` 级的 `benchmark-timeout` 秒级控制），故未添加 `timeout: 8000` 以避免导入报错。
- `静态中转` 保留 `['高质量', '大流量', '日常']`，避免引用 `HongKong`/`Taiwan` 等带 `include-all: true` 的组而触发 Stash 5.1.0 的 `dialer-proxy` 循环依赖 bug；建议在客户端将 `静态中转` 选定机场的香港/台湾线路作为静态 IP 上游（例如 `高质量 -> 西瓜机场 -> 西瓜机场｜香港`），最稳且延迟低。
- 将 `AI专用` 改为 `select` 组（顺序：`台湾家宽` → `日本家宽` → `Taiwan` → `Japan` → `United States` → `Singapore`），移除跨国 `非港家宽` 组，拆分为 `台湾家宽` 与 `日本家宽` 两个隐藏单国 `fallback` 子组（`interval: 600`, `lazy: true`），避免按域名拆出口；`AI` 与 `Google` 首项仍为 `AI专用`。
- 在 4 份主配置 `RULE-SET,Anthropic,AI` 之前补齐 `oaiusercontent.com`、`usercontent.goog`、`googleusercontent.com`、`usercontent.google.com`、`clients6.google.com`、`content-push.googleapis.com`、`challenges.cloudflare.com`、`cdn.auth0.com` 分流至 `AI`（保持 `codex.zhuanyedaili.com,Manual`、`Reject` 与 `YouTube` 规则不变）。
- 清理 4 份主配置及 `airports-{1,2,3}.stoverride`（含 `stash/` 与 `trial/`）台湾正则中的 `🇨🇳|`，避免带国旗 emoji 的机场将内地或香港节点误收进台湾组。

## 2026-12-24

- 新增单机场参数化覆写 `trial/airports-1.stoverride` 与 `stash/airports-1.stoverride`，供仅剩 1 个订阅时替换 `airports-2/3.stoverride`（`大流量`、`高质量`、`日常` 均指向同一家机场，避免假订阅报错与空组）。
- 新增共享底层组 `AI专用`（`fallback`：`非港家宽` → `Taiwan｜自动` → `United States｜自动` → `Singapore｜自动` → `Japan｜自动`）与隐藏 `非港家宽` 组（仅匹配台/日/美/新家宽关键词且排除香港与静态 IP），将 `AI` 与 `Google` 的默认首项改为 `AI专用`（外层仍保持独立 `select`）；`自动兜底` 移除 `HongKong｜自动`；新增规则 `DOMAIN-SUFFIX,opencode.ai,United States` 绕开部分 HiNet 线路对 `opencode.ai` 的 TLS 断连。
- 将 5 个地区分组（`HongKong`、`United States`、`Singapore`、`Japan`、`Taiwan`）改为 `select` 组，新增对应的隐藏自动子组（`<地区>｜自动`，`hidden: true`，`Stash-static` 保留 `smart`、`Stash-multi` 保留 `url-test`）放在首项，既保留默认自动选路又支持随时手选具体线路；`自动兜底` 改为引用这 5 个 `｜自动` 子组。
- 为 `Stash-static.yaml` 与 `Stash-multi.yaml`（含 `stash/` 与 `trial/` 同步副本）的全部 13 个业务/手动策略组（`Manual`、`Emby`、`Streaming`、`Spotify`、`Google`、`AI`、`Social`、`Telegram`、`Game`、`Microsoft`、`Global`、`GFWList`、`Final`）统一补齐 `自动兜底`、`HongKong`、`United States`、`Singapore`、`Japan`、`Taiwan`、`其他地区` 选项，保留原有默认首项及 `静态中转` 不变。

## 2026-12-20

- 静态 IP 主配置和 raw 兼容副本显式关闭 IPv6，并固定 DNS 为 Fake-IP 模式；移除会绕过 Fake-IP 的全量通配过滤项。
- 主配置与三机场覆写的自动选路组改用 Stash Smart Group。地区筛选同时排除以“静态IP”结尾的名称，防止静态出口混入测速候选。
- Reject 规则改用透明 GIF 响应，并移除 GitHub 主机名的额外精确规则，交由规则集处理。

## 2026-12-13

- nvenix v1.4 在覆写内补齐节点域名策略要求的默认 DNS 列表，处理 v1.3 保存参数时可能出现的校验错误。默认节点 DNS 设为仓库主配置使用的阿里 DoH，两条私有 DoH 的参数名和匹配范围保持不变。
- 多机场试用说明补充三家机场的推荐角色示例。吹雪云用于大流量，西瓜用于高质量，nvenix 用于日常。地址仍通过设备参数填写。
- 新增可选的 [nvenix 节点 DNS v1.3 覆写](../stash/nvenix-dns.stoverride)。两条 DoH 地址由设备参数提供，保留主配置的默认节点 DNS。
- 试用版双机场和三机场覆写支持在参数表单中自定义机场组及其地区、自动测速组的名称，保留原订阅参数和默认组名。
- 新增独立的 [Stash 多机场试用版](../stash/README.md)，含静态 IP 和无静态 IP 两套主配置共用双机场或三机场参数覆写，可另填静态 SOCKS5 和自定义 Emby 域名。
- 试用版单独匹配 YouTube。视频默认走大流量，Google、AI 和 Social 默认走高质量。各机场独立测速并支持手选，节点不按倍率分组或过滤。原版配置及覆写保持不变。

## 2026-12-10

- 含静态 IP 的远程覆写和本地示例将五条同出口的倍率×10 链路合为 `静态IP｜倍率×10｜链路｜统一入口`，继续使用 `静态IP｜倍率×10` 策略组。旧私密覆写的节点名仍可被该组识别。
- 两套主配置将 Github 规则集交给 `Global`，并在 AI 规则集前精确匹配网页、HTTPS Git、raw 下载和 API 使用的三个主机名，处理 AI 集合的 API 规则和 Anthropic 集合在 macOS 上的 Claude 进程匹配。
- 新增两份可独立启停的公开 DNS 测试覆写，分别测试移除 Fake-IP 全局过滤通配和清空 Fallback DNS 服务器。

## 2026-12-09

- 为含静态 IP 和无静态 IP 的主配置新增 Stash 5.0+ 参数化远程覆写。每套覆写必填第一家机场订阅，含静态 IP 的版本用同一组 SOCKS5 参数配置普通和倍率×10 链路，端口为整数。
- 新增独立可选的第二家机场覆写。单机场用户只安装配套覆写即可。
- 修复双机场节点因覆写顺序而消失的问题。两套配套覆写均改为合并订阅表，`ProviderA` 和 `ProviderB` 可按任意顺序加入。原覆写地址和参数名保持不变。
- 增加 iPhone 导入链接、个人规则和 DNS 迁移说明。保留旧版本地覆写示例，Tailscale 继续在各设备单独登录。

## 2026-12-08

- 两套主配置增加 VPSDance 的 Anthropic 规则集，按 YAML classical 格式通过 AI 策略组，每日更新。

- 两套 Stash 主配置优先将 `usemagpie.ai` 和 `codex.zhuanyedaili.com` 交给 `Manual`，避免被 AI 规则集或最终规则先匹配。
- 静态 IP 版增加独立的 `静态IP｜倍率×10` 链路组。公开覆写示例复制五条静态 SOCKS5 出口并绑定普通倍率组，普通倍率、地区和自动兜底组排除静态链路及高倍率节点。
- 移除不可用的三倍倍率策略组、静态链路副本及其业务候选。保留普通倍率×10、静态IP｜倍率×10 和原有默认项、选路周期。已有设备需要备份并更新本地私密覆写后重新启用。

## 2026-11-29

- 新增无静态 IP 的 Stash 主配置与配套本地覆写示例，移除静态 SOCKS5 链路和策略引用，保留原版供现有设备继续使用。

## 2026-11-12

### 变更

- 为 Mihomo 安装器增加带时间戳的阶段日志、失败命令定位和持久日志路径，便于排查配置校验、服务重启及运行验证失败。
- 安装器在下载目录缺少核心时复用同机已校验的 Mihomo v1.19.33 运行时文件及 geodata 缓存。
- 旧宿主机安装器检测到 MetaCubeXD Docker 服务运行时会拒绝执行，避免两套 Mihomo 管理路径同时存在。

## 2026-10-23

### 新增

- 为需要真实解析的境外域名增加 DoH 回退策略，保留国内解析和独立的节点域名解析；境外 DoH 通过自动兜底组转发。
- 增加香港、新加坡、日本、台湾、美国之间的自动兜底，作为 Manual 和链式入口的首选候选。

### 变更

- 地区组健康检查周期由 300 秒调整为 120 秒，增加 50 毫秒切换容差并关闭懒惰测试。
- 订阅集和静态 SOCKS5 的测速目标统一为 Google 的 HTTP 204 地址，保留 5 秒超时和每日订阅更新周期。
- 补充已有设备需手动选择自动兜底、覆写数组合并方式以及验证范围说明。
- 说明 `fallback-filter.domain` 只决定真实解析的 DNS 选择，以及 Apple TV 需要在网络设置中手动开启 Fallback DNS。

### 兼容性

- 保留现有 Fake-IP 过滤、业务规则和私密凭据分离方式，AI 与社交的最终静态 IP 出口不变。
- 本次配置未热加载到 Apple TV；跨地区切换和 Stash 内置 DNS 的运行效果需要更新配置后验证。

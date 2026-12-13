# Stash 配置

想让 YouTube、Emby 和 AI 分别使用不同订阅，可单独试用[双机场和三机场分流配置](trial/README.md)。试用版保留参数表单，所有倍率节点同等参与选择。下文介绍原版。

Stash 5.0+ 可以分别订阅公开主配置和配套覆写，在设备上填一次机场订阅及静态 SOCKS5 参数。以后在 Stash 更新这两份文件即可，远程覆写会保留仍适用的自定义值。参数保存在各设备上，换设备需重新填写。

## iPhone 导入

选择一组主配置和配套覆写。在 iPhone 上点「导入」，或在 Stash 的 URL 下载入口粘贴对应的下载地址。

| 方案 | 主配置 | 配套覆写 |
| --- | --- | --- |
| 含静态 IP | [导入主配置](https://link.stash.ws/install-config/raw.githubusercontent.com/ViewWholeWorld/stash-config/main/Stash.yaml) · [下载 YAML](https://raw.githubusercontent.com/ViewWholeWorld/stash-config/main/Stash.yaml) | [导入覆写](https://link.stash.ws/install-override/raw.githubusercontent.com/ViewWholeWorld/stash-config/main/remote.static-ip.stoverride) · [下载覆写](https://raw.githubusercontent.com/ViewWholeWorld/stash-config/main/remote.static-ip.stoverride) |
| 无静态 IP | [导入主配置](https://link.stash.ws/install-config/raw.githubusercontent.com/ViewWholeWorld/stash-config/main/Stash-no-static-ip.yaml) · [下载 YAML](https://raw.githubusercontent.com/ViewWholeWorld/stash-config/main/Stash-no-static-ip.yaml) | [导入覆写](https://link.stash.ws/install-override/raw.githubusercontent.com/ViewWholeWorld/stash-config/main/remote.no-static-ip.stoverride) · [下载覆写](https://raw.githubusercontent.com/ViewWholeWorld/stash-config/main/remote.no-static-ip.stoverride) |

1. 导入主配置与配套覆写。在覆写参数表单里填入第一家机场的完整订阅 URL。含静态 IP 的版本再填写 SOCKS5 服务器地址、整数端口（1–65535）、用户名、密码。主配置需要启用与之配套的覆写才有订阅和节点。
2. 如果有第二家机场，安装共用的第二家机场覆写，填入它的完整订阅 URL。两家订阅分别以 `ProviderA` 和 `ProviderB` 加入订阅表，两份覆写可任意排序。只有一家机场时跳过这一步。已安装两份覆写的设备可在 Stash 内沿原地址更新两份覆写，继续使用已填写的参数。[导入第二家机场覆写](https://link.stash.ws/install-override/raw.githubusercontent.com/ViewWholeWorld/stash-config/main/remote.second-provider.stoverride) · [下载第二家机场覆写](https://raw.githubusercontent.com/ViewWholeWorld/stash-config/main/remote.second-provider.stoverride)
3. 已有设备先备份原本的私密覆写，按下节迁移个人规则和 DNS，然后停用旧的订阅、静态 IP、Tailscale 等重复覆写。切到选定的主配置，启用配套覆写与所需的可选覆写后连接。若设备保留了旧的手动选择，可在代理列表重新选 `Manual`、`自动兜底` 或所需的静态 IP 策略。
4. 需要 Tailscale 时，从代理列表打开 `beans` 节点菜单，进入「Tailscale」并在本机认证。每台设备独立保存认证，模板省略 `auth-key` 和 `hostname`。Apple TV 使用 Fallback DNS 时还需在 Stash「网络设置」中打开 Fallback DNS。[Stash Tailscale 文档](https://stash.wiki/proxy-protocols/proxy-types#tailscale) · [Stash 发布说明](https://t.me/s/StashFeed?after=70)

之后可在覆写详情的「参数」中改订阅或 SOCKS5 凭据。使用上述 URL 导入，Stash 就能沿原地址更新。链接里的地址均为公开模板地址。[Stash 覆写文档](https://stash.wiki/configuration/override) · [Stash URL Scheme 文档](https://stash.wiki/faq/url-schema)

## 迁移已有私密规则和 DNS

从自己使用的旧覆写里复制仍需要的个人 `rules`、`hosts` 和自定义 `dns` 字段，存为单独的本地 `*.local.stoverride`，在设备上导入并排在配套覆写及可选的第二机场覆写下方。订阅、静态 SOCKS5、`beans` 节点和基础 Fallback DNS 已由配套覆写提供。旧公开示例中的其余规则供参考，按自己原先使用的内容迁移。

下面演示如何把一个内网域交给系统 DNS 解析，再通过 `tailscale` 组连接。将示例域名、DNS 和策略替换为原有设置。若原配置修改的是 DNS 服务器列表，需整组替换时在对应列表键后加 `#!replace`，例如 `nameserver: #!replace`。

```yaml
name: 私有规则与 DNS
dns:
  nameserver-policy:
    '+.internal.example': system
rules:
  - DOMAIN-SUFFIX,internal.example,tailscale
```

Stash 默认把覆写规则插到现有规则之前。迁移时检查宽泛后缀、`RULE-SET` 和 `MATCH`，以免盖过主配置的规则。例如原私密覆写若有 `DOMAIN-SUFFIX,zhuanyedaili.com,DIRECT`，删除这条广泛规则或缩小到确实需要直连的域名，让 `codex.zhuanyedaili.com` 继续由主配置交给 `Manual`。私有 DNS 和规则文件只保存在自己的设备或私下备份处。[Stash DNS 文档](https://stash.wiki/features/dns-server)

## 策略与 DNS

- 地区组通过 `include-all: true` 从已启用的订阅按节点名称筛选，不依赖订阅集名称。普通地区组排除静态链路和高倍率节点。普通 `倍率×10` 只匹配符合命名的十倍倍率节点，排除静态链路。
- 含静态 IP 的模板用同一组 SOCKS5 参数生成六条节点。`静态IP` 包含分别经香港、新加坡、日本、台湾、美国的五条普通链路。`静态IP｜倍率×10` 仅包含 `静态IP｜倍率×10｜链路｜统一入口`，经 `倍率×10` 连接。无静态 IP 的版本中，AI、社交等业务组首选 `Manual`，其首选是 `自动兜底`。
- 两套主配置都将 GitHub 网页、HTTPS Git、raw 下载和 API 交给 `Global`。`github.com`、`raw.githubusercontent.com` 和 `api.github.com` 的精确规则先于 AI 规则集匹配，覆盖 AI 集合中的 API 规则和 macOS 上 Anthropic 集合的 Claude 进程规则。
- 主配置将 `usemagpie.ai` 和 `codex.zhuanyedaili.com` 优先交给 `Manual`。GFWList 规则位于 LAN 规则之后、`GEOIP,CN,DIRECT` 和 `MATCH,Final` 之前，交由独立的 `GFWList` 组，首选 `Global`。
- 主配置对 `geosite:cn` 使用阿里 DoH，常规 `nameserver` 使用 Cloudflare 和 Google DoH。配套覆写沿用原示例的 Fallback DNS 和过滤列表，例如 Google、YouTube 指定域名在需要真实解析时走 Fallback DNS。境外 DoH 的连接走 `自动兜底`，Bootstrap 和代理节点域名使用独立的阿里 DoH。保留主配置的 Fake-IP 过滤。
- `自动兜底` 纳入香港、新加坡、日本、台湾、美国地区组。订阅每 86400 秒检查更新，提供的测速目标是 Google 的 HTTP 204，超时 5 秒。策略组的测速设置由主配置决定。[Stash 策略组文档](https://stash.wiki/proxy-protocols/proxy-groups) · [Stash 延迟测试文档](https://stash.wiki/proxy-protocols/proxy-benchmark)

## 可选 DNS 测试

在 Stash 的覆写列表用下方 URL 下载。沿用已安装的主配置、机场覆写和已填写的参数。先在两项都关闭时记录基线，再一次只启用一项。禁用该测试覆写即可恢复基线，再切换到另一项。

- **Fake-IP**。把测试覆写排在配套覆写下方、独立的私人 DNS 覆写上方。它从基线过滤列表移除 `*`，保留具体例外。私人 DNS 可继续添加例外。若私人 DNS 整组替换 `fake-ip-filter` 或含全局通配，可能盖过测试效果。[下载 Fake-IP 测试覆写](https://raw.githubusercontent.com/ViewWholeWorld/stash-config/main/remote.test-fake-ip.stoverride)
- **关闭 Fallback DNS**。把测试覆写排在配套覆写和私人 DNS 覆写下方。它会临时清空所有 `fallback` 服务器，包括私人 DNS 设置的备用服务器。此时 `fallback-filter` 不生效，`nameserver`、`nameserver-policy` 和其他独立解析设置仍按原配置使用。[下载 Fallback DNS 测试覆写](https://raw.githubusercontent.com/ViewWholeWorld/stash-config/main/remote.test-no-fallback.stoverride)

[Stash 覆写顺序与合并规则](https://stash.wiki/configuration/override#合并规则) · [Stash DNS 文档](https://stash.wiki/features/dns-server)

## 旧版 Stash 与本地覆写

原本地覆写仍可搭配对应主配置使用。需要重新配置时，下载对应示例，在本地填入自己的值，删除未使用的占位订阅，再导入 Stash；同一套设置只启用一种配套覆写。

- [含静态 IP 的本地覆写示例](https://raw.githubusercontent.com/ViewWholeWorld/stash-config/main/local.example.stoverride)
- [无静态 IP 的本地覆写示例](https://raw.githubusercontent.com/ViewWholeWorld/stash-config/main/local.no-static-ip.example.stoverride)

已有含静态 IP 的私密覆写仍可配合新版主配置使用，组内会继续显示旧覆写提供的倍率×10 节点。要合并成单条，请在设备上备份并编辑私密覆写，将其中一条倍率×10 链路改名为 `静态IP｜倍率×10｜链路｜统一入口`，删除其余四条。若个人规则直接引用旧节点名，请同步更新引用。

## 来源与验证

基础配置和业务规则源于 Repcz/Tool，GFWList 使用 Loyalsoldier 的域名转换版。版本变化见变更记录。[Repcz/Tool](https://github.com/Repcz/Tool) · [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) · [变更记录](docs/changelog.md)

本次按官方文档静态检查 YAML、参数类型与替换、单机场与双机场合并、策略组引用和规则顺序。Stash 客户端的导入和实际连接尚未实机验证。

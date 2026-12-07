# Stash 配置

公开主配置与本地私密覆写配合使用。仓库仅保存无真实密钥的配置和占位示例。

## 文件

| 文件 | 用途 |
| --- | --- |
| `Stash.yaml` | 含静态 IP 链路的通用主配置、业务策略组、DNS、公共规则集和 GFWList 补充分流 |
| `Stash-no-static-ip.yaml` | 不含静态 IP 链路的主配置 |
| `local.example.stoverride` | 含静态 IP 链路的本地私密覆写填写示例，不含真实凭据 |
| `local.no-static-ip.example.stoverride` | 无静态 IP 的本地私密覆写填写示例，不含真实凭据 |
| `docs/changelog.md` | 配置行为和兼容性变更记录 |

真实的 `本地私密设置.stoverride` 单独保存，不在此仓库中。

## 不使用静态 IP

1. 下载[无静态 IP 覆写示例](https://raw.githubusercontent.com/ViewWholeWorld/stash-config/main/local.no-static-ip.example.stoverride)，在本地填入自己的订阅地址，删除不用的占位订阅。
2. 在 Stash 中停用旧覆写，只启用填好的新版覆写，再导入[无静态 IP 主配置](https://raw.githubusercontent.com/ViewWholeWorld/stash-config/main/Stash-no-static-ip.yaml)。
3. AI、社交等原先首选静态 IP 的策略组现首选 `Manual`，其默认选项为 `自动兜底`。Tailscale 与 DNS 设置保留不变。

## 导入原版（含静态 IP）

1. 在 Stash 中先导入并启用单独提供的 `本地私密设置.stoverride`。它提供你自己的订阅集、`静态IP` 与 Tailscale 节点，以及个人内网和自定义直连规则。订阅集可以任意命名，也可以同时配置多个。
2. 从以下地址导入新的主配置（仓库须公开，才能匿名下载）：

   `https://raw.githubusercontent.com/ViewWholeWorld/stash-config/main/Stash.yaml`

3. 切换到新主配置时，停用原来的静态 IP、Tailscale、DNS、苹果代理、路由规则、远程代理六份覆写，仅保留新的本地私密覆写，避免数组重复合并和旧策略组覆盖。
4. 连接后检查订阅是否加载。按需在 `Manual`、`Global` 和各业务组中选择 `静态IP`、`静态IP｜倍率×10` 或 `静态IP｜倍率×3`。已有设备可能保留旧的手动选择，更新主配置不会自动改写选择状态。
5. 在 Apple TV 的 Stash「网络设置」中打开 `Fallback DNS`。配置中的 `fallback` 服务器列表与应用里的功能开关需要同时生效；官方历史发布说明要求使用该功能时手动开启开关，见下方说明。

主配置依赖本地覆写提供节点与订阅集，不能单独作为完整配置启动。示例中的占位地址和密钥不可直接使用。新设备需要单独导入真实本地覆写；日常更新主配置无需重新填写凭据。

## 整理内容

- 合并原主配置、DNS 加密和苹果代理策略组；个人内网规则及自定义直连规则留在本地私密覆写。
- 主配置不使用 `use` 绑定特定订阅集；各地区组通过 `include-all: true` 自动纳入所有代理和订阅集，不依赖订阅集的名称或数量。
- 地区组保留地区名称和地区代码筛选及自动测速；本地 `静态IP`、两组静态倍率链路与 `beans` 不匹配这些地区筛选，因此不会进入地区自动节点列表。普通 `倍率×10`、`倍率×3` 组只筛选订阅中的对应倍率节点，排除所有静态链路。`Manual` 提供自动兜底、普通地区组、三组静态链路和 DIRECT，不自动展开订阅中的单个节点。
- 苹果服务按原苹果代理覆写交给 `Manual`，合并重复的 Apple 规则集声明。
- 静态 SOCKS5 凭据、订阅地址和个人内网规则保留在本地文件；静态链路的三组节点使用相同出口副本，分别将 `dialer-proxy` 绑定到普通地区、`倍率×10` 或 `倍率×3` 组。Tailscale 节点省略 `auth-key` 和 `hostname`，在每台设备内独立登录。
- 原 `fake-ip-filter` 保留，包括其中的 `*`，此次不改变 DNS 过滤语义。
- 公共业务规则沿用原 Repcz 链接，每天更新；GFWList 使用 Loyalsoldier 的域名转换版，每 6 小时检查更新。

主配置先匹配 `DOMAIN-SUFFIX,usemagpie.ai,Manual` 和 `DOMAIN,codex.zhuanyedaili.com,Manual`，再匹配 AI 等规则集和 `MATCH,Final`。如果本地覆写中仍有旧的 `DOMAIN-SUFFIX,zhuanyedaili.com,DIRECT`，应删除它或改成上述精确的 Codex 规则，避免同域冲突。GFWList 位于 LAN 规则之后、`GEOIP,CN,DIRECT` 和 `MATCH,Final` 之前。GFWList 命中后交给独立的 `GFWList` 策略组，可单独选择 Global、Manual、静态 IP 链路、地区组或 DIRECT；默认首选 Global，保持原有分流行为。

## 透明网关的 DNS 与故障切换

- 国内真实解析继续使用阿里和腾讯 DoH；Google、YouTube 等指定域名在需要真实解析时仅使用境外 `fallback`，其他域名按 `fallback-filter` 判断是否使用境外结果。Fake-IP 过滤列表保持原样，不将所有域名改成境外解析。
- `fallback-filter.domain` 是强制使用回退 DNS 的域名名单。例如 `+.google.com` 包含根域名及其子域，需要真实解析时直接查询 `fallback`，不等待国内 DNS 失败，也不采用国内 DNS 的答案。它不改变网站的代理出口，不是 `fake-ip-filter`，也不会强迫原本只需 Fake-IP 的请求额外做本地真实解析。
- `follow-rule: true` 使境外 DoH 的连接遵循分流；`1.1.1.1:443` 和 `8.8.8.8:443` 交给 `自动兜底`。bootstrap 和节点域名继续使用独立的 `proxy-server-nameserver` 直连解析，避免 DNS 与代理建立过程互相依赖。
- `自动兜底` 按香港、新加坡、日本、台湾、美国的顺序选择可用地区，不纳入静态 IP、Tailscale 或上游入口自身。`Manual` 可手动选择某个地区；选择具体地区后，就不会自动跨地区切换。
- 地区组每 120 秒测试，设置 `tolerance: 50`，减少因很小的延迟差异反复切换节点；禁用懒惰测试，让备用地区保持检查。该周期不是恢复时间保证，故障识别仍取决于测速目标和超时。
- 本地订阅集和静态 SOCKS5 节点统一使用 `http://www.gstatic.com/generate_204`，测试超时为 5 秒。订阅集的 `interval: 86400` 仍表示订阅更新周期，健康检查周期由策略组控制。
- HTTP 测试检查对应域名的 HTTP 路径，不保证 HTTPS、QUIC 和所有业务都可用；保留 HTTPS 实际访问检查。静态链路组分别通过普通地区、`倍率×10` 或 `倍率×3` 选择上游入口。

更新时不要在另一个覆写里直接追加同名 `Manual` 或地区组；覆写默认拼接数组。策略组修改同步到主配置，或者明确使用完整的 `proxy-groups: #!replace`。

## 更新已有设备的私密覆写

主配置更新不会改写设备里的私密覆写。含静态 IP 的设备需要在原私密覆写中保留五条 `静态IP｜链路｜...`，再复制两组五条节点，分别改成 `静态IP｜倍率×10｜链路｜...`、`静态IP｜倍率×3｜链路｜...`，并把 `dialer-proxy` 分别设为 `倍率×10`、`倍率×3`。复制前备份原文件，导入新主配置后停用旧的重复覆写，只启用这一份更新后的私密覆写。

无静态 IP 的设备继续只启用 `local.no-static-ip.example.stoverride` 填好的本地覆写。设备上的 Stash 需要重新导入或更新主配置，并重新启用对应私密覆写，已有业务组的手动选择需要在应用内按需改选。

Apple TV 更新配置后还需检查「网络设置 → Fallback DNS」是否开启；仅写入 YAML 不能代替应用中的开关操作。官方在引入该开关时明确说明需要手动开启，见 [Stash 官方发布说明](https://t.me/s/StashFeed?after=70)。本仓库不会通过管理 API 自动修改设备开关。

以上参数参考 [Stash DNS 文档](https://stash.wiki/features/dns-server)、[策略组文档](https://stash.wiki/proxy-protocols/proxy-groups) 和 [延迟测试文档](https://stash.wiki/proxy-protocols/proxy-benchmark)。

## 任意订阅集名称与多个机场

主配置中的地区动态节点组使用 `include-all: true`，不会引用任何固定的订阅集名称。Manual 引用地区组，不直接展开订阅节点。你可以在本地覆写中使用 `ProviderA`、`ProviderB` 或自己喜欢的其他名称；这些名称不需要与主配置同步。

```yaml
proxy-providers: #!replace
  ProviderA:
    type: http
    url: https://example.invalid/your-first-subscription
    benchmark-url: http://www.gstatic.com/generate_204
    benchmark-timeout: 5
    interval: 86400
  ProviderB:
    type: http
    url: https://example.invalid/your-second-subscription
    benchmark-url: http://www.gstatic.com/generate_204
    benchmark-timeout: 5
    interval: 86400
```

地区组根据实际节点名称筛选；节点名称没有地区标识时，不会被地区组自动纳入。Manual 用于选择自动兜底、地区策略组、静态 IP 或 DIRECT。本地节点 `静态IP`、`beans` 和策略组名称是配置内部引用，保留现有名称；不要把静态链式代理改成带地区标识的名字后直接纳入地区组，否则可能形成循环。

## 多台设备使用 Tailscale

本地覆写中的 Tailscale 节点只保留：

```yaml
proxies:
  - name: beans
    type: tailscale
```

每台设备分别导入本地覆写与主配置后，在 Stash 的代理列表打开 `beans` 节点菜单，进入 `Tailscale` 页面，点击开始认证并完成登录。认证身份保存在各设备本地，已认证的节点通常无需在每次更新配置后重新登录。交互登录需要 iOS/tvOS 3.4+ 或 macOS 4.2+。

`name: beans` 是本配置中的节点标签，可以在不同设备共用。省略 `hostname` 后，Stash 使用系统报告的设备主机名；系统没有提供时，由控制服务器命名。配置不再把所有设备强制命名为同一个 hostname。如果几台设备本身的系统名称相同，可给系统设置不同名称，或仅在各设备本地覆写的 Tailscale 节点中指定不同 `hostname`，例如 `stash-iphone`、`stash-ipad`、`stash-mac`。

不要在共享配置中重新添加 `auth-key` 或固定的 `hostname`。支持参数及登录流程见 [Stash Tailscale 文档](https://stash.wiki/proxy-protocols/proxy-types#tailscale)。

## 维护

- 修改策略组或规则顺序：编辑 `Stash.yaml`，然后在 Stash 更新该配置。
- 修改真实订阅或静态 SOCKS5 凭据：只编辑设备中的本地私密覆写。
- 重命名订阅集或新增机场：只在本地覆写的 `proxy-providers` 下修改或新增条目，主配置无需修改；不上传真实订阅链接。
- 不将原始附件或导出的完整配置提交到仓库；`.gitignore` 仅防止常见误提交，不会清除已经进入历史的秘密。

## 来源

基础配置和业务规则源自 [Repcz/Tool](https://github.com/Repcz/Tool)，保留原作者来源；图标沿用上传配置中的原链接。
GFWList 域名转换版源自 [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules)。它是域名列表，不完整保留 AutoProxy 的 URL 路径、关键词和正则语义。

当前验证范围：YAML、覆写合并后的引用、链式代理依赖及真实敏感值隔离；通过已有代理检查测速目标和境外 DoH 的可达性。配置修改尚未加载到实际 Stash 客户端，不能据此认定历史断网原因或保证故障切换效果。



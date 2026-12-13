# Stash 多机场正式配置

先试双机场时，只需导入 [Stash-multi.yaml](Stash-multi.yaml) 和 [airports-2.stoverride](airports-2.stoverride)，在 Stash 5.0+ 的覆写参数里填写两条订阅链接。A 填流量大的，B 填质量好的。链接需能返回 Stash 支持的节点集合。

当前三机场的推荐填写方式是把机场 A 命名为「吹雪云」并填大流量订阅，把机场 B 命名为「西瓜」并填高质量订阅，把机场 C 命名为「nvenix」并填日常订阅。这样分组名称会直接显示为吹雪云、西瓜和 nvenix。订阅地址仍只保存在设备参数中。

## 选择文件

| 使用场景 | 主配置，选一个 | 必需覆写 |
| --- | --- | --- |
| 无静态 IP | [Stash-multi.yaml](Stash-multi.yaml) | 一份机场覆写 |
| 含静态 IP | [Stash-static.yaml](Stash-static.yaml) | 一份机场覆写和 [socks5.stoverride](socks5.stoverride)，填写服务器、端口、用户名和密码 |

- **机场覆写二选一**。两条链接用 [airports-2.stoverride](airports-2.stoverride)，三条用 [airports-3.stoverride](airports-3.stoverride)。三机场表单的 C 填日常用的订阅。参数分别保存在各设备的各份覆写中，切换机场覆写需另填一次。两份主配置可以复用同一份已填的机场覆写。
- **可选**。如果公网 Emby 服务器没有命中公共规则，导入 [emby.stoverride](emby.stoverride)，填一个服务器域名，如 `emby.example.org`。该域名及子域名会优先交给 Emby。不要填协议、端口、路径或共享 CDN 的根域名。独立媒体域名可在个人规则中另加 `DOMAIN-SUFFIX,media.example.org,Emby`。局域网服务器通常保留直连即可。

- **可选的 nvenix 节点 DNS**（Stash 5.1+）。沿原地址更新到 v1.4，或停用旧版后[导入覆写](https://link.stash.ws/install-override/raw.githubusercontent.com/ViewWholeWorld/stash-config/main/stash/nvenix-dns.stoverride)。在设备上分别填写使用域名和 IP 的完整 DoH 地址。仅匹配 `*.acckio.com` 和 `sb.nyyen.com` 的节点域名，不同机场共用这些域名时同样会命中。
- [v1.4 模板](nvenix-dns.stoverride)同时声明默认节点 DNS，使用 `#!replace` 将列表设为仓库四份主配置使用的阿里 DoH，避免重复添加。若另有自定义默认节点 DNS，请将该自定义覆写放在 nvenix 下方并用 `#!replace` 指定所需列表。

## 自定义机场名

在已安装的双机场或三机场覆写中打开「参数」，在每条订阅上方填写显示名称。例如把 B 改成「蓝海」，「高质量」的首选就会显示为「蓝海」，进入后可选「蓝海｜自动」「蓝海｜香港」和具体节点。沿用默认名称时仍显示「机场A」「机场B」「机场C」。

名称要互不相同，避开现有节点名和策略名（如「大流量」「高质量」「日常」「Manual」）。改名后请复查原有的手动选择，个人规则若直接引用旧组名也要同步更新。订阅参数和内部标识 `ProviderA/B/C` 保持不变，机场提供的节点名保持原样。

## 试用和回退

1. 记录当前主配置和已启用覆写。把试用文件存到设备，在 Stash 中分别导入配置和覆写。可以先仅安装，在覆写详情的「参数」中填写。无需把订阅或凭据写进文件。
2. 断开连接，停用旧机场、静态 IP 和重复的 Tailscale 覆写，切换到试用主配置，启用上表配套覆写后连接。试用主配置依赖机场覆写提供策略组。若个人覆写引用原版地区组、倍率组或自动兜底，请先停用或改用新组名。保留原有的 DNS 设置和 beans 节点，Tailscale 仍需设备认证。
3. 在「代理」里确认各机场已加载有效节点，检查下表的选项。客户端可能沿用之前保存的选择。先播放 YouTube 和 Emby，再打开 Gemini，查看连接记录中的匹配策略及实际节点。切换后重新播放或新建连接测试，已有连接可能继续使用旧线路。
4. 要恢复原版，断开后停用全部试用覆写，切回原主配置并恢复之前的覆写及策略选择。

## 怎么切换

| 业务或用途 | 初始选择 | 双机场 | 三机场 |
| --- | --- | --- | --- |
| YouTube、Emby、Streaming、Spotify | 大流量 | A | A |
| Google、AI（含 Gemini）、Social、Game | 高质量 | B | B |
| Telegram、Microsoft、Global、Manual、境外 DoH | 日常 | A | C |
| GFWList、Final | 分别跟随 Global、Manual | A | C |

- **只改一个业务**。把 YouTube 切到「高质量」，Emby 继续走「大流量」。选 Manual 的业务会跟随 Manual。含静态 IP 版需在目标业务中手选「静态IP」，「静态中转」默认跟随「高质量」。
- **一起换机场**。在「大流量」「高质量」或「日常」中选择机场。所有跟随该用途的业务一起换。三个用途都支持手动切换，自动测速只在所选机场内运行。
- **选具体节点**。进入对应的机场组，选全机场自动、地区自动或具体节点。共享同一机场组的业务共用该选择。所有倍率一视同仁，自动测速也可能选到 ×10，流量按机场费率结算。

地区按节点名识别。缺少对应节点时请选择全机场自动或具体节点。Stash 文档说明空的远程代理集可能用 DIRECT 替代，请检查订阅是否加载成功。分流按连接匹配，独立 CDN、个人覆写和规则集更新都可能影响实际结果。

参考 [Stash 覆写参数与合并](https://stash.wiki/configuration/override) · [策略组](https://stash.wiki/proxy-protocols/proxy-groups) · [远程代理集](https://stash.wiki/proxy-protocols/proxy-providers)


本目录是当前正式套件。你已实测的静态版本使用 `Stash-static.yaml`、`airports-3.stoverride`、`socks5.stoverride`、`emby.stoverride` 和 `nvenix-dns.stoverride`。

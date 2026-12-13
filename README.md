# 多机场分流配置

当前正式基准是已经实测通过的 Stash 三机场静态 IP 套件。目录按客户端整理：

- [`stash/`](stash/) 是正式 Stash 配置和四份覆写，旧版文件在 [`stash/legacy/`](stash/legacy/)。三机场、静态 SOCKS5、Emby 自定义规则和 nvenix 专用 DNS 都以这里为准。
- [`FIClash/`](FIClash/) 是按同一逻辑展开的完整 Mihomo YAML。FIClash 不解析 Stash 的参数覆写，因此机场、静态 SOCKS5 和 DoH 使用占位项，填写后使用。
- [`mihomo/`](mihomo/) 保存 Mihomo 说明。私密运行配置仍在本机 `private/`，不会提交。
- [`trial/`](trial/) 是旧 raw 地址的兼容副本。为保证你目前已经安装的 raw.githubusercontent.com 链接继续可更新，暂时保留并与 `stash/` 同步。后续修改以 `stash/` 为准。

## 当前套件

主配置使用 `stash/Stash-static.yaml`，配套启用：

1. `stash/airports-3.stoverride`
2. `stash/socks5.stoverride`
3. `stash/emby.stoverride`（需要自定义公网 Emby 域名时）
4. `stash/nvenix-dns.stoverride`

机场角色和默认顺序保持为吹雪云负责大流量、西瓜负责高质量、nvenix 负责日常。YouTube、Emby 和流媒体默认走大流量，Google、AI 和 Social 默认走高质量，日常、Telegram、Microsoft 和 Global 默认走日常。

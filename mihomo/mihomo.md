# Ubuntu Mihomo＋Zashboard

本项目的地区筛选、业务分流、自动兜底和静态 SOCKS5 链式出口可迁移到 Mihomo。主配置仍以 `stash/legacy/Stash.yaml` 为业务规则来源；构建脚本转换平台字段并合并本地私密文件，生成完整的 Mihomo 配置。Zashboard 用于运行时管理节点、策略组、连接和日志，不代替文件合并或订阅内容转换。

## 已检查的兼容性

| 项目 | 处理方式 |
| --- | --- |
| `select`、`url-test`、`fallback`、地区正则、图标 | 保留；地区动态组只纳入订阅集，避免静态落地进入其上游选择 |
| `静态IP → dialer-proxy: 链式入口` | 保留链式关系；AI、Social 默认使用静态落地，其余业务默认 Manual |
| 23 个远程规则集 | 检查过当前返回内容的规则类型，未发现不支持的类型；保留现有来源和顺序 |
| `dns.follow-rule` | 转换为 Mihomo 的 `dns.respect-rules`；保留独立节点域名 DNS，避免解析循环 |
| `fallback`、`fallback-filter`、DoH | 保留；Mihomo 通过配置启用，不依赖 Stash 应用里的 Fallback DNS 开关 |
| 代理与规则 provider | 补充 `type: http`；缓存路径可由内核根据 URL 生成 |
| `benchmark-url`、`benchmark-timeout` | 订阅集转换为 `health-check`，秒转换为毫秒；移除不适用的节点级字段 |
| `.stoverride` 的 `#!replace` | 这是 Stash 的合并约定，Mihomo 不会执行该注释；由构建脚本显式合并 |
| Tailscale | 按本次要求不纳入迁移；生成配置移除该节点类型与同名策略组，本项目不调整系统 Tailscale |

公开仓库没有真实订阅及 SOCKS5 凭据，所以以上不代表实际订阅中的每一种节点协议、服务商返回格式和 UDP 能力已经验证。节点订阅需提供 Mihomo 能读取的代理集合内容，不能假定任意 Stash 专有订阅都能直接使用。

## 优化与取舍

- **默认出口对应实际使用习惯**：AI、Social 保持静态 IP，其他业务跟随 Manual。Mihomo 保存面板选择，重启后继续使用；已有 Stash 设备的缓存选择不会被重置。
- **健康检查明确分工**：订阅节点由 provider 每 120 秒检查，地区自动选择与跨地区回退也使用明确的 HTTPS 测试地址、5 秒超时和 204 状态码。静态 SOCKS5 不再使用 Stash 专有的节点级测速字段，可在面板按需测速；它失效时不会把 AI、Social 自动切到其他落地 IP。
- **避免意外直连**：地区筛选结果为空时回退到 REJECT，防止名字不匹配时隐式转成 DIRECT。延迟容差仍为 50 毫秒；健康检查周期不是故障恢复时间保证。
- **DNS 语义明确**：显式开启 Fake-IP，仅列出局域网、认证域名等例外，不照搬裸 `*`。国内 DoH、境外回退、节点域名解析继续分工。是否使用 Fake-IP 与网站最终出口是两回事。
- **运行与界面分离**：Mihomo 可由 systemd 常驻，Zashboard 下载到本机后由内核提供静态页面。按当前需求，控制接口监听 `0.0.0.0:9090`，通过安装脚本的独立防火墙表限制为局域网与 Tailscale 来源，私密文件提供 API 密钥。应通过配套安装脚本启动，确保访问限制先于监听生效。
- **先检查再接管**：模板的 TUN 默认关闭。先验证显式代理、静态出口及解析，再开启 TUN。没有在当前 NUC 上安装服务、修改网关或接管流量。

## 生成私密配置

在项目目录中建立项目虚拟环境并安装 `requirements.txt`。如果 Ubuntu 缺少 `venv` 支持，需要先安装对应版本的 `python3-venv`。本次审查环境复用了系统已经安装的 PyYAML 6.0.3，命令为 `python3 -m venv --without-pip --system-site-packages .venv`，没有安装系统依赖。

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
mkdir -p private
chmod 700 private
cp mihomo.local.example.yaml private/mihomo.local.yaml
chmod 600 private/mihomo.local.yaml
```

编辑 `private/mihomo.local.yaml`：填写自己的订阅、静态 SOCKS5 信息和随机控制密钥；删除或替换示例内网域名。可以配置任意数量、任意名称的订阅集。构建器默认拒绝 `REPLACE_` 和 `.invalid` 占位值，不会把本地字段输出到终端。

```bash
.venv/bin/python scripts/build_mihomo.py
```

输出位于 `private/mihomo.yaml`，权限为 0600，并通过临时文件原子替换。该目录已被 Git 忽略。本地规则在公共规则之前匹配；同一规则只保留第一次出现的位置。构建脚本会拒绝未定义引用、静态链路循环和重复 YAML 键。

如果复用 Stash 的本地覆写，可用 `--local` 指定该文件，补充 `secret` 后再构建；节点与订阅的 Stash 测速字段会转换。`name`、`desc` 仅作为元数据忽略。其他平台参数集中写到 `mihomo.settings.yaml`，不在本地文件里混入旧覆写。

## 核心校验与部署边界

下载文件统一放在 `/home/tromso/downloads`。本次核心校验使用 Mihomo **v1.19.33** 的 Linux amd64 compatible 发行文件；下载归档经过 GitHub 发布资产 SHA-256 校验，二进制保存在 `/home/tromso/downloads/mihomo-v1.19.33/mihomo`。示例面板固定为 Zashboard **v3.30.0**，升级时明确修改版本。

```bash
/home/tromso/downloads/mihomo-v1.19.33/mihomo -t \
  -d /home/tromso/downloads/mihomo-v1.19.33/check-data \
  -f "$PWD/private/mihomo.yaml"
```

`-t` 只解析配置并退出，不启动 TUN 或代理服务；初次可能下载 GEOIP/ASN 数据。它不能验证真实订阅可达性、节点连通性、DNS 实际转发或出口 IP。

2026-10-31 初步审查：基于仓库原提交 `1a6d6f5` 完成兼容性检查，23 个公共规则集均可读取，合成的占位示例通过 Mihomo v1.19.33 的 `-t` 检查。后续已完成吹雪云在用户态测试实例中的订阅刷新、节点加载和 HTTPS 检查，构建与检查逻辑共 17 项测试通过。系统安装的缓存权限问题已修复，仍待重新安装确认，详情见 [部署指南](deploy-ubuntu.md)。WestData、静态落地及 TUN 接管尚未完成运行验证。

需要验证公开示例时，可使用下面的命令生成仅用于检查的文件，不能把这份占位配置当成生产配置：

```bash
.venv/bin/python scripts/build_mihomo.py \
  --local mihomo.local.example.yaml \
  --output work/example-mihomo.yaml --allow-placeholders
.venv/bin/python -m unittest discover -s tests -v
```

实际启用前需要补充验证：订阅加载、五个地区的筛选结果、AI/Social 的静态出口 IP、普通业务出口、DNS、HTTPS 和所需 UDP 功能。模板中静态 SOCKS5 默认 `udp: false`，仅在整条链路支持时开启。TUN 的运行和 Docker/其他 VPN 的共存不属于本次离线配置验证。

## 参考

- [Mihomo DNS](https://wiki.metacubex.one/config/dns/)
- [代理集合与健康检查](https://wiki.metacubex.one/config/proxy-providers/)
- [代理组字段](https://wiki.metacubex.one/config/proxy-groups/)
- [链式出口 dialer-proxy](https://wiki.metacubex.one/config/proxies/dialer-proxy/)
- [规则集合](https://wiki.metacubex.one/config/rule-providers/)
- [systemd 运行方式](https://wiki.metacubex.one/startup/service/)
- [Zashboard](https://github.com/Zephyruso/zashboard)

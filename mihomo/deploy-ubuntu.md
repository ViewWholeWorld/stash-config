# 在当前 NUC 上部署 Mihomo

推荐本机 systemd 服务配合 Zashboard。核心需要接触宿主机路由、TUN 和 DNS，本机部署便于管理这些状态；面板是核心提供的静态页面，无需再运行一个 Docker 容器。

## 当前准备状态

- Mihomo v1.19.33：优先使用 `/home/tromso/downloads/mihomo-v1.19.33/mihomo`；下载目录缺失时，安装器使用同机已校验的 `/home/tromso/projects/metacubexd-server/runtime/mihomo-v1.19.33/mihomo`。
- Zashboard v3.30.0：`/home/tromso/downloads/zashboard-v3.30.0/dist.zip` 及解压目录 `dist/`。
- 两份发行文件均核对过 GitHub 发布资产 SHA-256。
- 公共规则缓存：`/home/tromso/downloads/mihomo-rules/`。
- 私密订阅缓存：`/home/tromso/downloads/mihomo-private/`，目录权限 0700，节点文件 0600。
- 当前部署输入：`private/mihomo.airport.local.yaml`，只启用吹雪云；API 密钥已在该文件中随机生成。
- 完整导入草稿保存在 `private/mihomo.local.yaml`，其中 WestData 当前不可用，暂不用于部署。

吹雪云按 `User-Agent: clash.meta` 返回 25 个 VLESS 节点，香港、美国、新加坡、日本和台湾都有匹配节点。不要删掉本地 provider 的 `header` 设置，否则服务商可能返回另一种订阅格式。

2026-10-31 用户态测试实例已通过：核心自行刷新吹雪云订阅成功，25 个节点与 23 个规则集加载成功；Google HTTPS 返回 204、百度和 GitHub 返回 200；本机 DNS 和 Zashboard 页面正常。验证进程没有继承终端的 Stash 代理变量，TUN 关闭，完成后已停止。首次系统服务安装因运行缓存继承了普通用户的私密权限而失败并回退，安装器现已修正缓存归属并加入受限权限检查。构建与运行检查逻辑共 17 项自动测试通过，系统服务仍需重新安装验证。

## 安装常驻服务

先生成仅使用机场的配置：

```bash
cd /home/tromso/projects/stash-config
.venv/bin/python scripts/build_mihomo.py \
  --local private/mihomo.airport.local.yaml \
  --output private/mihomo.airport.yaml --without-static-exit
sudo bash scripts/install_mihomo.sh
```

安装脚本将核心放到 `/usr/local/bin/mihomo`，配置放到 `/etc/mihomo/config.yaml`，运行数据放到 `/var/lib/mihomo`。systemd 服务开机启动、异常退出后重启；安装过程有四分钟自动回退任务，验证成功后取消。已有其他来源的 Mihomo 安装不会被覆盖；本项目管理的安装更新时显式使用 `--update`。失败回退会恢复此前的管理入口规则与服务配置。

安装前会在独立网络命名空间中运行真实 Mihomo，检查局域网/Tailscale 放行、未认证请求拒绝、其他来源阻断，以及其他端口不受影响。该测试需要 root 创建网络命名空间，不接触宿主机的网络接口与防火墙；检查失败时不会开始安装。

安装器还会使用临时文件复现旧复制方式的跨用户权限问题，验证修复后的读写行为。实际运行缓存复制后统一归属 root，再以去掉全部 capabilities 的子进程检查读取和目录写入；不会通过放宽服务权限或公开订阅缓存解决问题。

如果此前安装验证失败并已回退，文件仍保留用于检查，可以直接重试本项目的更新安装：

```bash
sudo bash /home/tromso/projects/stash-config/scripts/install_mihomo.sh --update
```

初次机场验证时应先把 `mihomo.settings.yaml` 的 `tun.enable` 设为 `false`，仅通过显式代理验证。当前 NUC 已进入 TUN 使用阶段，平台配置已同步为 `true`，日常更新完整配置时保留该值。未提供静态落地时，构建器移除其占位节点，AI、Social 默认选择 REJECT；普通业务跟随 Manual。若确实希望 AI/社交临时使用机场，可在面板中主动将对应组改为 Manual。

## 局域网与 Tailscale 管理

安装后可以通过以下地址打开面板，管理 API 均需要原有密钥：

| 访问位置 | 当前地址 |
| --- | --- |
| NUC 本机 | `http://127.0.0.1:9090/ui/` |
| 家庭局域网 | `http://192.168.1.72:9090/ui/` |
| Tailscale | `http://100.71.150.88:9090/ui/` |

面板填写控制密钥时，读取 `private/mihomo.airport.local.yaml` 的 `secret` 字段即可，不要把密钥提交到仓库。面板静态页面本身可以打开，操作管理 API 时需要认证。HTTP 与 SOCKS5 端口仍为 `127.0.0.1:7890`，此次只开放管理入口。

管理接口监听 `0.0.0.0:9090`。独立的 nftables 表 `inet mihomo_management` 只约束这个 TCP 端口，并限制来源和入口：

- 本机回环接口。
- 当前局域网 `192.168.1.0/24`，经 `wlp6s0`、`eno1`、`enp5s0` 进入；也允许这些接口上的当前 IPv6 ULA 网段 `fdf4:a4a8:93f4:48cb::/64` 和链路本地地址。
- 经 `tailscale0` 进入的 `100.64.0.0/10` 和 `fd7a:115c:a1e0::/48`；Tailscale 自身的访问策略仍然生效。
- 其他来源访问 TCP 9090 会被阻断，包括默认 Docker 网段。

规则位于 `deploy/mihomo-management.nft`，安装到 `/etc/mihomo/management.nft`。服务每次启动先加载规则；加载失败不会启动管理监听。重载通过单次 nftables 事务更新自己的表，不清空系统规则，不启用或关闭 UFW。当前 NUC 的 UFW 配置为未启用；若以后启用其他入站防火墙，还需在那套规则中允许对应来源访问 9090。

如果局域网地址或网卡名称变化，更新上述规则后再运行安装脚本。DHCP 更换 NUC 地址时，面板 URL 也要使用新地址。可以用下面的命令查看已安装的限制：

```bash
sudo nft list table inet mihomo_management
```

管理入口已在用户执行的管理员安装检查中通过：局域网和 Tailscale 的 IPv4/IPv6 访问、密钥认证、其他来源阻断、其他端口保留以及规则重载保护均正常。首次安装后续因订阅缓存权限失败而回退，目前服务停止，重新安装成功前这些入口不提供管理服务。

日常检查：

```bash
systemctl status mihomo --no-pager
sudo journalctl -u mihomo -n 50 --no-pager
wget -qO /dev/null -e use_proxy=on \
  -e https_proxy=http://127.0.0.1:7890 \
  https://www.google.com/generate_204
```

如果希望当前终端中的命令临时使用本机代理，可执行：

```bash
export http_proxy=http://127.0.0.1:7890
export https_proxy=http://127.0.0.1:7890
export all_proxy=socks5h://127.0.0.1:7890
export HTTP_PROXY="$http_proxy" HTTPS_PROXY="$https_proxy" ALL_PROXY="$all_proxy"
```

这些环境变量只影响支持它们的程序；安装脚本本身不会改写桌面系统代理或 shell 启动文件。

日志可能包含节点服务器或订阅错误，请在本机查看，分享前隐藏敏感值。

## 自己配置 SOCKS5 静态落地

编辑本地文件，只修改 `proxies` 中的静态节点，保留已有订阅、规则和 `secret`：

```bash
nano /home/tromso/projects/stash-config/private/mihomo.airport.local.yaml
```

将占位内容替换为供应商提供的真实值：

```yaml
proxies:
  - name: 静态IP
    type: socks5
    server: "落地服务器域名或IP"
    port: 1080
    username: "你的用户名"
    password: "你的密码"
    dialer-proxy: 链式入口
    udp: false
```

`dialer-proxy` 保留后，链路是「本机 → 机场节点 → SOCKS5 静态落地 → 目标网站」。没有认证时删除 `username`、`password`，不要保留占位值。只有 SOCKS5 服务和上游机场都支持 UDP 时才设 `udp: true`。

然后生成完整配置并更新服务：

```bash
cd /home/tromso/projects/stash-config
.venv/bin/python scripts/build_mihomo.py \
  --local private/mihomo.airport.local.yaml \
  --output private/mihomo.with-static.yaml
sudo bash scripts/install_mihomo.sh \
  --config "$PWD/private/mihomo.with-static.yaml" --update
```

在面板确认 AI、Social 选中 `静态IP`，`链式入口` 选中 `自动兜底`。先测试静态节点连通性，再用绑定到该策略的出口检测网站确认实际出口与供应商提供的静态 IP 一致。当前导入的个人规则已将 `ippure.com` 交给 AI，可在使用本机代理的浏览器中打开它检查。仅测速成功不等于出口 IP 已验证。

安装验证检查普通代理，不会用未知的静态凭据替你确认出口。静态落地失效时，AI/Social 不会自动换成其他出口 IP；机场入口故障则由自动兜底选择其他地区。

## 后续透明代理与 Docker

先完成上面的显式代理验证，再启用 TUN。修改 `mihomo.settings.yaml` 的 `tun.enable` 为 `true`，重新生成配置并使用安装脚本更新；部署前还要检查当前 VPN、路由优先级及 Docker 网络。当前模板没有对所有容器网络作出透明代理保证。

Docker 的三类流量要分别处理：

1. `docker pull` 由 Docker daemon 发起，必要时为 daemon 单独设置代理。
2. 容器内应用可以显式设置代理，但容器里的 `127.0.0.1` 指向容器自身，不能直接照搬宿主机地址。需要另行设置仅对容器网段开放的宿主机代理入口。
3. 不支持显式代理的容器，需要验证宿主机的转发流量是否被透明接管，并单独检查容器 DNS。

本部署脚本不重启 Docker，也不修改 Docker daemon 或现有容器配置。

## TUN 持久化与 Codex

面板中的 TUN 开关是运行设置，不能据此认定磁盘配置也已更新。当前已确认运行中的 TUN 可以接管无显式代理请求，仓库平台配置及完整生成文件已同步为 `true`。可执行下面的命令核对并保存系统配置：

```bash
sudo /home/tromso/projects/stash-config/.venv/bin/python \
  /home/tromso/projects/stash-config/scripts/persist_tun.py
```

脚本先核实运行中的 TUN 已开启；磁盘中已经开启则直接退出，否则备份 `/etc/mihomo/config.yaml` 后只更新 `tun.enable`。它不重启服务，不更改节点、规则或密钥。

NUC 的 `/home/tromso/.config/codex/environment.sh` 已改为在 `codex()` 子进程内清除 HTTP/SOCKS 显式代理变量，通过 TUN 出网。其他程序的代理环境不受该函数影响。新终端会加载新函数；已有终端可重新加载：

```bash
source /home/tromso/.config/codex/environment.sh
```

已启动的 Codex 或后台进程保留启动时的环境，需要在合适时机重新启动；修改文件不会动态清除运行进程的变量。本次未终止当前 Codex 会话。

## 新增供应商

当前 Zashboard v3.30.0 的供应商页面支持查看、测速和刷新已有 provider，没有把一个订阅 URL 持久新增到本项目配置的专用入口。“更新配置”可以指定服务器文件或粘贴完整 YAML，但 Mihomo 的该 API 只解析并加载配置，不写回本项目的配置文件。

推荐的持久流程是：

1. 在 `private/mihomo.airport.local.yaml` 的 `proxy-providers` 下增加一个唯一名称的条目，填写真实 URL、正确的 User-Agent 和更新间隔。
2. 下载并验证该订阅的节点格式，在 `downloads/mihomo-private/proxy-providers/` 准备首份私密缓存，并将相对缓存路径写到 provider 的 `path`。当前安装器要求这份缓存，避免新订阅首次拉取失败造成空组。
3. 合并 `private/dialer-proxy.yaml` 的节点与个人规则后重新生成完整配置，并更新服务；TUN 开关保留为 `true`。

无需修改公共主配置中的地区组：地区组使用 `include-all-providers`，会自动按节点名称筛选新供应商。已有供应商只是更新节点时，在面板点击刷新即可。交互命令或管理工具也能自动维护这些文件，但当前项目尚未提供“输入名称和 URL 即新增”的命令。

实现依据：[Zashboard 配置更新界面](https://github.com/Zephyruso/zashboard/blob/v3.30.0/src/components/settings/backend/UpdateConfigModal.vue)、[Mihomo 配置加载接口](https://github.com/MetaCubeX/mihomo/blob/v1.19.33/hub/route/configs.go)。

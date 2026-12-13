# FIClash 配置

`FIClash-static.example.yaml` 是按 `stash/Stash-static.yaml` 和已测试的三机场覆写生成的完整 Mihomo 配置。策略组、默认顺序、地区组、规则集和静态 IP 链式入口保持一致。

首次使用前复制一份配置，在 FIClash 中填写以下占位项：

- `REPLACE_WITH_CHUIXUE_SUBSCRIPTION_URL` 作为大流量机场
- `REPLACE_WITH_XIGUA_SUBSCRIPTION_URL` 作为高质量机场
- `REPLACE_WITH_NVENIX_SUBSCRIPTION_URL` 作为日常机场
- `REPLACE_WITH_SOCKS5_SERVER`、用户名、密码和端口，以及 `REPLACE_WITH_NVENIX_DOH_DOMAIN` 和 `REPLACE_WITH_NVENIX_DOH_IP`

此文件是可编辑示例，不能直接连接，必须先替换所有 `REPLACE_WITH_` 占位项。FIClash 使用完整 YAML，不能解析 Stash 的 `${args...}` 参数覆写语法，所以这里采用可搜索替换的占位项。配置中已预留 nvenix 的 `proxy-server-nameserver-policy`。把两个 DoH 占位项替换成原覆写中填写的完整 HTTPS 地址即可。

规则顺序和策略组来源以 `stash/` 目录为准。`trial/` 目录保留为旧 raw.githubusercontent.com 地址的兼容副本。

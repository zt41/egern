# egern

Egern 配置，由 [zt41/surge.config](https://github.com/zt41/surge.config) 的 `surge.conf`（Rabbit-Spec「Surge_EN」5.1.3）转换而来。原 Surge 仓库保持不动。

## 使用

1. 在 Egern 中导入 `egern.yaml`（配置文件 → 导入，或用本仓库 raw 链接下载导入）。
2. 把「我的节点」策略组 `urls` 里的 `你的订阅地址` 换成你自己的订阅链接（与 Surge 版相同，这里只放占位符，不含任何真实订阅）。

## 转换说明（2026-11-11）

- 24 个策略组全部对应：17 个 `select` + 7 个 `smart`（6 个地区组 + 低倍率）；地区的 `policy-regex-filter` 转为 Egern 的 `flatten + filter`，并加了不区分大小写。
- 规则一一对应；Surge 的 `RULE-SET,LAN,DIRECT` 在 Egern 无内建 LAN 集，改用 blackmatrix7 的 Lan 规则集；两条 Emby 名单的地址由 GitHub 网页地址改成了 raw 地址。
- 2026-11-11 刚给直连规则加的快手域名（在 EmbyDirect 名单里）这里另以显式规则列出，导入即生效，不依赖名单更新。
- `[General]` 中 DNS、跳过代理、Always Real IP、GeoIP 数据库、测速 URL、DNS 劫持均已对应转换。
- 未转换：Surge 的 MITM 证书（Egern 的 CA 与 App 绑定，必须在 Egern 内重新生成并信任）、`udp-policy-not-supported-behaviour`、`all-hybrid` 等 Surge 专有项。
- Surge 模块（AshNet-DNS、PCDN-Block）无需放进本仓库：Egern 支持直接添加 Surge 模块 URL。

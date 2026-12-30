# CLAUDE.md

本文件为维护者与 AI 助手提供仓库的架构约定与操作规范。修改规则前请通读本文件。

## 仓库定位

Shadowrocket（iOS）代理分流配置。核心策略：国内域名/IP 直连，境外走代理，强化 DNS 防泄露与防污染。

> **v2rayN 端已停止维护**（2026-09-27 冻结），`v2rayn/` 目录保留可用。该端的配置说明、维护流程与排查记录归档至 [docs/v2rayn.md](docs/v2rayn.md)，本文件不再承载其约定。

## 目录结构

| 路径 | 作用 | 是否手改 |
|------|------|---------|
| `shadowrocket.conf` | Shadowrocket 主配置（DNS、Proxy Group、Rule、URL Rewrite） | 手改 |
| `rules/bybit.list` | 正式版和日本单节点版共用的 Bybit 域名表 | 手动合并上游并去重 |
| `rules/bybit.mrs` | Mihomo `domain` 二进制规则集 | 随 `rules/bybit.list` 重新编译（`mihomo convert-ruleset domain text`） |
| `diagnostics/Bybit-JP-only.conf` | Bybit 日本单节点版 | 与正式配置同步，保留独立的 `BybitJP` 组 |
| `rules/ChinaDirect.list` | 国内直连补充表 | 随上游合并更新 |
| `v2rayn/` | v2rayN 端配置（已停止维护） | 不再维护，见 [docs/v2rayn.md](docs/v2rayn.md) |

## 核心约定

### 规则来源

保留 MetaCubeX 的 classical 规则集，并从 [DuskWander87/shadowrocket-config](https://github.com/DuskWander87/shadowrocket-config) 同步 `rules/ChinaDirect.list`。客户端通过本分支的公开链接读取直连表。合并上游时保留本分支的订阅链接、地区选择和 Bybit 分流。

### 路由规则顺序绝不可乱改

代理分流按**首条匹配生效**（first-match-wins），规则顺序即优先级。

`shadowrocket.conf` 的 `[Rule]` 按 `Bybit → 私有地址 → Apple → 广告 → 直连补充表 → 国内域名/IP → GEOIP,CN → FINAL` 自上而下匹配。

- 先匹配 `category-ads-all`，防止直连补充表覆盖已有的广告拦截。
- 正式版的 Bybit 规则指向台湾组，日本单节点版指向 `BybitJP`。地区选择默认走美国组（含 `美国`、港/日/新/台/英/法/加/澳/马/泰普通组及美/港/日/韩/台/越/德家宽组共 18 个地区组）。各地区组均使用 `3x-ui,use=true` 限定订阅来源，再用 `policy-regex-filter` 匹配节点名称（普通国家组排除家宽 / 双ISP / 原生节点，家宽组仅匹配家宽 / 双ISP / 原生节点）。节点筛选由订阅服务完成（`美国` 仅保留自建节点，排除上游普通美国节点）。配置中不写入私人节点或订阅地址。
- **`FINAL` 必须置于末尾** —— 它匹配一切流量，一旦前移会吞掉后续所有规则，分流形同虚设。

### IPv6 保持彻底关闭

`shadowrocket.conf` 中 `ipv6 = false` + `prefer-ipv6 = false`，避免 v6 通道绕过 DNS 配置造成泄露。

### 上游规则集（meta-rules-dat）

除本仓库的 Bybit 域名表和直连补充表外，远程规则取自 [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) `meta` 分支的 classical 列表（已于 2026-10-07 全面取代 ACL4SSR）：

| 用途 | 列表 | 说明 |
|---|---|---|
| Bybit | [rules/bybit.list](rules/bybit.list) | 按 README 中的来源合并，保留精确匹配。两份配置都将这份表放在首位。 |
| 私有地址 | `geosite private` + `geoip private` | 含 `100.64.0.0/10`（Tailscale） |
| Apple | `geosite apple` | 比原 ACL `Apple.list` 缺 `appstore.com`、`akadns.net` |
| 广告 | `geosite category-ads-all` | 仅覆盖原 ACL `BanAD/BanProgramAD` 的约 12%（取舍已接受） |
| 国内域名 | `geosite cn` | 约 11 万条/3MB，**iOS 隧道内存有风险，上手机后若 Shadowrocket 崩溃/卡顿，先移除该行** |
| 国内 IP | `geoip cn` | meta 列表无内联 `no-resolve`，已在 `RULE-SET` 行补 |

迁移时的损失：原 ACL `ChinaCompanyIp` 有 94 段（阿里/腾讯海外段等）不在 `geoip cn`，现走代理；原 `UnBan` 无对应物，已丢弃；原 `ChinaDomain/ChinaMedia` 有 63 条 meta 未收录，包括 `baidustatic.com`、`snssdk.com`、`bootcss.com` 等国内业务域名与境外游戏/下载域名（steam、epic、playstation、teamviewer 等），现均不再直连。本分支已恢复上游 `ChinaDirect.list`，广告拦截继续使用 MetaCubeX。

**不要用** meta `geolocation-cn` 代替 `cn.list`：仅 5.4k 条，漏掉 163.com、1688.com、360buyimg.com 等；**不要加** `category-httpdns-cn`（见 [troubleshooting](docs/troubleshooting.md) BlockHttpDNS 一节）。

## 排查参考

Shadowrocket 端运行时排查见 [docs/troubleshooting.md](docs/troubleshooting.md)；v2rayN 端的排查记录见 [docs/v2rayn.md](docs/v2rayn.md)。遇到代理异常**先查对应文档**，避免误改分流规则——许多"看似分流问题"的症状实为系统层原因。

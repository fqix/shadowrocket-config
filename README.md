# Shadowrocket 防 DNS 泄露配置

基于 [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) 规则集的 Shadowrocket 配置文件，普通代理流量默认走美国，Bybit 单独走台湾。

## 订阅链接

复制以下任一链接到 Shadowrocket 进行订阅。电脑端如使用 v2rayN，请见 [v2rayN 归档说明](docs/v2rayn.md)。

**raw.githubusercontent.com（权威源）：**

```
https://raw.githubusercontent.com/fqix/shadowrocket-config/main/shadowrocket.conf
```

**jsDelivr CDN（备用，可能有缓存延迟）**

```
https://cdn.jsdelivr.net/gh/fqix/shadowrocket-config@main/shadowrocket.conf
```

## 使用方法

配置不含节点。请先在首页将目标节点订阅的备注设为 `3x-ui`，并确保没有重名订阅。各地区组只从该订阅筛选节点。

1. 打开 Shadowrocket → 底栏「配置」→ 右上角 `+`
2. 粘贴上述任一订阅链接 → 「下载」
3. 等待下载完成后，长按该配置 → 「使用配置」
4. 配置生效后，规则集会自动从远端拉取（首次加载需联网）
5. 首页选中美国节点，将「全局路由」设为「配置」。在「代理分组」→「地区选择」中可切换美国、港、日、新、台、英、法、加、澳、马、泰及美、港、日、韩、台、越、德家宽分组

正式版的 Bybit 流量固定走「台湾」组，不受「地区选择」影响。如需固定使用 `日本1-1.5x`，可订阅[日本单节点版](https://raw.githubusercontent.com/fqix/shadowrocket-config/main/diagnostics/Bybit-JP-only.conf)。

## 核心特性

### DNS 防泄露

- IP 规则使用 `no-resolve`，命中 `FINAL` 的请求通过 `force-remote-dns` 由代理**远端解析**
- **本地解析仅国内 UDP**：阿里/腾讯承担直连域名与代理节点域名的解析，公共 DNS 按递归源 IP 调度，CDN 就近
- **禁用 IPv6**：避免 v6 通道绕过 DNS 配置造成泄露
- **拒绝私有 IP 应答**：防 DNS rebinding 攻击

### URL 重写

- **Google 域名重定向**：`g.cn` / `google.cn` 自动 302 跳转至 `google.com`，避免访问国内镜像

### 分流策略

| 序号 | 策略 | 规则 | 说明 |
|---|---|---|---|
| 1 | 台湾 | [Bybit 域名表](rules/bybit.list) | 优先匹配，使用台湾组当前节点 |
| 2 | DIRECT | 局域网 | meta `geosite/geoip private`（含 Tailscale `100.64.0.0/10`） |
| 3 | DIRECT | Apple / App Store | meta `geosite apple`，**美区账号不清楚是否有风险** |
| 4 | REJECT | 广告域名 | meta `category-ads-all` |
| 5 | DIRECT | [直连补充表](rules/ChinaDirect.list) | 与广告规则重叠时优先拦截 |
| 6 | DIRECT | 国内域名 | meta `geosite cn` |
| 7 | DIRECT | 国内 IP | meta `geoip cn` |
| 8 | DIRECT | `GEOIP,CN` | 内置 GeoIP 兜底 |
| 9 | 地区选择 | 其他流量 | `FINAL,地区选择,force-remote-dns`，默认走美国 |


## 维护

### 规则集同步

`RULE-SET` 分两类：

- [MetaCubeX 远程规则](https://github.com/MetaCubeX/meta-rules-dat) 引用 `meta` 分支，上游更新后下次刷新订阅自动同步。
- 本仓库的 `bybit.list` 和 `ChinaDirect.list` 更新后，下次刷新订阅生效。

### 修改配置

直接编辑 `shadowrocket.conf` 并推送到本仓库，Shadowrocket 下次刷新订阅即生效。

### 自建规则维护

| 文件 | 用途 |
|---|---|
| [`rules/bybit.list`](rules/bybit.list) | 合并 [MetaCubeX](https://github.com/MetaCubeX/meta-rules-dat/blob/meta/geo/geosite/classical/bybit.list) 与 [wuleaves](https://github.com/wuleaves/bybit-loon-rules/blob/c8043ebbc176299e73e23295308213989f7ac742/rules/Bybit.list) 的 Bybit 规则，手动去重并保留原匹配类型 |
| [`rules/bybit.mrs`](rules/bybit.mrs) | 由 `rules/bybit.list` 编译的 Mihomo `domain` 格式二进制规则集 |
| [`rules/ChinaDirect.list`](rules/ChinaDirect.list) | 国内域名直连补充表，随[上游仓库](https://github.com/DuskWander87/shadowrocket-config)同步 |

新增域名前建议先用 `domain-verify` skill 确认归属，避免误添加抢注域名。

### 切换 CDN 源

如发现 `raw.githubusercontent.com` 在国内拉取失败，临时改用 jsDelivr 订阅链接即可。如需让配置文件内部的 `RULE-SET` 也走 jsDelivr，替换以下两处前缀：

**MetaCubeX 规则**

```
https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/
```
→
```
https://cdn.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@meta/
```

**自建规则：**

```
https://raw.githubusercontent.com/fqix/shadowrocket-config/main/rules/
```
→
```
https://cdn.jsdelivr.net/gh/fqix/shadowrocket-config@main/rules/
```

文件路径保持不变。

## v2rayN（已停止维护）

v2rayN 端已于 2026-09-27 停止维护，配置说明、维护流程与排查记录归档至 [docs/v2rayn.md](docs/v2rayn.md)。`v2rayn/` 目录与 `routing.json` 订阅链接继续可用，规则不再更新。

# 许可证

本仓库以 [MIT License](LICENSE) 发布，可自由使用、修改与再分发。

远程引用的 [MetaCubeX 规则集](https://github.com/MetaCubeX/meta-rules-dat) 遵循其仓库的许可条款。

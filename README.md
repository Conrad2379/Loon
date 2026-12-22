# Loon

个人自用 **Loon 3.5+** 完整配置文件与自定义分流规则库，严格遵循 [Loon 官方文档](https://nsloon.app/docs/intro)（2026 标准），面向「**机场订阅 + 自建中转（DMIT）+ 落地住宅 IP 链式代理**」多地区精细分流场景。

> **iOS / macOS 一键导入**：[点此通过 Loon 通用链接导入 `Loon.conf`](https://www.nsloon.com/openloon/import?sub=https%3A%2F%2Fraw.githubusercontent.com%2FConrad2379%2FLoon%2Fmain%2FLoon.conf)

---

## 仓库结构与订阅直链

```text
.
├── Loon.conf          # Loon 3.5+ 完整主配置文件（15 策略组 / 21 远程规则 / 5 基础插件）
├── Rules/
│   ├── US.list        # 美国专属规则（Red Pocket / Talkatone / AI 合集 / eBay / PayPal / TikTok，共 466 条）→ 住宅IP
│   ├── UK.list        # 英国专属规则（Lloyds / Monzo / iFAST Global Bank，共 16 条）→ 英国节点
│   └── HK.list        # 香港专属规则（中银香港 / 汇丰香港 / 众安银行 / 八达通 / AlipayHK / CSL(HKT) / Spotify，共 65 条）→ 香港节点
├── LICENSE
├── .gitignore
└── README.md
```

| 文件 | 用途 | Raw 订阅地址 |
|---|---|---|
| [`Loon.conf`](./Loon.conf) | 主配置（全量） | `https://raw.githubusercontent.com/Conrad2379/Loon/main/Loon.conf` |
| [`Rules/US.list`](./Rules/US.list) | 美国专属 → `住宅IP` | `https://raw.githubusercontent.com/Conrad2379/Loon/main/Rules/US.list` |
| [`Rules/UK.list`](./Rules/UK.list) | 英国专属 → `英国节点` | `https://raw.githubusercontent.com/Conrad2379/Loon/main/Rules/UK.list` |
| [`Rules/HK.list`](./Rules/HK.list) | 香港专属 → `香港节点` | `https://raw.githubusercontent.com/Conrad2379/Loon/main/Rules/HK.list` |

---

## 核心特性

- **100% 对齐 Loon 3.5.1+ 官方规范**：零弃用参数；采用 Rewrite v2 表达式语法、原生 `[Proxy Chain]`、`ip-mode = v4-only` + `ipv6-vif = off`、`disconnect-on-policy-change = true` 与严格 MITM 上游证书校验（`skip-server-cert-verify = false`）。
- **三类节点彻底隔离管理**：
  - **机场节点**（`[Remote Proxy]` → `机场订阅`）：8 个 `[Remote Filter]` 显式绑定仅筛选 `机场订阅`，自动剔除流量/到期/公告/回国/校园节点，兼容下划线命名及 `10Gbps` / `10Gbit` / `10Gb/s` 带宽标注，避免误伤吉隆坡/仙台/南美/北美/亚美尼亚。
  - **自建中转**（`[Proxy]` → `DMIT`）：不进入任何筛选器，以独立成员出现在 `住宅中转` 与 4 个业务策略组中。
  - **住宅落地**（`[Proxy]` → `住宅落地`）：不进入筛选器、不直接暴露给策略组，仅由 `[Proxy Chain]` 封装为 `住宅IP = 住宅中转, 住宅落地, udp=false` 供高风控业务调用。
- **家宽防泄露闭环与高频避坑直通**：`PROTOCOL, QUIC, REJECT` + `disable-stun = true` + `udp-fallback-mode = REJECT` + `ip-mode = v4-only`，避免走住宅 IP 的业务因 UDP 回落或 IPv6 泄露真实归属，同时保留 Wi-Fi Calling（UDP 500/4500）可用性；在 `[Rule]` 内置 Gmail / Outlook / iCloud 邮件服务器直通 `住宅中转`（绕过住宅落地端口封禁），并将跨设备通行密钥（`cable.auth.com` 及对应 443 端口中继）单独直连并排除 Fake-IP（不影响 5223 端口 APNs 推送）。
- **6 层清晰分流架构（21 条远程规则）**：
  1. **规则修正**：`Repcz/Tool` `Direct.list`（置于去广告之前，防误杀）
  2. **广告与劫持拦截**：`Cats-Team/AdRules`（`adrules.list`）+ `Hijacking` + `SystemOTA`
  3. **局域网与直连补充**：`Lan` + `PanVod` + `ResourceSite`
  4. **精准业务与地域分流**：`Rules/US.list`（→ `住宅IP`）、`Rules/UK.list`（→ `英国节点`）、`Rules/HK.list`（→ `香港节点`）、`Apple推送修正`（→ `Apple推送` `fallback` 容灾组）
  5. **生态、媒体与全球网站**：`Apple`、`BiliBili`、`GlobalMedia`、`Global`（`blackmatrix7` 按官方要求 `.list` + `_Domain.list` 成对订阅）
  6. **国内直连与 GeoIP 兜底**：`China` + `China_Domain` + `LoonLiteRules/direct/cn.list`（`GEOIP, CN` 置底不抢跑 IP 规则）
- **15 个精简策略组**：
  - **核心（2）**：`住宅中转`（`select`）、`自动选择`（`url-test`，间隔 3600s、容差 50ms）
  - **业务（6）**：`Apple服务`（默认 `DIRECT`）、`Apple推送`（`fallback` 优先 `DMIT` 容灾回落 `自动选择`）、`港台媒体`、`国际媒体`、`国际网站`、`Final分流`
  - **地区（7，全手动 `select`）**：`美国节点`、`英国节点`、`香港节点`、`台湾节点`、`日本节点`、`狮城节点`、`其他节点`
- **精简基础插件（5 个）**：
  - 默认启用：`Block_HTTPDNS.lpx`（防 HTTPDNS 绕过）、`Node_detection_tool.lpx`（长按节点测入口落地 / 地理位置 / 流媒体与 AI 解锁）
  - 默认关闭按需开启（均已绑定 `policy=国际网站`）：`Sub-Store`、`Script-Hub`、`BoxJs`

---

## 快速上手

### 1. 导入主配置

点击上方一键导入链接，或在 Loon 中进入 **配置 → 从 URL 下载配置**，填入：

```text
https://raw.githubusercontent.com/Conrad2379/Loon/main/Loon.conf
```

### 2. 配置机场订阅（保持同名）

导入后进入 Loon **节点 → 远程订阅**，直接**编辑**已有的 **`机场订阅`** 条目：

1. 将占位链接 `https://example.com/subscribe` 替换为你的真实机场订阅地址；
2. 打开该订阅的启用开关；
3. **请保持订阅名称为 `机场订阅`**，下方 8 个 `[Remote Filter]` 会自动仅筛选该订阅，确保机场节点与本地 `DMIT` / `住宅落地` 彻底隔离。

### 3. 添加本地自建节点与家宽代理链

1. 在 Loon 本地节点（`[Proxy]`）中按配置内注释模板分别添加：
   - 名为 **`DMIT`** 的自建节点（VLESS + Vision + Reality 等）；
   - 名为 **`住宅落地`** 的住宅 IP 节点（SOCKS5，`udp=false`）。
2. 在 Loon 节点页创建名为 **`住宅IP`** 的代理链（对应 `[Proxy Chain]` 中的 `住宅IP = 住宅中转, 住宅落地, udp=false`），前置节点选择策略组 `住宅中转`，落地节点选择 `住宅落地`。

> 如暂不使用家宽或 DMIT，直接在各策略组中选择其他地区节点或 `自动选择` 即可，不影响整体运行。

### 4. 配置 MITM 证书（可选）

如需让 Google 重定向、`Block_HTTPDNS.lpx` 的 HTTPS 重写，以及后续手动安装的去广告插件生效，需在设备上完成一次本地证书信任：

1. 在 Loon 中进入 **配置 → MitM**，点击 **生成新证书**（或导入已有私有 `.p12` 证书）；
2. 点击 **安装证书**，下载配置描述文件；
3. 打开系统 **设置 → 通用 → VPN 与设备管理** 安装描述文件；
4. 打开系统 **设置 → 通用 → 关于本机 → 证书信任设置** 开启完全信任；
5. 回到 Loon 开启 **MitM** 与 **复写 / 脚本** 开关。

### 5. 维护个人分流规则

直接编辑仓库中的以下文件并提交，在 Loon 中刷新远程规则即可生效：

- [`Rules/US.list`](./Rules/US.list)：需要走 **住宅IP** 的高风控域名/规则（已内置 Red Pocket Mobile、Talkatone、AI 合集、eBay、PayPal、TikTok）
- [`Rules/UK.list`](./Rules/UK.list)：需要走 **英国节点** 的域名/规则（已内置 Lloyds、Monzo、iFAST Global Bank）
- [`Rules/HK.list`](./Rules/HK.list)：需要走 **香港节点** 的域名/规则（已内置港行 App、八达通、AlipayHK、CSL(HKT) Wi-Fi Calling、Spotify）

---

## 安全须知

本仓库为**公开仓库**，切勿将以下敏感内容提交至 Git：

- 真实机场订阅链接与 Token
- 自建节点服务器地址、UUID、Reality 公私钥、SOCKS5 账号密码
- MITM CA 证书（`ca-p12`、`ca-passphrase`、`*.p12`、`*.pem`、`*.key`）

---

## 参考与致谢

- [Loon 官方文档](https://nsloon.app/docs/intro) · [LoonLiteRules](https://github.com/Loon0x00/LoonLiteRules)
- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) · [Cats-Team/AdRules](https://github.com/Cats-Team/AdRules) · [Repcz/Tool](https://github.com/Repcz/Tool)
- [Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip) · [P3TERX/GeoLite.mmdb](https://github.com/P3TERX/GeoLite.mmdb)
- [iKeLee / ProxyResource](https://github.com/luestr/ProxyResource) · [Koolson/Qure](https://github.com/Koolson/Qure)
- [Sub-Store](https://github.com/sub-store-org/Sub-Store) · [Script-Hub](https://github.com/Script-Hub-Org/Script-Hub) · [BoxJs](https://github.com/chavyleung/scripts)

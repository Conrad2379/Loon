# Loon

个人自用 **Loon 3.x** 完整配置文件与自定义分流规则库。

## 仓库结构

```text
.
├── Loon.conf          # Loon 完整主配置文件
└── Rules/
    ├── Direct.list    # 自定义直连规则（最高优先级）
    ├── Proxy.list     # 自定义代理规则（最高优先级）
    └── Reject.list    # 自定义广告/拦截规则（最高优先级）
```

## 特性概览

- **适配 Loon 3.x 官方最新语法**：使用 `ip-mode`、`ipv6-vif`、`doh-server`、`domain-reject-mode`、`udp-fallback-mode` 等最新 `[General]` 参数，无已弃用配置项。
- **内置订阅解析器**：集成 [Sub-Store Loon Parser](https://github.com/sub-store-org/Sub-Store)，支持直接导入常见订阅格式。
- **自动地区分组与测速**：通过 `[Remote Filter]` 正则自动过滤套餐信息节点，并按地区（香港、台湾、日本、新加坡、美国、其他）自动分类与 `url-test` 延迟优选，同时保留 `手动选择` 与 `故障转移` 策略组。
- **完整现代分流体系**：
  - **AI 服务**：OpenAI、Claude、Gemini、Copilot（默认优选美/日/新/台，避开受限地区）
  - **流媒体**：YouTube、Netflix、Disney+、Spotify、TikTok、国际媒体、哔哩哔哩
  - **效率与平台**：GitHub、Telegram、Google、Microsoft、Apple、PayPal、Steam
  - **广告拦截与直连**：AdvertisingLite、LAN、ChinaMax、GEOIP CN 与兜底分流
- **个人规则优先**：通过 `Rules/*.list` 管理个人补充规则，无需改动主配置即可直接生效。

## 快速上手

### 1. 导入主配置

在 Loon 中选择 **配置 → 从 URL 下载配置**，填入以下地址：

```text
https://raw.githubusercontent.com/Conrad2379/Loon/main/Loon.conf
```

### 2. 添加节点订阅

以下两种方式任选其一：

- **方式 A（推荐，不暴露订阅链接）**：导入配置后，直接在 Loon App 的 **节点 → 添加订阅** 中添加你的订阅链接，并删除或保持配置中示例 `机场订阅` 为关闭状态。
- **方式 B（本地编辑配置）**：编辑 `[Remote Proxy]` 中的 `机场订阅`，将 URL 替换为你的订阅地址并将 `enabled=false` 改为 `enabled=true`。

> **安全提示**：切勿将包含真实机场订阅链接或私有节点密码的配置文件直接提交到公开仓库。

### 3. 开启 MITM（可选）

本配置默认关闭 `[MITM]`（纯分流 + 域名级广告拦截无需 MITM）。如果你后续添加了需要 HTTPS 解密的去广告或重写插件：

1. 在 Loon 中打开 **MITM** 开关；
2. 点击 **生成新的 CA 证书** 并下载描述文件；
3. 在系统 **设置 → 通用 → VPN 与设备管理** 中安装描述文件；
4. 在 **设置 → 通用 → 关于本机 → 证书信任设置** 中启用对该证书的完全信任。

## 自定义规则

直接编辑对应列表并在 Loon 中更新远程规则即可：

- `Rules/Direct.list`：强制直连的域名或 IP
- `Rules/Proxy.list`：强制走 `节点选择` 的域名或 IP
- `Rules/Reject.list`：强制走 `广告拦截` 的域名或 IP

## 参考致谢

- [Loon 官方文档](https://nsloon.app/docs/intro/)
- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)
- [Koolson/Qure](https://github.com/Koolson/Qure)
- [Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip)
- [Sub-Store](https://github.com/sub-store-org/Sub-Store)

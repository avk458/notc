# notc

个人代理客户端配置、模块与分流规则仓库（原 `shadowrocket-config`，已保留全部小火箭配置）。

> **说明**：本仓库为公开仓库，仅存放通用规则、模块与脚本，不包含任何节点信息、密码、UUID 或私人订阅链接。

## 目录结构

```text
.
├── shadowrocket/        # 原有 Shadowrocket 配置与模块
│   ├── default-dns-protected.conf
│   └── adblock-lite.srmodule
├── surge/
│   ├── modules/         # Surge 模块 (.sgmodule)
│   └── js/              # 模块配套脚本（script-path 已指向本仓库）
├── rules/               # 分流规则集 (.list)，可用于 Surge RULE-SET 等
└── THIRD_PARTY_UKIX_LICENSE
```

## Surge 模块 (`surge/modules/`)

模块中的脚本地址均已本地化至本仓库 `surge/js/`，无第三方外链依赖。启用需要 HTTPS 解密的模块前，请在 Surge 中开启 **MITM** 并安装信任 CA 证书。

| 模块 | 说明 | Raw URL |
| --- | --- | --- |
| 轻量去广告（自用） | 纯域名 + HTTPDNS + 亲宝宝去广告，无 JS，极低内存开销 | `https://raw.githubusercontent.com/avk458/notc/main/surge/modules/adblock-lite.sgmodule` |
| HTTPDNS 拦截 | 精准拦截列明的 HTTPDNS 服务与 IP 解析路径，保留普通 IP 访问 | `https://raw.githubusercontent.com/avk458/notc/main/surge/modules/HTTPDNS.sgmodule` |
| FuckADS | 通用广告拦截规则与 Map Local（注意：勿与大量重叠模块无脑叠加） | `https://raw.githubusercontent.com/avk458/notc/main/surge/modules/FuckADS.sgmodule` |
| 淘宝去广告 | 过滤淘宝开屏广告 | `https://raw.githubusercontent.com/avk458/notc/main/surge/modules/Taobao.sgmodule` |
| 京东去广告 | 过滤开屏配置和推广楼层 | `https://raw.githubusercontent.com/avk458/notc/main/surge/modules/JD.sgmodule` |
| 拼多多去广告 | 移除开屏及取件页推广 | `https://raw.githubusercontent.com/avk458/notc/main/surge/modules/Pinduoduo.sgmodule` |
| 小红书去广告 | 过滤信息流推广、移除图片/实况/视频水印 | `https://raw.githubusercontent.com/avk458/notc/main/surge/modules/Xiaohongshu.sgmodule` |
| 闲鱼去广告 | 移除闲鱼信息流与弹窗广告 | `https://raw.githubusercontent.com/avk458/notc/main/surge/modules/FleaMarket.sgmodule` |
| 美团去广告 | 移除美团开屏与广告资源 | `https://raw.githubusercontent.com/avk458/notc/main/surge/modules/meituan.sgmodule` |
| 米家去广告 | 移除开屏、我的页面轮播推广及底栏活动图标 | `https://raw.githubusercontent.com/avk458/notc/main/surge/modules/MiHome.sgmodule` |
| Sofascore 去广告 | 移除信息流广告 | `https://raw.githubusercontent.com/avk458/notc/main/surge/modules/Sofascore.sgmodule` |
| Spotify Premium | 首页与播放页去广告，集成歌词补全与双语翻译（参数 `Lyrics` / `Translate` / `TargetLanguage`） | `https://raw.githubusercontent.com/avk458/notc/main/surge/modules/Spotify.sgmodule` |
| YouTube Music | 移除播放广告和底栏升级入口，启用后台播放 | `https://raw.githubusercontent.com/avk458/notc/main/surge/modules/YouTubeMusic.sgmodule` |
| Telegram 重定向 | 将 `t.me` / `telegram.me` 链接跳转至指定客户端（默认 `tg`） | `https://raw.githubusercontent.com/avk458/notc/main/surge/modules/Telegram302.sgmodule` |
| URL 重定向 | `g.cn` / `google.cn` / `google.com.hk` 重定向至 `google.com` | `https://raw.githubusercontent.com/avk458/notc/main/surge/modules/UrlRedirect.sgmodule` |

> 提示：`adblock-lite.sgmodule` 仅解密 `api.qbb6.com` 一个域名；如需省内存且不折腾 MITM，仅开启它即可。`Spotify` / `YouTube Music` / 各国内 App 去广告模块按需开启，避免重复叠加同类模块。

## 分流规则集 (`rules/`)

可直接用于 Surge `RULE-SET`（或 Shadowrocket 规则集），Raw URL 前缀：

```text
https://raw.githubusercontent.com/avk458/notc/main/rules/<文件名>
```

包含以下规则列表：

- **AI / 开发**：`Intelligence.list`、`Github.list`、`Google.list`、`Speedtest.list`
- **社交 / 通讯 / 影音**：`Telegram.list`、`X.list`、`Discord.list`、`Spotify.list`、`TikTok.list`
- **苹果 / 支付 / 交易 / PT**：`Apple.list`、`PayPal.list`、`Binance.list`、`MTeam.list`
- **国内 / 广告**：`XHS.list`、`DouYin.list`、`FuckAds.list`

> 超大列表（如 `CN.list` / `Proxy.list`）未复制进本仓库，如需可直接引用上游 [Loyalsoldier/surge-rules](https://github.com/Loyalsoldier/surge-rules) 或 [Reukix/ukix](https://github.com/Reukix/ukix)。

## Shadowrocket 配置 (`shadowrocket/`)

完整保留了原有小火箭配置（仓库更名后路径移至 `shadowrocket/`）：

- 主配置：`https://raw.githubusercontent.com/avk458/notc/main/shadowrocket/default-dns-protected.conf`
- 轻量去广告模块：`https://raw.githubusercontent.com/avk458/notc/main/shadowrocket/adblock-lite.srmodule`

### 原配置主要特性（`default-dns-protected.conf`）

- `Claude` 策略组（`select`）：通过 `policy-regex-filter=(?i)DMIT-US.*(hy2|hysteria)` 锁定 `DMIT-US` Hysteria2 节点。
- 屏蔽代理流量的 HTTP/3（`AND,((PROTOCOL,UDP),(DEST-PORT,443)),REJECT-NO-DROP`），避免 QUIC-over-TCP 卡顿。
- 防泄漏 DNS：`dns-fallback = true`、`direct-dns-server` / `proxy-dns-server` 使用 IP DoH、`dns-fallback-system = false`。
- 不含 `[MITM]` 段，避免远程更新覆盖本地 HTTPS 解密证书。如需本地解密，可单独建本地模块：

```ini
#!name=Local MITM Cert
#!desc=Keep local HTTPS decryption enabled across remote config updates

[MITM]
enable = true
h2 = true
ca-passphrase = <your-passphrase>
ca-p12 = <your-ca-p12>
```

## 来源与致谢

- `surge/modules/`（除 `adblock-lite.sgmodule` 外）、`surge/js/` 及 `rules/` 复制自 [Reukix/ukix](https://github.com/Reukix/ukix)（MIT License，详见 [THIRD_PARTY_UKIX_LICENSE](THIRD_PARTY_UKIX_LICENSE)），已剔除与本仓库无关的部署脚本、破解模块及超大列表。
- 相关上游规则来源见 `Reukix/ukix` README（`MetaCubeX/meta-rules-dat`、`Loyalsoldier/surge-rules`、`TG-Twilight/AWAvenue-Ads-Rule`、`Blankwonder/surge-list`、`blackmatrix7/ios_rule_script` 等）。

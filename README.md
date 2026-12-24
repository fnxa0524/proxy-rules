# proxy-rules

个人代理规则仓库：Clash 覆写脚本与 Shadowrocket 配置，只含策略组、规则与 DNS/General 逻辑，不含节点、订阅地址、Token、UUID 或账号信息；节点订阅由客户端自行独立维护。

## Raw 链接

Clash 覆写脚本（`clashmi.js`）：

```text
https://raw.githubusercontent.com/fnxa0524/proxy-rules/main/clashmi.js
```

Shadowrocket 配置（`shadowrocket.conf`）：

```text
https://raw.githubusercontent.com/fnxa0524/proxy-rules/main/shadowrocket.conf
```

## 当前版本

- `clashmi.js`：**v3.14**（`2026.12.24-clash-client-v3.14`）：接入日韩免费家宽 OpenVPN 池（`vpngate-home.yaml`，`override.dialer-proxy: ♻️ 全局优先` 持久链式），基础组改为显式 `use: baseProviderKeys` 物理隔离家宽防死循环，新增 `🏠 日本家宽` / `🏠 韩国家宽` / `🏠 家宽手动` / `🏠 家宽出口`（仅作为可选项加入统一出口/AI/TikTok/视频/流媒体组，默认不接管日常与敏感流量）。
- `shadowrocket.conf`：**V4.10**（`2026-12-22 V4.10`）：`♻️ 全局优先` `url-test` 间隔 `600s` → `1800s`；补 Cloudflare 直连兜底 `RULE-SET`（排在 Emby REJECT 与业务规则之后）；`kimi.com` / `moonshot.cn` 归入 `🎯 国内直连`（去掉 `force-remote-dns`）。

## clashmi.js

JS 覆写脚本（main(config)），适配 Clash-Client。动态地区分组、DNS 分流；机场私有节点 DNS 由脚本运行时从配置继承，不写进仓库。

使用：在 Clash-Client 覆写库里用上面的 raw 链接添加本文件，配置的覆写脚本选它；更新后在覆写库点全部更新（raw 直链约 5 分钟缓存；连着 VPN 时拉取可能失败，断开再更新）。

## shadowrocket.conf

Shadowrocket 的规则、策略组与 DNS/General 配置。没有 `[Proxy]` 节点段；策略组用动态正则筛选客户端已有节点。

使用：Shadowrocket「配置 → 右上角 + → 从 URL 下载」，粘贴上面的 raw 链接，下载后选择“使用配置”；首页全局路由设为“配置”。更新后先检查地区策略组是否有节点，再进行日常连接。

广告拦截由 Shadowrocket 模块独立维护，本仓库不内置广告策略组。

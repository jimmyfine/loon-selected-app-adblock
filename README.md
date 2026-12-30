# 精选App去广告合集

这是公开发布的 Loon 单文件整合插件，规则来源与审计记录见本仓库。

## 当前合并范围

当前插件合并了 **34 个独立 App 插件源**。筛选条件是：频道中 2026 年仍有明确提及、源文件可直接读取（HTTP 200）、并包含 Loon 插件名称和配置区段；集合型插件不纳入。每项沿用上游规则内容与默认参数，并保留各作者署名和原始链接。

频道归档覆盖 2022—2026 年共 1,578 条公开帖子。审计发现 97 个带独立 `.plugin`/`.lpx` 链接且有去广告语境的来源：37 个当前可读且结构完整；其中 34 个是近期单 App 去广告插件并入本稿，另 1 个是 2024 年旧源、1 个是集合插件、1 个是 bilibiliEx 混合功能插件，均未并入。其余 60 个来源返回 56 个 403 和 4 个 404。403 代表本次无法读取，不等于确定失效；对无法核验的项目不作有效性推断，也不放进插件。

频道另有 255 条包含内嵌规则样式的帖子，混有跨 App/小程序集合、旧版应用规则、其他代理工具语法及脚本缺件。因缺少可验证的近期 Loon 插件源或 App 端实测证据，本稿未把它们当作有效规则并入。2026-12-29 的 [bilibiliEx](https://t.me/Aa28413761/2391) Loon 插件源可读取，但除去广告外还提供 P2P/CDN、画质、界面及付费装扮相关功能；为避免扩大范围，暂不纳入。

97 条独立插件来源的状态、作者、决定和频道帖均记录在[来源审计表](source-audit.csv)中。

## Loon 兼容性与合并处理

合并稿最低要求设为 **Loon 3.5.4(1028)**；官方 App Store 页面在 2026-12-30 报告的当前版本为 **3.5.5**。Loon 官方插件文档支持本文件使用的 `#!name`、`#!icon`、`#!loon_version`、`#!date` 等字段。源插件中的 Argument 内部键名有重名；合并时全部加了 App 专属前缀并同步更新参数引用，避免淘宝/天猫、点评/百度地图等不同插件之间串值。

若规则需要 HTTPS MitM，启用后 Loon 可能要求安装并信任证书；本文件没有替用户安装配置，也没有运行时抓包验证 App 内实际去广告效果。合并稿引用的 32 个外部 JavaScript 地址均在本次核验时返回 HTTP 200；脚本引用仍由上游维护，逐条结果见[脚本可达性检查表](script-checks.csv)。

## 已并入的独立 App 与来源

| App / 插件名 | 频道帖日期 | 频道标注 App 版本 | 上游作者 | 上游规则 |
|---|---:|---|---|---|
| 航旅纵横去广告 | 2026-11-04 | 频道帖未标注 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/Umetrip/refs/heads/main/umetrip.plugin) · [频道帖](https://t.me/Aa28413761/2286) |
| 挖煤姬去广告 | 2026-12-04 | 2.1.14 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/Meruki/refs/heads/main/Meruki.plugin) · [频道帖](https://t.me/Aa28413761/2315) |
| 飞猪去广告 | 2026-12-07 | 10.0.15.101 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/Fliggy/refs/heads/main/Fliggy.plugin) · [频道帖](https://t.me/Aa28413761/2320) |
| 淘宝去广告 | 2026-12-09 | 10.70.0 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/Taobao/refs/heads/main/Taobao.plugin) · [频道帖](https://t.me/Aa28413761/2323) |
| 3HK去广告 | 2026-12-11 | 3.8.6 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/3HK/refs/heads/main/3HK.plugin) · [频道帖](https://t.me/Aa28413761/2327) |
| 盒马去广告 | 2026-12-12 | 8.14.0 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/Freshippo/refs/heads/main/Freshippo.plugin) · [频道帖](https://t.me/Aa28413761/2328) |
| 大麦去广告 | 2026-12-12 | 9.0.40 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/Damai/refs/heads/main/Damai.plugin) · [频道帖](https://t.me/Aa28413761/2329) |
| 山姆去广告 | 2026-12-13 | 5.0.157 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/SamsClub/refs/heads/main/SamsClub.plugin) · [频道帖](https://t.me/Aa28413761/2333) |
| 大众点评去广告 | 2026-12-13 | 11.77.3 | SummerSun | [插件](https://raw.githubusercontent.com/xingjiu29/Dianping/refs/heads/main/Dianping.plugin) · [频道帖](https://t.me/Aa28413761/2334) |
| 天猫去广告 | 2026-12-14 | 15.95.0 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/Tmall/refs/heads/main/Tmall.plugin) · [频道帖](https://t.me/Aa28413761/2337) |
| 沃尔玛去广告 | 2026-12-16 | 1.32.0 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/Walmart/refs/heads/main/Walmart.plugin) · [频道帖](https://t.me/Aa28413761/2341) |
| 麦当劳去广告 | 2026-12-17 | 7.0.48.0 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/McDonalds/refs/heads/main/McDonalds.plugin) · [频道帖](https://t.me/Aa28413761/2343) |
| 星巴克中国去广告 | 2026-12-17 | 10.33.3 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/Starbucks/refs/heads/main/Starbucks.plugin) · [频道帖](https://t.me/Aa28413761/2346) |
| 华住会去广告 | 2026-12-17 | 9.50.0 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/H-Would-Group/refs/heads/main/H%20Would%20Group.plugin) · [频道帖](https://t.me/Aa28413761/2348) |
| 亚朵去广告 | 2026-12-18 | 4.17.0 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/Atour/refs/heads/main/Atour.plugin) · [频道帖](https://t.me/Aa28413761/2352) |
| 锦江荟去广告 | 2026-12-18 | 6.4.1 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/Jin-Jiang-Hotels/refs/heads/main/Jin%20Jiang%20Hotels.plugin) · [频道帖](https://t.me/Aa28413761/2353) |
| 希尔顿荣誉客会去广告 | 2026-12-18 | 2.22.2 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/Hilton/refs/heads/main/Hilton.plugin) · [频道帖](https://t.me/Aa28413761/2357) |
| 知乎去广告 | 2026-12-19 | 11.20.0 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/Zhihu/refs/heads/main/Zhihu.plugin) · [频道帖](https://t.me/Aa28413761/2360) |
| 优酷去广告 | 2026-12-20 | 11.2.31 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/Youku/refs/heads/main/Youku.plugin) · [频道帖](https://t.me/Aa28413761/2362) |
| 猫眼去广告 | 2026-12-21 | 9.85.0 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/Maoyan/refs/heads/main/Maoyan.plugin) · [频道帖](https://t.me/Aa28413761/2363) |
| Pixiv去广告 | 2026-12-21 | 频道帖未标注 | chaoscard[https://github.com/chaoscard] | [插件](https://raw.githubusercontent.com/chaoscard/proxyrules/master/Pixiv.lpx) · [频道帖](https://t.me/Aa28413761/2364) |
| 翼支付去广告 | 2026-12-21 | 频道帖未标注 | chaoscard[https://github.com/chaoscard] | [插件](https://raw.githubusercontent.com/chaoscard/proxyrules/master/BestPay.lpx) · [频道帖](https://t.me/Aa28413761/2364) |
| 瑞幸咖啡去广告 | 2026-12-22 | 5.6.27 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/LuckinCoffee/refs/heads/main/LuckinCoffee.plugin) · [频道帖](https://t.me/Aa28413761/2365) |
| 必胜客去广告 | 2026-12-23 | 6.63.0 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/PizzaHut/refs/heads/main/PizzaHut.plugin) · [频道帖](https://t.me/Aa28413761/2368) |
| 阿里巴巴去广告 | 2026-12-24 | 12.32.2 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/1688/refs/heads/main/1688.plugin) · [频道帖](https://t.me/Aa28413761/2371) |
| 菜鸟去广告 | 2026-12-25 | 8.11.1225 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/Cainiao/refs/heads/main/Cainiao.plugin) · [频道帖](https://t.me/Aa28413761/2374) |
| 大润发优鲜去广告 | 2026-12-25 | 2.4.4 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/RT-MART/refs/heads/main/RT-MART.plugin) · [频道帖](https://t.me/Aa28413761/2376) |
| 首旅如家去广告 | 2026-12-25 | 11.16.0 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/BTG-Homeinns/refs/heads/main/BTG-Homeinns.plugin) · [频道帖](https://t.me/Aa28413761/2377) |
| 百度地图去广告 | 2026-12-26 | 22.4.0 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/BaiduMap/refs/heads/main/BaiduMap.plugin) · [频道帖](https://t.me/Aa28413761/2378) |
| 汉堡王中国去广告 | 2026-12-27 | 2.1.11 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/BurgerKing/refs/heads/main/BurgerKing.plugin) · [频道帖](https://t.me/Aa28413761/2387) |
| 霸王茶姬去广告 | 2026-12-28 | 3.51.0 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/CHAGEE/refs/heads/main/CHAGEE.plugin) · [频道帖](https://t.me/Aa28413761/2389) |
| 美团外卖去广告 | 2026-12-28 | 8.89.0 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/Meituan-Waimai/refs/heads/main/Meituan%20Waimai.plugin) · [频道帖](https://t.me/Aa28413761/2390) |
| 小象超市去广告 | 2026-12-30 | 7.42.0 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/Xiaoxiang-Supermarket/refs/heads/main/Xiaoxiang%20Supermarket.plugin) · [频道帖](https://t.me/Aa28413761/2392) |
| 神州租车去广告 | 2026-12-30 | 9.6.6 | 杏九 | [插件](https://raw.githubusercontent.com/xingjiu29/CAR-Inc./refs/heads/main/CAR%20Inc.plugin) · [频道帖](https://t.me/Aa28413761/2393) |

## App Store 图标

![App Store 图标](assets/app-store-icon.png)

使用 App Store（iOS 2024）图标，素材页及授权标记见 [Wikimedia Commons 文件页](https://commons.wikimedia.org/wiki/File:App_Store_(iOS,_2024).svg)。页面注明来源/作者为 Apple，并标记为商标；公开发布时仍应遵守 Apple 商标要求，避免造成与 Apple 的关联暗示。

## 发布状态

本插件已公开发布在 [GitHub 仓库](https://github.com/jimmyfine/loon-selected-app-adblock)；`main` 分支中的 `精选App去广告合集.plugin` 是可直接订阅的整合文件。

## 核验边界

已核验公开频道帖子、规则源 HTTP 可达性、`#!name` 与配置区段结构，以及本插件的参数唯一性和区段布局。没有对各 App 当前版本逐一启动、抓取请求并验证广告是否消失；因此 README 不把“源文件可达”说成“App 实测有效”。历史来源无法读取或没有近期独立插件版本时，不纳入当前合并稿。

## 依据

- [Loon 官方插件文档](https://loon0x00.github.io/en/docs/Plugin/)
- [Loon 官方旧版 Rewrite 文档（说明新版语法自 3.5.1 起）](https://loon0x00.github.io/en/docs/Rewrite/)
- [Loon App Store 页面](https://apps.apple.com/us/app/loon/id1373567447)
- [频道公开归档](https://t.me/s/Aa28413761)

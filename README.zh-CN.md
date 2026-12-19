# BestHubs

**一键连接，畅通全球。**

[English](README.md) · [版本说明](CHANGELOG.md)

BestHubs 是一个纯 VPN 客户端，不塞别的东西。四个菜单
（首页 / 配置 / 数据 / 我的），每时每刻只有一个选定节点，
连接状态说实话：隧道没真连通，首页就显示「未连接」。

> **状态：内部试用中。** BestHubs 暂未开放公开下载。本仓库公开
> 源码供查阅与自建；发行版只通过官网分发，不放在 GitHub
> Release。

## 功能亮点

- **唯一节点。** 任何时刻只有一个选定节点。场景优选、路由规则
  自动选节点后焦点立即跟随；手工选的节点永远优先，不会被悄悄
  改掉。
- **节点按延迟排序。** 后台定时测速，节点按延迟从低到高排，
  列表最上面就是你该连的那个。
- **智能分流。** 国内直连、境外走隧道。用规则集替代整包 geo
  数据库，隧道扩展内存占用小，启动快。
- **权限组＋节点勾选。** 账户可属于一个或多个权限组，组内
  节点可逐个勾选，只同步你选的节点到客户端。
- **流量统计单一事实源。** 用量以客户端统计为准，同步到后台，
  App、个人中心、管理后台三处数字一致，按日期、按节点都能查。
- **按量付费。** 流量 ¥0.35/GB，从账户余额扣除。用多少算多少，
  没有套餐、没有订阅、没有年费绑架。

## 架构

![BestHubs 架构图](docs/architecture.svg)

```mermaid
flowchart LR
    subgraph Client["客户端"]
        UI["Flutter 界面<br/>首页 / 配置 / 数据 / 我的"]
        TUN["隧道扩展"]
        CORE["Clash.Meta 内核<br/>规则集 · 智能分流"]
        UI --> TUN --> CORE
    end
    PANEL["面板服务<br/>账户 · 余额<br/>权限组 · 节点同步"]
    NODES["节点池<br/>延迟测试 · 自动排序"]
    NET["互联网"]
    DIRECT["直连<br/>国内流量不走隧道"]
    UI <-->|同步| PANEL
    CORE -->|隧道| NODES --> NET
    CORE -->|智能分流| DIRECT
```

- `client/` — Flutter 客户端（iOS / Android / macOS / Windows /
  Linux），衍生自 FlClash，GPL-3.0。
- `server/` — 面板后端（账户、权限组、节点管理、计费），
  衍生自 Xboard，MIT。

## 技术栈

| 层 | 选型 |
| --- | --- |
| 客户端界面 | Flutter / Dart，Riverpod |
| 代理内核 | Clash.Meta（规则集分流） |
| iOS 隧道 | Network Extension（Packet Tunnel），薄扩展层 |
| 面板 | Laravel（PHP）+ MySQL + Redis |
| 本地数据 | Drift（SQLite） |

## 从源码构建

本仓库不提供预编译下载。构建客户端：

```bash
cd client
flutter pub get
flutter run          # 在已连接设备上调试运行
```

各平台发行构建走标准 Flutter 工具链
（`flutter build apk` / `ios` / `macos` / `windows` / `linux`）。
`server/` 面板是标准 Laravel 应用
（`composer install`，配置 `.env`，`php artisan migrate`）。

## 许可证

客户端采用 **GPL-3.0**（见 [`LICENSE`](LICENSE)）。
服务端组件采用 **MIT**，许可证声明保留在服务端源码中。
上游项目：FlClash（客户端）与 Xboard（面板），在此致谢。

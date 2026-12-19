# Changelog / 版本说明

Release builds are distributed through the official website only.
This file records version notes in the repository; no installers are
attached to GitHub Releases.

发行版只通过官网分发。本文件在仓库内记录版本说明，
GitHub Release 不挂安装包。

## 0.2.15 (build 2026110466) — 2026-12-18

- Fix: VPN no longer stalls other iOS apps — DNS respect-rules,
  sniffing, QUIC reject, MTU 1280 (IPv6 black-hole and overseas-DNS
  timeout root causes addressed).
- 修复：VPN 打开时其他 App 连不上/变慢——DNS 遵循规则、流量
  嗅探、QUIC 拒绝、MTU 1280（IPv6 黑洞与境外 DNS 超时根因）。
- Status: uploaded for internal trial; on-device verification of
  the stall fix is still pending. / 已上传内部试用；该修复的
  真机验证仍待确认。

## 0.2.15 (build 2026110465) — 2026-12-17

- Pure-VPN BestHubs split out as its own app and repository:
  four menus (Home / Config / Data / Mine), no AI entry points.
- 纯 VPN 版 BestHubs 独立成 App 与仓库：四菜单
  （首页 / 配置 / 数据 / 我的），无 AI 入口。
- Config tab restored; profiles entry renamed to "Import nodes".
- 配置页恢复；订阅入口改名「导入节点」。
- Source snapshot sanitized for personal identifiers and server
  addresses before publication. / 源码发布前已净化个人标识与
  服务器地址。

## Earlier

BestHubs was previously developed inside a combined client.
Versions before 0.2.15 belong to that lineage and are not listed
here.

BestHubs 此前在合并版客户端中开发，0.2.15 之前的版本属于
该谱系，不在此列。

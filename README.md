<div align="center">

<img src="images/icon.png" width="128" height="128" alt="Sapere 的应用图标">

# Sapere

**简体中文** · [English](README.en.md)

macOS 原生代理客户端。

[下载](../../releases) · [使用许可](LICENSE) · [第三方许可](THIRD_PARTY_LICENSES.txt)

</div>

Sapere 只是客户端，**不提供节点、订阅或任何网络服务**，配置需要自行准备。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/groups-dark.png">
  <img src="images/groups-light.png" alt="策略组页面：左侧是订阅节点，右侧是策略组">
</picture>

## 功能

- **订阅与节点**：导入 Clash / Mihomo 格式的订阅，编辑节点，设置中转，导出配置。
- **策略组**：拖放整理节点和策略组，修改可以撤销。
- **按网站或应用分流**：选一个网站、服务或应用，再选走哪个策略组或地区，保存前会说明影响，改错了可以撤销。也支持关键词、IP 段、国家或地区和规则集。
- **查网站去向**：搜索网站或服务，查看它走哪个策略组、由哪条规则决定。规则带有服务标签，可以按标签筛选。
- **连接来源**：查看每个连接来自哪个应用。
- **流量统计**：按应用和节点查看今天、本月和上月的用量，点开应用能看到它走了哪些节点，也可以选择记录网站。
- **系统代理与 Tun**：Tun 模式可以接管不支持系统代理的应用。Tun 模式下按应用分流，需要先在“网络”页打开“识别全部应用”，并授权一次。
- **按网络自动切换**：连上家里或公司的网络时，自动开关系统代理、Tun 或切换出站模式，离开后恢复。
- **局域网共享**：让手机、平板等设备使用这台 Mac 的代理，页面会列出要填的地址和端口。
- **IP 质量与稳定性**：查看节点出口 IP 的信誉，测量延迟、抖动和失败率，并可按结果自动分组。
- **防泄漏保护**：阻止指定网站绕过代理直接连接。
- **模块**：支持 Surge 模块、Loon 插件、Quantumult X 片段、Stash 覆写和 Surge 面板。HTTPS 解密用的证书可以通过隔空投送发送到 iPhone 和 iPad。
- **打开家里的设备**：登录 Tailscale 后，在外面也能打开自己的 NAS、电脑和路由器，Mac 上不用安装 Tailscale。可选功能，从侧栏添加。
- **更新软路由**：把节点、策略组和分流规则更新到 OpenWrt 上的 OpenClash，没有成功就换回原来的配置。可选功能，从侧栏添加。
- **局域网网关**：让不能设置代理的设备（如部分游戏机和电视）经过这台 Mac 上网，并使用同样的分流规则。需要在设备上手动填写网关和 DNS。可选功能，从侧栏添加。
- **备份与恢复**：将订阅、规则、模块和设置保存为加密文件，方便换机或恢复。也可以每天或每周自动备份到指定的文件夹。

界面使用 SwiftUI 开发，内核采用开源的 [Concord](https://github.com/concord-net/concord)。

## 截图

以下截图和上方的策略组页面均使用示例数据。

**新建分流**：选择网站和去向，保存前说明会改变什么

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/route-dark.png">
  <img src="images/route-light.png" width="520" alt="新建分流面板：让 ChatGPT 走美国节点">
</picture>

**分流规则**：查看每条规则的服务标签、目标策略和来源

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/rules-dark.png">
  <img src="images/rules-light.png" alt="分流规则页面">
</picture>

**IP 与稳定性**：比较各节点的 IP 质量评分、稳定性和延迟

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/quality-dark.png">
  <img src="images/quality-light.png" alt="IP 与稳定性页面">
</picture>

**局域网网关**：加入设备，照着页面在设备上填写网络设置

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/gateway-dark.png">
  <img src="images/gateway-light.png" alt="局域网网关页面：三台设备已经设置好，一台等待连接">
</picture>

> 局域网网关目前只在一台 iPhone 上实际使用过，还没有在游戏机和电视上测试。它只处理 IPv4，开启前请先在路由器上关闭 IPv6，否则设备可能绕过 Sapere 直接连接。Mac 关机、睡眠或退出 Sapere 时，加入的设备会断网。

## 系统要求

- 搭载 Apple 芯片（M 系列）的 Mac，暂不支持 Intel 机型
- macOS 15 或更高版本

> 目前只在 macOS 27 上测试和使用过。macOS 15 和 26 可以安装，但未经测试，可自行测试。

## 安装

1. 从 [Releases](../../releases) 下载 `.dmg` 文件，打开后将 Sapere 拖入“应用程序”文件夹。
2. 打开 Sapere。应用未经 Apple 公证，首次打开会被 macOS 拦截，请前往“系统设置 → 隐私与安全性”，点击“仍要打开”。
3. 导入订阅或配置文件。

请只从本仓库下载。其他来源的安装包并非由本项目发布，无法保证未被修改。

以后的新版本可以在“设置 → 软件更新”中安装。1.0.2 及更早的版本需要先手动更新一次。

只有系统代理、Tun、防泄漏保护等需要系统权限的功能，才会要求输入管理员密码，用于授权或安装辅助程序。

## 卸载

请先移除系统组件，再删除应用。**防泄漏保护在应用退出或删除后仍然生效**，如果直接将应用移到废纸篓，受保护的网站将一直无法访问。

1. 如需保留数据，先在“设置 → 导出与备份”中备份。
2. 在“防泄漏保护”页点击“卸载…”。
3. 如果使用过局域网网关，先在每台设备上把网络设置改回“自动”，否则它们会一直无法上网。
4. 在侧栏底部关闭系统代理和 Tun，再到“网络”页点击“卸载辅助程序”。
5. 如果启用过 HTTPS 解密，在“模块”页移除证书。曾把证书发送到其他设备时，也要在那些设备上删除。
6. 如果登录过 Tailscale，在“Tailscale”页面点击“退出登录”。
7. 在“设置”中关闭“开机启动”，退出 Sapere，然后将它从“应用程序”移到废纸篓。
8. 如果不再需要数据，删除 `~/Library/Application Support/Sapere`，其中包含节点密码和订阅链接。再在“终端”中运行 `defaults delete local.sapere.app`，删除设置、按网络切换的地点和网关设备列表。自动备份的文件仍在你选择的文件夹里。

没有安装过的组件可以跳过。如果应用已经删除，但受保护的网站仍无法访问，请在“终端”中运行：

```
sudo "/Library/Application Support/Sapere Guard/SapereGuard" uninstall
```

## 隐私与联网

Sapere 无需注册账号，不含统计代码，也不会将配置、日志或浏览记录上传给开发者。所有数据都保存在本机。

部分功能需要连接外部服务：

| 功能 | 连接的服务 | 是否可选 |
|:---|:---|:---|
| 域名解析 | 系统 DNS，或在配置和设置中指定的 DNS | 必需 |
| 订阅、规则集和模块 | 你添加的链接 | 添加后才会连接。节点全部失效时会自动更新订阅，可在设置中关闭 |
| 测速 | Cloudflare，或配置中指定的测速地址 | 可手动测速。使用自动测速或故障转移策略组时，内核会定期测速 |
| 稳定性检测 | Cloudflare、Google 和 Apple 的检测地址，部分可自定义 | 可选，手动运行或自行开启定时检测 |
| 出口 IP 与 IP 质量查询 | ipify、IPPure、ipapi.is、proxycheck.io、AbuseIPDB、Scamalytics | 可选，每个服务都可以单独关闭。AbuseIPDB 和 Scamalytics 需要自备密钥 |
| Tailscale | Tailscale 的登录、协调和中转服务器，以及你的 Tailscale 网络里的设备 | 可选，登录后才会连接 |
| 更新软路由 | 你填写的路由器 | 可选，仅手动更新 |
| 软件更新 | GitHub | 可选，自动更新默认关闭 |
| 内核更新 | GitHub | 可选，自动更新默认关闭 |
| 地理数据库更新 | GitHub | 可选，仅手动更新 |

- 查询 IP 质量时，待查询的 IP 会发送给已启用的服务。
- 服务密钥加密保存在本机，只会发送给对应的服务。使用时请遵守各服务的条款，例如 AbuseIPDB 的免费额度仅限非商业用途。
- 使用 Tailscale 时，它的服务器会收到你的账号、设备和网络地址，适用 Tailscale 自己的隐私政策。
- 更新软路由会把当前配置发送给你的路由器，其中包含节点密码。路由器地址不是 `https://` 开头时，密码和配置在局域网里不加密传输。路由器密码加密保存在本机。
- 识别应用和网站标签都在本机完成，不会上传。
- 添加网关设备时，Sapere 会向当前局域网的各个地址发送一个空数据包，列出有回应的设备。结果不会上传。
- 流量统计记录用过的应用和节点，只保存在本机，保留本月和上月，可以随时清空。访问过的网站默认不记录，打开后才会记录。
- 按网络自动切换靠路由器的地址识别网络。只有开启“遇到同名的 Wi-Fi 时问我”，才需要定位权限来读取 Wi-Fi 名称，Sapere 不读取位置。
- 模块可以运行脚本，也可能连接其他网站，请只安装可信的模块。

## 许可说明

| 组件 | 许可 |
|:---|:---|
| Sapere 应用及两个系统辅助程序 | 闭源，保留所有权利 |
| Concord 内核 | 开源，GPL-3.0-or-later。[对应版本的源码](https://github.com/concord-net/concord/tree/v0.1.1%2B3)，每个 Release 也附有一份 |
| Tailscale 库（随 Concord 提供） | 开源，BSD-3-Clause 等 |
| 地理数据库 | 开放数据，CC BY-SA 4.0 与 GPL-3.0 |
| libyaml | 开源，MIT |

Sapere 是闭源软件，本仓库只提供安装包和说明文档，不包含应用源码。你可以免费使用，但不得修改后重新发布，也不得更换名称或图标后发布。

Concord 作为独立进程运行，其源码未经修改。上述限制不适用于开源组件，相关权利以各组件的许可证为准。完整的来源和许可证见 [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt)。

This product includes GeoLite Data created by MaxMind, available from <https://www.maxmind.com>.

## 使用声明

- Sapere 不面向中国大陆提供，也不在中国大陆推广。
- 请遵守所在地的法律法规，以及所用网络和服务的规定。
- 软件按现状提供，不作任何担保。防泄漏保护可以降低风险，但不能保证在所有情况下都不会泄漏。
- Sapere 与 Concord、Clash、Mihomo、Surge、Loon、Quantumult X、Stash、Tailscale、OpenWrt、OpenClash 及上述服务均无隶属关系，相关名称归各自所有者所有。

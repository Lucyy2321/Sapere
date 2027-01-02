<div align="center">

<img src="images/icon.png" width="128" height="128" alt="Sapere app icon">

# Sapere

[简体中文](README.md) · **English**

A native proxy client for macOS.

[Download](../../releases) · [License](LICENSE) · [Third-party licenses](THIRD_PARTY_LICENSES.txt)

</div>

Sapere is only a client. It **does not provide proxy servers, subscriptions or any network service**. You need to bring your own configuration.

> The app's interface is currently available in Simplified Chinese only. Where this page mentions a button or page, its Chinese name is given as well.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/groups-dark.png">
  <img src="images/groups-light.png" alt="Policy groups page, with subscription nodes on the left and groups on the right">
</picture>

## Features

- **Subscriptions and nodes**: import Clash / Mihomo subscriptions, edit nodes, chain them through a relay, and export your configuration.
- **Policy groups**: arrange nodes and groups by drag and drop, and undo changes.
- **Routing by website or app**: pick a website, service or app, then the policy group or region it should use. Sapere explains the effect before you save, and you can undo it. Keywords, IP ranges, countries or regions, and rule sets are supported too.
- **Route lookup**: search for a website or service to see which policy group it uses and which rule decides that. Rules carry service labels, and you can filter by label.
- **Connection sources**: see which app each connection comes from.
- **Traffic statistics**: see how much traffic each app and node used today, this month and last month. Click an app to see which nodes it went through. Recording websites is optional.
- **System proxy and Tun**: Tun mode also covers apps that ignore the system proxy. To route by app in Tun mode, first turn on Identify All Apps (识别全部应用) on the Network page (网络) and authorize it once.
- **Automatic switching by network**: turn the system proxy or Tun on or off, or change the outbound mode, when you join your home or office network. Your previous settings return when you leave.
- **Sharing on the local network**: let phones, tablets and other devices use the proxy on this Mac. The app lists the address and port to enter.
- **IP quality and stability**: check the reputation of a node's exit IP, measure latency, jitter and failure rate, and optionally group nodes by the results.
- **Leak protection**: stop the websites you choose from being reached directly, bypassing the proxy.
- **Modules**: supports Surge modules, Loon plugins, Quantumult X snippets, Stash overrides and Surge panels. The certificate for HTTPS decryption can be sent to an iPhone or iPad with AirDrop.
- **Your devices at home**: sign in to Tailscale to open your NAS, computers and router from anywhere, without installing Tailscale on the Mac. Optional, added from the sidebar.
- **Router updates**: send nodes, policy groups and routing rules to OpenClash on an OpenWrt router. If the new configuration does not work, the old one is put back. Optional, added from the sidebar.
- **Local network gateway**: let devices without proxy settings, such as some game consoles and TVs, go online through this Mac with the same routing rules. You enter the gateway and DNS on the device by hand. Optional, added from the sidebar.
- **Backup and restore**: save subscriptions, rules, modules and settings to an encrypted file, for moving to another Mac or recovering your setup. Sapere can also back up to a folder of your choice every day or every week.

The interface is built with SwiftUI, and the core is the open-source [Concord](https://github.com/concord-net/concord).

## Screenshots

These screenshots, and the policy groups page above, use sample data.

**New route (新建分流)**: choose a website and where it should go, and see what will change before you save

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/route-dark.png">
  <img src="images/route-light.png" width="520" alt="New route panel, sending ChatGPT through nodes in the United States">
</picture>

**Routing rules (分流规则)**: see the service label, target policy and source of every rule

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/rules-dark.png">
  <img src="images/rules-light.png" alt="Routing rules page">
</picture>

**IP and stability (IP 与稳定性)**: compare the IP quality score, stability and latency of your nodes

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/quality-dark.png">
  <img src="images/quality-light.png" alt="IP and stability page">
</picture>

**Local network gateway (局域网网关)**: add a device, then enter the network settings shown here on it

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/gateway-dark.png">
  <img src="images/gateway-light.png" alt="Local network gateway page, with three devices set up and one waiting to connect">
</picture>

> So far, the gateway has only been used with one real device, an iPhone. It has not been tested with game consoles or TVs. It handles IPv4 only, so turn off IPv6 on your router first, or devices may bypass Sapere and connect directly. The devices you add lose their connection when the Mac is shut down or asleep, or when Sapere is closed.

## Requirements

- A Mac with Apple silicon (M series). Intel Macs are not supported at the moment
- macOS 15 or later

> So far, Sapere has only been tested and used on macOS 27. It can be installed on macOS 15 and 26, but has not been tested there. You are welcome to try it.

## Installation

1. Download the `.dmg` file from [Releases](../../releases), open it, and drag Sapere to the Applications folder.
2. Open Sapere. The app is not notarized by Apple, so macOS blocks it the first time. Go to System Settings → Privacy & Security and click Open Anyway.
3. Import your subscription or configuration file.

Please download Sapere from this repository only. Installers from other sources are not published by this project and may have been modified.

Later versions can be installed from Settings → Software Update (软件更新). Versions 1.0.2 and earlier have to be updated by hand once.

You are asked for an administrator password only by features that need system access, such as the system proxy, Tun and leak protection. It is used to authorize the change or install a helper.

## Uninstalling

Remove the system components before deleting the app. **Leak protection stays active after the app is closed or deleted.** If you simply move the app to the Trash, protected websites will remain unreachable.

1. To keep your data, first create a backup in Settings → Export and Backup (设置 → 导出与备份).
2. On the Leak Protection page (防泄漏保护), click Uninstall… (卸载…).
3. If you have used the local network gateway, first set the network settings of each device back to automatic. Otherwise they will stay offline.
4. Turn off the system proxy and Tun at the bottom of the sidebar, then click Uninstall Helper (卸载辅助程序) on the Network page (网络).
5. If you have used HTTPS decryption, remove the certificate on the Modules page (模块). If you sent it to other devices, delete it there as well.
6. If you have signed in to Tailscale, click Sign Out (退出登录) on the Tailscale page.
7. In Settings (设置), turn off Open at Login (开机启动). Quit Sapere, then move it from Applications to the Trash.
8. If you no longer need your data, delete `~/Library/Application Support/Sapere`. It contains node passwords and subscription links. Then run `defaults delete local.sapere.app` in Terminal to delete your settings, the networks used for automatic switching and the list of gateway devices. Automatic backups stay in the folder you chose.

Skip any component you never installed. If you have already deleted the app and protected websites are still unreachable, run this in Terminal:

```
sudo "/Library/Application Support/Sapere Guard/SapereGuard" uninstall
```

## Privacy and network connections

Sapere needs no account, contains no analytics, and does not send your configuration, logs or browsing history to the developer. All data is stored on your Mac.

Some features need to connect to external services:

| Feature | Services | Optional? |
|:---|:---|:---|
| DNS resolution | The system DNS, or the DNS servers set in your configuration and settings | Required |
| Subscriptions, rule sets and modules | The links you add | Contacted only after you add them. If all nodes of a subscription stop working, it is updated automatically. You can turn this off in Settings |
| Latency tests | Cloudflare, or the test address in your configuration | Can be run manually. The core also runs them regularly for url-test and fallback groups |
| Stability tests | Test addresses of Cloudflare, Google and Apple, some of them customizable | Optional. Run manually, or on a schedule if you turn it on |
| Exit IP and IP quality lookups | ipify, IPPure, ipapi.is, proxycheck.io, AbuseIPDB, Scamalytics | Optional. Each service can be turned off. AbuseIPDB and Scamalytics need your own API key |
| Tailscale | Tailscale's sign-in, coordination and relay servers, and the devices in your Tailscale network | Optional. Contacted only after you sign in |
| Router updates | The router you enter | Optional. Manual only |
| App updates | GitHub | Optional. Automatic updates are off by default |
| Core updates | GitHub | Optional. Automatic updates are off by default |
| Geo database updates | GitHub | Optional. Manual only |

- An IP quality lookup sends the IP address being checked to the services you have enabled.
- API keys are stored encrypted on your Mac and sent only to the service they belong to. Please follow each service's terms. For example, AbuseIPDB's free plan is for non-commercial use only.
- When you use Tailscale, its servers receive your account, devices and network addresses. Tailscale's own privacy policy applies.
- A router update sends your current configuration to your router, including node passwords. If the router's address does not start with `https://`, the password and configuration cross your local network unencrypted. The router password is stored encrypted on your Mac.
- Apps and website labels are identified on your Mac. Nothing is uploaded for this.
- When you add a gateway device, Sapere sends an empty packet to each address in your local network to list the devices that answer. The result is not uploaded.
- Traffic statistics record the apps and nodes you use. They stay on your Mac, cover this month and last month, and can be cleared at any time. The websites you visit are recorded only if you turn that on.
- Automatic switching recognizes a network by the addresses of its router. Location permission is needed only if you turn on Ask About Wi-Fi With the Same Name (遇到同名的 Wi-Fi 时问我), to read the Wi-Fi name. Sapere does not read your location.
- Modules can run scripts and may connect to other websites. Install only modules you trust.

## Licensing

| Component | License |
|:---|:---|
| The Sapere app and its two system helpers | Closed source, all rights reserved |
| Concord core | Open source, GPL-3.0-or-later. [Source code of this version](https://github.com/concord-net/concord/tree/v0.1.1%2B3), also attached to every release |
| Tailscale library (supplied with Concord) | Open source, BSD-3-Clause and others |
| Geo databases | Open data, CC BY-SA 4.0 and GPL-3.0 |
| libyaml | Open source, MIT |

Sapere is closed-source software. This repository contains only installers and documentation, not the app's source code. You may use Sapere free of charge, but you may not redistribute a modified version or release it under another name or icon.

Concord runs as a separate process and its source code is unmodified. The restrictions above do not apply to the open-source components, whose own licenses determine your rights. See [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt) for all sources and licenses.

This product includes GeoLite Data created by MaxMind, available from <https://www.maxmind.com>.

## Notices

- Sapere is not offered or promoted in mainland China.
- Follow the laws that apply to you and the rules of the networks and services you use.
- The software is provided as is, without warranty of any kind. Leak protection reduces the risk of leaks but cannot guarantee that none will occur.
- Sapere is not affiliated with Concord, Clash, Mihomo, Surge, Loon, Quantumult X, Stash, Tailscale, OpenWrt, OpenClash or any of the services mentioned above. Their names belong to their respective owners.

![](/assets/0fa694cac7582d73.svg)

# NetProxy

  **基于 sing-box 的跨平台透明代理工具**

  Android · Windows · Linux · Web

  [
    ![](/assets/a819cd53aa68d8b8.svg)
  ](https://github.com/NetProxy-Project/NetProxy/releases)
  [
    ![](/assets/f806b0116f18bb34.svg)
  ](https://github.com/NetProxy-Project/NetProxy/releases)
  ![](/assets/c31b0ef34ef98338.svg)

  [下载模块与管理器](https://github.com/NetProxy-Project/NetProxy/releases) ·
  [使用文档](https://www.netproxy.store/) ·
  [在线管理面板](https://www.netproxy.store/panel/) ·
  [管理器源码](https://github.com/NetProxy-Project/NetProxy/tree/main/src/manager) ·
  [Telegram](https://t.me/NetProxy_Magisk)

  中文 | [English](https://github.com/NetProxy-Project/NetProxy/blob/main/README_EN.md)

## 项目简介

NetProxy 是基于 sing-box 的跨平台透明代理工具，支持 Android、Windows、Linux 和 Web 面板。

## 界面预览

  ![](/assets/160aa88e5f83bde3.jpg)

## 主要功能

- **透明代理**：Android 支持 eBPF 和 TUN；Windows、Linux 使用 TUN。Android eBPF 也支持热点和 USB 共享网络。

- **节点与订阅**：导入节点链接、文本、Clash YAML 或 sing-box JSON，管理订阅筛选、请求头和自动更新。

- **策略组与测速**：切换节点、测试延迟，使用自动选择或自定义策略组。

- **分应用代理**：Android 支持黑名单、白名单和多用户应用。

- **配置与诊断**：编辑 sing-box 配置和代理规则，查看日志并导出诊断信息。

## 安装与开始使用

[隐私政策](https://www.netproxy.store/privacy)

### Windows 11 x64

从 [Releases](https://github.com/NetProxy-Project/NetProxy/releases) 下载 Windows x64 安装包。安装并打开 NetProxy，添加节点后即可启动代理。详见 [Windows 使用说明](https://github.com/NetProxy-Project/NetProxy/blob/main/src/manager/desktop/README.md)。

### Linux x64

Debian / Ubuntu 下载并安装 Linux x64 `.deb`，打开 NetProxy，添加节点后启动服务。详见[安装说明](https://www.netproxy.store/guide/installation)。

### Android

从 [Releases](https://github.com/NetProxy-Project/NetProxy/releases) 下载模块包，在 Magisk、KernelSU 或 APatch 中刷入。打开管理器，在“资源”中添加节点或订阅，再到“仪表盘”启动服务。详见[安装说明](https://www.netproxy.store/guide/installation)。

## 使用文档

内容
文档

安装与首次使用
[安装说明](https://www.netproxy.store/guide/installation) · [快速开始](https://www.netproxy.store/guide/quick-start)

节点、订阅与测速
[节点与订阅](https://www.netproxy.store/guide/nodes-subscriptions)

入站与网络设置
[入站配置](https://www.netproxy.store/config/inbound) · [Wi-Fi 自动策略](https://www.netproxy.store/guide/wifi-policy)

代理规则与配置
[配置参考](https://www.netproxy.store/config/singbox) · [策略组](https://www.netproxy.store/config/policy-groups)

故障排查
[常见问题](https://www.netproxy.store/guide/faq)

[更新日志](https://www.netproxy.store/changelog) · [隐私政策](https://www.netproxy.store/privacy)

## 奶屁伙伴

  [![](/assets/3e93656b086bc580.svg)](https://www.netproxy.store/mascot/dragon)
  [![](/assets/8b9b6b9e81bec72c.png)](https://www.netproxy.store/mascot/niang)

奶屁龙是通路工坊的开路员，奶屁娘是工坊主人。看看[工坊故事](https://www.netproxy.store/mascot/)和[表情包](https://www.netproxy.store/mascot/stickers)。

## 源码结构

```
VERSION                    全平台版本号
src/defaults/              默认配置与规则
src/packaging/             Android、Windows、Linux 安装包
src/netproxyd/              Go 后台服务
src/manager/shared/         多端共用的管理界面
src/manager/android/        Android 应用
src/manager/web/            Web 面板
src/manager/desktop/        Windows 与 Linux 应用
docs/                       使用文档站
tests/                      自动化测试

```

## 鸣谢

项目
用途

[reF1nd/sing-box](https://github.com/reF1nd/sing-box)
sing-box 核心与 eBPF 上游

也感谢 [Proxylink](https://github.com/Fanju6/Proxylink)、[CHIZI-0618/sing-box](https://github.com/CHIZI-0618/sing-box)、[Xray-core](https://github.com/XTLS/Xray-core)、[AndroidTProxyShell](https://github.com/CHIZI-0618/AndroidTProxyShell)、[IPSET_LKM](https://github.com/TanakaLun/IPSET_LKM) 与 [KsuWebUIStandalone](https://github.com/KOWX712/KsuWebUIStandalone) 曾为早期版本提供核心能力或实现参考。

## 交流与贡献

- [Telegram 群组](https://t.me/NetProxy_Magisk)

- [提交 Issue](https://github.com/NetProxy-Project/NetProxy/issues)

- [提交 Pull Request](https://github.com/NetProxy-Project/NetProxy/pulls)

## 许可证

[GPL-3.0 License](https://github.com/NetProxy-Project/NetProxy/blob/main/LICENSE)

## Star

[Star History Chart](https://star-history.dera.page/#NetProxy-Project/NetProxy&type=date&legend=top-left)

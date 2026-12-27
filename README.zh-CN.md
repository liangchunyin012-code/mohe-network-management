<p align="center"><a href="https://www.mohenet.com/zh/"><img src="https://www.mohenet.com/flagship-r70-ui/flagship-mark.svg" alt="MOHE 魔盒" width="76"></a></p>
<h1 align="center">MOHE 魔盒 · 网络管理</h1>
<p align="center"><strong>不同工作，各有各的网络出口。</strong><br>让网络流向，由你掌控。</p>
<p align="center">
  <a href="https://www.mohenet.com/zh/download-info/"><strong>官网下载及镜像</strong></a> ·
  <a href="https://github.com/liangchunyin012-code/mohe-network-management/releases/tag/v1.0.0-seq23"><strong>GitHub 正式发行</strong></a> ·
  <a href="https://www.mohenet.com/zh/">官方网站</a> ·
  <a href="README.md">English</a>
</p>
<p align="center">Windows 10/11 x64 · 免费版 · 自有节点管理</p>

<p align="center"><a href="https://www.mohenet.com/product-100/zh-homeSection.webp"><img src="https://www.mohenet.com/product-100/zh-homeSection.webp" alt="MOHE 魔盒网络总览界面预览" width="820"></a></p>
<p align="center"><sub>以下为客户端源码渲染的示例界面，使用示例数据，非 Windows 实机截图。</sub></p>

## MOHE 魔盒网络管理是什么？

**MOHE 魔盒 · 网络管理（MOHE Network Management）**是一款 Windows 10/11 x64 桌面网络管理软件，帮助用户管理自己已有、合法授权的网络连接。官方网站是 [mohenet.com](https://www.mohenet.com/zh/)。它不是手机 Wi-Fi 信号检测工具，不提供 VPN 订阅，也不销售网络代理节点。

按实际需求选择教程：

- [怎样让指定 Windows 软件单独选择网络出口](https://www.mohenet.com/zh/solutions/windows-app-routing/)。
- [怎样建立独立 Chrome、Edge 浏览器工作环境并选择网络出口](https://www.mohenet.com/zh/solutions/browser-workspaces/)。
- [怎样使用兼容 OpenWrt 路由器管理不同 Wi-Fi 网络的出口](https://www.mohenet.com/zh/solutions/openwrt-wifi-routing/)。
- [Windows 应用代理工具如何选择：功能与适用场景对比](https://www.mohenet.com/zh/solutions/windows-proxy-comparison/)。

免费版支持两个应用分流，不限制节点数量；路由器分流须确认 OpenWrt 硬件与固件兼容。魔盒商业客户端本身并非开源，第三方组件对应源码及许可证见正式发行文件。

## 直接下载魔盒 1.0.0 Windows 版

<div align="center">

| | |
|:--|:--|
| **[免费下载简体中文版 ↗](https://github.com/liangchunyin012-code/mohe-network-management/releases/download/v1.0.0-seq23/MOHE_Setup_Asia_x64.exe)** | **[Download English installer ↗](https://github.com/liangchunyin012-code/mohe-network-management/releases/download/v1.0.0-seq23/MOHE_Setup_Global_x64.exe)** |
| Windows 10/11 x64 · 52.4 MiB | Windows 10/11 x64 · 52.4 MiB |

**[查看完整发行与校验文件](https://github.com/liangchunyin012-code/mohe-network-management/releases/tag/v1.0.0-seq23)** · [官网及香港下载镜像](https://www.mohenet.com/zh/download-info/)

</div>

### 不用懂专业术语，三步免费试用

1. 选择语言下载安装包，按安装向导提示安装。
2. 打开魔盒，添加你已有的合法授权网络连接。
3. 选择应用、分配网络出口、开启分流，再检查每个应用实际连接。免费版无需购买会员即可分流两个应用。

[快速上手](QUICKSTART.zh-CN.md) · [帮助与故障排查](https://www.mohenet.com/zh/help/)

需要核对安装包完整性？下载 [SHA256SUMS.txt](https://github.com/liangchunyin012-code/mohe-network-management/releases/download/v1.0.0-seq23/SHA256SUMS.txt)，在 PowerShell 运行 `Get-FileHash .\MOHE_Setup_Asia_x64.exe -Algorithm SHA256`，与文件中对应的哈希比对。更新签名文件是发布方签名元数据，不是 Windows Authenticode 证书。

发行同时提供 [Mihomo 对应源码](https://github.com/liangchunyin012-code/mohe-network-management/releases/download/v1.0.0-seq23/Mihomo_Source.zip) 和 [第三方许可证](https://github.com/liangchunyin012-code/mohe-network-management/releases/download/v1.0.0-seq23/MOHE_1_0_0_Licenses.zip)；魔盒商业应用本身并非开源软件。

## 三大功能，一个网络工作台

### 01 · 应用分流

给指定 Windows 软件选择独立网络出口，其他流量保持所需的默认网络策略。无需把全电脑软件都切到同一条线路。

<p align="center"><a href="https://www.mohenet.com/product-100/zh-appsSection.webp"><img src="https://www.mohenet.com/product-100/zh-appsSection.webp" alt="MOHE 魔盒应用分流界面预览" width="820"></a></p>

[查看应用分流教程 →](https://www.mohenet.com/zh/solutions/windows-app-routing/)

### 02 · 浏览器多开

为 Chrome、Edge 建立独立浏览器工作环境，分开工作与个人浏览，并按需要选择网络出口。

<p align="center"><a href="https://www.mohenet.com/product-100/zh-roomsSection16.webp"><img src="https://www.mohenet.com/product-100/zh-roomsSection16.webp" alt="MOHE 魔盒浏览器多开界面预览" width="820"></a></p>

[查看浏览器多开教程 →](https://www.mohenet.com/zh/solutions/browser-workspaces/)

### 03 · 一键 Wi-Fi 分流

借助兼容的 OpenWrt 路由器管理独立 Wi-Fi，并设置各自网络出口。使用前请检查路由器型号、固件及组件兼容性。

<p align="center"><a href="https://www.mohenet.com/product-100/zh-wifiSection16.webp"><img src="https://www.mohenet.com/product-100/zh-wifiSection16.webp" alt="MOHE 魔盒 Wi-Fi 分流界面预览" width="820"></a></p>

[查看一键 Wi-Fi 分流和兼容性说明 →](https://www.mohenet.com/zh/solutions/openwrt-wifi-routing/)

## 三步开始免费体验

| 步骤 | 操作 |
| --- | --- |
| 1 | [从 GitHub 直接下载](https://github.com/liangchunyin012-code/mohe-network-management/releases/download/v1.0.0-seq23/MOHE_Setup_Asia_x64.exe)，或使用[官网镜像](https://www.mohenet.com/zh/download-info/)。 |
| 2 | 安装并启动魔盒，导入自有的兼容节点。 |
| 3 | 选择应用、分配出口、开启分流，再核对连接状态。 |

Free 版支持最多两个应用分流，不限制节点数量。最新付费会员详情以官网为准。[三个场景快速上手 →](QUICKSTART.zh-CN.md)

## 更多教程与支持

- [Windows 应用代理工具对比](https://www.mohenet.com/zh/solutions/windows-proxy-comparison/)
- [AI 开发网络工作流](https://www.mohenet.com/zh/solutions/ai-development-network/)（使用服务须符合平台授权范围）
- [技术说明](https://www.mohenet.com/zh/technical/)
- [帮助中心及故障排查](https://www.mohenet.com/zh/help/)

魔盒管理自有兼容节点和订阅，不销售代理节点，不保证第三方平台访问。部分复杂应用及路由器需要额外兼容验证。求助时请勿公开密码、节点地址或订阅链接。

## 授权说明

MOHE 魔盒为商业软件。第三方组件保留各自许可证，以正式发行包版权和授权声明为准。本仓库用于公开产品文档，不包含魔盒私有源码。

<p align="center"><strong><a href="https://www.mohenet.com/zh/download-info/">立即免费体验 Windows 版 →</a></strong></p>

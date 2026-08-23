# 安装

QQ空间导出助手提供两种安装方式：**在线安装**（从浏览器商店一键添加，推荐）与**离线安装**（下载离线包手动加载，适用于商店不可用、想抢先体验新版本等场景）。

## 一、在线安装（Chrome / Edge）

在对应浏览器的官方商店中打开下方地址，点击「添加至浏览器 / 获取」即可完成安装：

| 渠道 | 适用浏览器 | 安装地址 |
| --- | --- | --- |
| Chrome 应用商店 | Chrome | <https://chrome.google.com/webstore/detail/aofadimegphfgllgjblddapiaojbglhf> |
| Edge 加载项 | Edge | <https://microsoftedge.microsoft.com/addons/detail/djfalpkpjgpkfnkfmnegbalnicdoljcn> |
| 360 应用市场 | 360 安全浏览器 | <https://ext.chrome.360.cn/webstore/detail/dboplopmhoafmbcbmcecapkmcodhcegh> |
| Firefox 扩展商店 | Firefox | <https://addons.mozilla.org/zh-CN/firefox/addon/qzone-export/> |

> 安装后扩展图标会出现在浏览器工具栏。若未显示，可在扩展管理页将其「固定」到工具栏。

## 二、Firefox 安装

Firefox 版现已在 Firefox 扩展商店（AMO）正式上架，推荐通过商店在线安装（地址见上方在线安装表）：

1. 打开上方「Firefox 扩展商店」地址；
2. 点击「添加到 Firefox」，按提示确认即可完成安装。

> 若商店不可用、或想抢先体验新版本，也可离线安装：前往项目 [Releases](https://github.com/ShunCai/QZoneExport/releases) 下载 Firefox 构建产物，解压后在 `about:debugging` →「此 Firefox」→「临时加载附加组件」选择 `manifest.json` 即可。

## 三、离线安装（Chrome / Edge）

当商店不可用、想抢先体验新版本、或所在网络无法访问商店时，可下载离线包手动加载。

### 1. 获取离线包

前往项目发布页下载最新版本的扩展压缩包：<https://github.com/ShunCai/QZoneExport/releases>

解压后会得到一个包含 `manifest.json` 的文件夹。

### 2. 加载已解压的扩展

1. 打开扩展管理页：
   - Chrome：`chrome://extensions`
   - Edge：`edge://extensions`
2. 右上角开启「**开发者模式**」。
3. 点击「**加载已解压的扩展程序**」，选择刚解压出来的文件夹。
4. 扩展图标出现在工具栏后即安装完成。

> 离线安装的版本在浏览器每次启动时可能提示「未从商店安装的扩展」，属正常现象；在扩展管理页保持启用即可。

## 验证安装

1. 打开并登录 [QQ空间](https://qzone.qq.com/)。
2. 点击工具栏的扩展图标，应弹出备份引导 / 确认弹窗（首次使用会触发新手引导）。
3. 若图标点击无反应，请确认扩展已启用、未被禁用；如仍异常，见 [常见问题](Question)。

## 官方与反馈渠道

- 项目与离线包：<https://github.com/ShunCai/QZoneExport>
- 问题反馈：GitHub Issues、对应商店的评价区
- QQ 交流群：**959828088**（快速反应渠道，也可用于「防丢失」）

> ⚠️ 请仅从 **官方与商店地址** 安装本助手；从任何第三方地址安装，后果自负。助手开源免费，请勿从第三方购买及倒卖。
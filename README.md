# X 统一助手 Lite

一个免费、可独立安装的 Chrome / Edge 扩展，提供帖子浏览流速和草稿中译英。

## 安装

1. 从 [GitHub Releases](https://github.com/bljping1/x-unified-assistant-lite/releases) 下载 `x-unified-assistant-lite-v1.0.8.zip` 并解压。也可以下载源码并使用其中的 `extension` 目录。
2. 打开 Chrome 的 `chrome://extensions` 或 Edge 的 `edge://extensions`，开启开发者模式。
3. 点击「加载已解压的扩展程序」，选择直接包含 `manifest.json` 的 `extension` 目录。
4. 刷新 X 页面。将鼠标悬停在流速徽章上，或用 Tab 键聚焦徽章，可查看计算说明。升级时用新版文件覆盖原来加载的 `extension` 目录，再到扩展管理页点击「重新加载」。

## 草稿中译英

在 X 发帖或回复时，点输入框下方、原生工具栏上方独立一行的「中译英」。引用、串帖和私信也支持。英文会替换整段草稿，可以继续编辑，也可点击「恢复中文」。发布或发送由你确认。

安装包自带离线翻译模型，支持简繁中文。翻译在设备上运行，无需账号或 API Key。

## 浏览流速怎么计算

- 用页面上的累计浏览量除以发布至今的小时数。页面使用缩写时，结果会受显示精度影响。
- 每小时达到 1,000 次显示「飙升」，达到 10,000 次显示「爆热」。这些分档衡量发布至今的平均值。
- 发布不足一分钟时显示「刚发布」。帖子缺少可识别的发布时间或浏览量时，跳过该帖。

扩展只在 `x.com` 和 `twitter.com` 运行。流速读取页面已显示的数据，中译英使用随安装包分发的模型。扩展不会收集、保存或上传浏览和账号数据，也不会上传草稿。

## 开发

```sh
node --test tests/*.test.mjs
```

从 **v1.0.6** 起，Lite 与完整版同步版本号和中译英功能。

## 许可

本仓采用 [MIT License](LICENSE)。流速公式、显示格式和默认阈值参考了 [X Viral Monitor 1.18.14](https://github.com/Icy-Cat/x-viral-monitor/tree/5788d9c529e91a309d1d08d2efc30174353d1f36)，原始 [MIT 许可声明](extension/licenses/THIRD-PARTY-MIT.txt) 随源码及安装包分发。

离线翻译的模型、运行库与字典按各自许可证分发，详见[第三方翻译组件](extension/translation/THIRD-PARTY.md)。

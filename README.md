# X 统一助手 Lite

一个免费、可独立安装的 Chrome / Edge 扩展。在 X 帖子的作者下方显示自发布以来的平均每小时浏览量，例如 **流速 860/h**。

## 安装

1. 从 [GitHub Releases](https://github.com/bljping1/x-unified-assistant-lite/releases) 下载 `x-unified-assistant-lite-v0.1.0.zip` 并解压。也可以下载源码并使用其中的 `extension` 目录。
2. 打开 Chrome 的 `chrome://extensions` 或 Edge 的 `edge://extensions`，开启开发者模式。
3. 点击「加载已解压的扩展程序」，选择直接包含 `manifest.json` 的 `extension` 目录。
4. 刷新 X 页面。将鼠标悬停在流速徽章上，或用 Tab 键聚焦徽章，可查看计算说明。

## 浏览流速怎么计算

- 用页面上的累计浏览量除以发布至今的小时数。页面使用缩写时，结果会受显示精度影响。
- 每小时达到 1,000 次显示「飙升」，达到 10,000 次显示「爆热」。这些分档衡量发布至今的平均值。
- 发布不足一分钟时显示「刚发布」。帖子缺少可识别的发布时间或浏览量时，跳过该帖。

扩展只在 `x.com` 和 `twitter.com` 运行，读取网页已有的数据。扩展本身不会额外发起网络请求，也不会收集、保存或上传浏览和账号数据。

## 开发

```sh
node --test tests/post-speed.test.mjs
```

本仓的首个版本为 **v0.1.0**，源自 X 统一助手 **v1.0.5** 中的帖子浏览流速模块。

## 许可

本仓采用 [MIT License](LICENSE)。流速公式、显示格式和默认阈值参考了 [X Viral Monitor 1.18.14](https://github.com/Icy-Cat/x-viral-monitor/tree/5788d9c529e91a309d1d08d2efc30174353d1f36)，原始 [MIT 许可声明](extension/licenses/THIRD-PARTY-MIT.txt) 随源码及安装包分发。

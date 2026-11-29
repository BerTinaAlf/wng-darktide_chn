# 暗潮：夺回 · Foundry VTT 简体中文汉化

适配 Foundry VTT 14、Wrath & Glory 8.2.0、暗潮原模组 `wng-darktide` 7.0.1 和 Babele 2.9.1。

## 安装

在 Foundry 设置页打开「附加模组 → 安装模组」，将下方链接粘贴到 Manifest URL。

```text
https://github.com/BerTinaAlf/wng-darktide_chn/releases/latest/download/module.json
```

也可以从 [GitHub Releases](https://github.com/BerTinaAlf/wng-darktide_chn/releases/latest) 下载 `wng-darktide_chn.zip`，解压后将文件夹放入 Foundry 用户数据目录的 `Data/modules`。

发布新版时，提高 `module.json` 中的 `version`，创建对应的 GitHub Release，并上传 `module.json` 和 `wng-darktide_chn.zip`。

## 启用

1. 进入 Wrath & Glory 世界，在「管理模组」中启用暗潮原模组、Babele 及 **Translation: 中文 [暗潮：夺回]**。Babele 依赖 libWrapper。
2. 将客户端语言设为「中文」（`cn`），重新载入世界。由 GM 先进入一次，让 Babele 将译文文件列表提供给玩家客户端。
3. 在资料包侧栏打开「暗潮：夺回」，从中文资料包浏览或导入所需文档。已有的世界文档是此前导入的独立副本。

如果日志或角色卡引用了 `wng-core` 的文档或图片，也要启用对应的 Wrath & Glory 核心规则书模组。

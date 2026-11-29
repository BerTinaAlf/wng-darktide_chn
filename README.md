# 暗潮：夺回 · Foundry VTT 简体中文汉化

适配 Foundry VTT 14、Wrath & Glory 8.2.0、暗潮原模组 `wng-darktide` 7.0.1 和 Babele 2.9.1。

## 安装

在 Foundry 设置页打开「附加模组 → 安装模组」，将下方链接粘贴到 Manifest URL。

```text
https://github.com/BerTinaAlf/wng-darktide_chn/releases/latest/download/module.json
```

也可以从 [GitHub Releases](https://github.com/BerTinaAlf/wng-darktide_chn/releases) 下载 `wng-darktide_chn.zip`，解压后把 `wng-darktide_chn` 文件夹放入 Foundry 用户数据目录的 `Data/modules`。

## 启用

1. 进入 Wrath & Glory 世界，在「管理模组」中启用暗潮原模组、Babele 及 **Translation: 中文 [暗潮：夺回]**。Babele 依赖 libWrapper。
2. 将客户端语言设为「中文」（`cn`），重新载入世界。由 GM 先进入一次，让 Babele 将译文文件列表提供给玩家客户端。
3. 在资料包侧栏打开「暗潮：夺回」，从中文资料包浏览或导入所需文档。已有的世界文档是此前导入的独立副本。

如果日志或角色卡引用了 `wng-core` 的文档或图片，也要启用对应的 Wrath & Glory 核心规则书模组。

## 译文和覆盖范围

- 7 本冒险日志，合计 33 页。
- 18 个角色，含角色备注、内嵌物品及效果名称。
- 79 件物品，含系统描述与效果名称。
- 15 张随机表，合计 132 条结果。
- 1 个场景，含场景名、楼层名与地图批注。

冒险正文和名称优先使用《暗潮：夺回》朝凤宋重排版对应的译文数据。Foundry 新增的说明、能力与物品描述按资料包原文补译。系统规则术语参照现有《怒火与荣耀》汉化。角色表中用作规则判定的关键词保留英文标识，说明使用中文。电子游戏角色导入器的界面和外部服务返回文本沿用原模组语言。

译文按原资料包与文档 ID 维护，位于 `translation/cn`。Babele 在中文客户端加载译文，资料包使用原模组的图片和数据。

## 验证

使用本机 Babele 2.9.1 的翻译引擎对五个原资料包执行离线加载，核对了文档名称、日志页、角色备注和物品说明、随机表结果、场景批注，以及对应的文档 ID、随机表骰式和场景墙体。交互界面与电子游戏角色导入流程尚待在实际世界中验证。

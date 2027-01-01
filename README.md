# BBPTranslations

Baldi's Basics Plus（简称 BB+）及其模组的汉化翻译文件。

> Translation files for Baldi's Basics Plus and its mods.

## 目录

- `MOD/`：整合好的 BB+ 汉化模组（`com.baymaxawa.bbpc`），可直接合并进游戏
- `pack/`：按模组拆分的翻译包，内容与 `MOD/` 基本一致，可只取需要的部分

```text
BALDI_Data/StreamingAssets/Modded/com.baymaxawa.bbpc/
├── Language/<语言>/         文本：SChinese 简中、TChinese 繁中、English 英文
├── PosterFiles/SChinese/    海报文字布局（textKey 关联文本）
├── Textures/<语言>/         汉化贴图
├── Data/<语言>/Credits.json 制作人员名单
├── EditorData/              关卡编辑器数据（非翻译文本）
└── ch2                      UnityFS 资源包（二进制，勿手动修改）
```

`pack/` 中各目录对应的模组：`BBPC`（汉化模组本体与游戏文本）、`CarnivalPack`、`LevelEditor`、`MicroEvents`、`Modifiers`、`MPC`、`NULLStyle`、`PineDebug`、`QOP`。BBX 与 NewDecorationsPlus（`ND_Subtitles.json`）的翻译目前只在 `MOD/` 里。

## 使用

1. 本仓库只有汉化资源，不含游戏本体与模组程序；请先安装对应版本的 BB+ 及所需模组
2. 把 `MOD/`（或 `pack/<模组>/`）里的 `BALDI_Data` 合并进游戏目录，覆盖前先备份
3. 在游戏内切换为简体 / 繁体中文即可

## 参与翻译

- 文本位于 `Language/<语言>/*.json`，格式为 `{"items":[{"key":"...","value":"..."}]}`；只改 `value`，不改 `key`
- `"value": "COMMENT"` 为注释占位，保持原样；保留 `<b>`、`<color=...>`、`{0}`、`\n` 等标记与占位符
- 保持文件为合法 UTF-8 JSON；`EditorData/` 中带尾逗号的写法是游戏原生数据，不是翻译文件
- 贴图在 `Textures/<语言>/` 下同名替换
- 修改 `MOD/` 时如涉及 `pack/`，请一并同步；欢迎提 Pull Request

## 许可

[MIT + No Capture License (MITNC-1.1)](LICENSE)（SPDX：`LicenseRef-MITNC-1.1`，Source-Available，非 OSI 开源）。使用或分发前请阅读全文；游戏本体与各模组版权归原作者所有。

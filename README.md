# 剪映分段草稿工具包（JianyingCutTools）

配套 Quicker 动作：**剪映：按剪辑单生成分段草稿** 的公开下载源与版本信息。

## 最新版本

- Release：https://github.com/chengpeng2026/jianying-cut-tools/releases/latest
- 资产：`JianyingCutTools.zip`（约 90MB，Windows x64）
- 版本清单：[`version.json`](version.json)

## 包里有什么

- `runtime/python`：Python 3.12.10 便携版 + pymediainfo / imageio / uiautomation / pillow / numpy
- `runtime/node.exe`：Node 24.19（用于官方剪映 MCP 打开新草稿）
- `build_draft.py`、`build_draft_full.py`、`open_draft_mcp.mjs`、`pyJianYingDraft-main`、`jianying-mcp-package`
- `version.txt`、`安装.bat`、`使用说明.txt`

不含任何商品素材、剪辑单或账号数据。

## 自动更新

动作每次运行会请求：

`https://api.github.com/repos/chengpeng2026/jianying-cut-tools/releases/latest`

把 `tag_name` 与本地 `%LOCALAPPDATA%\JianyingCutTools\version.txt` 比较；不同则下载 `JianyingCutTools.zip`（校验 sha256）并解压覆盖到 `%LOCALAPPDATA%\JianyingCutTools`，然后继续生成草稿。需要电脑能访问 api.github.com 和 github.com 下载域名。

## 手动安装

解压 `JianyingCutTools.zip` 后双击 `安装.bat`，会把整个文件夹复制到 `%LOCALAPPDATA%\JianyingCutTools`。

## 发布新版本（维护）

1. 更新 `portable\JianyingCutTools` 里的脚本/运行时，把 `version.txt` 改成新 tag（如 `v1.0.1`）。
2. 重新打 zip，计算 sha256。
3. 建新的 Release（tag 与 version.txt 一致），上传 `JianyingCutTools.zip`，同步更新本仓 `version.json`。

## v1.1.2（2026-12-26）

- `build_draft.py` / `build_draft_full.py` 同步 v3.29 `pips[]` 画中画独立轨（固定静音，可跨主轨切点）。
- 同步 v3.31 `voiceovers[]` 独立配音轨：同商品官方主播声可配到官模/画面；被配音覆盖的主轨镜头自动静音（volume=0）；target 须整段对齐主轨镜头边界；需要 PATH 中有 `ffmpeg` 抽音频到 WAV（缓存到素材文件夹 `剪辑单素材/_自动生成/配音音频/`）。
- 其余（五字体库 / 自动主标 / 0.1s 音频 fade）保持。

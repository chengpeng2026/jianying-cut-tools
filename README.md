# 剪映分段草稿工具包（JianyingCutTools）

配套 Quicker 动作：**剪映：按剪辑单生成分段草稿** 的公开下载源与版本信息。

## 最新版本

- Release：https://github.com/chengpeng2026/jianying-cut-tools/releases/latest
- 资产：`JianyingCutTools.zip`（约 90MB，Windows x64）
- 版本清单：[`version.json`](version.json)

## 包里有什么

- `runtime/python`：Python 3.12.10 便携版 + pymediainfo / imageio / uiautomation / pillow / numpy
- `runtime/node.exe`：Node 24.19（用于官方剪映 MCP 打开新草稿）
- `build_draft.py`、`open_draft_mcp.mjs`、`pyJianYingDraft-main`、`jianying-mcp-package`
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
# Gamefolio

Gamefolio 是一款在 Windows 本地运行的作品库与游戏评测工具。你可以整理本体与 DLC，记录每次评测，在标准榜和综合榜中查看分数和细项。

## 下载 Gamefolio v1.1.2

- [下载安装包 · Windows x64](https://github.com/PLq1la/Gamefolio/releases/download/v1.1.2/Gamefolio-Setup-1.1.2-win-x64.exe)
- [下载 SHA-256 校验文件](https://github.com/PLq1la/Gamefolio/releases/download/v1.1.2/SHA256SUMS-1.1.2.txt)
- [本版更新说明](https://github.com/PLq1la/Gamefolio/releases/tag/v1.1.2) · [历史版本](https://github.com/PLq1la/Gamefolio/releases)

请使用 Windows 10 1809 或更新版本的 x64 系统，并安装 Microsoft Edge WebView2 运行时。安装包已包含 .NET 运行时。目前程序和安装包均未签名，Windows 可能提示未知发布者。请核对下载来源和 SHA-256。

## 界面设置

在「设置 → 界面强调色」中选择常用色或输入 HEX 色值。切换胶片主题或深浅模式时，强调色会保留。作品库背景使用本地作品封面，选择「精简」或「关闭」动效可让封面墙保持静止。

## 安装与更新

首次使用时运行安装包，按照简体中文向导安装。默认创建桌面快捷方式，安装完成后可直接启动。

从 v1.0.0、v1.0.1、v1.1.0 或 v1.1.1 更新时，请在原 Windows 账户下保存评测并退出程序，再运行新版安装包。安装器会沿用原安装目录，无需先卸载。同一版本可选修复安装。

## 本地资料

作品、评测、偏好和本地媒体保存在当前 Windows 账户的 `%LOCALAPPDATA%\Gamefolio`。更新或修复前，安装器会将已有数据库的一致性快照保存到该目录的 `backups\before-update`，校验失败会停止安装。卸载默认保留本地资料，同一账户重装后可继续使用。

自动快照只包含数据库。换电脑、重装系统或需要备份图片时，请先在「设置 → 本地数据」中导出包含本地媒体的完整备份。

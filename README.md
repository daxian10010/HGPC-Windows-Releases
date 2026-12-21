# HGTV Windows 下载与更新（仅发布物）

本仓库是 HGTV Windows 客户端的**公开下载与更新仓库**，只保存已构建的安装包、SHA-256 校验文件与更新清单，**不包含源代码**。

- 下载：在 Releases 中获取 `windows-vX.Y.Z`（附件 `HGTV-windows-flutter-x64-<版本>.zip` 与 `SHA256SUMS.txt`）
- 自动更新：客户端「设置 → 在线更新」自动请求本仓库的 `updates/latest.json`；GitHub 直连不通时使用 gh-proxy 等备用镜像
- 清单直链：<https://raw.githubusercontent.com/daxian10010/HGTV-Windows-Releases/main/updates/latest.json>

## 激活与购买
- 启动需要有效授权 Key；首次激活二选一：绑定本机设备 / 绑定红果账号（管理员可解绑）；之后每 5 分钟校验。
- 购买页面：<https://api.user575.top/>（1 小时 ¥1 / 1 个月 ¥30 / 永久 ¥99，时长从首次激活起算）。
- 付款方式：订单页显示对应套餐的微信收款码；**付款时必须在微信付款备注中填写手机号**，管理员核对到账后确认并发 Key，订单页/客户端会自动显示 Key。
- 管理后台：<https://api.user575.top/admin>。

## 许可证与源码
本项目基于 **GPL-3.0** 发布（上游：<https://github.com/wuzuo/HGTV>）。本仓库不含源码；依据 GPL-3.0，任何获取本程序副本的人均有权向管理员索取对应版本的完整源码（包括上游代码与本项目的全部修改和新增代码）。请通过购买页或管理员联系并提供版本号（tag），将以源码压缩包或私有源码仓库只读访问的方式免费提供。

## 说明
本仓库仅用于发布与更新。每次发布附带 SHA-256 校验（`SHA256SUMS.txt` 与 `updates/latest.json`）。

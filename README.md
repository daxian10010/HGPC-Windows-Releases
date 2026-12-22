# HGPC Windows 红果短剧电脑端无广告（同步官方账号；下载与更新，仅发布物）

**关键词：** 红果短剧、红果电脑端、红果 PC 端、电脑端无广告、无广告播放、同步官方账号、官方账号同步、Windows 客户端、桌面版、HGPC。

本仓库是 HGPC Windows 客户端的**公开下载与更新仓库**，只保存已构建的安装包、SHA-256 校验文件与更新清单，**不包含源代码**。

- 下载：在 Releases 中获取 `windows-vX.Y.Z`（附件 `HGPC-windows-flutter-x64-<版本>.zip` 与 `SHA256SUMS.txt`）
- 自动更新：客户端「设置 → 在线更新」自动请求本仓库的 `updates/latest.json`；GitHub 直连不通时使用 gh-proxy 等备用镜像
- 0.1.74：修复播放视频时接口返回空响应——设备注册后补充官方 `app_alert_check` 激活（`log.snssdk.com` → `is.snssdk.com` → `security.snssdk.com` 回退），Go 辅助组件的激活域名同步回退；App 短信/MFA 登录同时保存并携带 `x-tt-token`。
- 0.1.73：短信登录遇到平台“额外身份验证”时，按官方流程展示接收号码与短信内容，用户用登录手机号的系统短信应用发送后点击“我已发送，完成验证”，客户端查询上行短信并携带 MFA 参数重发 `sms_login` 完成登录。
- 0.1.72：修复扫码登录后设备注册域名被 DNS/网络拦截导致的 PKIX 证书错误和二维码误报失效（设备注册改用 `is.snssdk.com` / `log.snssdk.com` 并自动回退）；短信登录恢复并修正 App passport 协议（XOR 表单 + 完整设备参数，直接 `sms_login`，优先避免官网滑块），失败回退官网通道；已注册 Key 且设备名额未满（或本机已绑定）的红果账号，扫码/短信登录后可直接自动激活，无需重新输入 Key；绑定前会显示当前已绑定/剩余设备数并确认。
- 0.1.71 修复 Windows 0.1.70 及更早版本在英文/中文目录均可能出现的 `0xc0000374`（`ntdll.dll` 堆损坏）崩溃（Flutter 3.50 Windows ANGLE/D3D11 多线程竞争，flutter#196618/#197238）；升级到包含完整 ANGLE 修复的 Flutter beta 3.52.0-0.2.pre，并移除中文路径启动拦截，中文目录可直接启动。
- 旧版升级：0.1.70 起程序/目录/更新器/仓库更名为 HGPC；0.1.69 及更早版本的自动更新不兼容新包结构，请手动下载一次 `HGPC-windows-flutter-x64-0.1.74.zip` 完整包；本地 `%APPDATA%\HGTV` 数据会自动迁移到 HGPC。
- 清单直链：<https://raw.githubusercontent.com/daxian10010/HGPC-Windows-Releases/main/updates/latest.json>

## 许可证与源码
本项目基于 **GPL-3.0** 发布。本仓库不含源码；依据 GPL-3.0，任何获取本程序副本的人均有权向管理员索取对应版本的完整源码（包括本项目的全部修改和新增代码）。请通过管理员联系并提供版本号（tag），将以源码压缩包或私有源码仓库只读访问的方式免费提供。

## 说明
本仓库仅用于发布与更新。每次发布附带 SHA-256 校验（`SHA256SUMS.txt` 与 `updates/latest.json`）。

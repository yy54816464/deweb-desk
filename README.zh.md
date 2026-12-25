# DeWeb Desk

DeWeb Desk 是 TapeOut 生态的链上桌面，本仓库收录最新 Android、Windows PC 与 Web Desk 三端源码快照。

## 目录

- `android/` — Android 壳，**Android 443**（`versionCode 443`，`com.deweb.shell`）：钱包命名空间隔离、快捷站点、多窗口与链上 Web Desk 流程。
- `pc/` — Windows PC Shell，**0.1.18**（WPF + WebView2）：钱包请求生命周期、OKX 外链处理、站点窗口隔离与更新工具。
- `web/` — Web Desk，构建 **4EBD7464**（`499,972` 字节）：会话隔离的加密云同步、LWW 配置/文件夹/壁纸、安全响应头与回归测试。

## TapeOut

DeWeb Desk 为 **TapeOut** 链上生态而生。Web Desk 内置 TapeOut 官方协议（`https://tapeout.net/`）与 TapeOut 应用导航（`https://tapeout.link/`）。

## 源码来源

- Android：`https://github.com/yy54816464/deweb-desktop-android`（main `d85b6ae`）
- PC：`https://github.com/yy54816464/deweb-desktop-pc`（main `b72e0ae`）
- Web：`https://github.com/yy54816464/deweb-desktop-web`（main `c1bbe5d`）

## 许可证

MIT。见 `LICENSE`；各子目录保留各自的 `LICENSE`、第三方声明与许可证文件。

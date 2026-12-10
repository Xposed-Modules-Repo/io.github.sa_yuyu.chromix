# chromix

chromix 是适用于 Android 版 Google Chrome 的 LSPosed 模块。可以在浏览器里安装用户脚本、管理广告过滤规则、选择下载器和调整网络隐私设置。

## 安装与作用域

1. 从 [Releases](https://github.com/Xposed-Modules-Repo/io.github.sa_yuyu.chromix/releases/latest) 下载正式版 APK。设备需要 Android 9 或更新版本、arm64-v8a 和支持 API 102 的 LSPosed。
2. 在 LSPosed 管理器中启用 chromix，勾选你实际使用的浏览器。可以同时选择多个渠道。

   | 渠道 | 作用域包名 | 已验证版本 |
   | --- | --- | --- |
   | Chrome 稳定版 | `com.android.chrome` | 158.0.8127.107 |
   | Chrome Beta | `com.chrome.beta` | 160.0.8195.35 |
   | Chrome Dev | `com.chrome.dev` | 161.0.8207.0 |

3. 强行停止并重新打开已勾选的浏览器。在 Chrome 的 **⋮ → 设置 → chromix** 中配置模块。当前网页的用户脚本和广告拦截快捷操作也可以从网页菜单进入。

## 功能

- **用户脚本**：从脚本站点打开 `.user.js` 链接预览并安装，也可以导入本地文件、编辑脚本或按站点启停。支持常用 GM API、早期注入及 iframe。
- **广告拦截**：基于 adblock-rust，提供地区预置订阅、自定义订阅和规则、网络请求拦截、跟踪参数清理、元素隐藏及 scriptlet。可以在网页中点选要隐藏的元素。
- **地址栏与下载**：可隐藏地址栏历史搜索建议，并选择系统或第三方下载器接管网页下载。
- **网络隐私**：可限制 WebRTC 使用非代理 UDP，或禁用 QUIC。若启用这些选项，请在停用或卸载模块前关闭相应开关，恢复 Chrome 原生配置。
- **备份与恢复**：用户脚本、广告拦截和 Chrome 设置支持分区导出和恢复，可预览后选择合并或覆盖。

## 诊断与反馈

遇到问题时，在受影响渠道的 **Chrome 设置 → chromix → 模块设置 → 调试** 中查看 **Hook 状态**，或打开 **模块日志 → 导出**。反馈时请注明渠道、Chrome 版本和复现步骤。[提交问题](https://github.com/sa-yuyu/chromix/issues)

[项目源码与构建说明](https://github.com/sa-yuyu/chromix) · [English documentation](https://github.com/sa-yuyu/chromix/blob/main/README.en.md) · [开源许可](https://github.com/sa-yuyu/chromix/blob/main/LICENSE.txt) · [第三方组件](https://github.com/sa-yuyu/chromix/blob/main/THIRD_PARTY_NOTICES.md)

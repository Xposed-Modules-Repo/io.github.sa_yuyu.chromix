# chromix

chromix 是适用于 Android 版 Google Chrome 的 LSPosed 模块。可以在浏览器里运行用户脚本、启用基于 Rust 的广告过滤、使用下载确认与第三方下载器，以及配置网络隐私选项。

## 安装与作用域

1. 从 [Releases](https://github.com/Xposed-Modules-Repo/io.github.sa_yuyu.chromix/releases/latest) 下载正式版 APK。设备需要 Android 9.0 及以上系统、`arm64-v8a` 架构，以及支持 API 102 的 LSPosed。
2. 在 LSPosed 管理器中启用 chromix，勾选 **Chrome 稳定版**（`com.android.chrome`）。
3. 首次启用或更新模块后，强行停止并重新打开 Chrome。在右上角 **⋮ → 设置 → chromix** 中管理模块；当前网页的快捷操作也可从地址栏左侧**网站控件**或右上角 **⋮** 菜单进入。

## Chrome 版本适配

**chromix 0.4.109 真机验证版本：Chrome 稳定版 `159.0.8154.80`（`arm64-v8a`）。** 只为最新稳定版新增适配，旧版保留已有支持。Beta 和 Dev 仅用于开发测试。

| Chrome 稳定版 | 适配状态 | 跨进程 iframe 广告脚本状态恢复 |
| --- | --- | --- |
| `159.0.8154.80` | 当前适配 | 支持 |
| `158.0.8127.125` | 历史适配 | 支持 |
| `158.0.8127.107` | 历史适配 | 不启用 |

以上三个版本均已适配冷启动标签页恢复、下载确认复用原请求和跨进程 iframe 用户脚本继承。**未列出的版本不保证兼容，即使只有末位版本号不同。** 原生入口校验失败时，仅对应功能回退或停用。

## 主页与标签页

在 **⋮ → 设置 → 主页** 中设置 Chrome 主页地址，再到 **⋮ → 设置 → chromix → Chrome 设置** 按需开启以下选项：

- **启动时打开主页**：Chrome 未运行时，从桌面图标启动会打开主页。若已关闭 Chrome 主页，则打开新标签页。从其他应用打开链接时仍访问原链接。
- **保留上次的标签页**：仅在开启「启动时打开主页」后生效。此时默认不恢复上次的普通标签页，但不会清除浏览记录。要同时保留原有标签页，请开启此项。
- **点按加号打开主页**：点按网址栏旁、标签页列表顶部或标签组内的「＋」，在新标签页中打开主页。此选项可单独开启，不影响无痕标签页。

## 功能

- **用户脚本**：从脚本站打开 `.user.js` 链接即可预览安装，也支持本地导入、内置编辑器与按站点排除。实现常用 `GM_*` / `GM.*` API，支持冷启动恢复、同源和跨进程嵌套 iframe 注入。
- **脚本运行时机**：省略 `@run-at` 时默认使用 `document-end`，也可指定 `document-start`、`document-body` 或 `document-idle`。如需保留原来的异步调度，请显式声明 `@run-at document-idle`。沙箱脚本可直接使用当前环境的 `unsafeWindow`，不会因此切换到页面环境。
- **广告拦截**：基于 `adblock-rust 0.13.6`，支持地区预置订阅、自定义订阅与规则、网络请求拦截、`removeparam` 参数清理、文档 CSP、元素隐藏与页面元素点选屏蔽，覆盖新标签页与热启动首请求以及专用 Worker 请求参数清理。
- **地址栏与下载**：可隐藏地址栏历史搜索建议；支持**下载确认弹窗**与**外部下载器接管**，可自由选择 Chrome 内置下载器、系统下载或第三方下载器，保留页面原始 User-Agent 与来源标签页，在已适配的 Chrome 稳定版上确认后直接复用原请求继续下载。
- **网络隐私**：支持限制 WebRTC 使用非代理 UDP 以及禁用 QUIC（对普通与无痕标签页均有效）。停用或卸载模块前请先关闭相关开关以恢复 Chrome 原生配置。
- **备份与恢复**：用户脚本、广告拦截与 Chrome 设置支持分区打包为 ZIP 备份，恢复时可预览并选择合并或覆盖。

## 诊断与反馈

遇到问题时，可在 **Chrome 设置 → chromix → 模块设置** 中查看 **Hook 状态**、一键复制环境信息，或进入 **模块日志** 导出日志。提交反馈请附带 Chrome 渠道、版本号及复现步骤：[提交问题](https://github.com/sa-yuyu/chromix/issues)

[项目源码与构建说明](https://github.com/sa-yuyu/chromix) · [English documentation](https://github.com/sa-yuyu/chromix/blob/main/README.en.md) · [开源许可](https://github.com/sa-yuyu/chromix/blob/main/LICENSE.txt) · [第三方组件](https://github.com/sa-yuyu/chromix/blob/main/THIRD_PARTY_NOTICES.md)

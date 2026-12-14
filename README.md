# chromix

**在原版 Android Chrome 里安装油猴脚本、拦截广告，把下载交给常用的下载器。**

chromix 是一个 LSPosed 模块，无需更换浏览器。模块设置集成在 Chrome 中，浏览网页时也能从地址栏左侧的网站控件或右上角 **⋮** 菜单打开当前网站的快捷操作。

## 主要功能

- **油猴脚本**：在 Greasy Fork 等脚本站点按安装即可预览脚本，也能从本地导入、编辑脚本，按网站启用或停用。
- **广告拦截**：订阅过滤规则，拦截广告请求，清理网址中的跟踪参数。遇到漏掉的广告，可直接在网页上点选屏蔽。
- **下载管理**：下载前弹窗确认，可使用 Chrome 内置下载器、系统下载，或交给 ADM、1DM、Aria2 等外部下载器。
- **主页与标签页**：从桌面冷启动或点按「＋」时打开 Chrome 主页。两个选项可独立开启，启动时还能选择是否保留上次的标签页。
- **地址栏与隐私**：隐藏地址栏中的历史搜索建议，限制 WebRTC 使用非代理 UDP，或禁用 QUIC。
- **备份与恢复**：将用户脚本、广告拦截和 Chrome 设置按需导出为 ZIP。恢复前可预览内容，选择合并或覆盖。

## 安装与作用域

1. 从 [Releases](https://github.com/Xposed-Modules-Repo/io.github.sa_yuyu.chromix/releases/latest) 下载正式版 APK。设备需要 Android 9.0 及以上系统、`arm64-v8a` 架构，以及支持 API 102 的 LSPosed。
2. 在 LSPosed 管理器中启用 chromix，勾选 **Chrome 稳定版**（`com.android.chrome`）。
3. 首次启用或更新模块后，强行停止并重新打开 Chrome。进入 **⋮ → 设置 → chromix** 管理模块。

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

## 使用说明

- **脚本兼容性**：参考 Violentmonkey 实现常用 `GM_*` / `GM.*` API，支持在冷启动恢复的页面、同源和跨进程嵌套 iframe 中运行脚本。
- **脚本运行时机**：省略 `@run-at` 时默认使用 `document-end`，也可指定 `document-start`、`document-body` 或 `document-idle`。如需保留原来的异步调度，请显式声明 `@run-at document-idle`。沙箱脚本可直接使用当前环境的 `unsafeWindow`，不会因此切换到页面环境。
- **过滤规则**：广告拦截默认关闭。开启后可使用按地区预选的内置订阅，也可添加自定义订阅和规则。过滤引擎基于 `adblock-rust 0.13.6`，支持 `removeparam`、文档 CSP、元素隐藏和专用 Worker 请求参数清理。
- **下载确认**：已适配的 Chrome 稳定版可在确认后复用原请求继续下载，保留原始 User-Agent 和来源标签页。
- **网络隐私**：WebRTC 和 QUIC 设置对普通与无痕标签页均有效。停用或卸载模块前请先关闭相关开关，恢复 Chrome 原生配置。
- **广告订阅备份**：只导出自定义订阅。合并和覆盖恢复都会保留本机的内置订阅设置。

## 诊断与反馈

遇到问题时，可在 **Chrome 设置 → chromix → 模块设置** 中查看 **Hook 状态**、一键复制环境信息，或进入 **模块日志** 导出日志。提交反馈请附带 Chrome 渠道、版本号及复现步骤：[提交问题](https://github.com/sa-yuyu/chromix/issues)

[项目源码与构建说明](https://github.com/sa-yuyu/chromix) · [English documentation](https://github.com/sa-yuyu/chromix/blob/main/README.en.md) · [开源许可](https://github.com/sa-yuyu/chromix/blob/main/LICENSE.txt) · [第三方组件](https://github.com/sa-yuyu/chromix/blob/main/THIRD_PARTY_NOTICES.md)

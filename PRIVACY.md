# 链迹隐私政策 / LinkTrace Privacy Policy

[中文](#中文) · [English](#english)

## 中文

本政策适用于 Microsoft Edge 和 Chrome 上的链迹。浏览记录默认保存在当前浏览器资料中。无需注册链迹账号，开发者没有接收浏览记录的服务器。

### 哪些内容会记录在本机

在你允许访问的网页上，链迹会检查链接地址、链接文字、页面标题、周围的网页结构以及点击和导航事件，判断哪些链接属于已访问内容。记录包括网址、标题、首次和最近访问时间。设置、站点与路径排除、视觉忽略规则和本地快照也保存在当前浏览器资料中。

- 站点权限会限制记录和标记。设为仅点击时允许时，授权前的导航不会补记。可在工具栏暂停本站记录和标记，或在管理页排除站点和路径。
- 视觉忽略只隐藏匹配的标记，仍可记录访问。网页脚本可能通过颜色、封面效果或角标判断本页哪些链接已被标记。
- 允许在 InPrivate 或无痕窗口中运行时，链迹仅显示已有标记，不新增访问记录，并禁用历史导入。
- 链迹检查键盘事件以响应快捷键和页内工具操作，不记录输入的按键序列，不读取网页密码框或 PIN 码中的输入内容。你自己设置的快捷键组合会保存在本机。

### 可选的浏览器历史导入

默认不读取浏览器自带的历史库。在普通窗口中，你可以主动授权导入近 7、30 或 90 天的本机访问。浏览器可能提示“读取并更改浏览历史”，因为该权限未拆分为只读授权。链迹只读取和筛选网址、标题和访问时间，合并到自己的记录中，不修改浏览器历史。每次上限为 50,000 个网址、500,000 次访问和 20,000 条有效导入记录。

导入结束、取消或发生异常时，链迹会请求移除临时权限并核对结果。关闭、刷新或离开导入页也会触发清理。若提示权限未释放，请在浏览器扩展设置中检查权限。已配置 WebDAV 时，导入前会提示确认同步目标和方式。导入本身不主动上传，导入的记录会纳入之后的同步。

### 可选的 WebDAV 同步

保存配置后，服务地址、账号和密码存放在当前浏览器资料中。测试连接会用填写或保存的凭据向你指定的服务认证，并尝试读取已有的同步历史文件，不上传本机历史。若已开启自动同步，保存设置后可能安排后台同步。

手动或自动同步会与该服务交换访问历史、视觉忽略规则及合并所需的删除和恢复标记等数据。站点和路径排除规则仅在另行启用后同步。服务提供方处理认证请求、网络连接信息和存放的文件。请选用可信的服务，妥善保护账号和应用密码。

远程服务必须使用 HTTPS。只有本机回环地址可使用未加密的 HTTP。旧的远程 HTTP 配置会暂停同步并保留本机记录。请改用 HTTPS 后更新地址和凭据。

### 数据管理、备份和诊断

可在管理页搜索、导出或删除记录，管理忽略规则，关闭自动同步或清除 WebDAV 配置。记录保留在本机，直到清理、覆盖或移除扩展数据。开启同步时，删除操作可在后续同步中传到其他设备。清除配置或卸载扩展不会自动删除云端文件或已导出的备份。请在相应服务和存储位置另行管理这些副本。旧快照或备份可能仍含已删除的记录。

本地备份按所选范围包含历史、忽略规则或配置，不含 WebDAV 地址、账号或密码。诊断日志在本机保留最近 150 条同步或读写事件，过滤网址、标题和凭据。复制报告需要你主动操作。检查链接的结果可能包含页面信息，分享前请先脱敏。

### 评价、反馈和数据使用

从 1.1.0 起，支持评价提示的商店安装会在本机保存访问计数、提示次数、相关时间和关闭状态。评价入口按安装来源打开对应商店。提建议或报错会打开 GitHub 表单，不会自动提交报告。商店和 GitHub 按各自政策处理你访问或提交的信息。

链迹遵守 [Chrome Web Store 用户数据政策](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq)及有限使用要求。通过扩展权限取得的数据仅用于提供上述面向用户的功能，不出售，不用于广告、个性化推荐、信用评估或贷款。

如有隐私问题，可在[公开反馈区](https://github.com/returnk/lianji-support/issues)提问。不要公开私人网址、访问记录、完整诊断报告、备份、WebDAV 地址或凭据。

## English

This policy covers LinkTrace for Microsoft Edge and Chrome. History stays in your current browser profile by default. No LinkTrace account is required. The developer does not operate a server that receives browsing history.

### Local data and site access

On sites you allow, LinkTrace inspects link addresses and text, page titles, nearby page structure, clicks and navigation events to identify visited content. It stores URLs, titles and first and most recent visit times. Preferences, site and path exclusions, visual ignore rules and local snapshots also stay in your browser profile.

- Site permissions limit recording and marking. With access set to “on click”, earlier navigation is not recorded retroactively. Pause a site from the toolbar or exclude sites and paths in the manager.
- Ignoring a mark hides it while visits can still be recorded. Page scripts may detect which links are marked through changes in color, thumbnail effects or badges.
- If allowed in InPrivate or Incognito windows, LinkTrace displays existing marks without recording new visits. Browser history import is disabled there.
- LinkTrace checks keyboard events for shortcuts and on-page controls. It does not log keystrokes or read passwords or PINs typed into websites. Shortcut combinations you configure are saved locally.

### Optional browser history import

LinkTrace does not read your browser’s history database by default. In a regular window, you can grant access to import local visits from the last 7, 30 or 90 days. The browser may request permission to read and change history because it does not offer a separate read-only permission. LinkTrace only reads and filters URLs, titles and visit times, then merges them into its own records. It leaves browser history unchanged. Each import is limited to 50,000 URLs, 500,000 visits and 20,000 eligible records.

On completion, cancellation or failure, LinkTrace requests removal of temporary access and checks the result. Closing, reloading or leaving the import page also triggers cleanup. If you see a warning about access remaining, check the extension’s permissions in your browser. If WebDAV is configured, you’ll be asked to confirm the sync destination and settings before importing. Importing does not initiate an upload. Later syncs include imported records.

### Optional WebDAV sync

The server address, username and password you save are stored in your browser profile. Connection tests authenticate with the service you choose using entered or saved credentials and try to read an existing history file without uploading local history. Saving settings with automatic sync enabled may schedule a background sync.

Manual and automatic sync exchange history, visual ignore rules and merge information such as deletion and restoration markers with that service. Site and path exclusions sync only if separately enabled. The provider processes authentication requests, network connection information and stored files. Choose a trusted provider and protect your account and app password.

Remote servers require HTTPS. Unencrypted HTTP is allowed only on the local loopback interface. Older remote HTTP configurations pause sync and keep local records. Switch to HTTPS and update your address and credentials to resume.

### Managing records, backups and diagnostics

Use the manager to search, export or delete records, manage ignore rules, turn off automatic sync or clear WebDAV settings. Records remain locally until cleared, overwritten or removed with extension data. With sync enabled, deletions can propagate to other devices on a later sync. Clearing settings or uninstalling does not delete remote files or exported backups. Manage those copies separately. Older snapshots and backups may retain deleted entries.

Local backups contain the history, ignore rules or settings you select. They exclude the WebDAV address, username and password. Local diagnostics retain the latest 150 sync or storage events and filter out URLs, titles and credentials. Copying a report requires your action. Inspect link results may contain page details. Redact them before sharing.

### Reviews, feedback and data use

Starting with version 1.1.0, eligible store installations keep a local visit counter, prompt count, timing and dismissal state for review reminders. Review links open the corresponding store. Suggestions and bug reports open GitHub forms without submitting reports automatically. The store and GitHub handle your visits and submissions under their own policies.

LinkTrace’s use and transfer of information obtained through browser extension APIs complies with the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including the Limited Use requirements. Data is used only for the user-facing features described here. It is never sold or used for advertising, personalized recommendations, credit decisions or lending.

For privacy questions, visit the [public issue tracker](https://github.com/returnk/lianji-support/issues). Never post private URLs, browsing records, full diagnostic reports, backups, WebDAV addresses or credentials.

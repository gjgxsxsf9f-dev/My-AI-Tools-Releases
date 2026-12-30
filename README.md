# 我的 Mac 工具

两个应用可独立使用，无需登录 GitHub。点击下方链接下载 ZIP，首次使用请先阅读权限说明。

| 下载 | 功能 |
| --- | --- |
| [点按收起 · Mac 版](https://github.com/gjgxsxsf9f-dev/My-AI-Tools-Releases/raw/refs/heads/main/Downloads/DockToggle-Mac.zip) | 再点一次程序坞中当前应用的图标，收起窗口 |
| [我的工具管理中心 · Mac 版](https://github.com/gjgxsxsf9f-dev/My-AI-Tools-Releases/raw/refs/heads/main/Downloads/ToolCenter-Mac.zip) | 在一个窗口管理个人应用、登录项和本机副本 |

## 安装和更新

1. 解压你需要的 ZIP。打开访达，按 **⌘ ⇧ G**，输入 `~/Applications` 并回车。如果文件夹不存在，在个人主目录中创建名为 Applications 的文件夹。
2. 把解压得到的 App 拖进去，双击打开。更新时请先退出应用，另存旧版再替换。仓库更新不会自动更新你电脑上的应用。
3. 这两个包仅使用本地临时签名，未经 Apple 开发者 ID 签名和公证。macOS 可能阻止打开。请先确认下载来源，并参阅 [Apple 安全说明](https://support.apple.com/zh-cn/102445)。不要关闭系统安全防护。尚未在所有系统版本及机型上测试。

## 点按收起

首次使用需在系统设置的「隐私与安全性」中授权辅助控制，具体名称随系统版本而异。按实际需要选择授权范围。此功能会检测鼠标点击，用于判断是否点中程序坞的应用图标。

- 普通单击当前应用的图标可最小化标准窗口，再次点按可恢复。全屏、对话框、部分多窗口场景可能不同。
- 在菜单栏可以暂停、退出、设置登录启动和排除应用。默认排除 Muse。
- 卸载前关闭登录启动并退出，再从系统设置撤销授权，将 App 移到废纸篓。

## 我的工具管理中心

- 只扫描 `~/Applications` 顶层具备独立标识的 App，不会列出管理中心自身。列表空白时，可先把「点按收起」放入上述目录。
- 点「管理」可定位、启动或停止应用、创建本机副本，或手动选取同标识的可信替换版本。卸载前请确认已保存工作。
- 本机副本保存在 `~/Library/Application Support/MyToolsCenter/Backups`，不含个人记录。程序包不附带其他工具、后台服务、云端备份账号或仓库权限。
- 如需卸载管理中心，退出后将它移到废纸篓。已创建的本机副本保留。

## 下载校验

可在下载目录运行 `shasum -a 256 文件名.zip`，将输出与下面的 SHA-256 对照。

- ToolCenter-Mac.zip  `cc7acc27496a4c43e3460c15694370a03e16973ccafc92eedf01685e8a890670`
- DockToggle-Mac.zip  `fc96283c412a1d59404f9127ce2b4b05077c1c7ac5368e2b9081937a17fa5f10`

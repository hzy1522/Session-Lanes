# Session Lanes · Codex 实时会话看板

[下载 v0.3.0 站点模板 ZIP（11.2 MB）](https://github.com/hzy1522/Session-Lanes/raw/refs/heads/main/Session-Lanes-Sites-Template-0.3.0.zip) · [复制自动配置提示词](#自动配置) · [手动使用](#手动使用)

把多个 Codex 会话并排放在一屏。每个会话一条时间线，点开可查看主任务、侧边分支和有记录的消息往来。看板约每 3 秒刷新一次，支持缩放。

**Windows 10 / 11 x64 · 社区预览版 · 仅当前用户安装**  
演示使用虚构数据，解压即可查看。实时模式需要本机 Codex 桌面会话和随包提供的 Windows 服务。安装包自带 Python，无需另外配置环境。

## 自动配置

在 Windows 版 Codex 里打开一个空文件夹，新建会话，复制下面整段提示词。要创建个人站点，请先确认账号可用 Sites。只想在本机体验时，把第 3 步替换为「仅打开本地预览，不上传任何文件」。

~~~text
请帮我配置 Session Lanes 0.3.0。请直接完成可自动执行的步骤，遇到需要我操作的系统确认时再提示我。

1. 在当前工作区新建独立空目录。从下面的 GitHub 链接下载模板，已有同名文件可校验后复用。不要覆盖已有项目。
https://github.com/hzy1522/Session-Lanes/raw/refs/heads/main/Session-Lanes-Sites-Template-0.3.0.zip
ZIP 的 SHA-256 必须为 fa69be19e6d1fa300846e6a2618ac3f6fd867dfe2566ac9b23a50c7c1601c6f0
2. 校验通过后安全解压。检查 SitesTemplate 目录下的 README.md、.openai/hosting.json、dist/index.html 和 dist/Session-Lanes-Setup.msi。拒绝目录穿越、符号链接和额外文件。MSI 的 SHA-256 必须为 bca79d45894b1bd238a279d43d2593c1657a5f52e5202284e14120d88c4d6f9f
任何校验失败都停止，不上传、不安装。
3. 请用 Sites 创建一个名为 Session Lanes、仅我可见的新私有站点。请在独立副本中只保留静态入口页面，把页面中的 MSI 下载链接换成第 1 步的 GitHub ZIP 下载链接，并将按钮文字改为“下载 ZIP，解压安装”。保留 sessionlanesboard://open 和虚构演示。静态目录为 dist，无需构建。只上传通用 HTML 和必要的站点配置，不上传 MSI、ZIP、本机路径、项目资料或会话。不要公开发布或修改已有站点。如果无法保证仅我可见，或没有 Sites 权限，改用本地 HTML 预览。
4. 确认是否已安装 Session Lanes。若未安装，请展示校验结果、未签名提示及当前用户协议注册说明。等我确认后再启动已校验的 MSI 安装向导，由我完成系统确认。不要静默安装或关闭安全防护。
5. 帮我打开站点或本地入口，检查演示切换和打开看板链接。不要代我选择项目或读取会话。告诉我入口地址、已完成的验证和仍需手动确认的步骤。
~~~

**首次打开**，点击「打开本机看板」，允许浏览器启动本机程序。进入「项目与隐私」→「读取本机项目列表」→ 选择项目 →「应用并查看」。需要显示会话标题、助手摘录、侧边任务或消息关系时，单独勾选相应选项。

私有站点创建成功后，可从自己的站点列表再次打开。安装 MSI 只注册本机入口，不会自动将站点加入 Codex。私有站点创建与浏览器唤起受账号权限及浏览器设置影响，尚未完成跨账号端到端验证。

## 手动使用

1. 点击页首的模板 ZIP 链接，下载后解压。若使用 GitHub 的 **Code → Download ZIP**，还需解压其中的模板 ZIP。
2. 打开 `SitesTemplate/dist/index.html`，切换三个演示会话。仅看演示无需安装。
3. 核实来源和下方校验值，再双击同目录的 `Session-Lanes-Setup.msi`。安装完成后返回网页，点击「打开本机看板」。可收藏这个本地入口。
4. 若要添加私有站点，可将上方提示词交给 Codex，并说明模板已下载。ZIP 内的 README 默认只做本地预览。

### 校验文件

在下载目录中打开 PowerShell，解压到当前目录后运行以下命令，与自动配置提示词中的两个 SHA-256 分别比对。

~~~powershell
Get-FileHash .\Session-Lanes-Sites-Template-0.3.0.zip -Algorithm SHA256
Get-FileHash .\SitesTemplate\dist\Session-Lanes-Setup.msi -Algorithm SHA256
~~~

校验值用于检查文件一致性。当前 MSI 未做代码签名，请核实来源，遇到安全拦截请保持系统防护开启。

## 隐私与故障排查

- **数据范围**　入口页不读取本机记录。看板默认演示，主动读取列表会显示项目文件夹名。选中项目后，本机服务以只读方式查询 Codex 本地数据库，默认展示编号、时间和状态。摘录过滤可能遗漏敏感信息，分享屏幕前请清除选择并返回演示。
- **点击无响应**　确认已安装，再用系统浏览器打开本地入口。专用链接 `sessionlanesboard://open` 可由其他网页请求调用，仅在可信页面允许启动。服务只监听 `127.0.0.1:18783`，不设置开机启动。
- **找不到项目**　先在本机 Codex 的项目文件夹中建立一次会话。数据库位置、权限或版本变化可能影响读取。消息连接仅在本机存在相应记录时显示。
- **卸载**　关闭页面后服务可能继续运行。注销 Windows 并重新登录，在「设置 → 应用 → 已安装的应用」中卸载 Session Lanes。若另建了私有站点，可在 Sites 中单独管理。

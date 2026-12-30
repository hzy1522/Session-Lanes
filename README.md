# Session Lanes · Codex 实时会话看板

[下载 v0.3.0 站点模板 ZIP（11.2 MB）](https://github.com/hzy1522/Session-Lanes/raw/refs/heads/main/Session-Lanes-Sites-Template-0.3.0.zip) · [复制自动配置提示词](#自动配置) · [自动备用下载](#自动备用下载) · [手动使用](#手动使用)

把多个 Codex 会话并排放在一屏。每个会话一条时间线，点开可查看主任务、侧边分支和有记录的消息往来。看板约每 3 秒刷新一次，支持缩放。

**Windows 10 / 11 x64 · 社区预览版 · 仅当前用户安装**  
演示使用虚构数据，解压即可查看。实时模式需要本机 Codex 桌面会话和随包提供的 Windows 服务。安装包自带 Python，无需另外配置环境。

## 自动配置

在 Windows 版 Codex 里打开一个空文件夹，新建会话，复制下面整段提示词。要创建个人站点，请先确认账号可用 Sites。只想在本机体验时，把第 3 步替换为「仅打开本地预览，不上传任何文件」。

~~~text
请帮我配置 Session Lanes 0.3.0。请直接完成可自动执行的步骤，遇到需要我操作的系统确认时再提示我。

1. 在当前工作区新建独立空目录。优先使用下方直链下载模板，连接超时设置为 45 秒。已存在的同名文件仅在 SHA-256 一致时复用，否则保留原件并换空目录。
https://github.com/hzy1522/Session-Lanes/raw/refs/heads/main/Session-Lanes-Sites-Template-0.3.0.zip
若直链超时、连接中断、HTTP 请求失败、返回网页或 ZIP 校验不符，请自动丢弃本次无效临时文件，立即用 GitHub Contents API 重试一次，无需等我手动下载。
GET https://api.github.com/repos/hzy1522/Session-Lanes/contents/Session-Lanes-Sites-Template-0.3.0.zip?ref=main
请求头 Accept: application/vnd.github.raw+json
超时 120 秒，匿名下载，不要索取令牌。按二进制保存响应，不解析 JSON，不关闭 TLS 校验。两条路径都先写入独立临时文件，校验通过才保存为 Session-Lanes-Sites-Template-0.3.0.zip。备用下载也失败时，报告两次失败原因并停止，不解压、不上传、不安装。
ZIP 的 SHA-256 必须为 fa69be19e6d1fa300846e6a2618ac3f6fd867dfe2566ac9b23a50c7c1601c6f0
2. 校验通过后安全解压。检查 SitesTemplate 目录下的 README.md、.openai/hosting.json、dist/index.html 和 dist/Session-Lanes-Setup.msi。拒绝目录穿越、符号链接和额外文件。MSI 的 SHA-256 必须为 bca79d45894b1bd238a279d43d2593c1657a5f52e5202284e14120d88c4d6f9f
解压检查或 MSI 校验失败时立即停止，不上传、不安装。
3. 请用 Sites 创建一个名为 Session Lanes、仅我可见的新私有站点。请在独立副本中只保留静态入口页面，把页面中的 MSI 下载链接换成第 1 步的 GitHub ZIP 直链（不要把需要请求头的 API 地址直接用作网页链接），在旁边添加指向 https://github.com/hzy1522/Session-Lanes#自动备用下载 的备用下载说明链接，并将按钮文字改为“下载 ZIP，解压安装”。保留 sessionlanesboard://open 和虚构演示。静态目录为 dist，无需构建。只上传通用 HTML 和必要的站点配置，不上传 MSI、ZIP、本机路径、项目资料或会话。不要公开发布或修改已有站点。如果无法保证仅我可见，或没有 Sites 权限，改用本地 HTML 预览。
4. 确认是否已安装 Session Lanes。若未安装，请展示校验结果、未签名提示及当前用户协议注册说明。等我确认后再启动已校验的 MSI 安装向导，由我完成系统确认。不要静默安装或关闭安全防护。
5. 帮我打开站点或本地入口，检查演示切换和打开看板链接。不要代我选择项目或读取会话。告诉我入口地址、已完成的验证和仍需手动确认的步骤。
~~~

**首次打开**，点击「打开本机看板」，允许浏览器启动本机程序。进入「项目与隐私」→「读取本机项目列表」→ 选择项目 →「应用并查看」。需要显示会话标题、助手摘录、侧边任务或消息关系时，单独勾选相应选项。

私有站点创建成功后，可从自己的站点列表再次打开。安装 MSI 只注册本机入口，不会自动将站点加入 Codex。私有站点创建与浏览器唤起受账号权限及浏览器设置影响，尚未完成跨账号端到端验证。

## 自动备用下载

如果页首链接打不开，或出现 `raw.githubusercontent.com` 连接中断，请在空文件夹中打开 PowerShell，复制运行下方整段命令。脚本先尝试直链，失败后自动向 GitHub API 请求同一份文件。两个来源都必须通过相同的 SHA-256 校验。

**这段命令只下载和校验 ZIP。** 成功后解压，继续执行下方手动使用的第 2 步。浏览器直接点击页首链接不会自动切换，使用上方 AI 提示词或下方脚本才会切换。若 API 返回 403 或 429，请稍后重试，无需提供个人访问令牌。

~~~powershell
$file = 'Session-Lanes-Sites-Template-0.3.0.zip'
$expected = 'fa69be19e6d1fa300846e6a2618ac3f6fd867dfe2566ac9b23a50c7c1601c6f0'
$repo = 'hzy1522/Session-Lanes'
$direct = "https://github.com/$repo/raw/refs/heads/main/$file"
$api = "https://api.github.com/repos/$repo/contents/${file}?ref=main"
$dest = Join-Path $PWD $file
if (Test-Path -LiteralPath $dest) {
    if ((Get-FileHash -LiteralPath $dest -Algorithm SHA256).Hash -ne $expected) {
        throw '已有同名文件但校验不符，请更换空目录。'
    }
    Write-Host "已校验并复用 $dest"
} else {
    $tmp = "$dest.$([guid]::NewGuid()).part"
    try {
        try {
            Invoke-WebRequest -UseBasicParsing -Uri $direct -OutFile $tmp -TimeoutSec 45 -ErrorAction Stop
            if ((Get-FileHash -LiteralPath $tmp -Algorithm SHA256).Hash -ne $expected) {
                throw '直链返回的内容校验不符'
            }
            Write-Host '直链下载校验通过'
        } catch {
            Write-Host '直链失败，正在改用 GitHub API…'
            $headers = @{ Accept = 'application/vnd.github.raw+json' }
            Invoke-WebRequest -UseBasicParsing -Uri $api -Headers $headers -OutFile $tmp -TimeoutSec 120 -ErrorAction Stop
            if ((Get-FileHash -LiteralPath $tmp -Algorithm SHA256).Hash -ne $expected) {
                throw 'GitHub API 返回的文件校验失败，已停止。'
            }
            Write-Host 'GitHub API 下载校验通过'
        }
        [IO.File]::Move($tmp, $dest)
        Write-Host "已保存 $dest"
    } finally {
        if (Test-Path -LiteralPath $tmp) { Remove-Item -LiteralPath $tmp -Force }
    }
}
~~~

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

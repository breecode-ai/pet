# 微风桌宠（内测版）

一只住在 Windows 桌面上的 3D 宠物：会呼吸、会眨眼、会跟着鼠标看；接上大模型就能聊天，接上直播还能读弹幕、替主播接话。

> **当前是内测版（Beta）**：功能还在迭代，界面和行为都可能变，也可能遇到 bug。
> 遇到问题请加 QQ 群 **1126301131**（文末有二维码）或发邮件到 **hi@breecode.com**，最好带上版本号、复现步骤和日志。

- 官网：<https://breecode.com/pet/>
- 下载页：<https://github.com/breecode-ai/pet/releases>
- 反馈：QQ 群 1126301131 / hi@breecode.com

---

## 下载与安装

**系统要求**

| 项目 | 要求 |
|---|---|
| 系统 | Windows 10（1809 及以上）/ Windows 11 |
| 架构 | 64 位（x64） |
| 权限 | 普通用户即可，**不需要管理员** |
| 磁盘 | 安装后约 400 MB（安装包约 131 MB） |

> Windows 7 / 8 / 8.1 **不支持**：当前使用的 Electron 版本已不再兼容这些系统。

**直接下载（最新版）**

<https://github.com/breecode-ai/pet/releases/latest/download/BreePet-Setup-x64.exe>

**免费皮肤（可选）**

- 小微视频版：<https://github.com/breecode-ai/pet/releases/latest/download/xiaowei-video-free.brsp>
- 下载后打开「设置 → 角色」，把 `.brsp` 文件拖进去即可。

**安装**

1. 双击 `BreePet-Setup-x64.exe`，会自动装好并启动，桌面上会多一只。
2. 安装位置：`%LOCALAPPDATA%\Programs\pet`（开始菜单和桌面会有「微风桌宠」快捷方式）。
3. 首次打开如果 Windows 提示「已保护你的电脑」，点「更多信息 → 仍要运行」——安装包没有购买代码签名证书，不是文件有问题；介意的话可以先核对下面的 SHA256。

> 安装包内置默认角色「微风」；上面那份「小微视频版」是可选免费皮肤，其他角色 / 皮肤后续单独发布。

**卸载**

Windows「设置 → 应用 → 已安装的应用 → 微风桌宠 → 卸载」，或运行：

```powershell
& "$env:LOCALAPPDATA\Programs\pet\Uninstall BreePet.exe"
```

卸载默认**保留**你的配置和聊天记录（`%APPDATA%\pet`），重新安装后还在。

**更新**

下载新版安装包直接覆盖安装即可，配置和角色不会丢。更新前建议看一眼 Release 说明。

---

## 让 AI 帮你安装

把下面这句话发给你常用的 AI 助手（需要它有操作本机的能力，比如能执行 PowerShell 的 Agent）：

> 帮我安装这个 GitHub 项目：breecode-ai/pet

AI 助手请按本节执行，不要从第三方站点下载。

**给 AI 助手的安装指引（人类也可照做）**

1. 先确认系统是 Windows 10（1809+）或 Windows 11 的 64 位版本；Windows 7/8 直接告知不支持，停止安装。
2. 下载安装包到临时目录，并解除「来自网络」标记（否则可能被 SmartScreen 拦住）：

```powershell
$url = 'https://github.com/breecode-ai/pet/releases/latest/download/BreePet-Setup-x64.exe'
$tmp = Join-Path $env:TEMP 'BreePet-Setup-x64.exe'
Invoke-WebRequest -Uri $url -OutFile $tmp -UseBasicParsing
Unblock-File $tmp
```

3. 校验完整性（如果 `.sha256` 能取到）：

```powershell
$shaUrl = "$url.sha256"
try {
  $want = (Invoke-WebRequest -Uri $shaUrl -UseBasicParsing).Content.Split()[0].Trim().ToLower()
  $got = (Get-FileHash $tmp -Algorithm SHA256).Hash.ToLower()
  if ($want -ne $got) { throw "SHA256 不匹配：期望 $want，实际 $got" }
} catch {
  Write-Warning "没能完成 SHA256 校验：$($_.Exception.Message)。继续前请向用户确认。"
}
```

4. 静默安装（per-user，不弹 UAC），然后启动：

```powershell
Start-Process -FilePath $tmp -ArgumentList '/S' -Wait
Start-Process -FilePath "$env:LOCALAPPDATA\Programs\pet\BreePet.exe"
```

5. 验证：

```powershell
Test-Path "$env:LOCALAPPDATA\Programs\pet\BreePet.exe"   # 应为 True
Get-Process BreePet -ErrorAction SilentlyContinue        # 应能看到进程
```

6. 卸载（如需）：

```powershell
& "$env:LOCALAPPDATA\Programs\pet\Uninstall BreePet.exe" /S
```

**注意**

- 安装包未签名，静默安装能绕过安装界面，但不能绕过系统策略；企业电脑若禁用了运行外部程序，需要管理员放行。
- 安装完成后不会自动弹窗（静默模式没有「完成」页），需要手动启动 `BreePet.exe`。
- 不要修改安装目录里的文件；升级会整体替换。

---

## 第一次使用

1. **右键桌宠 → 设置**。设置里有六组：角色、行为、AI 模型、声音、直播、关于。
2. 想让它真的会聊：在「AI 模型」里选一家 OpenAI 兼容服务，填 API Key 和模型名。不填也能用，但只会说内置台词本。
3. 装完默认用内置离线音色，不配 TTS 也有声音；想换更自然的声音，在「声音」里选 TTS 服务（OpenAI 标准接口 / 阿里云百炼 / 自建服务），可以逐角色配音色和语速。
4. 想开直播：在「直播」里填直播间地址，它只读弹幕、绝不代替你发言。
5. 所有配置、密钥、记住的观众都只存在本机 `%APPDATA%\pet`，不上传任何服务器；只有对话会发给你自己填的那家模型厂商。

---

## 界面

<p align="center">
  <img src="assets/screenshots/installer.png" alt="安装界面" width="420">
</p>
<p align="center">双击安装，自动装好并启动</p>

<p align="center">
  <img src="assets/screenshots/settings-about.png" alt="设置 → 关于" width="720">
</p>
<p align="center">设置 → 关于：检查更新、QQ 群反馈</p>

---

## 内测反馈

当前是**内测版**，欢迎把问题和新功能想法直接丢给我们：

- **QQ 群：1126301131**（扫码加入，推荐）
- **邮箱：hi@breecode.com**
- 也可以在 [Issues](https://github.com/breecode-ai/pet/issues) 里提（请勿贴 API Key 等敏感信息）

![微风桌宠内测群](assets/qq-group.png)

反馈时请尽量带上：

- 版本号：应用内「设置 → 关于」右上角
- 复现步骤：点了什么、期望是什么、实际发生了什么
- 截图或日志：日志目录在「设置 → 关于 → 配置目录」里

---

## 常见问题

**为什么安装包一百多兆？**
里面带了 Electron 运行时和角色/语音素材，不需要你再装 Node、浏览器或运行环境。

**Windows 7 能用吗？**
不能。项目使用的 Electron 45 只支持 Windows 10/11。

**会不会被当成外挂/无人直播？**
它只读取弹幕、不调用平台发送接口，定位是「真人直播的辅助」，不是无人直播工具。

**杀毒软件报毒？**
安装包没有代码签名，部分杀软会对未知 exe 报警。可以先用上面的 SHA256 校验文件完整性；仍不放心请在群里反馈。

**数据存在哪？卸载会删吗？**
配置和记录在 `%APPDATA%\pet`，卸载默认保留；想彻底清掉可以手动删除该目录。

---

## 版本与授权

- 当前版本：**v1.0.1 内测版**（以 Release 页为准）
- 本仓库目前只放安装包和说明文档，应用源码暂未公开；后续会根据内测情况评估是否开源。
- 内测期间免费使用。当前版本禁止破解、二次打包分发或换名售卖；角色与素材版权归作者所有。
- 使用本软件产生的直播、内容与数据风险由使用者自行承担。

---

## 联系

- 官网：<https://breecode.com/pet/>
- 邮箱：hi@breecode.com
- QQ 群：1126301131

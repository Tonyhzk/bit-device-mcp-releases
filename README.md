<p align="center">
  <img src="./assets/logo.png" width="80" height="80" alt="">
</p>

<h1 align="center">BitDeviceMCP</h1>

<p align="center">
  <strong>让 AI 使用你授权的电脑、手机和服务器</strong><br>
  macOS · Windows · Linux · Android
</p>

<p align="center">
  <a href="https://github.com/Tonyhzk/bit-device-mcp-releases/releases/latest"><strong>下载最新版</strong></a> ·
  <a href="#连接-chatgpt"><strong>连接 ChatGPT</strong></a> ·
  <a href="#快速接入">本机接入</a> ·
  <a href="#多设备协作">多设备</a>
</p>

BitDeviceMCP 通过 MCP（模型上下文协议）连接 AI 客户端和设备。你可以让 AI 查找文件、运行命令、操作浏览器或控制桌面，并为每台设备单独设置权限。**单机无需部署服务端。多台电脑可以分别接入，也可以通过服务端共用一个 MCP 地址。**

## 连接 ChatGPT

在 Mac 或 Windows 电脑上[安装 BitDeviceMCP](#下载安装)。用内置的 **OpenTunnel** 生成公网地址，在 **ChatGPT 网页版** 添加插件，再回到 BitDeviceMCP 完成 **OAuth** 授权。

<img src="./assets/chatgpt-setup.png" width="100%" alt="左边是 BitDeviceMCP 的公网首页，右边是 ChatGPT 添加自定义 MCP 服务器的表单。名称填这台电脑的名字（图中为 MacBook Air），服务器 URL 填这台电脑的 OpenTunnel 地址，身份验证选 OAuth。">

<p align="center"><sub>左侧复制本机的 OpenTunnel 地址，右侧填写设备名和「服务器 URL」。图中地址仅为示例。</sub></p>

### 1. 在电脑上复制 OpenTunnel 地址

1. 打开 BitDeviceMCP，按首页提示完成所需的系统授权。在「设置 → 功能权限」中只开启准备让 ChatGPT 使用的工具。
2. 回到首页，选择 **公网 → OpenTunnel**（默认渠道），点击中央的电源按钮。首次使用时，阅读提示并点击「申请并启动」。已有地址时，按提示选择「复用原地址」。
3. 等到首页显示「公网入口已就绪」和「OpenTunnel · 已连接」，点击 **复制地址**。保持客户端运行、电脑联网和隧道开启。

### 2. 在 ChatGPT 中按设备名添加插件

打开 [ChatGPT 插件页](https://chatgpt.com/plugins)，点击 **＋ 添加**，选择 **添加自定义 MCP 服务器**。新版插件页可直接添加，无需先开启开发者模式。

- **名称**　**每台电脑用一个不同的名字**，比如 `MacBook Air` 或 `MacBook Pro M5 Max`。用你平时的叫法，方便在对话里直接点名。图标和描述可以留空。
- **连接**　选 **服务器 URL**，粘贴刚复制的完整 HTTPS 地址，保留末尾的 `/mcp`。OpenTunnel 已经提供了公网地址，这里无需切换到「隧道」。
- **身份验证**　选 **OAuth**。一般保留自动发现设置即可。若要求选择注册方法，在「高级 OAuth 设置」中选「动态客户端注册（DCR）」。无需手填客户端 ID、客户端密钥或 MCP 访问密钥。

确认地址来自自己的设备，阅读风险提示，勾选「我已了解，并希望继续」，点击 **创建为插件**。如果出现「安装」或「连接」按钮，按页面提示继续。

### 3. 在电脑上确认 OAuth 授权

浏览器打开「在设备上确认授权」页面后，保持页面开启。回到运行 BitDeviceMCP 的电脑，在「OAuth 连接授权」弹窗中核对客户端、回调地址和本机的 OpenTunnel 地址。确认是自己刚发起的请求后，输入**浏览器显示的六位匹配码**，点击 **同意授权**。

<img src="./assets/chatgpt-oauth.png" width="100%" alt="左侧的浏览器页面显示六位匹配码，右侧 BitDeviceMCP 授权弹窗中输入同一组数字，点击同意授权。">

<p align="center"><sub>匹配码只填在 BitDeviceMCP 授权弹窗里。图中数字仅作示例，请勿把匹配码发到聊天中。</sub></p>

### 4. 在 ChatGPT 中设置这台电脑的工具权限

完成 OAuth 授权后，回到 ChatGPT 网页版。要让 ChatGPT 连续执行命令、写入文件或操作桌面，减少中途确认，建议为**你信任的设备**选择最高档「允许使用所有工具」。

1. 打开 [设置 → 插件](https://chatgpt.com/settings/plugins-settings)，选中刚刚添加的设备（例如 **MacBook Air**），点击 **权限**。
2. 如果连接了多个账号，先选中本次授权的账号。将默认的「允许使用低风险工具」切换为 **「允许使用所有工具」**。如有「保存」按钮，点击保存。

<p align="center">
  <img src="./assets/chatgpt-permissions.png" width="544" alt="ChatGPT 网页版权限选项。第三项允许使用低风险工具是默认值，第四项允许使用所有工具已选中，标有风险较高。">
</p>

> **风险较高**　开启后，修改文件、执行命令等操作可能不再逐次询问。ChatGPT 这一档控制何时需要确认。实际能用哪些工具，仍取决于 BitDeviceMCP 的「功能权限」、操作系统授权和工作空间策略。

找不到最高档时，先确认打开的是**这台电脑的插件权限**。全局默认权限里没有这一档，部分账号或工作空间也可能不提供。详见 [OpenAI 应用权限说明](https://help.openai.com/zh-hans-cn/articles/20001495-managing-app-permissions-in-chatgpt)。

### 5. 按设备名测试连接

新建对话，输入 `@`，选择第 2 步填写的设备名，例如 **MacBook Air**。发送下面的指令时，也用你自己的设备名。

> 请在我的 MacBook Air 上调用一次 `ConnectionCheck`，不传参数，只告诉我是否连通。

工具返回 `{"status":"ok"}` 表示连接成功。接下来就可以试试[这些任务](#可以做什么)。

**接入第二台电脑时**，在那台电脑上启动 OpenTunnel，用它自己的地址添加另一个插件，单独完成授权和权限设置。假设第二台叫 `MacBook Pro M5 Max`，你可以这样告诉 ChatGPT。

- 「去我的 MacBook Air 上找一下昨天下载的 PDF，只列文件名。」
- 「看看我的 MacBook Pro M5 Max 上视频导出到哪了，截一下进度窗口。」

如果想用一个地址管理所有设备，请看[多设备协作](#多设备协作)。

<details>
<summary><strong>找不到添加入口、连接失败或想撤销授权？</strong></summary>

- **没有添加入口**　检查当前账号或工作空间是否允许创建自定义 MCP 插件。旧版界面可查看「设置 → 应用 → 创建」。菜单差异见 [OpenAI 官方接入说明](https://help.openai.com/zh-hans-cn/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)。
- **无法发现 OAuth 设置**　确认复制的是「公网 → OpenTunnel」的完整地址，不能使用 `127.0.0.1` 或局域网地址。在「设置 → 网络接入 → 公网 → 连接与认证」检查认证方式，选择「OAuth 与访问密钥」或「仅 OAuth」。
- **匹配码过期**　回到 ChatGPT 重新发起连接，使用新页面上的匹配码。
- **工具不可用**　检查「功能权限」「系统授权」和「用户接管」状态。
- **撤销授权**　在 BitDeviceMCP 的「设置 → 网络接入 → 已授权客户端」中找到对应记录，单独撤销。若只想临时断开 OpenTunnel，在首页选中它并关闭该入口。

</details>

## 可以做什么

<table>
  <thead>
    <tr><th width="106">场景</th><th>可以这样告诉 AI</th></tr>
  </thead>
  <tbody>
    <tr><td>文件整理</td><td>在下载目录里找出内容相同、文件名不同的文件。列出路径和可节省的空间，先别删除。</td></tr>
    <tr><td>后台任务</td><td>在项目目录运行测试。耗时较长就放到后台，完成后只列出失败用例和对应日志。</td></tr>
    <tr><td>桌面操作</td><td>查看当前导出窗口。如果出现报错，截下这个窗口，把错误信息发给我。</td></tr>
    <tr><td>浏览器</td><td>打开本地预览页，逐个检查导航链接。遇到打不开的页面，截下当前标签页并记下地址。</td></tr>
    <tr><td>手机触控</td><td>在 Android 测试机上走一遍应用的新手引导，记录每一步出现的提示。</td></tr>
    <tr><td>音视频</td><td>在样片的前 30 秒里，每隔 3 秒抽一帧，拼成一张标有时间的预览图，再取出第 12 到 18 秒的同期声。</td></tr>
    <tr><td>目录同步</td><td>比较两台工作站的素材目录，列出新增文件、冲突和预计传输量，等我确认再同步。</td></tr>
  </tbody>
</table>

可用工具随设备平台和授权情况而变化。打开桌面端的「MCP与浏览器扩展」，可以查看工具参数、安装浏览器扩展，或接入已有的 MCP 子服务。多个 Agent 可以查找彼此的会话、互发消息，分别使用不同的浏览器窗口。

<details>
<summary><strong>查看桌面端首页与使用统计（演示数据）</strong></summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/overview-dark.png">
  <img src="./assets/overview-light.png" width="100%" alt="桌面端首页和使用统计。左侧可开启本机入口、复制 MCP 地址，右侧展示工具调用趋势、排行和接入渠道。">
</picture>

</details>

## 下载安装

打开 **[最新稳定版](https://github.com/Tonyhzk/bit-device-mcp-releases/releases/latest)**，在页面底部的 **Assets** 中选择客户端。客户端文件名均以 `BitDeviceMCP-<版本号>` 开头，按下表识别后缀。

<table>
  <thead>
    <tr><th width="36%">系统</th><th>安装包后缀</th></tr>
  </thead>
  <tbody>
    <tr><td>macOS 14+<br>Apple 芯片</td><td><code>.pkg</code></td></tr>
    <tr><td>Windows x64<br>10 (1809+) / 11</td><td>安装版 <code>-Setup.exe</code><br>便携版 <code>.exe</code>（无 Setup）</td></tr>
    <tr><td>Android 13+<br>ARM64</td><td><code>-android-arm64.apk</code></td></tr>
    <tr><td>Linux<br>systemd</td><td>x86-64 用 <code>-linux-amd64</code><br>ARM64 用 <code>-linux-arm64</code></td></tr>
  </tbody>
</table>

<details>
<summary><strong>macOS 首次打开与 Android 系统授权</strong></summary>

- **macOS** 应用采用项目本地签名，尚未经过 Apple 公证。首次打开如遇系统提示，请先核对下载来源，再到「系统设置 → 隐私与安全性」确认。无需关闭 Gatekeeper。
- **Android** 按系统提示安装 APK。需要控制其他应用时，按「系统授权」引导开启无障碍服务，并将 BitDeviceMCP 切到后台。读取手机文件可能还需要授予「所有文件访问权」。

</details>

<details>
<summary><strong>Linux 无桌面安装</strong></summary>

将对应架构的文件重命名为 `bit-device-mcp`，核对校验值后，在下载目录运行以下命令。

```bash
chmod +x ./bit-device-mcp
sudo ./bit-device-mcp install
```

安装器会注册 systemd 服务并启用开机自启。按提示设置管理密码，或直接回车跳过远程管理。运行 `sudo bit-device-mcp web` 可获取本机管理地址和一次性登录码。视频功能需要系统安装 FFmpeg 和 FFprobe。

**Linux 客户端以 root 身份运行。** 请谨慎开放终端、文件写入和可执行的子服务。HTTP 管理页只在可信网络内使用。

</details>

## 快速接入

以下步骤适用于安装在同一台电脑上的 AI 客户端。使用 ChatGPT 网页版请看[连接 ChatGPT](#连接-chatgpt)。

1. 打开 BitDeviceMCP，在「设置 → 功能权限」里选择要开放的工具。
2. 回到首页，选择「本机」。若入口还未开启，点击中央的电源按钮。
3. 在 AI 客户端添加 **Streamable HTTP** 类型的 MCP 服务。使用首页的「复制地址」填入服务地址。若启用了访问密钥，点旁边的箭头，选择「复制 MCP 配置」，把认证信息一并填入客户端。
4. 保存并刷新工具列表，在对话中发送下面这句话。

> 请在这台电脑上调用一次 `ConnectionCheck`，不传参数，告诉我设备是否连通。

看到 `{"status":"ok"}` 就说明连接成功。含密钥的配置只填入可信客户端的设置，请勿发到聊天或公开的 Issue 中。

### 该选哪个入口

<table>
  <thead>
    <tr><th width="100">首页入口</th><th>适用场景</th></tr>
  </thead>
  <tbody>
    <tr><td><strong>本机</strong></td><td>AI 客户端安装在同一台电脑上，直接使用首页显示的本机地址。</td></tr>
    <tr><td><strong>局域网</strong></td><td>从同一可信网络的另一台设备接入。在「网络接入」选择网卡，开启入口后复制地址和认证配置。</td></tr>
    <tr><td><strong>公网</strong></td><td>从云端访问一台设备。可选 OpenTunnel、Sakura Frp、Cloudflare Worker 或自建 HTTPS 入口，按提示使用 OAuth 或访问密钥。</td></tr>
    <tr><td><strong>服务端</strong></td><td>从同一个 AI 客户端管理多台设备。绑定后，添加一次统一 MCP 地址并授权。</td></tr>
  </tbody>
</table>

各入口可以同时使用，切换标签会保留现有连接。要关闭某个入口，选中它再点击电源按钮。

## 多设备协作

你可以让 AI 在 Windows 渲染工作站上检查导出进度，完成后只把新生成的样片传到 Mac 剪辑工作站，再抽几帧供你确认。想亲自查看导出窗口时，可以从网页打开远程桌面。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/devices-dark.png">
  <img src="./assets/devices-light.png" width="100%" alt="网页控制台的我的设备页，演示两台工作站、一台 Linux 服务器和一部 Android 手机的在线状态及远程桌面入口。">
</picture>

桌面端支持连接官方服务或自托管服务。在网页控制台的「我的设备」中点击「添加新设备」获取设备码，再到桌面端「设置 → 网络接入 → 服务端」输入设备码。也可以直接在客户端选择「登录并绑定」。将「统一 MCP 地址」添加到 AI 客户端并授权后，就能让 AI 列出在线设备。

- **传输与同步**　文件通过设备间的传输通道发送，无需把文件内容贴进对话。目录同步可以先预览变化和冲突，再传输并校验有变化的文件。
- **组网访问**　给两端分别授权后，可以访问对方共享的 TCP 服务和内网资源，也可以只开放指定端口。组网优先尝试局域网和点对点直连，必要时使用中继。
- **远程桌面**　确认网页端已授权，在目标设备上开启「允许被控」并完成系统授权。随后可从网页「我的设备」或客户端的「发起控制」连接。网页端可切换显示器，调整画质、帧率和码率。

## 权限与接管

在桌面端「设置 → 功能权限」里，可以单独控制读取、写入、文件管理、桌面操作、浏览器和终端等能力。只想让 AI 查找资料时，可以只开启「读取与搜索」。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/permissions-dark.png">
  <img src="./assets/permissions-light.png" width="100%" alt="桌面端功能权限面板，按文件与分享、控制与执行、扩展与协作分组设置开关。">
</picture>

- **随时接管**　点击底部「用户接管」或使用旁边显示的快捷键，暂停新的 MCP 工具调用。已启动的后台任务会继续运行。
- **查看记录**　在「使用详情」中查看调用成功率、耗时和流量。排查问题时可以按工具和时间筛选调用历史。
- **注意权限范围**　文件开关约束内置文件工具。终端和可执行的子服务拥有运行它们的系统账号权限，请仅向可信客户端开放。

## 更新与反馈

在桌面端打开「设置 → 通用设置 → 更新日志」，点击「检查更新」。下载完成后，等重要任务结束再点击「重启并安装」。如果旧版没有更新入口，请下载对应平台的安装包手动升级。

发布页中的 `SHA256SUMS.txt` 用于核对下载文件，`update.json` 是客户端使用的签名更新清单。macOS 的 `-macos-arm64.zip` 供应用内更新使用。

本仓库由 **BitFilmSet** 维护，仅发布客户端、版本说明和更新文件。提交问题时请附上系统、客户端版本和复现步骤，并遮盖账号、密钥和设备地址。

[查看所有版本](https://github.com/Tonyhzk/bit-device-mcp-releases/releases) · [提交问题](https://github.com/Tonyhzk/bit-device-mcp-releases/issues/new)

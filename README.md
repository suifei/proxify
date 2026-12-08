# proxify

> 给**任意一个程序**挂上代理，连同它的子进程、孙进程一起 —— **不碰 Windows / macOS 的系统全局代理**。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.6.0-blue.svg)](https://github.com/suifei/proxify/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey.svg)](#安装)
[![Build](https://github.com/suifei/proxify/actions/workflows/release.yml/badge.svg)](https://github.com/suifei/proxify/actions/workflows/release.yml)

```bash
proxify http://127.0.0.1:8080 -app chatgpt                 # ChatGPT Desktop / Codex
proxify http://127.0.0.1:8080 -app gemini                  # Google Gemini 桌面版
proxify http://127.0.0.1:8080 "D:\cursor\Cursor.exe"       # Cursor、VS Code 等桌面软件
proxify http://127.0.0.1:8080 git clone https://github.com/suifei/proxify
```

一个单文件 C 程序，零依赖，用法和 `nice` / `nohup` 一样：**先写代理，再写要启动的程序**。

---

## 目录

- [为什么需要它](#为什么需要它)
- [安装](#安装)
- [桌面软件指南](#桌面软件指南)：[ChatGPT](#chatgpt-desktop--codex) · [Gemini](#gemini-桌面版windows) · [Cursor / VS Code](#cursor--vs-code) · [其他 Electron 软件](#其他-electron--chromium-软件) · [Epic / Grok（macOS）](#epic-games-launcher--grok-botmacos) · [做成快捷方式](#做成快捷方式)
- [确认真的走了代理](#确认真的走了代理)
- [常见问题](#常见问题)
- [命令参考](#命令参考)
- [编译](#编译)
- [推荐走代理的域名](#推荐走代理的域名)
- [更新记录](#更新记录)

---

## 为什么需要它

给单个软件挂代理，常见的两条路都有坑：

- **开系统全局代理**：浏览器、系统更新、网盘全都跟着走代理。而且不能「开一下等软件起来再关」——软件会盯着系统设置，你一关它就直连了。
- **只设 `HTTP_PROXY` 环境变量**：命令行工具认，但桌面软件大多不认。

proxify 会按目标程序的类型把该给的都给上，并且**只影响它启动的这一棵进程树**，本机回环（`localhost` / `127.0.0.1` / `::1`）默认直连：

- 命令行工具（curl / git / npm / Python / Go……）：环境变量齐全；
- Electron / Chromium / CEF / WebView2 / Qt WebEngine 类桌面软件：连同内核认的代理设置一起给，绝大多数**不需要改它的任何文件**；
- 个别对「被挂代理」有特殊要求的软件，proxify 会对其安装文件做少量处理，改了什么、怎么还原、升级后怎么办都写在下面的对应小节里。

---

## 安装

到 [Releases](https://github.com/suifei/proxify/releases/latest) 下载对应平台的文件，改成短名字放进 PATH。

| 系统 | 下载 | 放到哪里 |
|---|---|---|
| Windows x64 | `proxify-windows-amd64.exe` | 改名 `proxify.exe`，放到 `C:\tools\` 或任意 PATH 目录 |
| macOS Apple Silicon | `proxify-darwin-arm64` | `chmod +x` 后拷到 `/usr/local/bin/proxify` |
| macOS Intel | `proxify-darwin-amd64` | 同上 |
| Linux x64 | `proxify-linux-amd64` | 同上 |
| Linux ARM64 | `proxify-linux-arm64` | 同上 |

macOS 首次运行若提示「无法验证开发者」：

```bash
xattr -d com.apple.quarantine proxify
```

下文都以本地 HTTP 代理 `http://127.0.0.1:8080` 为例。Clash / mihomo 的混合端口通常是 **7890**，v2rayN 常见 **10808 / 10809**，请换成你自己代理软件里显示的端口。

---

## 桌面软件指南

> **第一步永远是：彻底退出原软件。**
> Cursor、ChatGPT 关掉窗口后通常还活在托盘里，再开一次只会唤醒旧的那份，新设置会被直接丢掉。请在托盘图标上右键 **Quit / 退出**，或者 `taskkill /F /IM Cursor.exe`；macOS 上按 **Cmd+Q**（只点红色关闭按钮不算退出）。proxify 发现目标已在运行时会打印警告。

### ChatGPT Desktop / Codex

```bat
proxify.exe http://127.0.0.1:8080 -app chatgpt
```

```bash
proxify http://127.0.0.1:8080 -app chatgpt        # macOS
```

就这一行。`-app codex` 是同一个东西 —— ChatGPT 和 Codex 现在是同一个软件包（Windows 商店包 `OpenAI.Codex`，macOS bundle id `com.openai.codex`）。

商店软件的安装路径每次自动更新都会变，写死在快捷方式里过几天就失效，所以要内置名字：`-app chatgpt` 每次启动都查当前位置。**不需要改它的任何文件**，实测界面、登录、对话、Agent 全部走代理。

macOS 上会在 `/Applications`、`~/Applications` 里找 `ChatGPT.app`（旧安装叫 `Codex.app`），启动后立刻返回。

`-v` 应该看到：

```
[proxify] target     = /Applications/ChatGPT.app/Contents/MacOS/ChatGPT
[proxify] desktop    = gui, chromium-kernel
[proxify] inject     = --proxy-server=http://127.0.0.1:8080 ...
```

如果提示 `is not the Electron build`，说明装的还是早期的原生（Swift）版 ChatGPT：它只跟系统代理走，任何设置都无效，升级到当前版本即可。

**其他商店软件**没有内置名字时，用通用写法 `appx:<PackageFamilyName>`：

```bat
proxify.exe http://127.0.0.1:8080 appx:OpenAI.Codex_2p2nqsd0c76g0
```

```powershell
# 查 PackageFamilyName
Get-AppxPackage *关键字* | select Name, PackageFamilyName
```

### Gemini 桌面版（Windows）

```bat
proxify.exe http://127.0.0.1:8080 -app gemini
```

Gemini 对「被挂代理」有特殊要求，常规手段都不生效。proxify 会自动在它的安装文件里做好配套处理，遇到看不懂的新格式则自动放弃、原样启动。你只需要知道这些：

- 一行命令就能上代理；不需要管理员，改动只发生在 `%LOCALAPPDATA%` 下的 Gemini 自己目录里，并留有备份；
- **平时照常双击图标不受任何影响**：不经 proxify 启动时，Gemini 的行为和没被处理过完全一样（若你的环境变量里配了 `HTTPS_PROXY`，开机自启的实例也会顺带走代理）；
- **Gemini 自动更新后不用管**：下次用 proxify（或你的快捷方式）启动时自动适配新版本；
- **撤销**：`proxify.exe --restore -app gemini` 一键还原；
- 一个可见的副作用：`Gemini.exe` 的文件属性里数字签名会显示「无效」。不影响运行，介意可用上面的命令还原。

`-v` 应该看到：

```
[proxify] target     = C:\Users\<you>\AppData\Local\Google\Gemini\app-<版本>\Gemini.exe
[proxify] gemini     = patched ...\app-<版本>\resources\app.asar
[proxify] inject     = (none)
```

看到 `inject = (none)` 不要奇怪——对这家软件，代理不是靠命令行参数生效的。

另注意：**重装 / 大版本升级走官方安装器时**，安装器只认「系统代理」——直连不通的环境，安装期间临时开一下系统代理，装完关回即可。

### Cursor / VS Code

```bat
proxify.exe -v http://127.0.0.1:8080 "%LOCALAPPDATA%\Programs\cursor\Cursor.exe"
```

路径不确定的话：让软件先正常跑起来，在任务管理器里右键 →「打开文件所在的位置」，复制那个 `.exe` 的完整路径。

| 软件 | Windows 默认位置 | macOS |
|---|---|---|
| Cursor | `%LOCALAPPDATA%\Programs\cursor\Cursor.exe` | `/Applications/Cursor.app` |
| VS Code | `%LOCALAPPDATA%\Programs\Microsoft VS Code\Code.exe` | `"/Applications/Visual Studio Code.app"` |

**Cursor 多出来的一层。** Cursor 的 Agent 和模型列表不吃常规代理设置，proxify 会往它的安装目录写一个 hook 文件（`resources\app\out\proxify-hook.cjs`，并在入口文件登记一行）。这个 hook 在不经 proxify 启动时**完全无感**，不改变任何行为。

启动时看到下面这行就说明注入成功：

```
[proxify] patched Node entry ...\resources\app\out\bootstrap-fork.js
```

- Cursor 自动更新会覆盖那行登记，**再用 proxify 启动一次就会重新注入**。
- 不想让 proxify 改文件就加 `--no-hook`。这时需要自己在 Cursor 的 settings.json 里写 `"http.proxy"` 和 `"cursor.general.disableHttp2": true`，Agent 才会走代理。
- 装在 `Program Files` 这类不可写的位置：用管理员身份跑一次 proxify 完成注入，之后照常普通启动。
- hook 的调试日志在系统临时目录的 `proxify-hook.log`。

### 其他 Electron / Chromium 软件

Antigravity、Windsurf、Trae、Chrome、Edge 以及各种 CEF 套壳，都是同一个用法：

```bat
proxify.exe http://127.0.0.1:8081 D:\Antigravity\Antigravity.exe
```

proxify 会自动识别浏览器内核并注入对应参数（个别软件魔改了目录特征、认不出来时，加 `-g` 强制按桌面软件处理）：

```bat
proxify.exe -g http://127.0.0.1:8080 "D:\path\to\App.exe"
```

> 不要对**非** Chromium 的程序用 `-g`：严格解析命令行的程序会因为不认识代理参数而拒绝启动。

**macOS 不要用 `open -a Cursor`。** `open` 走 Launch Services，proxify 设好的环境变量和参数带不进去，必须直接启动 `.app` 里的程序本体。不用自己去翻 —— 把 `.app` 交给 proxify 即可：

```bash
proxify http://127.0.0.1:8080 /Applications/Cursor.app
proxify http://127.0.0.1:8080 app:Cursor          # 同上，在 /Applications 和 ~/Applications 里按名字找
```

`.app` 里的程序一律按图形程序处理：启动后立即返回、不占终端。想留在前台看它的日志就加 `-w`。

### Epic Games Launcher / Grok Bot（macOS）

```bash
proxify -s socks5://127.0.0.1:8080 -app grok    # xAI Grok 桌面版（Grok Bot.app）
proxify -s socks5://127.0.0.1:8080 -app epic    # Epic Games Launcher
```

- Grok Bot 和 ChatGPT 同类，用法完全相同。
- Epic Games Launcher 只认自家代理参数、且只支持 HTTP 代理，proxify 会自动换成它的写法。示例端口用 v2rayN / Clash 的「混合端口」即可（同一个端口两种协议都收）。
- Windows 版 Epic 同理：`proxify --http-proxy http://127.0.0.1:8080 "...\EpicGamesLauncher.exe"`（`--http-proxy` 是通用开关，不限于 `-app epic`）。
- 这几款都要先彻底退出旧实例再启动（见本节开头）。

### 做成快捷方式

**Windows** —— 桌面上建一个 `ChatGPT-代理.bat`：

```bat
@echo off
proxify.exe http://127.0.0.1:8080 -app chatgpt
if errorlevel 1 pause
```

Cursor 这类有固定路径的：

```bat
@echo off
set PROXY=http://127.0.0.1:8080
set APP=%LOCALAPPDATA%\Programs\cursor\Cursor.exe

if not exist "%APP%" (
    echo 找不到 Cursor: %APP%
    pause
    exit /b 1
)

proxify.exe %PROXY% "%APP%"
if errorlevel 1 pause
```

图形程序启动后 proxify 立刻返回，黑框一闪就没。想连闪都不要：给 bat 建个快捷方式，属性里「运行」选「最小化」；或者快捷方式的目标直接写
`C:\tools\proxify.exe http://127.0.0.1:8080 -app chatgpt`。以后点这个快捷方式，别点官方原来那个。

**macOS** —— 存成 `~/bin/cursor-proxy.command`，`chmod +x` 后双击（首次被拦截就右键 → 打开）：

```bash
#!/bin/bash
exec /usr/local/bin/proxify http://127.0.0.1:8080 /Applications/Cursor.app
```

ChatGPT 同理，最后一行换成 `exec /usr/local/bin/proxify http://127.0.0.1:8080 -app chatgpt`。

**Linux** —— `~/.local/share/applications/cursor-proxify.desktop`：

```ini
[Desktop Entry]
Name=Cursor (proxify)
Exec=/usr/local/bin/proxify http://127.0.0.1:8080 /usr/share/cursor/cursor
Terminal=false
Type=Application
Icon=cursor
```

---

## 确认真的走了代理

1. 加 `-v` 启动，核对打印出来的内容：

   ```
   [proxify] HTTP_PROXY  = http://127.0.0.1:8080
   [proxify] target     = C:\Program Files\WindowsApps\OpenAI.Codex_...\app\ChatGPT.exe
   [proxify] desktop    = gui, chromium-kernel
   [proxify] detach     = yes
   [proxify] inject     = --proxy-server=http://127.0.0.1:8080 --proxy-bypass-list=localhost;127.0.0.1;::1 --disable-quic --disable-http2
   ```

   `chromium-kernel` 表示识别到了浏览器内核；Cursor / VS Code 还会多一个 `vscode-family`。

2. 打开代理软件的连接日志（Clash 的「连接」页、v2rayN 的 `guiLogs\Vaccess_*.txt`），在软件里发一条消息，日志里应该出现 `chatgpt.com`、`api2.cursor.sh` 之类的连接。

3. 系统设置里的「使用代理服务器」保持关闭。那是全局的，和 proxify 无关。

---

## 常见问题

**启动了，但代理日志里没有流量。**
十有八九是旧实例没退干净（见[上面](#桌面软件指南)）。其次看日志里的出站是不是 `DIRECT`：有连接记录但走了直连，是你代理软件的分流规则问题，临时切全局模式验证一下。

**Cursor 窗口正常，Agent / 模型列表连不上。**
hook 没注入上。确认启动输出里有 `patched Node entry`；Cursor 刚更新过的话重新用 proxify 启动一次。如果输出里有 `WARNING: could not write / patch`，说明安装目录没有写权限：用管理员身份跑一次完成注入即可。

**ChatGPT 语音提示 “Voice chat took too long to start”，重试一次又好了。**
多半是代理节点延迟太高。语音要在几秒内完成信令加十几个来回的媒体握手，节点单程超过 1 秒时，第一次（冷连接）就会超时，重试时连接已经热了所以能成。用这条命令量一下（macOS / Linux 把 `NUL` 换成 `/dev/null`），第二个数（TLS 握手完成）最好在 0.5 秒以内：

```bash
curl -x http://127.0.0.1:8080 -o NUL -s -w "%{time_connect} %{time_appconnect} %{time_starttransfer}\n" https://api.openai.com/v1/models
```

另外要知道：语音通话有一部分媒体流走 UDP，能否经代理取决于你的代理节点是否支持；不支持时会自动退回可用的传输方式。

**公司内网的地址不想走代理。**
回环默认已经绕过，`-n` 只需要写额外的：

```bat
proxify.exe -n ".corp.local,10.0.0.0/8" http://127.0.0.1:8080 -app chatgpt
```

已有的 `NO_PROXY` 环境变量也会被合并进来。

**用 SOCKS5 代理。**

```bat
proxify.exe -s socks5://127.0.0.1:7891 -app chatgpt
```

**程序因为不认识代理参数拒绝启动。**
那它不是浏览器内核类程序，去掉 `-g`；若是自动识别误判，加 `--no-flags`（环境变量照设，只是不追加启动参数）。

---

## 命令参考

```
proxify [options] <proxy_url> <command> [args...]
proxify [options] <proxy_url> -app <name> [args...]
```

| 选项 | 说明 |
|---|---|
| `<url>` | HTTP/HTTPS 代理地址，位置参数，如 `http://127.0.0.1:8080` |
| `-s <url>` | SOCKS 代理，如 `socks5://127.0.0.1:1080`。可与 HTTP 代理同时给 |
| `-app <name>` | 按内置名字启动：`chatgpt` / `codex` / `gemini`（Windows）；macOS 另有 `epic`、`grok`。名字后面的参数原样传给软件。也可写 `-a`、`--app` |
| `appx:<family>` | 写在 `<command>` 的位置（Windows）：按包名启动商店 / MSIX 软件，安装路径随更新变化也能跟上 |
| `latest:<目录>\<exe>` | 写在 `<command>` 的位置（Windows）：取 `<目录>` 下版本号最高的子目录里的 `<exe>`，适配每次更新换目录的安装布局；没有版本子目录时用 `<目录>` 里的同名文件 |
| `app:<Name>`、`*.app` | 写在 `<command>` 的位置（macOS）：按名字在 `/Applications`、`~/Applications` 里找应用，或直接给 `.app` 路径 |
| `-n <hosts>` | **追加**绕过代理的主机；回环地址永远直连 |
| `-g`, `--gui` | 桌面模式：启动后立即返回，并强制按桌面软件注入 |
| `-w`, `--wait` | 等待目标退出并转发退出码（控制台程序的默认行为） |
| `--no-flags` | 不追加代理启动参数，只设环境变量 |
| `--no-hook` | 不改动目标程序文件（Cursor / VS Code 的 hook、Gemini 的处理都跳过） |
| `--http-proxy` | 按 Epic 这类软件的自家代理参数注入（`-app epic` 已内置） |
| `--restore` | 还原对 Gemini 桌面版的改动并退出：`proxify --restore -app gemini` |
| `-v` | 启动前打印实际生效的配置 |
| `-h` | 帮助 |

```bash
# 命令行工具
proxify http://127.0.0.1:8080 curl https://example.com
proxify socks5://127.0.0.1:1080 curl https://example.com

# HTTP + SOCKS 同时给
proxify http://127.0.0.1:8080 -s socks5://127.0.0.1:1080 my_app arg1

# 参数里有和 proxify 选项撞名的，用 -- 隔开
proxify http://127.0.0.1:8080 -- my_app -v
```

---

## 编译

纯 C99，单文件，零外部依赖。

| 平台 | 命令 |
|---|---|
| Linux / macOS | `gcc -O2 -o proxify proxify.c` |
| Windows (MinGW) | `gcc -O2 -o proxify.exe proxify.c` |
| Windows (MSVC) | `cl /O2 /Fe:proxify.exe proxify.c` |
| Windows (TCC) | `tcc -o proxify.exe proxify.c` |

从 Linux / WSL2 交叉编译 Windows 版：

```bash
sudo apt install -y mingw-w64
x86_64-w64-mingw32-gcc -O2 -o proxify.exe proxify.c
```

改了 `proxify-hook.js` 之后要重新生成内嵌副本：

```bash
python _gen_hook_inc.py
```

推送 `v*` 标签时，GitHub Actions 会自动编译 Windows / macOS / Linux（amd64 + arm64）并发布到 Releases。

---

## 推荐走代理的域名

用规则分流（Clash、Surge 等）时，下面这些域名建议走代理。覆盖 VS Code 扩展市场、GitHub 资源、微软身份认证、Azure 和 Google 账号：

```
https://open-vsx.org
https://*.visualstudio.com
https://*.microsoft.com
https://aka.ms
https://*.gallerycdn.vsassets.io
https://*.github.com
https://login.microsoftonline.com
https://*.vscode.dev
https://*.github.dev
https://gh.io
https://portal.azure.com
https://raw.githubusercontent.com
https://private-user-images.githubusercontent.com
https://avatars.githubusercontent.com
https://accounts.google.com
https://*.google.com
https://*.goog
https://*.google
```

ChatGPT / Codex 还需要：`chatgpt.com`、`*.chatgpt.com`、`*.openai.com`、`*.oaistatic.com`、`*.oaiusercontent.com`，以及语音用到的若干 Azure 媒体服务器（以纯 IP 出现，规则里按 IP 段或用全局模式处理）。

Gemini 桌面版还需要：`gemini.google.com`、`cloudcode-pa.googleapis.com`、`generativelanguage.googleapis.com`。

---

## 更新记录

**1.6.0**
- 支持 Gemini 桌面版：`-app gemini` 一行上代理，自动跟随它的更新，`--restore` 一键还原。
- 新增 `latest:<目录>\<exe>` 写法：适配每次更新换目录的安装布局。
- macOS 新增 Epic Games Launcher（`-app epic`，Windows 版可用 `--http-proxy`）与 Grok 桌面版（`-app grok`）。
- 对 Gemini 的改动保证「要么完整生效、要么保持原样」，任何异常都不会影响软件本身启动。

**1.5.0**
- 适配 macOS 版 ChatGPT（现版安装包）；`<command>` 可直接给 `.app` 路径或 `app:<Name>`，`.app` 启动后立即返回（`-w` 改回等待）。

**1.4.0**
- 新增 `-app chatgpt`（`codex` 同义）与 `appx:<PackageFamilyName>`：商店软件安装路径随更新变化也能正常启动。
- 修复：脚本捕获输出（如 `proxify ... | findstr`）启动图形程序时不再卡住。

**1.3.0**
- Cursor / VS Code 的 Agent 流量完整走代理。

**1.1.0**
- 自动识别 Electron / CEF / Chromium 类软件并挂上代理；支持 WebView2、Qt WebEngine；Windows 图形程序不再占住控制台；本机回环默认直连；跨平台自动构建发布。

---

## License

[MIT](LICENSE) © 2026 [suifei](https://github.com/suifei)

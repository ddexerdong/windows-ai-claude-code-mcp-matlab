# Windows 配置 Claude Code + 国产模型 + MATLAB MCP + Simulink Agentic Toolkit 完整教程

> 本文档只提供教程、配置说明、验证流程和检查清单。所有安装命令请由客户在 Windows 电脑上确认后自行执行。所有 API Key、Base URL、模型名示例均为占位符或“以官方文档为准”。

## 1. 总体架构说明

Claude Code 是 AI 编程工作台；DeepSeek、Qwen、GLM、Kimi 等国产或第三方模型是可切换的 AI 大脑；CC Switch 用于保存和切换模型配置；MATLAB MCP Core Server 是 Claude Code 连接本机 MATLAB 的桥梁；Simulink Agentic Toolkit 让 AI Agent 通过 MATLAB MCP Core Server 读取、查询、编辑和测试 Simulink 模型。

```mermaid
flowchart LR
    A["Claude Code<br/>AI 编程工作台"] --> B["CC Switch / 模型配置"]
    B --> C["国产模型 API<br/>DeepSeek / Qwen / GLM / Kimi"]
    A --> D["MCP"]
    D --> E["MATLAB MCP Core Server"]
    E --> F["MATLAB / Simulink"]
    F --> G["Simulink Agentic Toolkit"]
```

核心目标：客户最终能在 Claude Code 中调用 MATLAB，读取和运行 MATLAB 代码，并通过 Simulink Agentic Toolkit 与已打开的 Simulink 模型交互。

## 2. 客户安装前需要准备什么

| 环境/账号 | 是否必须 | 用途 |
|---|---|---|
| Windows 10/11 | 必须 | 操作系统 |
| Claude Code | 必须 | AI 编程助手 |
| Git for Windows | 推荐必须 | Git Bash 和版本管理 |
| VS Code | 推荐 | 编辑项目 |
| MATLAB R2023a 或更高 | MATLAB/Simulink 连接必须 | 运行 MATLAB 和 Toolkit |
| Simulink | Simulink 连接必须 | 模型交互 |
| MATLAB License | 必须 | 合法使用 MATLAB |
| Simulink License | 必须 | 合法使用 Simulink |
| Python 3.10+ | 推荐 | 辅助脚本 |
| Node.js LTS | 推荐 | CLI 工具兼容 |
| CC Switch | 推荐 | 切换模型 |
| DeepSeek/Qwen/GLM/Kimi API Key | 如需国产模型则必须 | 调用国产模型 |

必须提醒：

- 没有 MATLAB/Simulink 授权，不能完成真实连接验证。
- MATLAB MCP Core Server 不是替代 MATLAB，而是让 AI 调用本机 MATLAB。
- Simulink Agentic Toolkit 也不是替代 Simulink，必须本机有 Simulink。
- 如果客户只要求“接口配置”，不包含具体仿真模型开发。
- MATLAB MCP Core Server 官方要求 MATLAB R2021a 或更高版本，并支持最近五年的 MATLAB 版本；Simulink Agentic Toolkit 官方要求 MATLAB R2023a 或更高版本。为了同时满足二者，本文按 MATLAB R2023a+ 规划。

## 3. 推荐目录结构

建议客户使用英文、无特殊符号、固定的工具目录：

```text
C:\AI-Tools\
├── ClaudeCode\
├── CC-Switch\
├── MathWorks-MCP\
├── Projects\
│   └── matlab-simulink-demo\
├── Docs\
└── Backup\
```

目录规范：

- 不要使用中文路径。
- 不要放在桌面。
- 不要让路径带特殊符号。
- 尽量使用英文路径。
- Windows 路径有空格时，命令中必须加英文双引号。

## 4. 安装 Git for Windows

下载网站：https://git-scm.com/download/win

PowerShell / CMD 验证：

```powershell
git --version
```

检查 Git Bash：

```powershell
"C:\Program Files\Git\bin\bash.exe" --version
```

如果找不到 Git，请重新安装 Git for Windows，并确认安装时勾选加入 PATH。Claude Code 官方文档建议 Windows 原生环境安装 Git for Windows；如果未安装，Claude Code 会退回 PowerShell 工具，具体行为以官方文档为准。

## 5. 安装 Claude Code

官方文档：

- Claude Code 官方文档：https://code.claude.com/docs/
- Quickstart：https://code.claude.com/docs/en/quickstart
- Setup：https://code.claude.com/docs/en/setup

列出官方安装方式，实际安装以官方文档为准。

PowerShell：

```powershell
irm https://claude.ai/install.ps1 | iex
```

CMD：

```cmd
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

WinGet：

```powershell
winget install Anthropic.ClaudeCode
```

验证：

```powershell
claude --version
claude
```

登录：

```text
/login
```

基础测试，在 Claude Code 中输入：

```text
请创建 hello.md，写入 hello claude。
```

预期：当前项目目录出现 `hello.md`，内容包含 `hello claude`。

## 6. 配置国产模型和 CC Switch

CC Switch 用途：

- 保存不同 Provider 的模型配置。
- 在 DeepSeek、Qwen、GLM、Kimi 等配置之间切换。
- 填入 API Key、Base URL、Model Name 后 Apply / Switch。
- 切换后建议重启 Claude Code，避免旧配置缓存。

下载与说明：

- CC Switch 官方网站：https://ccswitch.io/
- CC Switch GitHub：https://github.com/farion1231/cc-switch
- CC Switch Releases：https://github.com/farion1231/cc-switch/releases

DeepSeek 示例：

```text
Provider Name: DeepSeek
API Key: <YOUR_DEEPSEEK_KEY>
Base URL: 以 DeepSeek 官方文档为准
Model Name: 以 DeepSeek 官方文档为准
```

Qwen 示例：

```text
Provider Name: Qwen
API Key: <YOUR_QWEN_KEY>
Base URL: 以 DashScope OpenAI Compatible 官方文档为准
Model Name: qwen-plus / qwen-max / qwen-coder 等，以官方文档为准
```

其他 Provider：

| Provider | 申请入口 | 文档/说明 |
|---|---|---|
| DeepSeek | https://platform.deepseek.com/ | https://api-docs.deepseek.com/ |
| Qwen / DashScope | https://bailian.console.aliyun.com/ | https://help.aliyun.com/zh/model-studio/ |
| 智谱 GLM | https://open.bigmodel.cn/ | 模型名和接口格式以官方文档为准 |
| Kimi / Moonshot | https://platform.moonshot.cn/ | 模型名和接口格式以官方文档为准 |
| SiliconFlow | https://siliconflow.cn/ | 模型名和接口格式以官方文档为准 |
| OpenRouter | https://openrouter.ai/ | 多模型聚合接口，使用前确认合规和计费 |

安全提醒：

- 不要泄露 API Key。
- 不要上传 GitHub。
- 不要发给陌生人。
- 不要推荐或使用不明低价中转站。
- 不要把客户密钥写进文档、截图、聊天记录或公开仓库。

## 7. 安装和验证 MATLAB

要求客户先确认 MATLAB 已安装，且授权可用。

PowerShell / CMD 检查 MATLAB 是否能在命令行调用：

```powershell
where matlab
```

如果能找到，测试：

```powershell
matlab -batch "disp('MATLAB OK')"
```

如果找不到：

- 说明 MATLAB 未加入 PATH。
- 需要添加 MATLAB `bin` 路径，例如：

```text
C:\Program Files\MATLAB\R2024b\bin
```

验证 MATLAB 版本：

```powershell
matlab -batch "disp(version)"
```

验证工具箱：

```powershell
matlab -batch "ver"
```

验证 Simulink 是否安装并授权：

```powershell
matlab -batch "disp(license('test','Simulink'))"
```

正确现象：输出 `1` 表示 Simulink 许可可用，输出 `0` 表示不可用、未授权或当前账号无许可。

## 8. 配置 MATLAB MCP Core Server

MATLAB MCP Core Server 是 MathWorks 官方 MCP Server，可让 Claude Code 启动/退出 MATLAB、写和运行 MATLAB 代码、检查 MATLAB 代码。

官方来源：

- GitHub：https://github.com/matlab/matlab-mcp-core-server
- 产品页：https://ww2.mathworks.cn/products/matlab-mcp-core-server.html
- Claude Code MCP 文档：https://docs.claude.com/en/docs/claude-code/mcp

基于官方 GitHub 说明：

1. 安装 MATLAB R2021a 或更高版本，并加入系统 PATH。
2. MATLAB MCP Core Server 支持最近五年的 MATLAB 版本。
3. Windows 下载最新 Release 中的 Windows binary。
4. 或者从源码构建，需要 Go。
5. Claude Code 添加 MCP Server 的命令格式如下。

PowerShell / CMD，基础添加：

```powershell
claude mcp add --transport stdio matlab -- C:\fullpath\to\matlab-mcp-core-server-win64.exe
```

如果路径有空格，请加引号：

```powershell
claude mcp add --transport stdio matlab -- "C:\AI-Tools\MathWorks-MCP\matlab-mcp-core-server-win64.exe"
```

如果需要指定初始工作目录：

```powershell
claude mcp add --transport stdio matlab -- "C:\fullpath\to\matlab-mcp-core-server-win64.exe" --initial-working-folder=C:\AI-Tools\Projects\matlab-simulink-demo
```

如果需要指定 MATLAB 安装目录：

```powershell
claude mcp add --transport stdio matlab -- "C:\fullpath\to\matlab-mcp-core-server-win64.exe" --matlab-root="C:\Program Files\MATLAB\R2024b"
```

如果需要 nodesktop：

```powershell
claude mcp add --transport stdio matlab -- "C:\fullpath\to\matlab-mcp-core-server-win64.exe" --matlab-display-mode=nodesktop
```

删除 MCP：

```powershell
claude mcp remove matlab
```

注意：

- Windows 路径如果有空格，命令中要加引号。
- 例如 `C:\Program Files\MATLAB\R2024b` 需要注意引号。
- 路径以客户电脑实际安装位置为准。
- MATLAB MCP 的参数、工具列表和安全说明以 MathWorks 官方 GitHub 为准。

## 9. 验证 MATLAB MCP 是否正常

在 Claude Code 中测试：

```text
请检测当前 MATLAB 安装和工具箱。
```

```text
请运行 MATLAB 代码：disp("MATLAB MCP connected")
```

```text
请在当前项目中创建 test_matlab.m，内容为 disp("Hello from MATLAB")，然后运行它。
```

```text
请检查 test_matlab.m 的代码质量。
```

预期：

- Claude 能调用 MATLAB。
- 能返回 MATLAB 输出。
- 能运行 `.m` 文件。
- 能检测 toolbox。

如果失败，排查：

- MATLAB 是否加入 PATH。
- MCP binary 路径是否正确。
- Claude Code MCP 配置是否成功。
- MATLAB 许可是否可用。
- Windows 防火墙或权限是否阻止。

## 10. 安装 Simulink Agentic Toolkit

Simulink Agentic Toolkit 给 AI Agent 提供 Simulink 模型读取、编辑、查询、测试等能力，并通过 MATLAB MCP Core Server 连接 MATLAB/Simulink。

官方来源：

- GitHub：https://github.com/matlab/simulink-agentic-toolkit
- 产品页：https://ww2.mathworks.cn/products/simulink-agentic-toolkit.html

官方要求：

- MATLAB R2023a 或更高版本。
- 已安装 Simulink。
- 支持的 AI coding agent，比如 Claude Code、Codex、Copilot、Gemini CLI。
- Simulink Test 是可选，仅 `model_test` 需要。
- System Composer、Simscape、Stateflow 是可选增强。

推荐自动安装流程：

1. 从 Simulink Agentic Toolkit GitHub Releases 下载 `agenticToolkitInstaller.mltbx`。
2. 在 MATLAB 中安装该 toolbox。
3. 在 MATLAB 命令窗口运行：

```matlab
setupAgenticToolkit("install")
```

4. 后续新增 agent：

```matlab
setupAgenticToolkit("configure")
```

5. 更新：

```matlab
setupAgenticToolkit("update")
```

6. MATLAB 会下载 MCP server binary 和 toolkit 文件，并引导配置 coding agent。

如果需要初始化 Simulink Toolkit：

```matlab
addpath("~/.matlab/agentic-toolkits/simulink")
satk_initialize
```

注意：Windows 下如果路径不同，以 MATLAB 实际安装路径和 toolkit 实际路径为准。

## 11. 验证 Simulink Agentic Toolkit 是否正常

在 MATLAB 中打开 Simulink 示例：

```matlab
open_system("f14")
```

或者：

```matlab
openExample("simulink/AddBlockToModelFromLibraryExample")
open_system("f14")
```

然后在 Claude Code 中问：

```text
Describe the structure of the currently open model.
```

中文测试：

```text
请描述当前打开的 Simulink 模型结构。
请读取当前模型的子系统、输入输出和主要模块。
请检查当前 Simulink 模型是否可以仿真。
请不要修改模型，只做读取和分析。
```

预期：

- AI 能识别当前打开的 Simulink 模型。
- 能读取模型结构。
- 能查询模块和参数。
- 不报 MCP tool unavailable。
- 不报 MATLAB connection error。

## 12. 最小验收清单

### Claude Code

- [ ] `claude --version` 正常。
- [ ] `claude` 能启动。
- [ ] `/login` 正常。
- [ ] 能创建 `hello.md`。

### 国产模型

- [ ] CC Switch 能打开。
- [ ] DeepSeek/Qwen Provider 已配置。
- [ ] 切换后 Claude Code 能回复。
- [ ] 没有 API Key error / model not found。

### MATLAB

- [ ] `where matlab` 能找到。
- [ ] `matlab -batch "disp('MATLAB OK')"` 正常。
- [ ] `license('test','Simulink')` 输出 `1`。

### MATLAB MCP

- [ ] `claude mcp add` 成功。
- [ ] Claude 能运行 MATLAB 代码。
- [ ] Claude 能运行 `.m` 文件。

### Simulink

- [ ] MATLAB 能打开 Simulink。
- [ ] `open_system("f14")` 正常。
- [ ] Claude 能描述当前 Simulink 模型结构。

## 13. 客户使用说明

以后使用时：

1. 打开 CC Switch，确认模型 Provider。
2. 打开项目目录。
3. 启动 `claude`。
4. 如果要用 MATLAB，确认 MATLAB 已安装并许可可用。
5. 如果要用 Simulink，先在 MATLAB 中打开模型。
6. 在 Claude Code 中让 AI 分析或运行 MATLAB/Simulink。

建议客户保存：

- Claude Code 版本截图。
- CC Switch Provider 配置截图，注意遮挡 API Key。
- `where matlab` 输出截图。
- MATLAB MCP 添加成功截图。
- Claude Code 调用 MATLAB 输出截图。
- Claude Code 读取 Simulink 模型结构截图。

## 14. 常见问题 FAQ

### 1. claude 不是内部或外部命令

- 现象：PowerShell/CMD 输入 `claude` 报找不到命令。
- 可能原因：Claude Code 未安装成功，或安装目录未加入 PATH。
- 解决方法：重新打开终端；执行 `claude --version`；按官方文档重新安装；必要时检查用户 PATH。

### 2. Git 找不到

- 现象：`git --version` 报错。
- 可能原因：未安装 Git for Windows，或 PATH 未生效。
- 解决方法：从 https://git-scm.com/download/win 安装；重新打开终端；检查 `"C:\Program Files\Git\bin\bash.exe" --version`。

### 3. CC Switch 切换不生效

- 现象：切换 Provider 后 Claude Code 仍使用旧模型。
- 可能原因：未 Apply；Claude Code 未重启；配置写入位置与当前 Claude Code 不一致。
- 解决方法：在 CC Switch 中重新 Apply / Switch；关闭并重启 Claude Code；检查 CC Switch 官方说明。

### 4. API Key 无效

- 现象：Claude Code 或 Provider 返回认证失败。
- 可能原因：密钥复制错误、过期、余额不足、平台权限未开通。
- 解决方法：登录对应平台重新生成；确认没有多余空格；确认账号余额与模型权限。

### 5. model not found

- 现象：模型不存在或不可用。
- 可能原因：Model Name 写错；模型未对当前账号开放；Base URL 写错。
- 解决方法：按 DeepSeek、DashScope、智谱、Moonshot、SiliconFlow、OpenRouter 官方文档填写。

### 6. MATLAB 找不到

- 现象：`where matlab` 无输出。
- 可能原因：MATLAB 未安装或未加入 PATH。
- 解决方法：确认 MATLAB 安装；把 `C:\Program Files\MATLAB\R20xx\bin` 加入 PATH；重启终端。

### 7. matlab -batch 运行失败

- 现象：`matlab -batch "disp('MATLAB OK')"` 报错。
- 可能原因：MATLAB 安装损坏、许可不可用、路径权限问题。
- 解决方法：先从 Windows 开始菜单打开 MATLAB；检查 License；再回到命令行验证。

### 8. license('test','Simulink') 返回 0

- 现象：Simulink 许可检测输出 `0`。
- 可能原因：未购买 Simulink、当前账号无许可、许可服务器不可达。
- 解决方法：客户自行解决授权；联系单位管理员或 MathWorks 支持。

### 9. MATLAB MCP 添加失败

- 现象：`claude mcp add` 报路径或参数错误。
- 可能原因：MCP binary 路径错误、Windows 路径有空格但未加引号。
- 解决方法：使用绝对路径；给带空格路径加引号；先确认文件存在。

### 10. MCP tool unavailable

- 现象：Claude Code 中看不到 MATLAB 工具。
- 可能原因：MCP 未成功注册、Claude Code 未重启、配置作用域不对。
- 解决方法：重新执行 `claude mcp add`；重启 Claude Code；查看 Claude Code MCP 官方文档。

### 11. Claude 能聊天但不能调用 MATLAB

- 现象：模型回复正常，但无法运行 MATLAB。
- 可能原因：只配置了模型，没有配置 MCP；MATLAB MCP Server 未启动；许可不可用。
- 解决方法：确认 `claude mcp add` 成功；验证 `where matlab` 和 `matlab -batch`。

### 12. Simulink 模型无法读取

- 现象：Claude 无法描述当前模型。
- 可能原因：MATLAB 中未打开模型；Toolkit 未初始化；Simulink 未授权。
- 解决方法：在 MATLAB 中执行 `open_system("f14")`；执行 `satk_initialize`；检查许可。

### 13. f14 示例打不开

- 现象：`open_system("f14")` 报错。
- 可能原因：当前版本示例变化、Simulink 未安装、路径异常。
- 解决方法：尝试 `openExample("simulink/AddBlockToModelFromLibraryExample")`；以 MathWorks 官方示例为准。

### 14. Simulink Toolkit 安装失败

- 现象：`setupAgenticToolkit("install")` 报错。
- 可能原因：MATLAB 版本低于 R2023a；网络无法下载文件；权限不足。
- 解决方法：升级 MATLAB；检查网络；以管理员或有写权限的用户安装；以官方文档为准。

### 15. Windows 路径空格导致命令失败

- 现象：命令把 `C:\Program Files` 拆成两段。
- 可能原因：路径未加英文双引号。
- 解决方法：写成 `"C:\Program Files\MATLAB\R2024b"`。

### 16. 客户没有 MATLAB 授权怎么办

- 现象：MATLAB 或 Simulink 无法启动或许可检测失败。
- 可能原因：没有正版授权。
- 解决方法：客户自行购买或申请单位授权；交付范围只能完成文档和接口配置说明，不能完成真实连接验证。

## 官方网站汇总

| 网站 | 用途 |
|---|---|
| https://code.claude.com/docs/ | 查看 Claude Code 安装、配置、权限、MCP、Windows 设置 |
| https://code.claude.com/docs/en/quickstart | 查看 `claude` 命令、登录、基础使用 |
| https://code.claude.com/docs/en/setup | 查看 Windows 安装方式、Git Bash、PowerShell/CMD 差异 |
| https://docs.claude.com/en/docs/claude-code/mcp | 查看如何给 Claude Code 添加 MCP Server |
| https://code.claude.com/docs/en/settings | 查看 `settings.json`、配置位置、权限配置 |
| https://code.claude.com/docs/en/env-vars | 查看环境变量、API Key、Base URL 等配置 |
| https://ccswitch.io/ | 下载和了解 CC Switch |
| https://github.com/farion1231/cc-switch | 查看源码、Release、安全提醒 |
| https://github.com/farion1231/cc-switch/releases | 下载 Windows 安装包 |
| https://git-scm.com/download/win | 安装 Git 和 Git Bash |
| https://code.visualstudio.com/ | 作为代码编辑器 |
| https://www.python.org/downloads/windows/ | 安装 Python，辅助运行脚本或工具链 |
| https://nodejs.org/ | 部分 CLI 工具可能需要 |
| https://github.com/matlab/matlab-mcp-core-server | 下载和配置 MATLAB MCP Core Server |
| https://ww2.mathworks.cn/products/matlab-mcp-core-server.html | 查看官方说明 |
| https://github.com/matlab/simulink-agentic-toolkit | 下载和配置 Simulink Agentic Toolkit |
| https://ww2.mathworks.cn/products/simulink-agentic-toolkit.html | 查看官方说明 |
| https://www.mathworks.com/products/matlab.html | 确认 MATLAB 安装和许可 |
| https://www.mathworks.com/products/simulink.html | 确认 Simulink 安装和许可 |
| https://platform.deepseek.com/ | 申请 DeepSeek API Key |
| https://api-docs.deepseek.com/ | 查看 Base URL、模型名和调用格式 |
| https://bailian.console.aliyun.com/ | 申请 Qwen API Key |
| https://help.aliyun.com/zh/model-studio/ | 查看 Qwen OpenAI Compatible 接口和模型名 |
| https://open.bigmodel.cn/ | 申请 GLM API Key |
| https://platform.moonshot.cn/ | 申请 Kimi API Key |
| https://siliconflow.cn/ | 申请国产/开源模型 API Key |
| https://openrouter.ai/ | 使用多模型聚合接口 |

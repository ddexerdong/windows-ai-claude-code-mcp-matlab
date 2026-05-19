# MATLAB MCP + Simulink Agentic Toolkit 安装与验证极简版

> 目标：只解决一件事，让 Claude Code 能通过 MathWorks 官方 MCP 接入本机 MATLAB，并能通过 Simulink Agentic Toolkit 读取当前打开的 Simulink 模型。Claude Code 本身、模型切换、API Key 不在本文范围内。

## 0. 官方来源

只看这 4 个：

| 官方页面 | 用途 |
|---|---|
| https://github.com/matlab/matlab-mcp-core-server | MATLAB MCP Core Server 安装、Claude Code 接入命令、参数、工具列表 |
| https://ww2.mathworks.cn/products/matlab-mcp-core-server.html | MathWorks 产品页，确认 MATLAB MCP 的官方定位和工具能力 |
| https://github.com/matlab/simulink-agentic-toolkit | Simulink Agentic Toolkit 安装、初始化、验证流程 |
| https://ww2.mathworks.cn/products/simulink-agentic-toolkit.html | MathWorks 产品页，确认 Simulink Agentic Toolkit 的官方定位 |

## 1. 先选路线

| 你的目标 | 推荐做法 |
|---|---|
| 只让 Claude Code 运行 MATLAB 代码和 `.m` 文件 | 看第 3 节，手动接 MATLAB MCP Core Server |
| 让 Claude Code 读取和分析 Simulink 模型 | 看第 4 节，优先用 `setupAgenticToolkit("install")` 自动接入 |
| 自动接入失败 | 看第 4.3 节的手动兜底命令 |

一句话建议：如果目标包含 Simulink，优先走 Simulink Agentic Toolkit 的自动安装流程，不要先手动折腾 MATLAB MCP。

## 2. 先确认本机 MATLAB / Simulink 可用

PowerShell 或 CMD：

```powershell
where matlab
matlab -batch "disp('MATLAB OK')"
matlab -batch "disp(version)"
matlab -batch "disp(license('test','Simulink'))"
```

判断：

- `where matlab` 能找到 MATLAB，说明 MATLAB 已加入 PATH。
- `MATLAB OK` 能输出，说明 MATLAB 命令行能启动。
- `license('test','Simulink')` 输出 `1`，说明 Simulink license 可用。
- 如果输出 `0`，先解决 Simulink 授权，不然后续 Simulink 验证一定过不了。

如果 `where matlab` 找不到，把 MATLAB 的 `bin` 目录加入 PATH，例如：

```text
C:\Program Files\MATLAB\R2024b\bin
```

## 3. 只接 MATLAB MCP Core Server

适合：你只想先让 Claude Code 能运行 MATLAB 代码、运行 `.m` 文件、检测 toolbox。

### 3.1 下载 MATLAB MCP Core Server

从官方 GitHub Release 下载 Windows binary：

```text
https://github.com/matlab/matlab-mcp-core-server/releases
```

建议放到固定目录，例如：

```text
C:\AI-Tools\MathWorks-MCP\matlab-mcp-core-server-win64.exe
```

官方要求：

- MATLAB R2021a 或更高版本。
- MATLAB MCP Core Server 支持最近五年的 MATLAB 版本。
- MATLAB 建议加入系统 PATH。

### 3.2 添加到 Claude Code

PowerShell 或 CMD：

```powershell
claude mcp add --transport stdio matlab -- "C:\AI-Tools\MathWorks-MCP\matlab-mcp-core-server-win64.exe"
```

如果要指定 MATLAB 安装目录：

```powershell
claude mcp add --transport stdio matlab -- "C:\AI-Tools\MathWorks-MCP\matlab-mcp-core-server-win64.exe" --matlab-root="C:\Program Files\MATLAB\R2024b"
```

如果要指定 MATLAB 初始工作目录：

```powershell
claude mcp add --transport stdio matlab -- "C:\AI-Tools\MathWorks-MCP\matlab-mcp-core-server-win64.exe" --initial-working-folder="C:\AI-Tools\Projects\matlab-demo"
```

如果不想显示完整 MATLAB Desktop：

```powershell
claude mcp add --transport stdio matlab -- "C:\AI-Tools\MathWorks-MCP\matlab-mcp-core-server-win64.exe" --matlab-display-mode=nodesktop
```

删除重配：

```powershell
claude mcp remove matlab
```

### 3.3 验证 MATLAB MCP

重启 Claude Code，然后问：

```text
请检测当前 MATLAB 安装和工具箱。
```

再问：

```text
请运行 MATLAB 代码：disp("MATLAB MCP connected")
```

再问：

```text
请在当前目录创建 test_matlab.m，内容为 disp("Hello from MATLAB")，然后运行这个 m 文件。
```

能看到 MATLAB 输出，就说明 MATLAB MCP 接入成功。

MATLAB MCP 官方内置工具主要包括：

- `detect_matlab_toolboxes`
- `check_matlab_code`
- `evaluate_matlab_code`
- `run_matlab_file`
- `run_matlab_test_file`

## 4. 接 Simulink Agentic Toolkit

适合：你要 Claude Code 读取、查询、分析 Simulink 模型。官方更推荐这个自动流程，因为它会帮你下载 MCP server binary、toolkit 文件，并引导配置 coding agent。

### 4.1 前提

必须满足：

- MATLAB R2023a 或更高版本。
- 已安装 Simulink。
- 有可用 Simulink license。
- Claude Code 已可用。

可选增强：

- Simulink Test：只有 `model_test` 需要。
- Stateflow、Simscape、System Composer：看模型是否用到。

### 4.2 安装 Simulink Agentic Toolkit

1. 到官方 GitHub Release 下载：

```text
https://github.com/matlab/simulink-agentic-toolkit/releases
```

2. 下载 `agenticToolkitInstaller.mltbx`。
3. 双击或在 MATLAB 中安装这个 toolbox。
4. 在 MATLAB 命令窗口运行：

```matlab
setupAgenticToolkit("install")
```

官方说明：这个函数会下载 MCP server binary 和 toolkit 文件到 `~/.matlab/agentic-toolkits/`，并引导配置第一个 coding agent，包括 MCP server entry 和 skill registration。

以后新增或重配 agent：

```matlab
setupAgenticToolkit("configure")
```

更新 toolkit：

```matlab
setupAgenticToolkit("update")
```

### 4.3 接入 Claude Code

`setupAgenticToolkit("install")` 运行过程中会引导配置 coding agent。接入 Claude Code 时，按提示选择或填写 Claude Code。

推荐流程：

1. 先确认 Claude Code 命令可用。

```powershell
claude --version
```

2. 在 MATLAB 命令窗口运行安装。

```matlab
setupAgenticToolkit("install")
```

3. 安装向导询问 coding agent 时，选择 Claude Code。
4. 按提示确认 MCP server entry 和 skills registration。
5. 安装完成后，关闭并重新打开 Claude Code。

如果安装时跳过了 Claude Code，或后来换了 Claude Code 安装位置，在 MATLAB 里重新运行：

```matlab
setupAgenticToolkit("configure")
```

然后按提示选择 Claude Code。

如果自动配置失败，可以手动兜底：先找到 toolkit 下载的 `matlab-mcp-core-server-win64.exe`，再在 PowerShell 或 CMD 中执行：

```powershell
claude mcp add --transport stdio matlab -- "C:\Users\<你的用户名>\.matlab\agentic-toolkits\bin\matlab-mcp-core-server-win64.exe"
```

上面的路径只是示例，实际路径以 `setupAgenticToolkit("install")` 下载到本机的位置为准。如果 MATLAB 不在 PATH 中，再加 `--matlab-root`：

```powershell
claude mcp add --transport stdio matlab -- "C:\Users\<你的用户名>\.matlab\agentic-toolkits\bin\matlab-mcp-core-server-win64.exe" --matlab-root="C:\Program Files\MATLAB\R2024b"
```

接入完成后，重启 Claude Code，先验证 MATLAB MCP：

```text
请运行 MATLAB 代码：disp("MATLAB MCP connected")
```

再验证 Simulink Toolkit：

```text
请列出当前可用的 Simulink / MATLAB MCP 工具，并说明是否能读取当前打开的 Simulink 模型。
```

### 4.4 初始化 Simulink Toolkit

打开 MATLAB，运行：

```matlab
addpath("~/.matlab/agentic-toolkits/simulink")
satk_initialize
```

如果 Windows 下 `~/.matlab/...` 不能识别，就改成实际路径，通常类似：

```matlab
addpath("C:\Users\<你的用户名>\.matlab\agentic-toolkits\simulink")
satk_initialize
```

## 5. 验证 Simulink 是否接通

在 MATLAB 里打开一个模型。官方示例写法：

```matlab
openExample("simulink/AddBlockToModelFromLibraryExample")
open_system("f14")
```

然后回到 Claude Code，问：

```text
Describe the structure of the currently open model.
```

中文也可以：

```text
请描述当前打开的 Simulink 模型结构。只读取和分析，不要修改模型。
```

再问：

```text
请读取当前 Simulink 模型的子系统、输入输出、主要模块和关键参数。不要修改模型。
```

通过标准：

- Claude Code 能识别当前打开的 Simulink 模型。
- 能说出模型层级、子系统、主要 block、输入输出。
- 不报 `MCP tool unavailable`。
- 不报 MATLAB connection error。
- 不报 Simulink license error。

Simulink Agentic Toolkit 官方 MCP tools 包括：

- `model_overview`：看模型架构、层级、接口。
- `model_read`：读 block、表达式、信号流、参数。
- `model_edit`：编辑模型。
- `model_test`：测试模型，需要 Simulink Test。
- `model_query_params`：查参数。
- `model_resolve_params`：解析 workspace 变量实际值。

## 6. 最小排错

### 6.1 MATLAB MCP 不通

先查：

```powershell
where matlab
matlab -batch "disp('MATLAB OK')"
claude mcp remove matlab
claude mcp add --transport stdio matlab -- "C:\AI-Tools\MathWorks-MCP\matlab-mcp-core-server-win64.exe"
```

常见原因：

- MATLAB 没加 PATH。
- MCP exe 路径错了。
- 路径有空格但没加引号。
- MATLAB license 不可用。

### 6.2 Simulink Toolkit 不通

先查：

```powershell
matlab -batch "disp(license('test','Simulink'))"
```

MATLAB 里查：

```matlab
setupAgenticToolkit("configure")
addpath("~/.matlab/agentic-toolkits/simulink")
satk_initialize
open_system("f14")
```

常见原因：

- MATLAB 版本低于 R2023a。
- 没装 Simulink。
- Simulink license 输出 `0`。
- MATLAB 里没有打开任何 Simulink 模型。
- Toolkit 没有初始化。

## 7. 你实际交付时只需要截图这些

- `where matlab`
- `matlab -batch "disp('MATLAB OK')"`
- `matlab -batch "disp(license('test','Simulink'))"`
- `setupAgenticToolkit("install")` 选择 Claude Code 并完成配置，或手动 `claude mcp add --transport stdio matlab -- "...matlab-mcp-core-server-win64.exe"` 成功
- Claude Code 执行 `disp("MATLAB MCP connected")`
- MATLAB 打开 `f14`
- Claude Code 能描述当前打开的 Simulink 模型结构

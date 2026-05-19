# Windows Claude Code + 国产模型 + MATLAB/Simulink MCP 维护指南

> 本维护指南用于客户交付后的日常自检、升级、配置备份和故障信息收集。所有 API Key、Base URL、模型名都必须使用客户自己的平台信息，本文不保存真实密钥。

## 1. 日常自检命令

PowerShell / CMD：

```powershell
git --version
claude --version
where matlab
matlab -batch "disp('MATLAB OK')"
matlab -batch "disp(version)"
matlab -batch "disp(license('test','Simulink'))"
```

MATLAB 命令窗口：

```matlab
ver
setupAgenticToolkit("configure")
```

Claude Code 中：

```text
请检测当前 MATLAB 安装和工具箱。
请运行 MATLAB 代码：disp("MATLAB MCP connected")
请描述当前打开的 Simulink 模型结构，不要修改模型。
```

## 2. Claude Code 更新

官方原生安装通常会自动更新；WinGet 安装需要定期手动更新，具体以 Claude Code 官方 Setup 文档为准。

PowerShell：

```powershell
claude --version
claude update
winget upgrade Anthropic.ClaudeCode
```

更新后验证：

```powershell
claude --version
claude
```

## 3. CC Switch 更新

更新来源：

- 官方网站：https://ccswitch.io/
- GitHub：https://github.com/farion1231/cc-switch
- Releases：https://github.com/farion1231/cc-switch/releases

维护建议：

- 只从官方网站或 GitHub Releases 下载。
- 更新前截图保存 Provider 配置，密钥必须打码。
- 更新后重新打开 CC Switch，确认 DeepSeek/Qwen/GLM/Kimi 等 Provider 仍存在。
- 切换模型后重启 Claude Code 再验证。

## 4. API Key 更换

更换流程：

1. 登录对应平台控制台。
2. 新建 API Key。
3. 在 CC Switch 或等效配置工具中替换旧 Key。
4. 删除失效 Key。
5. 重启 Claude Code。
6. 发送简单问题验证模型可回复。

安全要求：

- 不在文档中记录真实 Key。
- 不在 GitHub、工单、微信群、截图中暴露真实 Key。
- 交付截图必须遮挡密钥。

## 5. Base URL 和模型名维护

Base URL 与 Model Name 经常随平台策略变化，请以官方文档为准：

| 平台 | 维护位置 |
|---|---|
| DeepSeek | https://api-docs.deepseek.com/ |
| Qwen / DashScope | https://help.aliyun.com/zh/model-studio/ |
| GLM | https://open.bigmodel.cn/ |
| Kimi / Moonshot | https://platform.moonshot.cn/ |
| SiliconFlow | https://siliconflow.cn/ |
| OpenRouter | https://openrouter.ai/ |

典型问题：

- `model not found`：模型名错误或未开通。
- 认证失败：API Key 错误、过期或余额不足。
- 连接失败：Base URL 错误、代理或网络限制。

## 6. MATLAB 路径维护

PowerShell / CMD：

```powershell
where matlab
matlab -batch "disp('MATLAB OK')"
matlab -batch "disp(version)"
```

如果 `where matlab` 找不到：

1. 找到 MATLAB 安装目录，例如 `C:\Program Files\MATLAB\R2024b\bin`。
2. 将该目录加入系统 PATH 或用户 PATH。
3. 重新打开 PowerShell/CMD。
4. 再次执行 `where matlab`。

如果电脑安装了多个 MATLAB 版本，建议在 MATLAB MCP 中显式指定：

```powershell
claude mcp remove matlab
claude mcp add --transport stdio matlab -- "C:\path\to\matlab-mcp-core-server-win64.exe" --matlab-root="C:\Program Files\MATLAB\R2024b"
```

## 7. MATLAB License 检查

PowerShell / CMD：

```powershell
matlab -batch "disp(version)"
matlab -batch "ver"
```

判断：

- MATLAB 能正常启动并输出版本，说明基础许可可用。
- 如果弹出登录或许可错误，客户需要联系单位管理员或 MathWorks。

## 8. Simulink License 检查

PowerShell / CMD：

```powershell
matlab -batch "disp(license('test','Simulink'))"
```

判断：

- 输出 `1`：Simulink 许可可用。
- 输出 `0`：Simulink 不可用、未安装或未授权。

MATLAB 命令窗口：

```matlab
open_system("f14")
```

如果示例打不开，以当前 MATLAB 版本官方示例为准。

## 9. MATLAB MCP Core Server 更新

官方来源：

- https://github.com/matlab/matlab-mcp-core-server
- https://ww2.mathworks.cn/products/matlab-mcp-core-server.html

更新流程：

1. 关闭 Claude Code。
2. 从官方 GitHub Releases 下载最新 Windows binary。
3. 放到固定目录，例如 `C:\AI-Tools\MathWorks-MCP\`。
4. 重新注册 MCP。

PowerShell / CMD：

```powershell
claude mcp remove matlab
claude mcp add --transport stdio matlab -- C:\path\to\matlab-mcp-core-server-win64.exe
```

如果路径有空格：

```powershell
claude mcp add --transport stdio matlab -- "C:\AI-Tools\MathWorks-MCP\matlab-mcp-core-server-win64.exe"
```

## 10. Simulink Agentic Toolkit 更新

MATLAB 命令窗口：

```matlab
setupAgenticToolkit("update")
setupAgenticToolkit("configure")
```

更新后验证：

```matlab
addpath("~/.matlab/agentic-toolkits/simulink")
satk_initialize
open_system("f14")
```

在 Claude Code 中：

```text
请描述当前打开的 Simulink 模型结构，只读取，不修改。
```

## 11. MCP 配置备份

Claude Code 的 MCP 配置位置和作用域以 Claude Code Settings/MCP 官方文档为准。维护时建议备份：

- 用户级 Claude Code 配置。
- 项目级 MCP 配置。
- CC Switch Provider 配置截图，注意遮挡密钥。
- MATLAB MCP binary 文件名和路径。
- MATLAB 版本与安装路径。

建议备份目录：

```text
C:\AI-Tools\Backup\
```

备份记录模板：

```text
备份日期：YYYY-MM-DD
Claude Code 版本：
CC Switch 版本：
MATLAB 版本：
MATLAB 路径：
MCP Server 路径：
已配置 Provider：DeepSeek / Qwen / 其他
备注：
```

## 12. 常见错误排查表

| 错误 | 常见原因 | 处理方法 |
|---|---|---|
| `claude` 找不到 | PATH 未生效或未安装 | 重新打开终端，按官方文档安装 |
| Git Bash 找不到 | 未安装 Git for Windows | 安装 Git for Windows |
| CC Switch 切换无效 | 未 Apply 或 Claude 未重启 | 重新 Apply 并重启 Claude |
| API Key error | Key 错误、过期、余额不足 | 登录平台重置并验证余额 |
| model not found | 模型名错误 | 按官方文档改模型名 |
| `where matlab` 无输出 | MATLAB 未加 PATH | 添加 MATLAB `bin` 路径 |
| MATLAB MCP 添加失败 | 路径错误或空格未加引号 | 使用绝对路径和英文双引号 |
| MCP tool unavailable | MCP 未注册或未加载 | 重新 `claude mcp add` |
| Simulink 许可为 0 | 未授权 | 客户解决授权问题 |
| Toolkit 安装失败 | MATLAB 版本低、网络或权限问题 | 升级 MATLAB，检查网络和权限 |

## 13. 出问题时发给技术支持的信息模板

请客户复制以下模板，隐去真实密钥：

```text
问题描述：
发生时间：
Windows 版本：
Claude Code 版本：执行 claude --version 的结果
Git 版本：执行 git --version 的结果
MATLAB 路径：执行 where matlab 的结果
MATLAB 版本：执行 matlab -batch "disp(version)" 的结果
Simulink 许可：执行 matlab -batch "disp(license('test','Simulink'))" 的结果
CC Switch Provider：DeepSeek / Qwen / GLM / Kimi / 其他
Base URL：只写平台名称，不写完整私有配置
模型名：
报错截图：
最近做过的改动：
是否重装系统或更换电脑：
```

## 14. 安全注意事项

- 只从官方渠道下载 Claude Code、CC Switch、MATLAB MCP Core Server、Simulink Agentic Toolkit。
- 不使用不明来源中转站。
- 不共享真实密钥。
- 不把密钥写入 Markdown、脚本、截图和公开仓库。
- 对 MATLAB/Simulink 的修改操作要先让 AI 说明计划，再由人工确认。
- 客户的 MATLAB/Simulink 授权问题由客户自行解决。

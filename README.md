# Windows Claude Code + 国产模型 + MATLAB/Simulink 部署文档包

## 1. 项目简介

本项目是面向客户交付的 Windows AI 开发环境部署文档包，覆盖 Claude Code、国产/第三方模型接口、CC Switch、MATLAB MCP Core Server、Simulink Agentic Toolkit 的安装配置说明、验证流程、维护指南和交付清单。

本项目只包含教程、脚本式命令说明、检查清单和配置说明，不包含真实 API Key，不执行安装命令，也不提供 MATLAB/Simulink 授权。

## 2. 快速入口

如果你的目标只是把 MATLAB / Simulink 接到 Claude Code，优先看这一份：

[MATLAB MCP + Simulink Agentic Toolkit 安装与验证极简版](docs/matlab_simulink_mcp_install_verify_quick_zh.md)

最短路线：

```text
确认 MATLAB / Simulink 可用
        ↓
安装 agenticToolkitInstaller.mltbx
        ↓
MATLAB 中运行 setupAgenticToolkit("install")
        ↓
按提示选择 Claude Code
        ↓
重启 Claude Code 并验证 MATLAB / Simulink
```

如果只接 MATLAB，不接 Simulink，可手动添加 MATLAB MCP Core Server：

```powershell
claude mcp add --transport stdio matlab -- "C:\path\to\matlab-mcp-core-server-win64.exe"
```

## 3. 文档列表

| 文件 | 用途 |
|---|---|
| [docs/matlab_simulink_mcp_install_verify_quick_zh.md](docs/matlab_simulink_mcp_install_verify_quick_zh.md) | 极简版：只保留 MATLAB MCP 和 Simulink Agentic Toolkit 的安装与验证 |
| [docs/windows_claude_code_domestic_models_matlab_simulink_setup_zh.md](docs/windows_claude_code_domestic_models_matlab_simulink_setup_zh.md) | 从零安装配置完整教程 |
| [docs/windows_claude_code_domestic_models_matlab_simulink_maintenance_zh.md](docs/windows_claude_code_domestic_models_matlab_simulink_maintenance_zh.md) | 日常维护、升级、备份和支持信息模板 |
| [docs/customer_delivery_checklist_zh.md](docs/customer_delivery_checklist_zh.md) | 客户交付验收清单、截图清单和售后边界 |
| [docs/troubleshooting_zh.md](docs/troubleshooting_zh.md) | 按模块排查 Claude Code、CC Switch、模型 API、MATLAB、MCP、Simulink Toolkit 问题 |

## 4. 推荐部署顺序

### 路线 A：只做 MATLAB / Simulink MCP

1. 确认 Claude Code 已可用。
2. 确认 MATLAB 和 Simulink 已安装并授权。
3. 安装 MathWorks 官方 Simulink Agentic Toolkit。
4. 在 MATLAB 中运行 `setupAgenticToolkit("install")`。
5. 按提示选择 Claude Code。
6. 打开 Simulink 示例模型。
7. 在 Claude Code 中验证能读取当前模型结构。

### 路线 B：完整客户交付包

1. 安装 Git for Windows。
2. 安装 Claude Code。
3. 安装 CC Switch 或等效模型切换工具。
4. 配置 DeepSeek/Qwen/GLM/Kimi 等客户指定 Provider。
5. 验证 Claude Code 能正常回复。
6. 按路线 A 接入 MATLAB / Simulink。
7. 按交付清单截图验收。

## 5. 验收流程

最小验收命令：

```powershell
git --version
claude --version
where matlab
matlab -batch "disp('MATLAB OK')"
matlab -batch "disp(version)"
matlab -batch "disp(license('test','Simulink'))"
```

Claude Code 中验收：

```text
请创建 hello.md，写入 hello claude。
请运行 MATLAB 代码：disp("MATLAB MCP connected")
请在当前项目中创建 test_matlab.m，内容为 disp("Hello from MATLAB")，然后运行它。
请描述当前打开的 Simulink 模型结构，只读取，不修改。
```

MATLAB 命令窗口：

```matlab
setupAgenticToolkit("configure")
open_system("f14")
```

## 6. 安全提醒

- 不要在任何文档中写入真实 API Key。
- 不要上传密钥、账号信息、许可证截图到 GitHub。
- 不要使用不明来源中转站。
- 不要从非官方渠道下载 MATLAB、Claude Code、CC Switch、MCP Server 或 Toolkit。
- 给客户截图时必须遮挡密钥。
- MATLAB/Simulink 的授权与合法使用由客户负责。

## 7. 售后边界

- 包含基础环境部署说明、验证流程、故障定位建议。
- 不包含 MATLAB 正版授权购买。
- 不包含 Simulink 正版授权购买。
- 不包含复杂仿真模型开发。
- 不包含具体工程项目建模。
- 不包含第三方 API 费用。
- 不保证所有国产模型都能完整替代 Claude 官方模型。

## 8. 官方链接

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

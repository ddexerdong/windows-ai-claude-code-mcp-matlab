# 故障排查：Claude Code + 国产模型 + MATLAB/Simulink

## Claude Code 问题

### claude 不是内部或外部命令

- 现象：PowerShell/CMD 输入 `claude` 报找不到命令。
- 检查命令：`claude --version`
- 可能原因：未安装、PATH 未生效、终端未重启。
- 解决方法：重新打开终端；按 https://code.claude.com/docs/en/setup 重新安装；检查用户 PATH。
- 是否需要联系客户/平台/MathWorks：通常不需要；若账号无法登录，联系 Anthropic/Claude 支持。

### Claude Code 无法登录

- 现象：`/login` 失败或浏览器授权失败。
- 检查命令：`claude`
- 可能原因：网络限制、账号不支持 Claude Code、浏览器拦截。
- 解决方法：检查网络；确认账号类型；按 Quickstart 登录流程操作。
- 是否需要联系客户/平台/MathWorks：可能需要联系 Claude 平台支持。

### Claude Code 能聊天但不能调用工具

- 现象：普通对话正常，但 MATLAB 工具不可用。
- 检查命令：`claude mcp remove matlab` 后重新 `claude mcp add ...`
- 可能原因：MCP 未注册、配置作用域错误、Claude Code 未重启。
- 解决方法：重新添加 MCP；重启 Claude Code；查看 MCP 官方文档。
- 是否需要联系客户/平台/MathWorks：若 MCP 添加成功但工具仍异常，联系技术支持或查 MathWorks GitHub Issues。

## CC Switch 问题

### 切换模型不生效

- 现象：CC Switch 显示已切换，但 Claude Code 仍调用旧模型。
- 检查命令：无固定命令，检查 CC Switch 当前 Provider。
- 可能原因：未 Apply、Claude Code 未重启、配置写入位置不一致。
- 解决方法：重新 Apply / Switch；关闭并重启 Claude Code；查看 CC Switch 官方说明。
- 是否需要联系客户/平台/MathWorks：通常不需要；软件异常可查 CC Switch GitHub。

### CC Switch 无法启动

- 现象：双击无响应或报安全拦截。
- 检查命令：无固定命令。
- 可能原因：下载文件损坏、Windows Defender 拦截、版本不兼容。
- 解决方法：只从 https://ccswitch.io/ 或 GitHub Releases 重新下载；不要使用不明来源安装包。
- 是否需要联系客户/平台/MathWorks：可能需要联系 CC Switch 项目维护方。

## 国产模型 API 问题

### API Key error

- 现象：认证失败、无权限、余额不足。
- 检查命令：在 Claude Code 中发送简单问题观察报错。
- 可能原因：Key 错误、过期、余额不足、平台未开通模型。
- 解决方法：登录平台重置 Key；确认余额；确认模型权限。
- 是否需要联系客户/平台/MathWorks：需要客户联系对应模型平台。

### model not found

- 现象：模型不存在、模型不可用。
- 检查命令：检查 CC Switch 中 Model Name。
- 可能原因：模型名写错、平台下线模型、账号未开通。
- 解决方法：按 DeepSeek、DashScope、智谱、Moonshot、SiliconFlow、OpenRouter 官方文档修改。
- 是否需要联系客户/平台/MathWorks：需要联系对应模型平台。

### Base URL 连接失败

- 现象：超时、连接失败、404。
- 检查命令：检查 CC Switch 中 Base URL。
- 可能原因：Base URL 写错、网络或代理限制、平台服务异常。
- 解决方法：按官方文档填写；检查代理；稍后重试。
- 是否需要联系客户/平台/MathWorks：可能需要联系网络管理员或模型平台。

## MATLAB 问题

### MATLAB 找不到

- 现象：`where matlab` 无输出。
- 检查命令：`where matlab`
- 可能原因：MATLAB 未安装或未加入 PATH。
- 解决方法：确认安装；将 `C:\Program Files\MATLAB\R20xx\bin` 加入 PATH；重启终端。
- 是否需要联系客户/平台/MathWorks：客户自行确认安装；安装损坏联系 MathWorks。

### matlab -batch 失败

- 现象：`matlab -batch "disp('MATLAB OK')"` 报错。
- 检查命令：`matlab -batch "disp('MATLAB OK')"`
- 可能原因：许可不可用、安装损坏、启动脚本报错。
- 解决方法：先手动打开 MATLAB；检查启动报错和许可状态。
- 是否需要联系客户/平台/MathWorks：授权问题联系客户单位管理员或 MathWorks。

### Simulink 许可不可用

- 现象：`license('test','Simulink')` 输出 `0`。
- 检查命令：`matlab -batch "disp(license('test','Simulink'))"`
- 可能原因：未购买、未安装、许可服务器不可达。
- 解决方法：客户解决授权；确认 Simulink 已安装。
- 是否需要联系客户/平台/MathWorks：需要客户或 MathWorks。

## MATLAB MCP 问题

### claude mcp add 失败

- 现象：添加 MATLAB MCP 报错。
- 检查命令：确认 exe 路径存在；重新执行 `claude mcp add`。
- 可能原因：路径错误、路径有空格未加引号、binary 版本不匹配。
- 解决方法：使用绝对路径；加英文双引号；从官方 Release 重新下载。
- 是否需要联系客户/平台/MathWorks：若 binary 本身异常，查 MathWorks GitHub Issues。

### MCP tool unavailable

- 现象：Claude Code 提示工具不可用。
- 检查命令：重启 Claude Code 后再测试 MATLAB 检测请求。
- 可能原因：MCP 未加载、配置作用域错误、Claude Code 版本过旧。
- 解决方法：升级 Claude Code；重新添加 MCP；检查官方 MCP 文档。
- 是否需要联系客户/平台/MathWorks：可能需要技术支持。

### MATLAB connection error

- 现象：MCP 工具存在，但连接 MATLAB 失败。
- 检查命令：`where matlab`、`matlab -batch "disp('MATLAB OK')"`
- 可能原因：MATLAB 路径错误、许可不可用、`--matlab-root` 指向错误版本。
- 解决方法：指定正确 `--matlab-root`；验证 MATLAB 命令行可运行。
- 是否需要联系客户/平台/MathWorks：授权问题联系 MathWorks。

## Simulink Agentic Toolkit 问题

### setupAgenticToolkit 安装失败

- 现象：MATLAB 命令窗口执行安装失败。
- 检查命令：`ver`、`setupAgenticToolkit("install")`
- 可能原因：MATLAB 版本低于 R2023a、网络下载失败、权限不足。
- 解决方法：升级 MATLAB；检查网络；以有写权限账号安装；以官方文档为准。
- 是否需要联系客户/平台/MathWorks：可能需要 MathWorks 支持。

### satk_initialize 失败

- 现象：初始化 Toolkit 报错。
- 检查命令：`addpath("~/.matlab/agentic-toolkits/simulink")`、`satk_initialize`
- 可能原因：Toolkit 路径不同、安装不完整、MATLAB 当前路径不对。
- 解决方法：确认实际安装目录；重新 `setupAgenticToolkit("configure")`。
- 是否需要联系客户/平台/MathWorks：可能需要 MathWorks GitHub Issues。

### 当前模型无法读取

- 现象：Claude 无法描述当前打开模型。
- 检查命令：MATLAB 中执行 `open_system("f14")`
- 可能原因：没有打开模型、MCP 未连接已有 MATLAB、Simulink 未授权。
- 解决方法：先在 MATLAB 中打开模型；初始化 Toolkit；重新连接 MCP。
- 是否需要联系客户/平台/MathWorks：授权或工具缺陷联系 MathWorks。

## Windows 路径问题

### 路径带空格

- 现象：命令把 `C:\Program Files` 拆开。
- 检查命令：查看命令中是否有引号。
- 可能原因：路径未加英文双引号。
- 解决方法：写成 `"C:\Program Files\MATLAB\R2024b"`。
- 是否需要联系客户/平台/MathWorks：不需要。

### 中文路径或特殊符号

- 现象：工具无法识别路径或脚本运行失败。
- 检查命令：检查项目路径。
- 可能原因：部分 CLI 或脚本对编码和特殊字符处理不稳定。
- 解决方法：迁移到 `C:\AI-Tools\Projects\matlab-simulink-demo`。
- 是否需要联系客户/平台/MathWorks：通常不需要。

## 权限问题

### 无法写入配置或项目目录

- 现象：保存配置失败、创建文件失败。
- 检查命令：在目标目录手动新建文本文件。
- 可能原因：目录权限不足、杀毒软件拦截、公司策略限制。
- 解决方法：使用用户目录下的固定项目目录；联系 IT 放行。
- 是否需要联系客户/平台/MathWorks：需要客户 IT。

### 防火墙或安全软件阻止

- 现象：工具启动但连接失败。
- 检查命令：查看 Windows 安全中心或公司安全软件日志。
- 可能原因：MCP binary、MATLAB 或模型 API 请求被拦截。
- 解决方法：让客户 IT 按官方来源放行。
- 是否需要联系客户/平台/MathWorks：需要客户 IT。

## 网络问题

### 模型 API 无法访问

- 现象：超时或连接失败。
- 检查命令：浏览器打开对应平台控制台和文档。
- 可能原因：公司网络限制、代理配置、平台服务异常。
- 解决方法：检查代理；切换网络；联系平台确认服务状态。
- 是否需要联系客户/平台/MathWorks：可能需要客户 IT 或模型平台。

### MathWorks 下载失败

- 现象：Toolkit 或 MCP 更新下载失败。
- 检查命令：浏览器打开 MathWorks 产品页和 GitHub 仓库。
- 可能原因：网络限制、GitHub 访问异常、代理问题。
- 解决方法：使用客户允许的网络；只从 MathWorks 官方 GitHub 或产品页获取。
- 是否需要联系客户/平台/MathWorks：可能需要客户 IT 或 MathWorks 支持。

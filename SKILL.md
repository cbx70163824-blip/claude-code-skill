---
title: Claude Code Skill
description: OpenClaw专用skill，允许开放平台一键调用Claude Code CLI工具，支持代码分析、编辑和项目级命令自动化。
inputs:
  - command: string # Claude Code CLI 命令（如edit、run、explain、plan、commit等）
  - file_path: string # 目标文件/目录路径（选填，根据命令而定）
outputs:
  - result: string # CLI执行输出
examples:
  - command: "edit src/app.js"
  - command: "plan deploy"
  - command: "run tests"
---

# 用法说明：
1. skill自动检测本地Claude Code CLI安装状态，如未安装可推送安装建议/脚本。
2. 用户可通过skill参数自定义调用命令，实现代码编辑、分析、自动化等多场景。
3. 支持workspace路径自动适配，兼容多种技术栈和开发环境。

# 技术实现建议：
推荐Node.js（claude-cli.js）或Python脚本，封装系统exec调用Claude Code CLI，实现参数透传和stdout/stderr捕获。

# 示例接口：
- runClaude({command, file_path})
- 返回 Claude 执行结果，以result字段输出。

# 权限提示
如涉及系统级资源/敏感命令调用，需主控人再次确认。
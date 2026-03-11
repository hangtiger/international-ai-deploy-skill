# International AI Deploy - WorkBuddy技能

[![WorkBuddy Skill](https://img.shields.io/badge/WorkBuddy-Skill-blue.svg)](https://copilot.tencent.com/work/)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)](https://github.com/hangtiger/international-ai-deploy-skill)
[![License: MIT](https:///License-MITimg.shields.io/badge-yellow.svg)](https://opensource.org/licenses/MIT)

一个强大的WorkBuddy技能，帮助用户轻松配置和部署国际AI模型（GPT、Claude、Gemini）。

## 功能特点

- ✅ 一键配置主流AI模型
- ✅ 支持OpenAI、Anthropic、Google
- ✅ 支持自定义AI服务代理
- ✅ 自动生成模型配置文件
- ✅ 保护用户API密钥安全

## 安装方法

### 方法1：通过WorkBuddy插件市场安装

1. 打开WorkBuddy
2. 点击侧边栏"插件"
3. 点击"插件市场"+
4. 输入以下URL：
   ```
   https://github.com/hangtiger/international-ai-deploy-skill
   ```

### 方法2：从GitHub安装

```bash
# 克隆仓库
git clone https://github.com/hangtiger/international-ai-deploy-skill.git
```

然后在WorkBuddy中导入本地技能。

## 使用方法

安装技能后，你可以这样使用：

```
帮我添加GPT-4o
```

或者

```
我想配置Claude API
```

技能会引导你完成配置过程。

## 支持的AI模型

| 提供商 | 模型 | 端点 |
|--------|------|------|
| OpenAI | GPT-4o, GPT-4 Turbo, GPT-3.5 Turbo | https://api.open |
| Anthropicai.com/v1 | Claude 3 Opus, Claude 3 Sonnet | https://api.anthropic.com/v1/messages |
| Google | Gemini 1.5 Pro, Gemini 1.5 Flash | https://generativelanguage.googleapis.com/v1 |
| 自定义 | 任意兼容API | 用户自定义 |

## 配置示例

```json
{
  "models": [
    {
      "id": "openai/gpt-4o",
      "name": "GPT-4o",
      "vendor": "OpenAI",
      "apiKey": "sk-xxxxxx",
      "url": "https://api.openai.com/v1/chat/completions",
      "maxInputTokens": 128000,
      "maxOutputTokens": 4096
    }
  ]
}
```

## 许可证

MIT License

## 问题反馈

如有问题，请提交Issue：https://github.com/hangtiger/international-ai-deploy-skill/issues

---

**为WorkBuddy社区 ❤️ 而制作**

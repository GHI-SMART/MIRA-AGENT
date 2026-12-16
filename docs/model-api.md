# 接入自己的模型

Mira 自带模型，不设置也能用。如果你有自己的大模型 API Key，可以让 Mira 用你的模型对话，这部分不扣 Mira 积分。

## 设置步骤

1. 打开 Mira，进入 **设置 → 模型 API**。
2. 点一个常用服务商，接口地址会自动填好；不在列表里的，手动填接口地址。
3. 填 **API Key** 和 **模型名**。
4. 点 **测试连接**。测试会告诉你这个模型能不能调用工具。
5. 保存后点 **使用**，以后对话就用这个模型。想换回来，点 **停用**。

![模型设置](../assets/model-api.png)

## 常用服务商的接口地址

| 服务商 | 接口地址 | 模型名示例 |
| --- | --- | --- |
| DeepSeek | `https://api.deepseek.com/v1` | `deepseek-chat` |
| 通义千问 | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `qwen-plus` |
| Kimi | `https://api.moonshot.cn/v1` | 见服务商文档 |
| 智谱 GLM | `https://open.bigmodel.cn/api/paas/v4` | 见服务商文档 |
| MiniMax | `https://api.minimaxi.com/v1` | `MiniMax-M2` |
| 豆包 | `https://ark.cn-beijing.volces.com/api/v3` | 填火山方舟里的接入点 |
| OpenAI | `https://api.openai.com/v1` | 见服务商文档 |
| Claude | `https://api.anthropic.com` | 见服务商文档 |
| Gemini | `https://generativelanguage.googleapis.com/v1beta/openai` | 见服务商文档 |
| OpenRouter | `https://openrouter.ai/api/v1` | 见服务商文档 |
| 硅基流动 | `https://api.siliconflow.cn/v1` | 见服务商文档 |

兼容 OpenAI 或 Anthropic 接口格式的服务都可以接，Mira 会自动识别。

## 注意

- **要选支持工具调用的模型。** 找客户、读文件、发邮件都靠工具调用。不支持工具调用的模型只能聊天和写信，测试连接时会提示。
- API Key 加密保存，保存后界面上不再显示。
- 找客户、查联系人、邮箱验证这些数据服务仍然按积分计费，和用哪个模型无关。

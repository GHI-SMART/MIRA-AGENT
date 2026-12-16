# 接入 MCP

MCP（Model Context Protocol）是一种通用的工具接入方式。接入 MCP 服务后，Mira 可以调用你自己的系统和数据，比如 ERP、表格、地图、数据库、自有的客户数据源。

## 设置步骤

1. 打开 Mira，进入 **设置 → MCP**，点 **添加服务器**。
2. 选填写方式：
   - **表单**：选传输方式，填名称、命令或 URL。
   - **JSON**：把 MCP 服务说明文档里的配置整段粘贴进来。
3. 选使用权限：
   - **每次询问**：Mira 用它之前弹窗让你确认。
   - **直接放行**：不再确认。
4. 保存。第一次启动本地服务可能要下载依赖，最多等两分钟，显示 **已连接** 就可以用了。

![MCP 设置](../assets/mcp.png)

## 三种传输方式

| 方式 | 适用 | 要填的内容 |
| --- | --- | --- |
| stdio（本地命令） | 在你电脑上运行的服务 | 命令（如 `npx`）、参数、环境变量、工作目录 |
| Streamable HTTP（远程） | 部署在服务器上的服务 | URL（`https://` 开头）、请求头 |
| SSE（远程，旧版） | 只提供 SSE 的老服务 | URL、请求头 |

本地服务通常要先装好 Node.js 或 Python。

## JSON 示例

本地服务：

```json
{
  "mcpServers": {
    "my-server": {
      "command": "npx",
      "args": ["-y", "@example/mcp-server"],
      "env": { "API_KEY": "xxxx" }
    }
  }
}
```

远程服务：

```json
{
  "mcpServers": {
    "my-remote": {
      "url": "https://example.com/mcp",
      "headers": { "Authorization": "Bearer xxxx" }
    }
  }
}
```

支持 `{"mcpServers": {…}}` 格式，也支持单个 server 对象。

## 用自己的数据源找客户

接入你自己的客户数据源后，直接在对话里说"用我的数据源找德国的 LED 灯具进口商"。Mira 会调用它，把结果整理成公司和联系人放进客户池。**导入不扣积分。**

## 安全

- 只添加你信任的服务。本地服务会在你电脑上运行程序。
- MCP 的 API Key 和请求头加密保存在你这台电脑上，不会上传。

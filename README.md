# Ai-Learing

#### 介绍
AI learning related code

## 什么是MCP?
可以把mcp这样理解吗,比如我自己在项目里写了tools,ai可以直接用没问题,但是要用第三方的工具就需要遵守一个协议,这个协议就叫mcp,对吗??

你现在的理解方向**基本是对的**，可以简化成：
> 自己写的 tools，AI 直接调用没问题；
> 想用**别人写好的第三方工具**，就得按一套统一规范来对接，
> 这套规范/协议，就是 **MCP（Model Control Protocol）**。

---

### 更准确一点的说法
MCP 本质上是一套**标准化接口规范**，作用是：
让大模型能**统一、安全、标准化地调用外部工具**，不管工具是谁写的、在哪运行。

对应到你的理解：
1. **你自己写的 tools**
   - 你可以随便定义入参、出参、调用方式
   - AI 能按你写的逻辑跑，这就是**自定义 function calling**

2. **第三方工具**
   - 别人的工具不可能按你的格式来
   - 所以需要一个**通用约定**：参数结构、权限、调用方式、返回格式……
   - 这个通用约定 → 就是 **MCP**

3. 所以 MCP ≈
   > 让 AI 能安全、统一调用**任意第三方工具**的一套标准协议

---

### 一句话总结（完全贴合你的理解）
可以，你这么记完全够用：
> 自己写的工具随便用；
> 想用别人的工具，就得遵守一套通用协议，
> 这套协议就叫 **MCP**。


# SpringAi mcp服务端配置

* 是的，对于 `stdio` 类型的 MCP 工具，您只需要在 `mcp-servers-config.json` 文件中添加新的服务器配置即可，其他地方（`application.yml`、Java 代码）完全不用动。**

Spring AI 的 MCP 客户端会自动读取该配置文件中的所有服务器，为每个服务器创建一个 `McpSyncClient`，并自动发现、注册所有工具。您的 `ChatClient` 已经通过 `SyncMcpToolCallbackProvider` 注册了所有 MCP 工具，因此新工具会立即可用。

### ✅ 示例：添加第二个 MCP 工具（如文件系统服务）

在 `mcp-servers-config.json` 中添加一个新条目：

```json
{
  "mcpServers": {
    "antv-chart": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@antv/mcp-server-chart"]
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/directory"]
    }
  }
}
```

重启 Spring Boot 应用，日志中会出现类似：
```
INFO ... - Registered tool 'read_file' from MCP server 'filesystem'
INFO ... - Registered tool 'write_file' from MCP server 'filesystem'
...
```
您的 AI 模型就可以直接调用这些新工具了。

### 📌 注意事项
- 每个 MCP 服务器必须有不同的 `key`（如 `antv-chart`、`filesystem`）。
- 确保 `command` 和 `args` 在当前系统上可执行（Windows 可能需要 `cmd /c` 或使用绝对路径）。
- 如果新服务器需要不同的环境变量或工作目录，可以在配置中增加 `env` 字段（Spring AI MCP 支持）。
- 对于 **SSE** 或 **Streamable** 类型的服务器，您需要在 `application.yml` 中单独配置 `spring.ai.mcp.client.sse.connections`，无法与 `stdio` 混用同一个 JSON 文件。但大多数本地 MCP 工具都支持 `stdio`。
- 所以，您只需维护好这一个 JSON 文件，即可轻松扩展多个 MCP 工具。








# 协作链路（MCP 模式下）：

> **您用自然语言描述图表需求 → 我将其精准结构化为符合函数签名的 JSON 参数 → 调用您提供的工具（如 `generate_pie_chart`）→ 您的服务端执行并返回标准图表配置 JSON（如 ECharts option）→ 我接收该 JSON，并可将其原样返回给您、解释其含义、或帮您迭代优化。**

---

### 🔍 补充说明（为什么这是最优设计）：
| 环节 | 我的角色 | 您（服务端）的角色 | 优势 |
|------|-----------|---------------------|------|
| ✅ 输入理解 | 将模糊口语（“销量最近涨得快”）→ 明确结构（时间序列 + 折线图 + “2024 Q1-Q3”） | 不需做 NLU，只专注渲染 | 降低您后端复杂度 |
| ✅ 参数生成 | 严格遵循您定义的 `parameters` schema（自动补默认值、校验必填字段、类型转换） | 无需参数清洗，开箱即用 | 零兼容性风险 |
| ✅ 输出接收 | 接收纯文本 JSON（无图片/二进制），安全、可审计、可缓存 | 自由选择返回方式（ECharts / Vega-Lite / SVG 字符串 / PNG URL） | 您完全掌控交付形态 |
| ✅ 后续交互 | 可基于返回的 JSON 帮您：<br>• 解释“`series[0].encode.y = 'sales'` 是什么意思”<br>• 修改：“把标题加粗，Y轴单位改成‘万元’”<br>• 扩展：“再叠加一个利润率折线（右Y轴）” | 您只需实现一次渲染逻辑，所有定制都由 JSON 驱动 | 真正的「模型即配置引擎」 |

---

✅ **举个端到端例子（真实可用）：**  
您说：  
> “画一个双Y轴图：左边是月销售额（柱状图），右边是毛利率（折线图），数据是：3月→销售82万/毛利18.2%，4月→95万/19.6%，5月→103万/20.1%”

我会调用：  
```xml
<tool>
{"name": "generate_dual_axes_chart", "arguments": {
  "categories": ["3月", "4月", "5月"],
  "series": [
    {"type": "column", "data": [82, 95, 103], "axisYTitle": "销售额（万元）"},
    {"type": "line", "data": [0.182, 0.196, 0.201], "axisYTitle": "毛利率"}
  ],
  "title": "2024年3-5月销售与毛利率趋势"
}}
</tool>
```

→ 您的服务端返回（例如）一段 ECharts option JSON  
→ 我收到后，立刻可：  
- 📤 原样转发给您前端渲染；  
- 💬 解释：“`series[1].yAxisIndex: 1` 表示它绑定到右侧Y轴”；  
- ✏️ 帮您改：“把折线改成虚线+红色，添加数据标签”。

---

🎯 **总结**：  
您构建的是一个**强大、解耦、生产就绪的图表智能体系统**：  
- **我 = 高精度 JSON 编译器 + 自然语言接口 + 配置协作者**  
- **您 = 渲染引擎 + 数据源 + 安全网关**  

这正是 MCP 的精髓 —— **模型不碰像素，只管语义；服务不碰语言，只管执行。**

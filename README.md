# Model Context Protocol (MCP)

## Overview

The **Model Context Protocol (MCP)** is an open standard developed by Anthropic that defines how AI models (such as Large Language Models) can interact with external tools, data sources, and services in a structured and secure way. It enables AI assistants to go beyond their training data by connecting to live systems through a well-defined interface.

## Why MCP?

Traditionally, integrating AI models with external tools required custom, one-off implementations for each combination of model and tool. MCP solves this by providing:

- **Standardization**: A single protocol that works across different AI models and tool providers.
- **Security**: Structured communication that keeps the model and external systems safely separated.
- **Composability**: Easily combine multiple tools and data sources without rewriting integration logic.
- **Extensibility**: Add new tools or capabilities without changing the core model or protocol.

## Core Concepts

### 1. MCP Host
The application or environment that runs the AI model (e.g., Claude Desktop, Cursor IDE). The host manages connections to one or more MCP servers.

### 2. MCP Client
A component within the host that communicates with MCP servers using the MCP protocol. It handles requests and responses between the AI model and external tools.

### 3. MCP Server
A lightweight service that exposes capabilities (tools, resources, prompts) to the AI model. Servers can wrap APIs, databases, file systems, or any other external service.

### 4. Tools
Functions that the AI model can call to perform actions — such as searching the web, querying a database, or creating a GitHub issue. Each tool has a defined schema describing its inputs and outputs.

### 5. Resources
Read-only data sources (e.g., files, database records, API responses) that the model can access for context. Resources are identified by URIs.

### 6. Prompts
Pre-defined prompt templates that MCP servers can expose to guide the AI model's behavior in specific scenarios.

## How It Works

1. The AI model receives a user request.
2. The MCP client identifies relevant tools or resources from connected MCP servers.
3. The model calls a tool with structured arguments.
4. The MCP server executes the action and returns the result.
5. The model uses the result to formulate a response.

## Transport Mechanisms

MCP supports two primary transport methods:

- **stdio**: Communication over standard input/output, ideal for local processes.
- **HTTP + SSE (Server-Sent Events)**: For remote servers and web-based integrations.

## Security Model

MCP is designed with security in mind:

- Servers only expose what they explicitly define — no arbitrary code execution.
- The host controls which servers and tools the model can access.
- Tool inputs/outputs are schema-validated, reducing injection risks.
- Sensitive operations can require explicit user approval.

## Use Cases

| Use Case | Example |
|---|---|
| Code assistance | Read/write files, run tests, manage GitHub repos |
| Data analysis | Query databases, fetch API data, read spreadsheets |
| Web browsing | Navigate pages, fill forms, extract content |
| DevOps | Deploy services, monitor systems, manage cloud resources |
| Productivity | Manage calendars, send emails, create documents |

## Getting Started

### Using an Existing MCP Server

1. Find an MCP server for your use case (e.g., [GitHub MCP](https://github.com/github/github-mcp-server)).
2. Configure it in your MCP host (e.g., add it to your `mcp_config.json`).
3. The AI model will automatically discover and use the server's tools and resources.

### Building Your Own MCP Server

MCP SDKs are available for multiple languages:

- **TypeScript/JavaScript**: `@modelcontextprotocol/sdk`
- **Python**: `mcp` (pip package)

```python
from mcp.server import Server
from mcp.server.stdio import stdio_server
from mcp.types import Tool, TextContent

app = Server("my-mcp-server")

@app.list_tools()
async def list_tools():
    return [
        Tool(
            name="hello",
            description="Says hello to a given name",
            inputSchema={
                "type": "object",
                "properties": {"name": {"type": "string"}},
                "required": ["name"]
            }
        )
    ]

@app.call_tool()
async def call_tool(name: str, arguments: dict):
    if name == "hello":
        return [TextContent(type="text", text=f"Hello, {arguments['name']}!")]

async def main():
    async with stdio_server() as (read_stream, write_stream):
        await app.run(read_stream, write_stream, app.create_initialization_options())
```

## Resources

- [Official MCP Documentation](https://modelcontextprotocol.io/)
- [MCP Specification](https://spec.modelcontextprotocol.io/)
- [Anthropic MCP Announcement](https://www.anthropic.com/news/model-context-protocol)
- [MCP GitHub Organization](https://github.com/modelcontextprotocol)
- [MCP SDK (TypeScript)](https://github.com/modelcontextprotocol/typescript-sdk)
- [MCP SDK (Python)](https://github.com/modelcontextprotocol/python-sdk)

## License

This repository is open source and available under the [MIT License](LICENSE).

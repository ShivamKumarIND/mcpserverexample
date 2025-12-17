# MCP Server DeepDive Deployment

## Installation

To install the 'add_tool' and use this MCP server, add the following configuration to your MCP configuration  file:

```json
{
  "mcpServers": {
    "add_tool": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/ShivamKumarIND/mcpserverexample.git",
        "mcp-server"
      ]
    }
  }
}
```

This will install the server directly from the GitHub repository using `uvx`.

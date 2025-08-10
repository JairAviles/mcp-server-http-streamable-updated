# MCP Server HTTP Streamable Updated

1. Run `mcp dev server.py`

2. Add the following installation to your MCP client:

```
{
	"mcpServers": {
		"remote-example": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "http://127.0.0.1:8000/mcp",
        "--allow-http",
        "--transport",
	      "http-only"
      ]
    }
	}
}
```
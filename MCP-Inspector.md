MCP Inspector is a developer tool used to test, debug, and explore MCP servers.

It provides a UI where you can:
- Connect to an MCP server.
- Discover available tools, resources, and prompts.
- Test tools by providing input and viewing responses.
- Inspect communication between the MCP client and server.
- Debug errors and verify server behavior.

## 1. Install MCP Inspector
- We need nodejs/npm before installing it
```console
npx @modelcontextprotocol/inspector@latest
```

## 2. Locate the server file
```python
import sys
from mcp.server.fastmcp import FastMCP

# stdio | streamable-http | sse
transport = sys.argv[1] if len(sys.argv) > 1 else "stdio"

mcp = FastMCP("shop", host="127.0.0.1", port=8000)

ORDERS = {
    "A1001": {"item": "Wireless Mouse", "status": "shipped"},
    "A1002": {"item": "USB-C Hub", "status": "processing"},
}


@mcp.tool()
def get_order_status(order_id: str) -> dict:
    """Look up an order by its ID (e.g. 'A1001')."""
    return ORDERS.get(order_id.upper(), {"error": "Order not found"})


if __name__ == "__main__":
    mcp.run(transport=transport)
```

## 3. Run the inspector
```console
npx @modelcontextprotocol/inspector@latest server.py
```
- The UI will be launched
- Select the transport type - `stdio` or `streamable-http`
- Click on `connect`
- Click on `Tools` tab -> List Tools
- In this case we will see `get_order_status` tool, click on that
- Enter the order id e.g `A1001`
- We will see details like this
```json
{
  "item": "Wireless Mouse",
  "status": "shipped"
}
```

![alt](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*78CvvdLp-9y2-lY-0lBjaA.png)

## 4. How it works

```mermaid
sequenceDiagram
    participant I as MCP Inspector
    participant S as Python MCP Server

    I->>S: initialize
    S-->>I: Server capabilities
    I->>S: tools/list
    S-->>I: add_numbers
    I->>S: tools/call (a=10, b=20)
    S->>S: Execute add_numbers()
    S-->>I: Result = 30
```
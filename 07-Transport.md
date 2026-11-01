A **transport** is the channel that carries MCP messages between a client and a server. 
- The messages themselves (tools, prompts, resources) are the same whichever transport you use. 
- Only the way they travel changes.

## 1. The basics

MCP messages are **JSON-RPC 2.0** messages encoded as UTF-8. A request looks like this:

```json
  {
    "jsonrpc": "2.0", 
     "id": 1, 
     "method": "tools/call",
     "params": {
         "name": "get_order_status", 
          "arguments": {
                  "order_id": "A1001"
                 }
            }          
  }
```

The transport only answers one question: *how do these messages get from the client to the server and back?*

```mermaid
flowchart LR
    A["LangChain Agent<br/>(MCP Client)"]
    B["MCP Server<br/>(Tools · Prompts · Resources)"]

    A -- "JSON-RPC over<br/>a transport" --> B
    B -- "JSON-RPC<br/>responses" --> A

    A ~~~ B
```

- The spec defines two standard transports, **stdio** and **Streamable HTTP**.
- It also allows custom transports, as long as they preserve the MCP message format.

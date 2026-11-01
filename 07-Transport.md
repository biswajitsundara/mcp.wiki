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


## 2. Transports at a glance

| | **stdio** | **Streamable HTTP** | Legacy HTTP + SSE |
|---|---|---|---|
| Where the server runs | Same machine, as a child process of the client | Anywhere: local or remote | Anywhere |
| Who starts the server | The client | You (separately) | You (separately) |
| Connection | stdin / stdout pipes | HTTP requests to one URL | Two URLs: one for SSE, one for POST |
| Multiple clients | No (one process per client) | Yes | Yes |
| Remote hosting | No | Yes | Yes |
| Auth | Environment credentials | HTTP headers / OAuth | HTTP headers / OAuth |
| Status | Standard | Standard (recommended for remote) | Deprecated, kept for compatibility |
| LangChain `transport` value | `"stdio"` | `"streamable_http"` | `"sse"` |
| FastMCP `run(transport=...)` | `"stdio"` | `"streamable-http"` | `"sse"` |


## 3. stdio

The client **launches the server as a subprocess** and exchanges messages over its standard input and output.

```mermaid
flowchart LR
    C[Client process] -- "writes to stdin" --> S[Server subprocess]
    S -- "writes to stdout" --> C
    S -. "stderr: logs only" .-> C
```

How it works:

- The client starts the server command (for example `python server.py`).
- Each JSON-RPC message is one line, terminated by a newline, so messages must not contain embedded newlines.
- The server writes **only MCP messages to stdout**. Logs go to **stderr**.
- To shut down, the client closes the server's stdin, then terminates the process if needed.

> ⚠️ **Never `print()` to stdout in a stdio server.** Any stray output corrupts the protocol stream and the client will fail with confusing errors. Use `logging` or `print(..., file=sys.stderr)`.

**Best for:** local tools, desktop apps (Claude Desktop uses stdio servers), development, and anything that touches local files.

**Not suitable for:** remote access or serving many clients at once.



## 4. Streamable HTTP

The server runs as an independent HTTP service with a **single endpoint** (for example `http://host:8000/mcp`) that handles both POST and GET.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server (/mcp)

    C->>S: POST initialize
    S-->>C: 200 + Mcp-Session-Id header
    C->>S: POST tools/call (with session id)
    alt quick result
        S-->>C: 200 application/json
    else long-running or streaming
        S-->>C: 200 text/event-stream (SSE)
    end
    opt server-initiated messages
        C->>S: GET /mcp
        S-->>C: SSE stream
    end
```

How it works:

- **POST:** the client sends each JSON-RPC message as an HTTP POST. It advertises that it accepts both `application/json` and `text/event-stream`.
- **Server replies** with either a single JSON response or an SSE stream, which lets it send progress updates and multiple messages for one request. For notifications and responses it returns `202 Accepted`.
- **GET:** the client can open an SSE stream so the server can send messages on its own (for example notifications).
- **Sessions:** the server may return an `Mcp-Session-Id` header when the connection is initialized. The client sends it back on every later request.
- **Resumability:** servers can attach event IDs to SSE events, and clients can reconnect with a `Last-Event-ID` header to pick up where they left off.
- Later revisions of the spec also have the client send an `MCP-Protocol-Version` header.

**Best for:** remote servers, shared servers with multiple clients, cloud deployments, and anything that needs authentication.

> Streamable HTTP replaced the older HTTP + SSE transport in the 2025-03-26 spec revision. Details such as headers evolve between revisions, so check the current spec before building a custom client or server.

---


## 5. Legacy HTTP + SSE

The original remote transport used two endpoints: a long-lived **SSE** connection for server-to-client messages and a separate **POST** endpoint for client-to-server messages.

It is **deprecated** in favor of Streamable HTTP. You will mainly meet it when connecting to older servers. LangChain and FastMCP still support it:

```python
# Server
mcp.run(transport="sse")            # default URL: http://127.0.0.1:8000/sse

# LangChain client
{"url": "http://127.0.0.1:8000/sse", "transport": "sse"}
```

For new servers, use Streamable HTTP.

---

## 6. Which one should I use?

```mermaid
flowchart TD
    A{Does the server need to be<br/>reachable over a network?} -- No --> B{Is the client launching it<br/>on the same machine?}
    A -- Yes --> H[Streamable HTTP]
    B -- Yes --> S[stdio]
    B -- No --> H
```

| Situation | Choose |
|---|---|
| Local development, one user, local files | **stdio** |
| Desktop app plugin (for example Claude Desktop) | **stdio** |
| Team-shared or cloud-hosted server | **Streamable HTTP** |
| Many clients hitting one server | **Streamable HTTP** |
| Needs login / API keys per user | **Streamable HTTP** |
| You must connect to an older server | **SSE** (legacy) |

A good workflow: build and test with **stdio**, then switch to **Streamable HTTP** when you deploy. The tool code does not change.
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


## 7. The Demo

### 7.1 The Server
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

### 7.2 The Agent
```python
import asyncio
import sys
from langchain.agents import create_agent
from langchain_mcp_adapters.client import MultiServerMCPClient
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

load_dotenv()  # Load environment variables from .env file

llm = ChatOpenAI(model="gpt-4o-mini")  # reads OPENAI_API_KEY from env

CONNECTIONS = {
    # The client launches the server itself
    "stdio": {
        "command": "python",
        "args": ["server.py", "stdio"],
        "transport": "stdio",
    },
    # The server is already running at this URL
    "http": {
        "url": "http://127.0.0.1:8000/mcp",
        "transport": "streamable_http",
    },
}


async def main(mode: str):
    client = MultiServerMCPClient({"shop": CONNECTIONS[mode]})
    tools = await client.get_tools()
    print(f"[{mode}] tools:", [t.name for t in tools])

    agent = create_agent(llm, tools)
    result = await agent.ainvoke(
        {"messages": [{"role": "user", "content": "Where is order A1001?"}]}
    )
    print("Agent:", result["messages"][-1].content)


if __name__ == "__main__":
    asyncio.run(main(sys.argv[1] if len(sys.argv) > 1 else "stdio"))
```
### 7.3 Run the code

**Option A: stdio.** The agent starts the server for you, so there is only one command:

```bash
uv run agent.py stdio
```

**Option B: Streamable HTTP.** Start the server first, then connect:

```bash
# Terminal 1
uv run server.py streamable-http      # serving at http://127.0.0.1:8000/mcp

# Terminal 2
uv run agent.py http
```

The agent code and the tool are identical in both cases. Only the connection dictionary differs.


## 8. More LangChain recipes

### 8.1 Use several servers over different transports

`MultiServerMCPClient` can combine servers that use different transports. Tools from all of them are returned in a single list:

```python
client = MultiServerMCPClient(
    {
        "files": {                      # local, launched by the client
            "command": "python",
            "args": ["file_server.py", "stdio"],
            "transport": "stdio",
        },
        "shop": {                       # remote, already running
            "url": "https://shop.example.com/mcp",
            "transport": "streamable_http",
        },
    }
)
tools = await client.get_tools()                       # all servers
shop_tools = await client.get_tools(server_name="shop")  # one server
```


### 8.2 Send authentication headers (HTTP transports)

```python
client = MultiServerMCPClient(
    {
        "shop": {
            "url": "https://shop.example.com/mcp",
            "transport": "streamable_http",
            "headers": {"Authorization": "Bearer YOUR_TOKEN"},
        }
    }
)
```


### 8.3 Pass credentials to a stdio server

A stdio server runs as a child process, so credentials usually go in through environment variables:

```python
import os

{
    "command": "python",
    "args": ["server.py", "stdio"],
    "transport": "stdio",
    "env": {"SHOP_API_KEY": os.environ["SHOP_API_KEY"]},
}
```

### Keep one session open across many calls

`get_tools()` opens a connection for each tool call by default. If you want a single long-lived session (useful for stateful servers), open it explicitly and load the tools from it:

```python
from langchain_mcp_adapters.tools import load_mcp_tools

async with client.session("shop") as session:
    tools = await load_mcp_tools(session)
    agent = create_agent(llm, tools)
    result = await agent.ainvoke(
        {"messages": [{"role": "user", "content": "Where is order A1001?"}]}
    )
```


### 8.4 Run a Streamable HTTP server in stateless mode

For horizontal scaling behind a load balancer, you can avoid server-side sessions and ask for plain JSON replies instead of SSE streams:

```python
mcp = FastMCP("shop", host="0.0.0.0", port=8000,
              stateless_http=True, json_response=True)
```

Use this only when your tools don't depend on state kept between requests, and see the [security notes](#security) before binding to `0.0.0.0`.


## 9. Production notes

- **Develop on stdio, deploy on Streamable HTTP.** Your `@mcp.tool()` code is identical.
- **Behind a load balancer**, either use stateless mode (above) or configure sticky sessions so requests with the same `Mcp-Session-Id` reach the same instance.
- **Reverse proxies** must not buffer responses, or SSE streams will stall. Disable proxy buffering for the MCP path.
- **Timeouts:** long-running tools hold a request open. Set generous timeouts on the client, proxy and server.
- **Use HTTPS** for anything that isn't localhost.
- **Health checks and logs:** log to stderr (stdio) or your normal logging stack (HTTP). Never to stdout on stdio.
- **Testing:** `mcp dev server.py` starts the MCP Inspector so you can try tools without writing an agent.


## 10. Security

- **Bind to `127.0.0.1`** for local HTTP servers. Binding to `0.0.0.0` exposes your tools to the whole network, so add authentication first.
- **Validate the `Origin` header** on HTTP servers. The spec calls this out to defend against DNS rebinding attacks from malicious web pages.
- **Authenticate remote servers.** Use bearer tokens, API keys, or the MCP OAuth-based authorization flow. The spec's authorization guidance is aimed at HTTP transports. For stdio, credentials normally come from the environment.
- **Treat tool permissions separately.** A transport only moves messages. It does not decide which tool calls are allowed. See the companion guide on MCP tool permissions for approval and deny-list patterns.
- **Don't expose a stdio server over a network** by wrapping it in an unauthenticated tunnel.


## 11. Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| `No module named 'mcp.server.fastmcp'` | You installed MCP SDK 2.x. Run `pip install "mcp[cli]<2"` |
| stdio client fails with parse or JSON errors | The server printed to stdout. Remove `print()` calls or send them to stderr |
| stdio: `command not found` / server never starts | Use the full path to Python (`sys.executable`) or the virtualenv's interpreter in `command` |
| Connection refused on HTTP | The server isn't running, or the port or path is wrong. The default FastMCP path is `/mcp` |
| 404 on `/sse` or `/mcp` | Transport mismatch. `streamable-http` serves `/mcp`; `sse` serves `/sse` |
| HTTP works locally but hangs behind a proxy | The proxy is buffering SSE. Disable buffering for that path |
| `421` / `403` errors from a remote server | Host or Origin validation is rejecting the request. Check the server's allowed hosts and origins |
| `ModuleNotFoundError: langchain.agents` | Upgrade LangChain: `pip install -U "langchain>=1.0"` |

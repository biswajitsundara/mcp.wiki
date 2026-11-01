Securing MCP servers: who is calling, what they may do, and how to wire it up with the agent
- The demo uses a mock online store with two users authenticated using different bearer tokens: Alice can only view orders, while Bob can view and cancel orders. The same agent behaves differently based on the logged-in user's permissions.

## 1. Why authentication matters

An MCP server running over HTTP is a network service that exposes **tools**. Tools can read private data and change real systems. If the endpoint is open, anyone who can reach the URL can call any tool directly, with or without an AI model involved.

Authentication answers two questions the server must be able to answer on every request:

1. **Who is calling?** (identity)
2. **What are they allowed to do?** (permissions, usually expressed as scopes or roles)


## 2. Authentication vs authorization vs approval
These three are often mixed up. They solve different problems and work best together.

| Concept | Question | Enforced by | Example |
|---|---|---|---|
| **Authentication** | Who are you? | Server | Validate a bearer token |
| **Authorization** | What may you do? | Server | Token has `orders:write` scope, so `cancel_order` is allowed |
| **Approval** (human in the loop) | Do you really want to do this? | Client / agent | Ask the user "Allow `cancel_order`? [y/N]" |

Authentication and authorization protect the **server** from any caller. Approval protects the **user** from the model's mistakes. A tool permission prompt does nothing if someone bypasses the agent and calls the server directly, so you need the server-side checks too.

## 3. Where authentication applies

It depends on the [transport](../mcp-transport/README.md):

| Transport | How credentials are handled |
|---|---|
| **stdio** | The client launches the server as a local subprocess. There is no network login. Credentials the server needs (for example an API key for a downstream service) are normally passed in through **environment variables**. |
| **Streamable HTTP** | The server is a network service. Use **HTTP authentication**: bearer tokens, API keys, or the OAuth-based authorization flow described in the MCP spec. |

The MCP authorization specification is aimed at HTTP-based transports. This guide focuses on those.


## 4. Authentication options

| Option | Good for | Trade-offs |
|---|---|---|
| **None, bound to `127.0.0.1`** | Local development | Only safe on a machine you control. Any local process can connect. |
| **Static API key / bearer token** | Internal tools, scripts, simple deployments | Easy. No expiry or user consent unless you build it. Keys must be stored and rotated carefully. |
| **OAuth 2.1 (the MCP spec's approach)** | Public or multi-user servers, user-delegated access | Most work to set up, but gives short-lived tokens, scopes, consent and revocation. |
| **Gateway / reverse proxy / mTLS** | Existing enterprise infrastructure | Auth lives outside the MCP server. Make sure the server is not reachable except through the gateway. |

The demo below uses bearer tokens validated by the server. The server-side pattern (verify token, read scopes) is the same one you would use with real OAuth access tokens.



## 5. How MCP's OAuth flow works

In the MCP authorization model (as of the spec revisions that introduced it), the **MCP server acts as an OAuth resource server**. It does not need to issue tokens itself. A separate **authorization server** (your identity provider) does that.

```mermaid
sequenceDiagram
    participant U as User
    participant C as MCP client
    participant S as MCP server (resource server)
    participant A as Authorization server

    C->>S: Request without a token
    S-->>C: 401 + WWW-Authenticate (resource_metadata URL)
    C->>S: GET /.well-known/oauth-protected-resource
    S-->>C: Which authorization server to use, supported scopes
    C->>A: Discover endpoints (authorization server metadata)
    C->>U: Open browser to log in and consent (authorization code + PKCE)
    U->>A: Approves
    A-->>C: Access token
    C->>S: Requests with Authorization: Bearer <token>
    S->>S: Validate token (signature, expiry, audience, scopes)
    S-->>C: Tool results
```

Key points:

- The client **discovers** where to log in from the server's `401` response. It doesn't need to be hard-coded.
- The authorization code flow uses **PKCE**, so public clients (desktop apps, CLIs) don't need a client secret.
- Tokens are sent on **every HTTP request** in the `Authorization: Bearer <token>` header, never in the URL query string.
- The server must validate that the token was **meant for it** (the audience), not just that it is valid for some server.
- A server must **not forward** the client's token to other upstream APIs ("token passthrough"). If your tool calls another service, use a separate credential for that service. Otherwise you create a confused-deputy problem.

> The authorization spec has changed between revisions (for example how clients register with the authorization server). Check the current spec before implementing a full OAuth client or server yourself, and prefer your SDK's and identity provider's built-in support.


## 6. Demo: bearer tokens with scopes

### 6.1 The Server
```python
from mcp.server.auth.middleware.auth_context import get_access_token
from mcp.server.auth.provider import AccessToken, TokenVerifier
from mcp.server.auth.settings import AuthSettings
from mcp.server.fastmcp import FastMCP

# DEMO ONLY: real servers validate tokens issued by an authorization server
# (for example verify a JWT's signature, issuer, audience and expiry).
TOKENS = {
    "alice-read-token": {"user": "alice", "scopes": ["orders:read"]},
    "bob-admin-token": {"user": "bob", "scopes": ["orders:read", "orders:write"]},
}


class StaticTokenVerifier(TokenVerifier):
    async def verify_token(self, token: str) -> AccessToken | None:
        info = TOKENS.get(token)
        if info is None:
            return None  # unknown token -> the SDK replies 401
        return AccessToken(
            token=token,
            client_id=info["user"],
            scopes=info["scopes"],
            expires_at=None,
        )


mcp = FastMCP(
    "shop-auth",
    host="127.0.0.1",
    port=8000,
    token_verifier=StaticTokenVerifier(),
    auth=AuthSettings(
        issuer_url="https://auth.example.com",         # your authorization server
        resource_server_url="http://127.0.0.1:8000",   # this server's public URL
        required_scopes=["orders:read"],               # needed for ANY request
    ),
)

ORDERS = {"A1002": {"item": "USB-C Hub", "status": "processing"}}


@mcp.tool()
def whoami() -> dict:
    """Return the authenticated caller and their scopes."""
    token = get_access_token()
    return {"user": token.client_id, "scopes": token.scopes}


@mcp.tool()
def get_order_status(order_id: str) -> dict:
    """Look up an order by its ID (requires orders:read)."""
    return ORDERS.get(order_id.upper(), {"error": "Order not found"})


@mcp.tool()
def cancel_order(order_id: str) -> dict:
    """Cancel an order (requires orders:write)."""
    token = get_access_token()
    if "orders:write" not in token.scopes:
        return {"error": "forbidden: requires scope orders:write"}
    order = ORDERS.get(order_id.upper())
    if not order:
        return {"error": "Order not found"}
    order["status"] = "cancelled"
    return {"order_id": order_id.upper(), "status": "cancelled", "by": token.client_id}


if __name__ == "__main__":
    mcp.run(transport="streamable-http")  # http://127.0.0.1:8000/mcp
```

### 6.2 The Agent
```python
import asyncio
import os

from langchain.agents import create_agent
from langchain_mcp_adapters.client import MultiServerMCPClient
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

load_dotenv()  # load environment variables from .env file

llm = ChatOpenAI(model="gpt-4o-mini")  # reads OPENAI_API_KEY from env

token="bob-admin-token"
#token = os.environ["MCP_TOKEN"]  # never hard-code or commit tokens

client = MultiServerMCPClient(
    {
        "shop": {
            "url": "http://127.0.0.1:8000/mcp",
            "transport": "streamable_http",
            "headers": {"Authorization": f"Bearer {token}"},
        }
    }
)

QUESTION = "Who am I logged in as? Then cancel order A1002."


async def main():
    tools = await client.get_tools()
    agent = create_agent(llm, tools)

    print(f"User: {QUESTION}\n")
    result = await agent.ainvoke({"messages": [{"role": "user", "content": QUESTION}]})
    print(f"Agent: {result['messages'][-1].content}")


if __name__ == "__main__":
    asyncio.run(main())
```
### 6.3 How to run
```bash
# Terminal 1
uv run server.py

# Terminal 2: run as Alice (read-only)
export MCP_TOKEN="alice-read-token"
uv run agent.py

# Run again as Bob (can cancel)
export MCP_TOKEN="bob-admin-token"
uv run agent.py
```

### 6.4 Expected behavior:

| Token | `whoami` | `cancel_order("A1002")` |
|---|---|---|
| `alice-read-token` | alice, `orders:read` | `forbidden: requires scope orders:write` |
| `bob-admin-token` | bob, `orders:read` + `orders:write` | cancelled, `by: bob` |
| missing or wrong token | | request rejected with `401` |

The model's wording will vary, but the tool results above come from the server and are deterministic.


### 6.5 Seeing the `401`

Call the server without a token:

```bash
curl -i -X POST http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"t","version":"1"}}}'
```

You should see:

```
HTTP/1.1 401 Unauthorized
www-authenticate: Bearer error="invalid_token", error_description="Authentication required",
  resource_metadata="http://127.0.0.1:8000/.well-known/oauth-protected-resource"
```

The `resource_metadata` URL is how an OAuth-capable client discovers where to log in. You can fetch it:

```bash
curl http://127.0.0.1:8000/.well-known/oauth-protected-resource
```

## 7. More LangChain recipes

### 7.1 Static header from an environment variable

Shown in `agent.py` above. This is the simplest option and fine for service-to-service use.
```python
token = os.environ["MCP_TOKEN"]  # never hard-code or commit tokens
```

### 7.2 A token that changes: custom `httpx.Auth`

If tokens expire or come from a vault, give the connection an `auth` object that fetches a fresh token for each request:

```python
import httpx
from langchain_mcp_adapters.client import MultiServerMCPClient


class BearerAuth(httpx.Auth):
    def __init__(self, get_token):
        self.get_token = get_token

    def auth_flow(self, request):
        request.headers["Authorization"] = f"Bearer {self.get_token()}"
        yield request


client = MultiServerMCPClient(
    {
        "shop": {
            "url": "http://127.0.0.1:8000/mcp",
            "transport": "streamable_http",
            "auth": BearerAuth(lambda: fetch_token_from_vault()),
        }
    }
)
```

`fetch_token_from_vault` is your own function, for example one that refreshes an OAuth token when it is close to expiring.


### 7.3 Different credentials per server

Each server in `MultiServerMCPClient` has its own connection settings, so each can have its own token:

```python
client = MultiServerMCPClient(
    {
        "shop": {
            "url": "https://shop.example.com/mcp",
            "transport": "streamable_http",
            "headers": {"Authorization": f"Bearer {os.environ['SHOP_TOKEN']}"},
        },
        "crm": {
            "url": "https://crm.example.com/mcp",
            "transport": "streamable_http",
            "headers": {"Authorization": f"Bearer {os.environ['CRM_TOKEN']}"},
        },
    }
)
```

### 7.4 stdio servers: credentials via environment

There is no HTTP login for a local subprocess. Pass any secrets the server needs as environment variables:

```python
{
    "command": "python",
    "args": ["server.py", "stdio"],
    "transport": "stdio",
    "env": {"SHOP_API_KEY": os.environ["SHOP_API_KEY"]},
}
```

### 7.5 Full interactive OAuth

For a real OAuth login (browser redirect, token storage, refresh), the MCP Python SDK includes client-side support (`mcp.client.auth.OAuthClientProvider`), which plugs into the SDK's own HTTP client. This guide does not cover that flow end to end, and I haven't tested it with LangChain. See the SDK's documentation and examples for the current API.

## 8. Production checklist

**Tokens and validation**
- Validate real tokens fully: signature, issuer, **audience**, expiry and scopes. Don't just check that a token "looks valid".
- Use **short-lived** access tokens and refresh tokens. Support revocation.
- Never accept tokens in URL query strings, because URLs end up in logs.
- Don't forward the client's token to downstream APIs (no token passthrough).
- If you must store static API keys, store **hashes**, not plain text, and make them rotatable.

**Authorization**
- Use **least privilege**: separate read and write scopes, and check scopes inside each sensitive tool.
- Re-check ownership. For example, a user should only be able to cancel *their own* orders, not any order ID they can guess.
- Keep the human-approval layer for destructive tools too. See the MCP tool permissions guide.

**Transport and network**
- Serve over **HTTPS** outside localhost.
- Bind to `127.0.0.1` unless you really need remote access, and never bind to `0.0.0.0` without authentication.
- Validate the `Origin` header to defend against DNS rebinding.
- Rate limit by caller.

**Operations**
- **Never log tokens.** Log the user ID and the tool called instead.
- Keep an **audit trail**: who called which tool, with which arguments, and when.
- Store secrets in a secrets manager or environment variables, not in code or git.
- Rotate credentials and have a way to revoke one caller without affecting others.


## 9. Limitations of this demo

- Tokens are **hard-coded** in `server.py`. This is for learning only.
- There is **no real authorization server**. `issuer_url` points to a placeholder, so no one can complete a real OAuth login against this demo. Only the server-side validation and the discovery metadata are demonstrated.
- Scopes are checked by hand inside each tool. A real system might centralize this.
- The `get_order_status` tool does not check order ownership, so any authenticated user can read any order.
- Tokens never expire (`expires_at=None`).
- It is plain HTTP on localhost. Do not deploy as is.


## 10. Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| `401` with `invalid_token` | Token missing, misspelled, or unknown to the server. Check `MCP_TOKEN` is exported in the same terminal |
| `401` even with a token | The header must be exactly `Authorization: Bearer <token>`. Don't forget the word `Bearer` |
| Agent crashes with `ExceptionGroup ... TaskGroup` | With `langchain-mcp-adapters`, a rejected connection (for example a wrong token) can surface as this generic error. Check the server log for a `401` and verify the token |
| Tool returns `forbidden: requires scope ...` | Authentication worked, but this token lacks the scope. Use a token with the right scope |
| `KeyError: 'MCP_TOKEN'` | The environment variable isn't set in the shell running `agent.py` |
| `No module named 'mcp.server.fastmcp'` | You installed MCP SDK 2.x. Run `pip install "mcp[cli]<2"` |
| `ImportError` for `mcp.server.auth...` | Older SDK version. Upgrade within v1: `pip install -U "mcp[cli]<2"` |
| Works locally, `401` behind a proxy | The proxy may be stripping the `Authorization` header. Configure it to pass it through |
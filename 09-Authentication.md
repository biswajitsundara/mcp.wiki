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

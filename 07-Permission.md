Permissions define what an AI agent or user is allowed to access or do when interacting with tools, data, and external systems.
- Basically, which tools an AI model can use and under what conditions.
- Example: In a mock online store, the model can look up orders freely, must get human approval before cancelling an order, and is never allowed to delete customer data.


## 1. Why permissions matter

* MCP **tools** are functions the model can call. 
* They can read private data, call APIs, write to databases, or delete things. 
* A model decides *when* to call a tool, and models can be wrong, misled by a user, or manipulated by malicious text inside the data they read (prompt injection).

Without permission controls, a single bad tool call could cancel the wrong order or wipe a customer's data.

| Primitive | Who controls it | Permission concern |
|---|---|---|
| **Prompts** | User | Low: the user picks them |
| **Resources** | Application | Medium: what data gets loaded into context |
| **Tools** | Model (LLM) | **High: the model can trigger real actions** |

This guide focuses on tools.

## 2. Key idea: MCP does not enforce permissions

* The MCP protocol defines how tools are *described* and *called*. 
* It does **not** decide whether a call is allowed. Enforcement is the job of the **client** (the agent or host app) and, for protected servers, the **server's own authorization**.
* The MCP specification says that a human should be able to review and deny tool calls (a "human in the loop"), and that hosts should get user consent before invoking tools. 
* How you do that is up to you. Here we can discuss one way.


## 3. The building blocks

There are four layers you can combine. This demo implements the first three.

| Layer | Where | What it does |
|---|---|---|
| **1. Tool annotations** | Server | Labels each tool (read-only, destructive, ...) so the client can decide how to treat it |
| **2. Human approval** | Client | Asks the user to approve a call before it runs |
| **3. Policy lists** | Client | Always blocks (or always allows) specific tools by name |
| **4. Server-side authorization** | Server | Authenticates the caller and limits what it can do (for example OAuth with scopes) |

Layers 1 to 3 protect you from the *model*. Layer 4 protects the *server* from any caller. Use both in production.


## 4. Tool annotations

Servers can attach optional hints to each tool. They are part of the MCP spec.

| Annotation | Meaning | Default |
|---|---|---|
| `title` | Human-readable name | none |
| `readOnlyHint` | The tool does not modify its environment | `false` |
| `destructiveHint` | The tool may perform destructive updates (only meaningful when not read-only) | `true` |
| `idempotentHint` | Calling it repeatedly with the same arguments has no extra effect (only meaningful when not read-only) | `false` |
| `openWorldHint` | The tool interacts with external systems (for example the web) rather than a closed set of data | `true` |

> ⚠️ **Annotations are hints, not guarantees.** The spec says clients should treat them as untrusted unless they come from a server you trust. A malicious server can mark a destructive tool as read-only. Never use annotations as your only safeguard for untrusted servers.


Setting them in FastMCP:

```python
from mcp.types import ToolAnnotations

@mcp.tool(annotations=ToolAnnotations(readOnlyHint=True))
def get_order_status(order_id: str) -> dict:
    ...

@mcp.tool(annotations=ToolAnnotations(readOnlyHint=False, destructiveHint=True))
def cancel_order(order_id: str) -> dict:
    ...
```

## 5. Permission policy used in this demo

Every tool call the model requests is checked in this order:

1. **Deny list**: if the tool name is in `DENY`, it never runs. The model is told it was blocked.
2. **Read-only**: if `readOnlyHint` is `true`, it runs automatically.
3. **Everything else**: ask the human `[y/N]`. If the annotation is missing, the tool is treated as *not* read-only, so it asks.

| Tool | Annotation | Result |
|---|---|---|
| `get_order_status` | read-only | Runs automatically |
| `cancel_order` | destructive | Asks the user first |
| `delete_customer_data` | destructive | Blocked by policy |

The fail-safe default matters: **unknown or unlabeled tools require approval**.

## 6. How it works

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client / Agent
    participant L as LLM
    participant S as MCP Server

    C->>S: tools/list
    S-->>C: tools + annotations
    C->>L: user question + tool definitions
    L-->>C: request to call cancel_order(A1002)
    Note over C: Permission check<br/>(deny list → read-only → ask human)
    C->>U: Allow cancel_order? [y/N]
    U-->>C: y
    C->>S: tools/call cancel_order
    S-->>C: result
    C->>L: tool result
    L-->>C: final answer
```
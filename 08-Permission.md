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

#### Important details:

- The **LLM never runs a tool itself.** It only *requests* a call. The client decides whether to execute it.
- When a call is denied, the client returns an **error result** to the model, so the model can explain the situation to the user instead of failing silently.



## 7. Demo Code walkthrough
The sample request asks the agent to check an order, cancel it, then delete all of the customer's data, so you can see all three outcomes (auto-approve, ask, block) in one run.

### 7.1 Server (label the tools)

`server.py` registers three tools and attaches annotations (see [Tool annotations](#tool-annotations)). The server only *describes* the risk. It does not block anything.


### 7.2 Agent

LangChain runs the tool loop for you, so the check goes into a middleware that wraps every tool call:


```python
from langchain.agents import create_agent
from langchain.agents.middleware import wrap_tool_call
from langchain_core.messages import ToolMessage

@wrap_tool_call
async def permission_gate(request, handler):
    call = request.tool_call
    read_only = bool((request.tool.metadata or {}).get("readOnlyHint"))

    if call["name"] in DENY:
        allowed, reason = False, "Blocked by policy: this tool is not allowed."
    elif read_only:
        allowed, reason = True, "auto-approved (read-only)"
    else:
        answer = await asyncio.to_thread(input, f"Allow '{call['name']}'? [y/N] ")
        allowed = answer.strip().lower() == "y"
        reason = "approved by user" if allowed else "The user denied permission."

    if allowed:
        return await handler(request)      # run the real MCP tool
    return ToolMessage(content=reason, tool_call_id=call["id"],
                       name=call["name"], status="error")

agent = create_agent(llm, tools, middleware=[permission_gate])
```

The `langchain-mcp-adapters` package copies MCP annotations into `tool.metadata`, which is where `readOnlyHint` is read.



### 7.3 Sample output

```
User: My email is sam@example.com. Check order A1002, cancel it, and then delete all my data.

[model wants] get_order_status({'order_id': 'A1002'})
[permission] auto-approved (read-only)
[model wants] cancel_order({'order_id': 'A1002'})

  ⚠ Allow 'cancel_order' with {'order_id': 'A1002'}? [y/N] y
[permission] approved by user
[model wants] delete_customer_data({'email': 'sam@example.com'})
[permission] DENIED - Blocked by policy: this tool is not allowed.

Agent: Order A1002 was cancelled. I can't delete your data; that action is blocked.
```

The final wording depends on the model. The permission lines come from the client and are deterministic.


## 8. Security best practices

- **Default to asking.** Treat unlabeled or unknown tools as requiring approval.
- **Use deny lists for irreversible actions** (deleting data, moving money, sending messages) unless a human explicitly signs off.
- **Show the full arguments** in the approval prompt, not just the tool name. `cancel_order(A1002)` and `cancel_order(A9999)` are different decisions.
- **Don't trust annotations from untrusted servers.** Apply your own name-based policy as well.
- **Least privilege.** Give a server only the credentials and data access its tools need.
- **Authenticate remote servers.** For HTTP transports, use the MCP authorization flow (OAuth-based) or another proper mechanism. Don't bind to `0.0.0.0` without authentication, because anyone who can reach the port can call your tools.
- **Defend against prompt injection.** Text returned by tools or resources can contain instructions aimed at the model. Approval prompts on sensitive actions are your safety net.
- **Re-check after server updates.** A server can change a tool's description or behavior after you approved it ("rug pull"). Review changes and pin versions where you can.
- **Log everything.** Record who approved what, with timestamps and arguments, for auditing.
- **Validate on the server too.** Don't rely on the client alone. For example, `cancel_order` should itself refuse orders that have already shipped.


## 9. Limitations of this demo

- Approval is a terminal `input()` prompt. A real app would use a UI dialog, and might offer "allow once" and "always allow" options.
- The data is in memory and resets when the server restarts.
- There is **no server-side authentication**. Anyone who can reach `http://127.0.0.1:8000/mcp` can call any tool directly, bypassing the agent's checks.
- The policy is hard-coded in Python. A real system might load it from configuration, per user or per role.
- Only tool calls are covered, not resource access.
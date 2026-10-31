An MCP resource is read-only data exposed by a server through a unique URI. An agent can fetch this data and provide it to the LLM as context.
- **Example**: `vendor://V101/profile` – The agent reads the vendor profile and passes its contents to the LLM.
- **Resources vs. Tools**: Resources provide read-only information without side effects, whereas tools perform actions or execute operations that may change data or trigger side effects.

## 1. Basic Resource Example

### I. MCP Server
```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("hello-server")


# This decorator is what EXPOSES the resource. The string is its URI (its address).
@mcp.resource("hello://greeting")
def greeting() -> str:
    return "Hello from the MCP resource! The company holiday is Dec 25."


if __name__ == "__main__":
    mcp.run(transport="streamable-http")   # serves at http://127.0.0.1:8000/mcp

# uv run src/resources/basic/hello_server.py
```

### II. The agent
```python
import asyncio

from langchain_mcp_adapters.client import MultiServerMCPClient
from langchain_openai import ChatOpenAI   
from dotenv import load_dotenv

load_dotenv() # loads OPENAI_API_KEY from the .env

async def main():
    # 1. Connect to the MCP server
    client = MultiServerMCPClient({
        "hello": {"transport": "streamable_http", "url": "http://127.0.0.1:8000/mcp"}
    })

    # 2. Read the resource by its URI
    blobs = await client.get_resources("hello", uris="hello://greeting")
    text = blobs[0].as_string()
    print("Resource says:", text)

    # 3. Give the resource text to the LLM as context
    llm = ChatOpenAI(model="gpt-4o-mini")
    reply = await llm.ainvoke([
        ("system", f"Answer using only this information:\n{text}"),
        ("human", "When is the company holiday?"),
    ])
    print("LLM says:", reply.content)


asyncio.run(main())

# uv run src/resources/basic/hello_agent.py
```
### III. This is also called `static` resource

A static resource is a resource with one fixed URI that always points to the same single piece of data. There is no placeholder in the URI, so the client doesn’t fill in anything.

```python
@mcp.resource("hello://greeting")
def greeting() -> str:
    return "Hello! The company holiday is Dec 25."
```
A client asks for hello://greeting and gets that one result. There’s only one URI and one thing it can return.


### IV. When to use it

Use a static resource when there is only one of the thing, such as a single policy or configuration document. In the procurement project, these are static:

* policy://procurement/approval-matrix
* policy://procurement/sourcing-rules

The data behind a static resource can still change. The URI is fixed, but the function can read from a file or database each time.
“Static” refers to the address, not to the content.

***


## 2. Templated Resource

A templated resource is a resource whose URI has a placeholder in it, so one definition can serve many different URIs.

#### I. Static vs. templated

A static resource has one fixed URI and returns one thing:

```python
@mcp.resource("hello://greeting")
def greeting() -> str:
    return "Hello!"
```

A templated resource has a {placeholder} in the URI. The client fills it in, and the server passes that value to your function:

```python
@mcp.resource("hello://greeting/{name}")
def greeting(name: str) -> str:
    return f"Hello {name}!"
```

#### II. Why it’s needed
- Without templates you’d have to write one resource per item, such as a separate function for every vendor, every budget and every PO. That isn’t practical when you have thousands of vendors. A template lets you describe the pattern once.

#### III. How the pieces connect
- The placeholder name in the URI ({name}) must match the function parameter (name).
- The value is always passed in as a string.
- You can have more than one placeholder, like budget://{cost_center}/{fiscal_year}.

#### IV. How clients discover it
A template can’t appear in the normal resource list, because it stands for a whole family of URIs, not a single one. Clients get it from a separate call (resources/templates/list). It tells them the shape of URI the server accepts, such as vendor://{vendor_id}/profile, and the client fills in a real ID when it wants to read one.

#### V. Examples
* vendor://{vendor_id}/profile → vendor://V101/profile
* budget://{cost_center}/{fiscal_year} → budget://CC-55/2026
* po://{po_number} → po://PO-1000


#### VI. The Server
```python
# {name} makes this a TEMPLATED resource: one function serves many URIs,
# e.g. hello://greeting/Alice and hello://greeting/Bob.
@mcp.resource("hello://greeting/{name}")
def greeting(name: str) -> str:
    return f"Hello {name}! The company holiday is Dec 25."
```

#### VII. The Agent
```python
 blobs = await client.get_resources("hello", uris="hello://greeting/Alice")  # name filled into the template
    text = blobs[0].as_string()
    print("Resource says:", text)
```

***

## 3. The Life Cycle

* **Discovery:** resources/list for static resources and resources/templates/list for templates.
* **Subscription (optional)**: resources/subscribe on a URI, then notifications/resources/updated when it changes. Servers may also send notifications/resources/list_changed when the available set changes. Both depend on the server declaring support.
* **Retrieval**: resources/read with a URI, returning a ReadResourceResult.

### Let's check the communication
```text
python hello_server.py            # terminal 1
python hello_discovery.py     # terminal 2
```

```python
"""
Shows what resources/list REALLY is: a JSON-RPC message sent over HTTP.
No MCP SDK here, only httpx, so nothing is hidden.
"""
import json

import httpx

URL = "http://127.0.0.1:8000/mcp"
HEADERS = {"Content-Type": "application/json",
           "Accept": "application/json, text/event-stream"}


def parse(resp: httpx.Response) -> dict:
    """The server may answer as plain JSON or as a server-sent event ('data: {...}')."""
    for line in resp.text.splitlines():
        if line.startswith("data:"):
            return json.loads(line[5:])
    return json.loads(resp.text)


def send(client, body: dict, session_id: str | None = None) -> httpx.Response:
    headers = dict(HEADERS)
    if session_id:
        headers["mcp-session-id"] = session_id
    print(f">>> REQUEST\n{json.dumps(body, indent=2)}\n")
    return client.post(URL, json=body, headers=headers)


with httpx.Client() as client:
    # Step 1: handshake. The server replies with a session id we must reuse.
    r = send(client, {
        "jsonrpc": "2.0", "id": 1, "method": "initialize",
        "params": {"protocolVersion": "2025-03-26", "capabilities": {},
                   "clientInfo": {"name": "raw-client", "version": "1"}},
    })
    session_id = r.headers["mcp-session-id"]
    print(f"<<< RESPONSE (session id: {session_id})\n{json.dumps(parse(r), indent=2)}\n")

    # Step 2: tell the server the handshake is complete (a notification: no reply expected)
    send(client, {"jsonrpc": "2.0", "method": "notifications/initialized"}, session_id)

    # Step 3: DISCOVERY of static resources
    r = send(client, {"jsonrpc": "2.0", "id": 2, "method": "resources/list"}, session_id)
    print(f"<<< RESPONSE\n{json.dumps(parse(r), indent=2)}\n")

    # Step 4: DISCOVERY of templates (a separate method)
    r = send(client, {"jsonrpc": "2.0", "id": 3, "method": "resources/templates/list"}, session_id)
    print(f"<<< RESPONSE\n{json.dumps(parse(r), indent=2)}\n")

    # Step 5: READ one
    r = send(client, {"jsonrpc": "2.0", "id": 4, "method": "resources/read",
                      "params": {"uri": "hello://greeting/Alice"}}, session_id)
    print(f"<<< RESPONSE\n{json.dumps(parse(r), indent=2)}")

```
What the script does

* `initialize`: the handshake. The server replies with a session id in the mcp-session-id header, which the script reuses in later requests.
* `notifications/initialized`: tells the server the handshake is done. It’s a notification, so no reply comes back.
* `resources/list`: discovery of static resources.
* `resources/templates/list`: discovery of templates.
* `resources/read`: reading hello://greeting/Alice.


## 4. Core Characteristics of Resources

* `URI-identified`: Every resource is addressed by a unique URI. The server chooses the scheme, and both standard and custom schemes are allowed. Examples: file:///logs/server.log, postgres://db/schemas, git://repo/readme.
* `Application-driven`: Unlike tools, which the model decides to call, resources are typically controlled by the host application or the user. For example, when a user picks a file with an @mention, the host application reads that resource and adds its content to the model’s context.
* `Flexible data types`: A resource can return text (including structured JSON) or binary data as a base64-encoded blob, such as an image or PDF. Each resource can carry metadata, such as mimeType, a description, a size, and annotations like lastModified.


Feature | MCP Resource | MCP Tool
-- | -- | --
Primary purpose | Expose read-only data as context | Execute actions or computations
Who controls it | The application or user chooses what to read | The model decides when to call it, usually with user approval
Side effects | None by design; safe to read repeatedly (the content itself may change over time) | Can change state, such as writing to a database or calling external APIs


## 5. Summary

* `Agent decides not the LLM, which resources to read`. For decisions that matter, the orchestrator or agent configuration fixes the resources each agent receives. For example, the sourcing agent always gets the sourcing policy and the vendor profile. This way we know exactly what context the LLM saw. Letting the LLM choose is a valid pattern, but it is best kept for low-stakes uses such as a help assistant.
* `In procurement, we pass small, well-defined data`. Good candidates are policies, vendor profiles, budgets and the approval matrix. Contracts are usually too large to pass whole, so we pass specific clauses or extracted fields instead (see the last point).
* `The basic flow is read, then prompt`. The agent’s code calls client.get_resources(server_name, uris=...) for its fixed set of URIs, receives the text, and places it in the prompt. The LLM then makes its decision based on that text.
* Access is controlled in two layers.
      * The server enforces authorization. Based on the caller’s identity and policy, it hides disallowed resources from resources/list and refuses direct reads of them.
      * The agent’s configuration defines what it needs. An agent normally knows its URIs in advance, so it reads them directly rather than listing everything and filtering at runtime. resources/list is mainly for discovery, tooling, or setups where the LLM chooses.
* `Resources front real systems`. The data can come from files, databases, an ERP or other services. The resource handler fetches it, shapes it and returns it, so the agent doesn’t need to know where it came from, and the backend can change without touching any agent.
* `Large data stays out of the prompt`. We don’t pass a 200-page contract. Large or searchable data is exposed as a tool, usually RAG behind something like search_contracts(query), which returns only the relevant passages. Resources work best for small, well-defined units of data, such as a contract summary or a single clause.


## TODO
- Session
- Authentication/Authorization

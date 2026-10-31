An MCP resource is read-only data exposed by a server through a unique URI. An agent can fetch this data and provide it to the LLM as context.
- **Example**: `vendor://V101/profile` – The agent reads the vendor profile and passes its contents to the LLM.
- **Resources vs. Tools**: Resources provide read-only information without side effects, whereas tools perform actions or execute operations that may change data or trigger side effects.

# 1. Basic Resource Example

## MCP Server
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

## The agent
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

# Templated Resource





***




* **Which resource to read is decided by code, not by the LLM**. 
For decisions that matter, the orchestrator or agent configuration fixes the resources each agent gets (for example, the sourcing agent always gets the sourcing policy and the vendor profile). That way we know exactly what context the LLM saw. Letting the LLM choose resources is a valid pattern, but it is kept for low-stakes uses like a help assistant.
* **For procurement, we pass small, well-defined data**: policies, vendor profiles, budgets and the approval matrix. Contracts are usually too large to pass whole, so we pass specific clauses or extracted fields instead (see point 6).
* **The basic flow**: the agent’s code calls `client.get_resources(server_name, uris=...)` for its fixed set of URIs, gets the text back, and puts it in the prompt. The LLM then makes its decision based on that text.
*** Access is controlled in two layers:**
     * The server enforces authorization. Based on the agent’s or user’s identity and policy, it hides resources the caller isn’t allowed to see in resources/list and refuses direct reads of them.
     * The agent’s configuration decides what it needs. The agent normally already knows its URIs, so it reads them directly rather than listing everything and filtering at runtime. resources/list is mainly for discovery and tooling, or for setups where the LLM chooses.
* **Resources front real systems**. The data can come from files, databases, an ERP or other services. The resource handler fetches it, shapes it and returns it, so the agent doesn’t know or care where it came from, and the backend can change without touching any agent.
* **Large data is not put in the prompt**. We don’t pass a 200-page contract. Large or searchable data becomes a tool, usually RAG exposed as something like search_contracts(query), which returns only the relevant passages. Resources work best for small, well-defined units of data, such as a contract summary or a single clause.



















`Resource` is a read-only data entity that an MCP server exposes to a client to provide background context for a Large Language Model (LLM)
* Think of resources like the `GET` request handlers in a traditional web server—they are designed purely for fetching information, ensuring that every request is deterministic, idempotent, and completely free of side effects

## 1. Core Characteristics of Resources
* `URI-Identified`: Every resource is uniquely addressed using standard or custom URI schemes, such as file:///logs/server.log, postgres://db/schemas, or git://repo/readme
* `Application-Driven Control`: Unlike tools (which the AI model decides to call independently), resources are typically controlled by the host application or the user. For example, when a user explicitly references a file using an @mention feature, the host application automatically injects that resource's content directly into the context window
* `Flexible Data Types`: Resources can serve text, structured JSON, or base64 binary blobs (like images or PDFs), complete with metadata annotations like mime_type and lastModified


Feature | MCP Resource 📄 | MCP Tool 🛠️
-- | -- | --
Primary Purpose | Exposing read-only context and data. | Executing actions or computations.
Execution Control | Selected by the user or application hierarchy. | Decided dynamically by the LLM itself.
Side Effects | None (Idempotent and safe to read multiple times). | Can modify state (e.g., writing to a DB, calling external APIs).


## 2. Types of Resources
* **Static Resources**: Fixed, direct datasets that a server registers out-of-the-box (e.g., a static configuration file or system log).
* **Templated Resources**: Parameterized URIs that follow patterns like docs://documents/{doc_id}. The server dynamically resolves these variables at runtime when a client requests a specific ID.


## 3. How the Lifecycle Works
1. Discovery (resources/list): The client queries the server to discover what static data context or templates are available.
2. Subscription (Optional): Clients can subscribe to specific resources to receive list_changed notifications if the underlying data updates.
3. Retrieval (resources/read): The client sends a request containing the specific resource URI, and the server returns the contents as a ReadResourceResult
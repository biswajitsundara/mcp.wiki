A tool is a named function that an MCP server exposes and an AI model can discover and call. Tools let a model do things it can’t do on its own, such as fetching live data, querying a database, calling an API, or taking an action in an external system.

## 1. How they work
* The server exposes tools. Each tool has a name, a description, and an input schema that defines its arguments.
* The client discovers them. The client (the agent or host app) calls tools/list to get the available tools and passes their definitions to the LLM along with the user’s request.
* The LLM decides which tool to call. Based on the request and the tool descriptions, the model chooses a tool and the arguments to use. The model doesn’t run anything itself; it only outputs a request to call the tool.
* The client executes the call. The client sends tools/call to the server, which runs the function and returns the result.
* The LLM uses the result. The client passes the result back to the model, which can call another tool or write the final answer.

## What a tool consists of
Each tool has:
* A name (get_order_status)
* A description, which the model reads to decide when the tool is useful
* An input schema describing the arguments, which FastMCP builds automatically from your Python type hints
* A function body that does the work and returns a result

```python
ORDERS = {
    "A1001": {"item": "Wireless Mouse", "status": "shipped"},
    "A1002": {"item": "USB-C Hub", "status": "processing"},
}


@mcp.tool()
def get_order_status(order_id: str) -> dict:
    """Look up an order by its ID (e.g. 'A1001')."""
    order = ORDERS.get(order_id.upper())
    if not order:
        return {"error": f"Order {order_id} not found"}
    return {"order_id": order_id.upper(), **order}


@mcp.tool()
def cancel_order(order_id: str) -> dict:
    """Cancel an order. Only orders that are still 'processing' can be cancelled."""
    order = ORDERS.get(order_id.upper())
    if not order:
        return {"error": f"Order {order_id} not found"}
    if order["status"] != "processing":
        return {"error": f"Order is '{order['status']}' and can't be cancelled"}
    order["status"] = "cancelled"
    return {"order_id": order_id.upper(), "status": "cancelled"}
```

## 2. What happens at runtime
* tools/list: The client asks the server which tools exist and gets back each name, description and input schema.
* The client gives those tool definitions to the LLM along with the user’s question.
* The user asks, “Where is order A1001?” The model decides to call get_order_status with order_id="A1001".
* tools/call: The client forwards that call to the server, which runs the function and returns {"order_id": "A1001", "item": "Wireless Mouse", "status": "shipped"}.
* The model reads the result and writes the final answer: “Your Wireless Mouse order has shipped.”

## The Agent
```python
import asyncio
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client


async def main():
    async with streamablehttp_client("http://127.0.0.1:8000/mcp") as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()

            tools = await session.list_tools()
            for t in tools.tools:
                print(t.name, "-", t.description)

            result = await session.call_tool("get_order_status", {"order_id": "A1001"})
            print(result.content[0].text)


asyncio.run(main())
```
This calls the tool directly, without an LLM. In a real agent, the model chooses the tool and arguments instead of your code.

## 3. Why tools matter

Without tools, a model can only answer from what it already knows or from what you paste into the prompt. With tools, it can look up your live data and change things, such as cancelling an order. Because tools can have side effects, clients usually ask the user to approve a call before it runs, especially for actions like cancel_order.


## 4. How MCP Tools Work

* Model-Controlled Execution: The AI model decides when to invoke a tool based on the conversation context, using structured schemas (name, title, description, inputSchema, outputSchema).
* Client & Server Bridge: MCP clients (such as Claude Desktop, Cursor, or Windows AI Foundry) discover the tools via tools/list and execute them via tools/call on the connected MCP server.
* Human-in-the-Loop Safety: Because tools can modify data or trigger external actions, the specification recommends keeping a human in the loop to review or deny tool invocations.
* Rich Content Results: Tool outputs can return plain text, structured JSON, images, audio, or embedded resources
Let's build MCP server and the MCP client and see how they work together

## 0. Setup
Install the below packages
```console
uv add fastmcp langchain langchain-mcp-adapters langchain-openai
```


## 1. MCP Server
```python
"""
MCP SERVER: exposes weather tools. Knows nothing about LLMs.
"""

from fastmcp import FastMCP

mcp = FastMCP("Weather Server")

WEATHER = {
    "london": {"temp_c": 14, "condition": "Cloudy"},
    "tokyo": {"temp_c": 22, "condition": "Sunny"},
    "new york": {"temp_c": 11, "condition": "Rainy"},
    "mumbai": {"temp_c": 31, "condition": "Humid"},
    "delhi": {"temp_c": 36, "condition": "Hazy"},
}


@mcp.tool
def get_weather(city: str) -> dict:
    """Get the current weather for a city (mock data for the demo)."""
    key = city.strip().lower()
    if key not in WEATHER:
        raise ValueError(
            f"No data for '{city}'. Available cities: {', '.join(sorted(WEATHER))}"
        )
    return {"city": key.title(), **WEATHER[key]}


if __name__ == "__main__":
    mcp.run(transport="http", host="127.0.0.1", port=8000)

```

## 2. Client
```python
"""
CLIENT: Holds the connection to the server and fetches its tools.
"""
from langchain_mcp_adapters.client import MultiServerMCPClient

MCP_SERVER_URL = "http://127.0.0.1:8000/mcp"

# --------------------------------------------------------
# Each entry is its own 1:1 client-server connection.
# Add more servers here to give the host more tools.
# ---------------------------------------------------------
def build_client() -> MultiServerMCPClient:
    
    return MultiServerMCPClient(
        {"weather": {"transport": "streamable_http", "url": MCP_SERVER_URL}}
    )


async def load_tools():
    """Connect, handshake, and discover the server's tools (tools/list)."""
    return await build_client().get_tools()

```

## 3. Host (AI Agent)
```python
"""
HOST: the AI application. Owns the LLM, runs the chat, uses the MCP client.
We can call this the agent also
"""

import asyncio

from dotenv import load_dotenv
from langchain.agents import create_agent
from langchain_openai import ChatOpenAI

from client import load_tools

load_dotenv()

SYSTEM_PROMPT = (
        "You are a helpful weather assistant. "
        "Use the available tools to answer questions instead of guessing. "
        "If a tool returns an error, explain it to the user and suggest valid options."
    )

async def main() -> None:
    tools = await load_tools()
    model = ChatOpenAI(model="gpt-4o-mini", temperature=0)
    agent = create_agent(model, tools, system_prompt=SYSTEM_PROMPT)

    question = "what is weather of mumbai?"
    response = await agent.ainvoke(
            {"messages": [{"role": "user", "content": question}]}
        )
    print(response["messages"][-1].content)


if __name__ == "__main__":
    asyncio.run(main())
``` 

## 4. Run the code
* First start the MCP server `uv run src/basic/server.py`
* The mcp servers will be available -  `http://127.0.0.1:8000/mcp`
* Then run the host `uv run src/basic/host.py`

## 5. The output
```text
The current weather in Mumbai is 31°C and humid.
```
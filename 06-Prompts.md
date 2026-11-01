A prompt is a reusable, pre-defined prompt template that an MCP server exposes to clients. 
* Think of it like a “slash command” or saved template: the server defines it, the user (or app) picks it, 
* and the client gets back ready-to-use messages to send to the LLM.




## 1. Key Characteristics

* **User-controlled**: A prompt is selected by the user (or by the client app on the user’s behalf), not by the LLM. The model doesn’t decide when to run a prompt, unlike tools.
* **Dynamic arguments**: Prompts act as templates that accept input variables (for example, a pull request ID or a week number). The client sends the arguments to the server, which fills in the template and returns the finished messages before anything goes to the model.
* **Structured messages**: A prompt returns a sequence of messages, each with a role (user or assistant). The content can be text, images, audio, or embedded resources.
* **Workflow guidance**: Prompts package domain knowledge, like a menu item at a restaurant. They can guide the LLM through specific steps in a predictable order, including which tools to call.


## 2. How They Work in Practice
* **Discovery**: The client sends prompts/list to the MCP server to see which prompt templates are available, along with each prompt’s description and arguments.
* **Selection and arguments**: The user picks a prompt in the client (often through a slash command or menu) and fills in any required arguments, such as a target ID or a code snippet.
* **Retrieval**: The client calls prompts/get with the prompt name and the arguments. The server fills in its template and returns the finished messages.
* **Execution**: The client adds those messages to the chat or agent session and sends them to the LLM, which produces its response.


## 3. Comparison
Prompts are different from the other two main MCP primitives

* Tools are functions the model decides to call (e.g., get_weather)
* Resources are data the app reads (e.g., a file’s contents)
* Prompts are templates the user chooses (e.g., “Review this code”)


Primitive | Controller | Primary function | Example
-- | -- | -- | --
Prompts | User | Reusable message templates that standardize a workflow | A /review-pr prompt that takes a pull request ID and returns a ready-made code review request
Tools | Model (LLM) | Let the model take actions or fetch live data from external systems | Creating a Jira ticket or querying a database
Resources | Application | Provide read-only data and context, each identified by a URI | Loading an architecture document (file:///docs/architecture.md) or a database record (db://users/42)


## 4. The Server
```python
from mcp.server.fastmcp import FastMCP
from mcp.server.fastmcp.prompts import base

mcp = FastMCP("demo-server", host="127.0.0.1", port=8000)


@mcp.prompt()
def code_review(code: str, language: str = "Python") -> str:
    """Review code for bugs and style."""
    return f"""Please review the following {language} code.
Point out bugs, style issues, and possible improvements.

````{language.lower()}
{code}
```"""


@mcp.prompt()
def summarize(text: str, style: str = "bullet points") -> str:
    """Summarize text in a chosen style."""
    return f"Summarize the following text as {style}:\n\n{text}"


if __name__ == "__main__":
    mcp.run(transport="streamable-http")  # endpoint: http://127.0.0.1:8000/mcp
```

## 5. The Agent
```python
import asyncio
from langchain_openai import ChatOpenAI
from langchain_mcp_adapters.client import MultiServerMCPClient
from langchain_mcp_adapters.prompts import load_mcp_prompt
from langchain.agents import create_agent
from dotenv import load_dotenv

load_dotenv()  # Load environment variables from .env file

llm = ChatOpenAI(model="gpt-4o-mini")

client = MultiServerMCPClient(
    {
        "demo": {
            "url": "http://127.0.0.1:8000/mcp",
            "transport": "streamable_http",
        }
    }
)


async def main():
    async with client.session("demo") as session:
        # 1. Discover: what prompts does the server offer?
        listed = await session.list_prompts()
        print("Available prompts:")
        for p in listed.prompts:
            args = ", ".join(a.name for a in (p.arguments or []))
            print(f"  - {p.name}({args}): {p.description}")

        # 2. Fetch a prompt with arguments filled in
        messages = await load_mcp_prompt(
            session,
            "code_review",
            arguments={"code": "def add(a, b): return a - b", "language": "Python"},
        )
        print("\nPrompt sent to the LLM:\n", messages[0].content)

        # 3. Send it to the LLM
        response = await llm.ainvoke(messages)
        print("\nLLM response:\n", response.content)

        # 4. Reuse a different prompt, same flow
        messages = await load_mcp_prompt(
            session,
            "summarize",
            arguments={
                "text": "MCP is an open protocol that lets AI apps connect to external data and tools.",
                "style": "one sentence",
            },
        )
        response = await llm.ainvoke(messages)
        print("\nSummary:\n", response.content)


if __name__ == "__main__":
    asyncio.run(main())
```
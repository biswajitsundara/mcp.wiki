## 1. What is MCP?
Model Context Protocol (MCP) is an open standard that connects LLMs to external tools, data sources, and services.
* think file systems, databases, Slack, email, and more.
* Think of it like USB-C for AI — a universal connector. Build once, plug into any compatible LLM.

## 2. Why MCP?
Without a standard like MCP, connecting LLMs to external tools is painful
* You write custom integration code for every tool and every LLM
* If Slack changes its API, you rewrite your code
* If you switch from GPT to Claude, you rebuild your integrations
* Every team solves the same problems from scratch


## 3. How MCP Helps
* Plug-and-play — pre-built MCP servers already exist for common tools (file systems, Slack, GitHub, databases, email, etc.)
* Model-agnostic — the same MCP server works with any LLM that supports MCP (Claude, GPT, Gemini, etc.)
* Maintainable — if a tool's API changes, only the MCP server updates, not your code
* Standardized — one protocol to learn, works across tools and models


## 4. MCP vs Frameworks like LangChain
 
|                         | MCP                                   | LangChain                   |
| :---------------------- | :-----------------------------------: | :--------------------------: |
| Type                    |   Universal protocol                  | Framework                   |
| Portability             |   Works with any MCP-compatible LLM   | Tied to LangChain ecosystem |
| Pre-built integrations  |   Yes                                 | Yes                         |
| API change impact       |  Only MCP server updates              | Your code updates           |
| Switching LLMs          |  No changes needed                    | Requires rework             |

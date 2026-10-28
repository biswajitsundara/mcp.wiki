MCP uses a client-server architecture with three participants - host, client, server

## 1. Host

The host is the AI application or agent the user interacts with, such as Claude or ChatGPT.

* It coordinates and manages one or more MCP clients.
* It owns the LLM, manages the conversation, decides which servers to connect to, and enforces user approval and security policy.
* Typical flow: the user interacts with the application, which triggers a conversation with the LLM. The LLM then decides which tool to call, and the host carries out that call through the appropriate MCP client.


## 2. MCP Client
* Maintains a connection to an MCP server and obtains context, tools, and resources from MCP server for the MCP host to use
* Lives inside the host, with one MCP client instance created for each MCP server connection
* Handles the actual protocol communication: sending requests, receiving responses, keeping the connection alive
* Whenever the host connects to a new MCP server, it creates a dedicated MCP client for that server.
* Each MCP client maintains a dedicated connection with its corresponding MCP server.
a connector component inside the host. Each client holds a dedicated 1:1 connection to a single server. If the host talks to three servers, it runs three clients.



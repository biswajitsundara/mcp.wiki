MCP uses a client-server architecture with three participants - host, client, server

## 1. Host

The host is the AI application or agent the user interacts with, such as Claude or ChatGPT.

* It coordinates and manages one or more MCP clients.
* It owns the LLM, manages the conversation, decides which servers to connect to, and enforces user approval and security policy.
* Typical flow: the user interacts with the application, which triggers a conversation with the LLM. The LLM then decides which tool to call, and the host carries out that call through the appropriate MCP client.


## 2. MCP Client
The MCP client is a connector component that lives inside the host. It maintains a connection to a single MCP server and obtains context, tools, and resources from that server for the host to use.
* One client per server: whenever the host connects to a new MCP server, it creates a dedicated MCP client for that server. This is a 1:1 relationship, so if the host talks to three servers, it runs three clients.
* Handles the protocol communication: it sends requests, receives responses, and keeps the connection alive.

## 3. MCP Server
An MCP server is a program that provides context and capabilities to MCP clients. It typically runs as a separate process, either locally or remotely, and exposes capabilities from an underlying system such as a database, API, or service.
* Exposes three kinds of capabilities:
     * Tools: functions the model can call to take actions.
     * Resources: data the application can read as context.
     * Prompts: reusable templates or structured workflows.
* Handles data access and actions: it connects to databases, APIs, and other tools on the client’s behalf.
* Processes requests and returns results: it responds to client queries, such as a tool call or a resource read.
* Integrates with many services: examples include GitHub, Slack, and cloud platforms.
* Is LLM-agnostic: it doesn’t know or care which LLM is using it. It only sees standard MCP requests from the client.

The flow: `Host ↔ Client ↔ Server`, using JSON-RPC messages. Local servers typically communicate over stdio, and remote servers over Streamable HTTP (which can use SSE for streaming responses).

## The Flow
<img src="https://github.com/biswajitsundara/mcp/blob/master/assets/mcp-architecture.png" width="70%" alt="Description">

Reading the diagram from top to bottom:

1. User to host: the user interacts with the host (Claude, an IDE, an agent). The host owns the LLM and decides which servers to connect to.
1. Host to clients: the LLM only requests a tool call. The host carries it out through the matching MCP client. Each client keeps a dedicated 1:1 connection to one server, so three servers means three clients.
1. Clients to servers: messages travel as JSON-RPC 2.0 in both directions. A local server (A) typically uses stdio, and remote servers (B and C) use Streamable HTTP.
1. Servers to external systems: each server wraps an underlying system such as a file system, the GitHub API, or Slack. It exposes that system’s tools, resources, and prompts in standard MCP form.

The LLM never talks to a server directly. The host mediates every step, which is where approvals and security checks live. The servers are also isolated from each other, so server A never sees what server B is doing unless the host passes it along.

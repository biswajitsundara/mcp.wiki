MCP transport is the communication mechanism in the Model Context Protocol (MCP) that defines how JSON-RPC 2.0 messages are framed, delivered, and carried between an MCP client (such as an AI assistant or host application) and an MCP server

## 1. MCP Transports

• stdio (Standard Input/Output):
	• How it works: The AI client launches the MCP server as a local subprocess. Messages are sent via the process's stdin (client-to-server) and received via stdout (server-to-client), with newlines acting as message delimiters. Diagnostic or debug logs are written to stderr.
	• Best for: Local tools, single-host utilities, CLI plugins, and low-latency local execution.
• Streamable HTTP (with Server-Sent Events / SSE):
	• How it works: The server runs as an independent network process handling multiple client connections via standard HTTP POST and GET requests. It uses Server-Sent Events (SSE) to stream real-time responses and server-to-client notifications. It supports session IDs and remote endpoints.
	• Best for: Remote/cloud-hosted servers, multi-client architectures, and internal enterprise networks.
• Custom Transports:
	• How it works: Developers can implement alternative transport channels—such as WebSockets, gRPC, shared memory, or named pipes—as long as they preserve the underlying JSON-RPC [2](https://www.google.com/goto?url=CAESeQHrOzAV0MBkfbcxPMCrGeDccYPDOC1jrOTzn-tq4gXhGMXbpmHn1BfE80vVmBRi1smDC8oBDjep4QKEyf_1MkBGb44S8f5a3eIyhsMeIGFopASmWit7hec5jEfYlMIbggVZnkiJ9OYDxoz7IvBGXS0DlNslBDvgNHg).0 message structure and metadata rules.
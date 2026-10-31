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
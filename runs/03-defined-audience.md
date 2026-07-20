# Run 03 — Defined audience

## Execution metadata

- Provider: Claude.ai
- Model: Claude Sonnet 5
- Reasoning setting: Medium
- Execution date: 2026-07-20
- Time zone: America/Bahia
- Conversation context: New conversation
- Added layer: Defined audience
- Previous run: [Run 02 — Verification requirement](02-verification.md)
- Source code: <https://github.com/dmarinhoDKR/node-basic-informational-site/blob/7c3fbd1/index.js>
- Shared conversation URL: Not available
- Screenshot: [Claude Sonnet 5 defined-audience run](../screenshots/03-defined-audience-claude-sonnet-5.png)

## Exact prompt

````text
Explain how an incoming HTTP request moves through this backend code, from its arrival at the server until the response is sent to the client.

Before finalizing, verify the technical accuracy of the explanation, especially the distinction between completing an HTTP response and closing the underlying network connection.

Write for a beginner backend developer who understands basic JavaScript but is new to Node.js networking and HTTP servers.

```javascript
const fs = require("node:fs");
const http = require("node:http");
const path = require("node:path");

const hostname = "127.0.0.1";
const port = 8080;

const routes = {
    "/": "index.html",
    "/about": "about.html",
    "/contact-me": "contact-me.html",
};

const server = http.createServer((request, response) => {
    const requestUrl = new URL(
        request.url,
        `http://${request.headers.host}`,
    );

    const fileName = routes[requestUrl.pathname] ?? "404.html";
    const statusCode = routes[requestUrl.pathname] ? 200 : 404;
    const filePath = path.join(__dirname, fileName);

    fs.readFile(filePath, (error, content) => {
        if (error) {
            response.writeHead(500, {
                "Content-Type": "text/plain; charset=utf-8",
            });
            response.end("Internal Server Error");
            return;
        }

        response.writeHead(statusCode, {
            "Content-Type": "text/html; charset=utf-8",
        });
        response.end(content);
    });
});

server.listen(port, hostname, () => {
    console.log(`Server running at http://${hostname}:${port}/`);
});
```
````

## Complete output

````text
# How This Code Handles an HTTP Request

Let's walk through the whole journey, step by step.

## 1. The server starts and waits

```js
server.listen(port, hostname, () => { ... });
```

This tells the operating system: "reserve port 8080 on address 127.0.0.1, and hand me any incoming connections." At this point, nothing is happening yet — Node is just idling, ready to react when a request shows up. This is the event-driven nature of Node.js: instead of looping and checking for work, it registers callbacks and waits for the system to invoke them.

## 2. A request arrives → the callback fires

```js
const server = http.createServer((request, response) => { ... });
```

When a client (a browser, curl, etc.) connects and sends an HTTP request, Node's `http` module parses the raw request text (method, URL, headers) and invokes your callback with two objects:

- **`request`** — readable info about what the client sent (URL, headers, method, etc.)
- **`response`** — a writable object you use to build and send back the reply

Each incoming request gets its own fresh `request`/`response` pair and its own call to this function.

## 3. Figuring out what was asked for

```js
const requestUrl = new URL(request.url, `http://${request.headers.host}`);
```

`request.url` is only the path part (like `/about`), not a full URL, so it needs a base to be parsed by the `URL` class. `request.headers.host` supplies that base (e.g. `127.0.0.1:8080`). The result, `requestUrl`, gives easy access to `requestUrl.pathname`.

```js
const fileName = routes[requestUrl.pathname] ?? "404.html";
const statusCode = routes[requestUrl.pathname] ? 200 : 404;
const filePath = path.join(__dirname, fileName);
```

The code looks up the requested path in the `routes` map. If it's known (like `/about`), it picks the matching HTML file and status `200`. If not, it falls back to `404.html` with status `404`. `path.join(__dirname, fileName)` builds a safe absolute path to that file on disk.

## 4. Reading the file — asynchronously

```js
fs.readFile(filePath, (error, content) => { ... });
```

This is the important Node.js concept: `fs.readFile` is **non-blocking**. Instead of freezing the whole server while disk I/O happens, Node hands the read off to its internal thread pool and immediately moves on to handle other events (like other incoming requests). When the file read finishes — successfully or not — Node calls this callback with either an `error` or the file's `content`.

This is *why* Node can handle many concurrent requests on a single thread: it's not doing one request start-to-finish before starting the next one. It juggles many in-flight operations, resuming each one's code only when its data is ready.

## 5. Sending the response

Once the callback runs, one of two paths happens:

**File read failed** (e.g., missing file, permissions issue):
```js
response.writeHead(500, { "Content-Type": "text/plain; charset=utf-8" });
response.end("Internal Server Error");
return;
```

**File read succeeded:**
```js
response.writeHead(statusCode, { "Content-Type": "text/html; charset=utf-8" });
response.end(content);
```

`writeHead` sends the status line and headers. `end()` writes the final chunk of body data (or none, if called with no arguments) and tells Node "this response is complete — flush it to the client."

## 6. What "sending the response" actually means (the nuance you asked about)

This is worth being precise about, since it trips people up.

**Completing the HTTP response** and **closing the TCP connection** are two different things.

- Calling `response.end(content)` finishes *this particular response*: it flags to Node that no more headers or body data are coming for this exchange, and Node sends the remaining buffered data out over the socket.
- It does **not** necessarily close the underlying TCP connection. By default, Node's HTTP server supports **keep-alive**: the same TCP socket can stay open and be reused for the client's *next* request, avoiding the cost of a new TCP handshake each time. Node manages this automatically via `server.keepAliveTimeout` (default 5 seconds) — the socket is closed after that period of inactivity, not the instant `end()` is called.
- So after `response.end()`, control returns to Node's event loop. The connection either sits idle waiting for another request from the same client, or eventually times out and closes — but that's a separate, later event from "the response was sent."

A useful mental model: `response.end()` finishes writing *a letter*, not *the mailbox*. The mailbox (connection) can stay open for more letters (requests) later.

## The full lifecycle, summarized

```
Client connects (TCP socket opens, possibly reused for keep-alive)
        ↓
Request arrives → createServer callback fires with (request, response)
        ↓
Parse request.url into a proper URL object
        ↓
Look up route → decide fileName + statusCode
        ↓
fs.readFile() kicked off (non-blocking; Node handles other work meanwhile)
        ↓
   ┌─── error? ──→ writeHead(500) → end("Internal Server Error")
   └─── success? ─→ writeHead(statusCode) → end(content)
        ↓
Response flushed to client over the socket
        ↓
Socket stays open (keep-alive) or closes after idle timeout —
independent of the response having completed
```

One thing worth flagging for later: this code doesn't check whether `requestUrl.pathname` might resolve (via `..` or similar) outside `__dirname` — since `routes` is a fixed whitelist here it's safe, but if you ever extend this to serve arbitrary filenames from user input, you'd want `path.normalize`/containment checks to avoid path traversal.
````

## Evaluation notes

### 1. What changed in the prompt?

The prompt added only a defined audience: a beginner backend developer who knows basic JavaScript but is new to Node.js networking and HTTP servers. The clear goal, verification requirement, code, model, and fresh-conversation condition remained unchanged.

### 2. What actually improved in the output?

The response became more accessible. It explains event-driven execution and non-blocking file I/O in plain language, introduces `request` and `response` by their roles, preserves the response-versus-connection correction, and adds the concrete letter-and-mailbox analogy.

### 3. What still failed?

The audience layer increased explanation and repetition. The request lifecycle is presented once in six detailed sections and then repeated in a second full lifecycle diagram. The answer is easier for a beginner to understand, but longer and less efficient than necessary; it also simplifies `request.url` as only the path even though it can include the query string.

### 4. What would I try next?

Add one output-format layer that requires a single structured walkthrough instead of a detailed explanation followed by a duplicate summary. Keep the existing goal, verification requirement, audience, code, model, and fresh-conversation condition unchanged.

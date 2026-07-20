# Run 04 — Output format

## Execution metadata

- Provider: Claude.ai
- Model: Claude Sonnet 5
- Reasoning setting: Medium
- Execution date: 2026-07-20
- Time zone: America/Bahia
- Conversation context: New conversation
- Added layer: Output format
- Previous run: [Run 03 — Defined audience](03-defined-audience.md)
- Source code: <https://github.com/dmarinhoDKR/node-basic-informational-site/blob/7c3fbd1/index.js>
- Shared conversation URL: Not available
- Screenshot: [Claude Sonnet 5 output-format run](../screenshots/04-output-format-claude-sonnet-5.png)

## Exact prompt

````text
Explain how an incoming HTTP request moves through this backend code, from its arrival at the server until the response is sent to the client.

Before finalizing, verify the technical accuracy of the explanation, especially the distinction between completing an HTTP response and closing the underlying network connection.

Write for a beginner backend developer who understands basic JavaScript but is new to Node.js networking and HTTP servers.

Use a single numbered walkthrough as the complete response, with each stage containing the relevant code, what happens, and why it matters.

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
Here's a step-by-step walkthrough of the request's journey through this code:

**1. The server starts listening for connections**
```js
server.listen(port, hostname, () => {
    console.log(`Server running at http://${hostname}:${port}/`);
});
```
This binds the server to `127.0.0.1:8080` and opens a TCP socket that waits for incoming connections. The callback just logs a confirmation — it doesn't run per-request. Nothing happens with actual requests until a client connects.

**2. A client connects and sends an HTTP request**
When a browser (or curl, etc.) sends a request to `http://127.0.0.1:8080/about`, Node's HTTP module handles the low-level TCP handshake and parses the raw bytes into HTTP semantics (method, URL, headers, body). This parsing happens inside Node internals — you don't see it in this code, but it's what makes `request.url` and `request.headers` available a moment later.

**3. Node invokes your request handler**
```js
const server = http.createServer((request, response) => {
```
Once Node has parsed enough of the request, it emits a `request` event and calls this callback, passing two objects: `request` (readable stream with the incoming data) and `response` (writable stream you use to send data back). This callback runs *once per request*, even if the same underlying TCP connection is reused for multiple requests (more on that in step 8).

**4. The URL is parsed into a structured object**
```js
const requestUrl = new URL(
    request.url,
    `http://${request.headers.host}`,
);
```
`request.url` is just the path-and-query part the client sent (e.g. `/about`), not a full URL — so it's combined with the `Host` header to build a proper `URL` object. This matters because `requestUrl.pathname` is what you actually want to route on, and doing it manually with string-splitting would be error-prone (query strings, encoding, etc.).

**5. The path is matched against known routes**
```js
const fileName = routes[requestUrl.pathname] ?? "404.html";
const statusCode = routes[requestUrl.pathname] ? 200 : 404;
const filePath = path.join(__dirname, fileName);
```
This looks up the pathname in the `routes` map. If it's found, we know which file to serve and that the request succeeded (200). If not, we fall back to a 404 page and status code. `path.join(__dirname, fileName)` builds an absolute filesystem path so the file read below doesn't depend on the process's current working directory.

**6. The file is read asynchronously**
```js
fs.readFile(filePath, (error, content) => {
```
This is the key async step. `fs.readFile` doesn't block the event loop — it kicks off the disk read and Node moves on to handle other work (like other incoming requests) until the read finishes, at which point this callback runs with either an `error` or the file's `content`. This is why Node can handle many concurrent requests on a single thread: while one request is waiting on disk I/O, another request's code can execute.

**7a. If the read fails, a 500 response is sent**
```js
if (error) {
    response.writeHead(500, {
        "Content-Type": "text/plain; charset=utf-8",
    });
    response.end("Internal Server Error");
    return;
}
```
`writeHead` sets the status code and headers — this is the point where the *response headers* are finalized and sent. `response.end(...)` writes the body and signals "there is no more data coming for this response." The `return` prevents the success-path code below from also running.

**7b. Otherwise, a success response is sent**
```js
response.writeHead(statusCode, {
    "Content-Type": "text/html; charset=utf-8",
});
response.end(content);
```
Same pattern: headers first (200 or 404, decided back in step 5), then the file's contents as the body, then `.end()` to close out the response.

**8. The response finishes — but the connection may stay open**

This is the subtle part worth calling out explicitly: **calling `response.end()` completes the HTTP response, but it does not necessarily close the TCP connection.**

By default, Node's HTTP server supports **keep-alive**. When `response.end()` is called, Node finishes writing the current response (status line, headers, body) and marks that response as done — the client's `fetch`/`XMLHttpRequest`/browser tab now has everything it needs and considers the request complete. But the underlying socket is typically left open, so the same client can send another request over that same connection without paying the cost of a new TCP handshake. You can see this yourself: if you open dev tools and load a page with multiple assets from this same server, several requests often reuse one connection.

The connection only actually closes when: the client closes it, a `Connection: close` header is involved, the server's idle/keep-alive timeout elapses, or the process shuts down. So "response sent" and "connection closed" are two separate lifecycle events — conflating them is a common source of confusion (e.g. assuming each request always gets a fresh connection, or that a slow client keeping a connection open means the server is still "working" on a finished response).
````

## Evaluation notes

### 1. What changed in the prompt?

The prompt added only an output-format layer: use one numbered walkthrough, with each stage containing the relevant code, what happens, and why it matters. The goal, verification requirement, audience, source code, model, and fresh-conversation condition remained unchanged.

### 2. What actually improved in the output?

The response removed the duplicate lifecycle summary from Run 03 and presented one continuous sequence from server startup through response completion and possible connection reuse. Each numbered stage combines a code excerpt with an explanation, making the answer easier to scan without losing the beginner-oriented language or the corrected keep-alive distinction.

### 3. What still failed?

Some runtime-dependent behavior is still phrased too confidently. In particular, calling `response.end()` finalizes the server-side response but does not prove that the remote client has already received every byte, even though the output says the client "now has everything it needs." Keep-alive behavior can also depend on protocol, client headers, Node configuration, and version rather than on this application code alone.

### 4. What would I try next?

Add one stated-assumptions layer requiring the model to distinguish facts guaranteed by the code from behavior that depends on Node defaults, client behavior, protocol, configuration, or network delivery. Keep every existing layer and the source code unchanged.

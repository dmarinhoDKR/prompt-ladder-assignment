# Run 05 — Stated assumptions

## Execution metadata

- Provider: Claude.ai
- Model: Claude Sonnet 5
- Reasoning setting: Medium
- Execution date: 2026-07-20
- Time zone: America/Bahia
- Conversation context: New conversation
- Added layer: Stated assumptions
- Previous run: [Run 04 — Output format](04-output-format.md)
- Source code: <https://github.com/dmarinhoDKR/node-basic-informational-site/blob/7c3fbd1/index.js>
- Shared conversation URL: Not available
- Screenshot: [Claude Sonnet 5 stated-assumptions run](../screenshots/05-stated-assumptions-claude-sonnet-5.png)

## Exact prompt

````text
Explain how an incoming HTTP request moves through this backend code, from its arrival at the server until the response is sent to the client.

Before finalizing, verify the technical accuracy of the explanation, especially the distinction between completing an HTTP response and closing the underlying network connection.

Write for a beginner backend developer who understands basic JavaScript but is new to Node.js networking and HTTP servers.

Use a single numbered walkthrough as the complete response, with each stage containing the relevant code, what happens, and why it matters.

State assumptions explicitly: distinguish behavior guaranteed by the code from behavior that depends on the Node.js version, HTTP protocol, client headers, server configuration, or network delivery.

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
## How a request flows through this server

**1. The server starts and begins listening for connections**
```js
server.listen(port, hostname, () => { ... });
```
Node asks the OS to open a TCP socket bound to `127.0.0.1:8080` and starts listening for incoming connections. This is guaranteed by the code. What's *not* guaranteed by the code is whether the port is actually free, whether firewalls/network config allow traffic to reach it, or how many connections the OS will queue — those depend on the environment, not this script.

**2. A client opens a TCP connection and sends an HTTP request**
This step isn't visible in the code at all — it happens in the OS network stack and inside Node's `http` module internals. Node accepts the TCP connection, then parses the raw bytes into an HTTP request as they arrive. Whether the client uses HTTP/1.1 or HTTP/2, keep-alive, pipelining, chunked upload, etc., depends on the client and the HTTP version — the code doesn't control this part.

**3. Node invokes your request handler**
```js
const server = http.createServer((request, response) => { ... });
```
Once Node has parsed enough of the request (method, URL, headers), it calls this callback once per request, passing an `IncomingMessage` (`request`) and a `ServerResponse` (`response`). This is guaranteed: every request that reaches the server and is successfully parsed triggers this callback exactly once. Because Node's event loop is single-threaded, if multiple requests arrive close together, their callbacks run interleaved rather than truly in parallel — but since the only async work here is `fs.readFile`, the JavaScript itself never blocks the loop while waiting on disk I/O.

**4. The request URL is parsed**
```js
const requestUrl = new URL(
    request.url,
    `http://${request.headers.host}`,
);
```
`request.url` is only the path+query (e.g. `/about?x=1`), not a full URL, so it needs a base to become a valid `URL` object. That base is built from the `Host` header the client sent. This step assumes the client actually sends a `Host` header — required by HTTP/1.1, and Node will supply one from the request line in HTTP/1.0/1.1 parsing, but if it were ever missing or malformed, `new URL()` would throw, which isn't handled here (an edge case, not something this code protects against).

**5. The path is matched against known routes**
```js
const fileName = routes[requestUrl.pathname] ?? "404.html";
const statusCode = routes[requestUrl.pathname] ? 200 : 404;
const filePath = path.join(__dirname, fileName);
```
This is pure synchronous JavaScript — a lookup in a plain object. It decides which file to serve and what status code to eventually send, but nothing has been sent to the client yet. This part's behavior depends only on the code and the request path; nothing here depends on Node version or network conditions.

**6. The file is read from disk, asynchronously**
```js
fs.readFile(filePath, (error, content) => { ... });
```
`fs.readFile` hands the actual disk I/O off to Node's libuv thread pool and returns immediately, freeing the event loop to handle other requests. The callback runs later, once the file has been fully read into memory (or failed). This is guaranteed by the code: no response is sent until this callback fires. What's *not* guaranteed by the code: how long this takes depends on disk speed, OS file cache, and file size — all environment-dependent.

**7a. Error branch — file read failed**
```js
if (error) {
    response.writeHead(500, { "Content-Type": "text/plain; charset=utf-8" });
    response.end("Internal Server Error");
    return;
}
```
If `fs.readFile` fails — e.g. `filePath` doesn't exist — a 500 response is sent. Note the fallback file is `"404.html"`; if *that* file is also missing, this branch runs for a request that should logically be a 404, and the client gets a 500 instead. That's a real behavior of this code, not a guess.

**7b. Success branch — file read succeeded**
```js
response.writeHead(statusCode, { "Content-Type": "text/html; charset=utf-8" });
response.end(content);
```
`writeHead` queues the status line and headers. `end(content)` queues the body and tells Node "this response is complete, nothing more will be written." Because `end()` is called with the entire body in one shot and no prior `write()` calls occurred, Node can compute the response framing (typically adding a `Content-Length` header automatically) at this point — this is standard Node `http` behavior, though the precise internal logic here is an implementation detail that has been stable across versions rather than something documented as an absolute guarantee you should depend on for correctness-critical logic.

**8. Node flushes the response onto the socket**
This isn't in your code — it's Node's `http` internals taking the queued status line, headers, and body and writing them out as bytes on the TCP socket, then handing them to the OS network stack. Whether the client actually *receives* those bytes promptly depends on the network path between server and client — outside this code's control.

**9. `response.end()` completes the HTTP response — but does not necessarily close the connection**
This is the key distinction to get right: calling `response.end()` finishes *this one HTTP response* (no more headers or body can be added to it). It does **not** mean the underlying TCP socket is closed.

- By default, Node's `http` server keeps HTTP/1.1 connections alive (`keepAliveTimeout`, default 5 seconds) so the same TCP socket can be reused for a *subsequent* request from the same client, avoiding the cost of a new TCP handshake.
- Whether the connection is actually kept open depends on: the HTTP version negotiated, whether the client sent `Connection: close`, and Node's default `keepAliveTimeout`/`server.keepAliveTimeout` — none of which this code overrides.
- Only when the connection is idle past the keep-alive timeout (or either side explicitly closes it) does the TCP socket actually get torn down.

So: "response sent" (step 7b/8) and "connection closed" (step 9) are two separate events, and this code — like most simple `http.createServer` code — only controls the first one explicitly. The second is governed by Node defaults and client behavior.

---

**Summary of what's guaranteed by this code vs. environment-dependent:**
- Guaranteed by code: one callback per request, synchronous route lookup, no response sent until `fs.readFile`'s callback fires, correct status code for known vs. unknown routes (except the double-404-miss edge case above).
- Depends on Node version: exact automatic header-setting behavior in `writeHead`/`end` (stable in practice, but an implementation detail).
- Depends on HTTP protocol/client headers: whether the connection persists after `end()`, whether `Host` header is present, request framing (chunked vs. fixed-length).
- Depends on network/server config: connection timing, port availability, firewall reachability, disk I/O latency.
````

## Evaluation notes

### 1. What changed in the prompt?

The prompt added only a stated-assumptions layer: distinguish behavior guaranteed by the code from behavior that depends on Node.js version, HTTP protocol, client headers, server configuration, or network delivery. The goal, verification requirement, audience, output format, source code, model, and fresh-conversation condition remained unchanged.

### 2. What actually improved in the output?

The response now separates application-code guarantees from environmental conditions throughout the walkthrough. It correctly qualifies port availability, firewall reachability, OS connection queues, `Host` handling, file-read timing, automatic response framing, network delivery, and keep-alive behavior. It also fixes Run 04's implication that completing the server-side response proves the client has already received every byte.

### 3. What still failed?

The extra assumptions made the answer longer and produced a separate summary after the numbered walkthrough, partially violating the prior instruction that the walkthrough be the complete response. More importantly, step 2 incorrectly presents HTTP/2 as a client-dependent possibility for this server: the code uses `node:http`, while Node.js implements HTTP/2 through the separate `node:http2` module. The verification layer therefore still did not catch every technical error.

### 4. What would I try next?

If another iteration were allowed, I would add a final review instruction requiring every protocol-specific claim to be checked against the exact imported Node.js module, then remove the duplicate summary and keep the assumptions inside their relevant numbered stages. For this assignment, the planned five improvements are complete, so the next action is to consolidate the six runs and preserve this remaining limitation honestly.

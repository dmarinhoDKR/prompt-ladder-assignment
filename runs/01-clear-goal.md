# Run 01 — Clear goal

## Execution metadata

- Provider: Claude.ai
- Model: Claude Sonnet 5
- Reasoning setting: Medium
- Execution date: 2026-07-20
- Time zone: America/Bahia
- Conversation context: New conversation
- Added layer: Clear goal
- Previous run: [Run 00 — Weak baseline](00-baseline.md)
- Source code: <https://github.com/dmarinhoDKR/node-basic-informational-site/blob/7c3fbd1/index.js>
- Shared conversation URL: Not available
- Screenshot: [Claude Sonnet 5 clear-goal run](../screenshots/01-clear-goal-claude-sonnet-5.png)

## Exact prompt

````text
Explain how an incoming HTTP request moves through this backend code, from its arrival at the server until the response is sent to the client.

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
Here's the full journey of a request through this code, step by step:

## 1. Server setup (happens once, at startup)

Before any requests arrive, `http.createServer(...)` creates an HTTP server with a callback function — the "request handler" — that will run every time a request comes in. `server.listen(port, hostname, ...)` then binds the server to `127.0.0.1:8080` and starts listening for TCP connections.

## 2. Request arrives

When a client (browser, curl, etc.) sends a request — say `GET /about` — Node's HTTP module parses the raw HTTP request and invokes the callback passed to `createServer`, handing it two objects:
- `request` — info about the incoming request (URL, headers, method, etc.)
- `response` — an object used to build and send the reply

## 3. Parsing the URL

```js
const requestUrl = new URL(request.url, `http://${request.headers.host}`);
```

`request.url` is only the path-and-query part (e.g. `/about?x=1`), not a full URL, so it can't be parsed by `URL` on its own. The code supplies `request.headers.host` (e.g. `127.0.0.1:8080`) as a base to turn it into a full, parseable URL. From this, `requestUrl.pathname` gives the clean path — `/about`.

## 4. Route lookup

```js
const fileName = routes[requestUrl.pathname] ?? "404.html";
const statusCode = routes[requestUrl.pathname] ? 200 : 404;
```

The `routes` object maps known paths to HTML filenames. If `pathname` matches a key (`/`, `/about`, `/contact-me`), it uses that file and status 200. Otherwise, it falls back to `404.html` with status 404.

## 5. Building the file path

```js
const filePath = path.join(__dirname, fileName);
```

This resolves the filename into an absolute path relative to the script's directory, so `fileName` is expected to sit alongside the server script.

## 6. Reading the file (async)

```js
fs.readFile(filePath, (error, content) => { ... });
```

`fs.readFile` is asynchronous — it doesn't block the event loop while the file is read from disk. The server can keep handling other incoming requests concurrently while this read is in flight. Once the read completes, its callback fires with either an `error` or the file's `content`.

## 7. Sending the response

Inside that callback, two outcomes:

- **Error** (e.g. the target file — including `404.html` — doesn't actually exist on disk): responds with `500 Internal Server Error` and a plain-text body, then calls `response.end(...)` to finish the response and closes the connection.
- **Success**: calls `response.writeHead(statusCode, {...})` to send the status line and headers (200 or 404, with `Content-Type: text/html`), then `response.end(content)` to send the file's bytes as the body and terminate the response.

`response.end()` is what actually flushes the response back to the client and signals there's no more data coming.

## 8. Back to listening

The server doesn't stop after one request — the callback simply returns, and Node continues listening for the next incoming connection, repeating this whole process independently for each request.

---

### A couple of subtle points worth noting
- **No method check**: the handler treats `POST /about` the same as `GET /about` — it never inspects `request.method`.
- **No path sanitization**: since `fileName` only ever comes from the fixed `routes` map (or the hardcoded `"404.html"`), there's no path-traversal risk here — but it's worth knowing this pattern would be dangerous if `fileName` were ever derived directly from user input.
- **404 file itself must exist**: if `404.html` is missing from disk, unmatched routes will actually 500, not 404, since the `fs.readFile` error path doesn't distinguish *why* the read failed.
````

## Evaluation notes

### 1. What changed in the prompt?

The prompt added one clear goal: explain the lifecycle of an incoming HTTP request from arrival at the server until the response reaches the client. The code, model, reasoning setting, and fresh-conversation condition remained unchanged.

### 2. What actually improved in the output?

The response replaced the baseline's broad code tour with eight chronological stages. It now connects server startup, request arrival, URL parsing, route lookup, file reading, both response branches, and continued listening as one continuous flow.

### 3. What still failed?

The clearer goal improved organization, but one technical detail became worse: the error-path explanation says `response.end(...)` closes the connection. The code only guarantees completion of the HTTP response; the underlying connection may remain open for keep-alive. The output therefore became easier to follow without becoming reliably verified.

### 4. What would I try next?

Add one verification requirement asking the model to check technical claims, especially the distinction between completing an HTTP response and closing the underlying connection. No audience, output format, real-world context, or other layer should be added yet.

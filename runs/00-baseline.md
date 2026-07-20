# Run 00 — Weak baseline

## Execution metadata

- Provider: Claude.ai
- Model: Claude Sonnet 5
- Reasoning setting: Medium
- Execution date: 2026-07-20
- Time zone: America/Bahia
- Conversation context: New conversation
- Added layer: None — weak baseline
- Source code: https://github.com/dmarinhoDKR/node-basic-informational-site/blob/7c3fbd1/index.js
- Shared conversation URL: Add if available

## Exact prompt

```text
Explain this backend code.
```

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

## Complete output

```text
# What this code does

This is a small static HTML server built with Node's built-in `http` module (no frameworks). Here's the breakdown:

## Setup
```javascript
const fs = require("node:fs");
const http = require("node:http");
const path = require("node:path");
```
It imports Node's core modules for file system access, HTTP server creation, and file path handling.

## Route table
```javascript
const routes = {
    "/": "index.html",
    "/about": "about.html",
    "/contact-me": "contact-me.html",
};
```
This is a simple lookup map: request path → HTML file to serve. Anything not in this list falls back to a 404 page.

## Handling each request
```javascript
const requestUrl = new URL(
    request.url,
    `http://${request.headers.host}`,
);
```
`request.url` is only a path (like `/about?foo=1`), not a full URL, so it's parsed into a proper `URL` object using the `Host` header as the base. This makes it easy to grab just the pathname and ignore query strings.

```javascript
const fileName = routes[requestUrl.pathname] ?? "404.html";
const statusCode = routes[requestUrl.pathname] ? 200 : 404;
```
- Looks up the pathname in `routes`.
- If found, use that file and respond with `200`.
- If not found, serve `404.html` and respond with `404`.

```javascript
const filePath = path.join(__dirname, fileName);
```
Builds the full filesystem path by joining the server's directory with the target filename — so it expects `index.html`, `about.html`, `contact-me.html`, and `404.html` to sit alongside the script.

## Reading and sending the file
```javascript
fs.readFile(filePath, (error, content) => {
    if (error) {
        response.writeHead(500, ...);
        response.end("Internal Server Error");
        return;
    }
    response.writeHead(statusCode, ...);
    response.end(content);
});
```
Reads the file asynchronously. If reading fails (e.g. file missing), it returns a `500`. Otherwise, it sends the file content back with the appropriate status code and an HTML content type.

## Starting the server
```javascript
server.listen(port, hostname, () => {
    console.log(`Server running at http://${hostname}:${port}/`);
});
```
Starts listening on `127.0.0.1:8080` and logs a confirmation message.

---

## A few things worth knowing

1. **No static assets** — it only serves the four mapped HTML files. There's no handling for CSS, JS, images, etc. If `index.html` links to `/styles.css`, that request would hit `404.html` since it's not in `routes`.
2. **`500` vs `404` overlap** — if `404.html` itself doesn't exist on disk, an unmatched route would actually return `500` (file read fails) rather than `404`, since the missing-file error happens *after* the routing decision.
3. **No path traversal risk here** — since `fileName` always comes from the fixed `routes` object (or the hardcoded `"404.html"`), user input never reaches `path.join` directly. That's a safe pattern; be cautious if this were ever changed to build `fileName` from user input directly.
4. **Synchronous route table** — adding a new page means manually adding it to `routes` and creating the file; there's no automatic directory scanning.

Want me to suggest an extension (e.g. serving static assets, or adding more routes) or refactor this into something like Express for comparison?
```

## Evaluation notes

### 1. What changed in the prompt?

Nothing. This is the intentionally weak baseline.

### 2. What actually improved in the output?

Not applicable because there is no previous run.

### 3. What still failed?

To be completed after reviewing the actual output.

### 4. What would I try next?

To be completed after identifying the output's biggest weakness.
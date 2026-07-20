# The Prompt Ladder

This document compares six independent runs of the same Node.js code through Claude Sonnet 5. It starts with an intentionally weak prompt and adds exactly one named layer per version so that changes in the output can be attributed to one prompt change at a time.

## Experiment controls

- Provider: Claude.ai
- Model: Claude Sonnet 5
- Reasoning setting: Medium
- Execution date: 2026-07-20
- Time zone: America/Bahia
- Conversation context: A new conversation for every run
- Source code: [`index.js` at commit `7c3fbd1`](https://github.com/dmarinhoDKR/node-basic-informational-site/blob/7c3fbd1/index.js)
- Controlled input: The same source code was included verbatim in all six prompts
- Evaluation method: Compare each output only with the immediately preceding run

Each linked run contains its exact prompt, complete output, execution metadata, screenshot, and four evaluation notes.

## Ladder overview

| Run | Added layer | Main effect on the output | Full evidence |
|---|---|---|---|
| 00 | None — weak baseline | Broad code tour without a single request-lifecycle focus | [Run 00](runs/00-baseline.md) · [Screenshot](screenshots/00-baseline-claude-sonnet-5.png) |
| 01 | Clear goal | Reorganized the answer into a chronological request flow, but introduced an inaccurate connection-closing claim | [Run 01](runs/01-clear-goal.md) · [Screenshot](screenshots/01-clear-goal-claude-sonnet-5.png) |
| 02 | Verification requirement | Corrected the distinction between finishing a response and closing its TCP connection | [Run 02](runs/02-verification.md) · [Screenshot](screenshots/02-verification-claude-sonnet-5.png) |
| 03 | Defined audience | Made the explanation more accessible to a beginner, but added repetition | [Run 03](runs/03-defined-audience.md) · [Screenshot](screenshots/03-defined-audience-claude-sonnet-5.png) |
| 04 | Output format | Produced one scannable numbered walkthrough and removed the duplicated lifecycle diagram | [Run 04](runs/04-output-format.md) · [Screenshot](screenshots/04-output-format-claude-sonnet-5.png) |
| 05 | Stated assumptions | Distinguished code guarantees from runtime and network conditions, but became longer and still missed one protocol error | [Run 05](runs/05-stated-assumptions.md) · [Screenshot](screenshots/05-stated-assumptions-claude-sonnet-5.png) |

## Run-by-run comparison

### Run 00 — Weak baseline

**Prompt:** `Explain this backend code.` followed by the source code.

**Representative output excerpt:** “This is a small static HTML server built with Node's built-in `http` module (no frameworks).”

1. **What changed in the prompt?** Nothing. This is the intentionally weak baseline.
2. **What actually improved in the output?** There is no previous run; it nevertheless identified the server, modules, routes, asynchronous file read, status codes, headers, and startup.
3. **What still failed?** The model chose a broad code-tour format and split attention among lifecycle, modules, limitations, security, and extensions. It also inferred its own audience and level of detail.
4. **What would I try next?** Add one clear goal focused on the request-to-response lifecycle.

### Run 01 — Clear goal

**Added instruction:** Explain how an incoming request moves from arrival at the server until the response reaches the client.

**Representative output excerpt:** “Here's the full journey of a request through this code, step by step.”

1. **What changed in the prompt?** Added only a clear goal; the code, model, and fresh-conversation condition stayed fixed.
2. **What actually improved in the output?** The broad tour became eight chronological stages connecting startup, arrival, parsing, routing, file reading, response paths, and continued listening.
3. **What still failed?** The answer incorrectly said `response.end(...)` closes the connection. Organization improved, but technical reliability did not.
4. **What would I try next?** Add a verification requirement focused on response completion versus connection closure.

### Run 02 — Verification requirement

**Added instruction:** Verify technical accuracy before finalizing, especially the response/connection distinction.

**Representative output excerpt:** “`response.end()` finalizes the HTTP response ... It does not necessarily close the TCP connection.”

1. **What changed in the prompt?** Added only the verification requirement; the clear goal and all controls stayed fixed.
2. **What actually improved in the output?** It corrected Run 01, explained keep-alive, and separated response completion from socket closure while preserving the chronology.
3. **What still failed?** The response became dense with terms such as `IncomingMessage`, `ServerResponse`, socket, event loop, keep-alive, and `writableEnded`, without an identified audience.
4. **What would I try next?** Define the reader as a beginner backend developer who knows basic JavaScript.

### Run 03 — Defined audience

**Added instruction:** Write for a beginner backend developer who understands basic JavaScript but is new to Node.js networking and HTTP servers.

**Representative output excerpt:** “A useful mental model: `response.end()` finishes writing a letter, not the mailbox.”

1. **What changed in the prompt?** Added only the audience; the goal, verification requirement, source, and controls stayed fixed.
2. **What actually improved in the output?** It explained event-driven execution and non-blocking file I/O in plainer language and introduced request/response objects by role.
3. **What still failed?** It explained the lifecycle twice—first in sections and then in a second diagram—and simplified `request.url` as only a path even though it can include a query string.
4. **What would I try next?** Require one structured walkthrough instead of a detailed explanation plus a duplicate summary.

### Run 04 — Output format

**Added instruction:** Use a single numbered walkthrough, with each stage containing relevant code, what happens, and why it matters.

**Representative output excerpt:** “The response finishes — but the connection may stay open.”

1. **What changed in the prompt?** Added only the output-format layer; all prior layers and controls stayed fixed.
2. **What actually improved in the output?** It removed Run 03's duplicated diagram and produced one scannable sequence without losing the beginner-oriented explanation or keep-alive correction.
3. **What still failed?** It implied the client already had every byte once the server called `response.end()`. It also described keep-alive defaults too confidently without separating code from runtime conditions.
4. **What would I try next?** Require explicit separation of code guarantees from Node.js, protocol, client, configuration, and network-dependent behavior.

### Run 05 — Stated assumptions

**Added instruction:** State assumptions explicitly and distinguish behavior guaranteed by the code from behavior dependent on Node.js version, HTTP protocol, client headers, server configuration, or network delivery.

**Representative output excerpt:** “`response.end()` completes the HTTP response — but does not necessarily close the connection.”

1. **What changed in the prompt?** Added only stated assumptions; the goal, verification, audience, format, source, and controls stayed fixed.
2. **What actually improved in the output?** It qualified port availability, firewall reachability, OS queues, `Host` handling, disk timing, response framing, network delivery, and keep-alive. It also corrected Run 04's client-receipt implication.
3. **What still failed?** It added a separate summary after the required numbered walkthrough and incorrectly treated HTTP/2 as a possible client choice for this `node:http` server; Node.js exposes HTTP/2 through the separate `node:http2` module.
4. **What would I try next?** If another run were allowed, verify protocol claims against the exact imported module and remove the duplicate summary. The assignment's five improvement runs are complete, so this limitation remains documented rather than hidden.

## Honest regression

The ladder did not improve smoothly. Run 01 became easier to follow but introduced the false claim that `response.end()` closes the underlying connection. Run 02 fixed that claim. Run 05 improved assumption handling but still produced an inaccurate HTTP/2 statement and partially broke the single-walkthrough constraint. These failures show why one-variable comparisons and output review matter even when a prompt becomes more detailed.

## Final reusable prompt

The following version keeps the final run's five tested layers and replaces the experiment-specific source with a clear placeholder so another backend developer can reuse it.

````text
Explain how an incoming HTTP request moves through the backend code below, from its arrival at the server until the response is sent to the client.

Before finalizing, verify the technical accuracy of the explanation, especially the distinction between completing an HTTP response and closing the underlying network connection.

Write for a beginner backend developer who understands basic JavaScript but is new to Node.js networking and HTTP servers.

Use a single numbered walkthrough as the complete response, with each stage containing the relevant code, what happens, and why it matters.

State assumptions explicitly: distinguish behavior guaranteed by the code from behavior that depends on the Node.js version, HTTP protocol, client headers, server configuration, or network delivery.

```javascript
[PASTE THE BACKEND SOURCE CODE HERE]
```
````

## Final assessment

The clearest improvement came from combining a precise goal with a defined audience and an enforced structure. Verification corrected a meaningful networking misconception, while stated assumptions exposed the boundary between application behavior and runtime conditions. More instructions did not automatically produce a flawless answer: every output still required technical review, and the final run's HTTP/2 claim demonstrates that prompt engineering reduces risk but does not replace verification.

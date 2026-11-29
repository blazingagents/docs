---
title: Client
description: Configure the TypeScript client and run turns with chat, completion, and structured output.
---

# Client

`BlazingAgents` is the one object your backend creates. Give it your API key once, then use its resource properties such as `client.agents` and its generation methods `chat()`, `continueChat()`, `completion()`, and `object()`. The [TypeScript SDK overview](/sdk/typescript#client-objects) lists every resource property.

## Create a client [#create-a-client]

```typescript
import { BlazingAgents } from "@blazingagents/sdk";

const client = new BlazingAgents({
  apiKey: process.env.BLAZING_AGENTS_API_KEY!,
  onResponse(response) {
    console.log(response.requestId, response.status);
  },
});
```

**Signature:** `new BlazingAgents(options: BlazingAgentsOptions)`

| Option | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `apiKey` | `string` | yes | none | Your API key, sent on every request |
| `baseUrl` | `string` | no | `https://api.blazingagents.com` | API origin; trailing slashes are removed |
| `clientRequestId` | `string` | no | none | Your own correlation ID, sent as `X-Client-Request-Id` on every request |
| `fetch` | `BlazingAgentsFetch` | no | `globalThis.fetch` | Replacement transport for logging, tests, or another runtime |
| `onResponse` | `(response: ResponseObservation) => void` | no | none | Called for every response before the body is read |

Creating a client makes no network request. Requests send `Authorization: Bearer <apiKey>`.

`onResponse` receives `method`, the path without its query string, `status`, `durationMs`, the server's `requestId`, and your `clientRequestId` if you set one. It runs for successes, API errors, malformed responses, and the start of each stream. It does not run when no response arrives, and an error thrown inside it is ignored. Keep `requestId` for support requests.

### `agent()` [#agent]

Selects one agent and returns the resources that belong to it. It makes no network request.

**Signature:** `agent(input: { agentId: string }): AgentClient`

```typescript
const { data } = await client.agent({ agentId: "ag_0123456789abcdef" }).skills.list();
```

Every skill operation goes through `client.agent({ agentId }).skills`. See [Skills](/sdk/typescript/skills).

### `withOptions()` [#with-options]

Returns a copy of the client that tags every request with your correlation ID. The original client is unchanged.

**Signature:** `withOptions(options: BlazingAgentsRequestOptions): BlazingAgents`

```typescript
const correlated = client.withOptions({ clientRequestId: "checkout-attempt-42" });
const agent = await correlated.agents.get({ agentId: "ag_0123456789abcdef" });
```

The ID uses 1 to 128 ASCII letters, digits, `.`, `_`, `:`, or `-`. Generation inputs also accept `clientRequestId` directly.

### `forUser()` [#for-user]

Use `forUser()` in your backend after you authenticate an end user. It returns a `UserClient` that sends `X-BA-User-Id` on every request. Reads and lists on it return only that end user's records, and another user's record answers `not_found` (HTTP `404`). Creates on it record that end user's ID.

**Signature:** `forUser(userId: string): UserClient`

```typescript
import { BlazingAgents } from "@blazingagents/sdk";

const client = new BlazingAgents({ apiKey: process.env.BLAZING_AGENTS_API_KEY! });

export async function startChat(verifiedUserId: string, text: string) {
  const user = client.forUser(verifiedUserId);
  const agent = await user.agents.create({
    name: "Assistant",
    providerId: "prv_0123456789abcdef",
    model: "openai/gpt-6-luna",
  });
  const result = await user.chat({
    agentId: agent.id,
    message: { id: crypto.randomUUID(), role: "user", parts: [{ type: "text", text }] },
  });
  return result.toResponse();
}
```

Pass the user ID from the sign-in your backend has verified. Do not take it from a request body or query parameter. The ID must contain 1 to 256 printable ASCII characters without a leading or trailing space, or `forUser()` throws `BlazingAgentsError` with code `invalid_request`. `withOptions()` on a `UserClient` keeps the user scope.

A scoped turn (`chat()`, `continueChat()`, `completion()`, `object()`, or a task run) needs an agent that belongs to the same end user, and that agent's workspace must belong to that end user too. Otherwise the turn fails with `not_found` for the agent or [`workspace_not_found`](/api-reference/protocols/errors#workspace_not_found) for the workspace, both HTTP `404`. A session you continue must also belong to that end user. An agent created on the scoped client without `workspaceId`, as above, gets a new workspace that belongs to the same end user. A scoped client sees only that end user's memories, never the agent's shared ones with `userId: ""`.

A request body's `userId` labels the resource or turn. It does not grant access. On a scoped request, the API fills in a missing `userId` with the scoped ID and rejects a different one. Without `forUser()`, your API key keeps tenant-wide authority, even when a request body contains `userId`.

Every turn of an agent runs in that agent's one workspace. If several end users chat with one agent through the tenant client, their turns share that workspace, so one user's files are visible to another user's turns. Give each end user their own agent and workspace on the scoped client when their files must stay apart.

Keep the tenant client for your backend's administration, such as providers, tenant settings, MCP connections, chat connections, merchant resources, the usage overview, agent spending limits, and reports across users. The `UserClient` does not have these methods.

## Custom fetch [#custom-fetch]

Pass `fetch` to time requests or to run on a runtime with its own transport. Your function must forward the request unchanged and return a standard `Response`.

**Type:** `type BlazingAgentsFetch = (input: string, init?: BlazingAgentsRequestInit) => Promise<Response>`

```typescript
const client = new BlazingAgents({
  apiKey: process.env.BLAZING_AGENTS_API_KEY!,
  fetch: async (input, init) => {
    const startedAt = performance.now();
    try {
      return await fetch(input, init);
    } finally {
      console.log(init?.method ?? "GET", input, performance.now() - startedAt);
    }
  },
});
```

The SDK supplies the URL, method, auth header, body, and abort signal. JSON requests include `Content-Type: application/json`. File uploads leave the multipart boundary to `fetch`.

## Cancellation [#cancellation]

Every network method accepts an optional `abortSignal` in its input object, including reads, writes, uploads, and generation:

```typescript
const controller = new AbortController();

const pending = client.completion({
  agentId: "ag_0123456789abcdef",
  prompt: "Summarize this request.",
  abortSignal: controller.signal,
});

controller.abort();
await pending;
```

The SDK passes it to `fetch` as `signal`. Aborting throws `BlazingAgentsError` with `code: "request_aborted"`. It stops your wait, not work the server already finished.

## Errors [#errors]

Every failed request throws `BlazingAgentsError`. Branch on `code`, never on `message`.

`message` is the API's message as it is, such as `Provider model discovery is unavailable`, so you can show it to a user. `error.code` holds the code, such as `model_validation_unavailable`. Node's `console.error` prints `code` with the error's other fields, so logs still show it.

```typescript
import { BlazingAgentsError } from "@blazingagents/sdk";

try {
  await client.agents.get({ agentId: "ag_0123456789abcdef" });
} catch (error) {
  if (BlazingAgentsError.isInstance(error) && error.code === "not_found") {
    console.log("Agent not found", error.requestId);
  }
}
```

Use `BlazingAgentsError.isInstance(error)` rather than `instanceof`, which fails when your app loads two copies of the package.

| Field | Type | Description |
| --- | --- | --- |
| `code` | `BlazingAgentsErrorCode` | Machine-readable API or SDK code |
| `message` | `string` | Human-readable description, prefixed with `[code]` |
| `status` | `number \| undefined` | HTTP status, when a response arrived |
| `details` | `Record<string, unknown> \| undefined` | Structured error details from the API |
| `param` | `string \| undefined` | The invalid parameter, when the API names one |
| `headers` | `Headers \| undefined` | Response headers, when available |
| `requestId` | `string \| undefined` | The server's ID for the request |
| `responseBody` | `string \| undefined` | A bounded copy of an unreadable response body |
| `responseBodyTruncated` | `boolean \| undefined` | Whether `responseBody` was cut short |
| `cause` | `unknown` | The underlying transport, parsing, or stream error |

Besides API codes, the SDK raises five codes of its own. `code` stays an open string type, so a code added to the API later reaches you unchanged.

| SDK code | Meaning |
| --- | --- |
| `network_error` | `fetch` failed before any response arrived |
| `request_aborted` | Your abort signal stopped the request |
| `invalid_response` | A response or error body could not be read |
| `stream_error` | A stream was missing, malformed, read twice, or broke while reading |
| `credential_echo` | A provider, MCP connection, chat connection, or merchant connection response contained a credential field. `details.field` names it, and the body is discarded |

The SDK also throws the API code `invalid_request` before any request when an ID in the URL path is `""`, `.`, or `..`, or when [`forUser()`](#for-user) gets an invalid user ID.

The [error reference](/api-reference/protocols/errors#find-a-code) lists every API code, and [SDK error classes](/api-reference/protocols/errors#sdk-error-classes) covers the codes the SDK raises itself.

## Generation methods [#generation-methods]

Four methods run an agent. `chat()` and `continueChat()` keep a session, a conversation Blazing Agents stores for you. `completion()` and `object()` keep nothing between calls. Every call counts as one turn in your usage.

| Method | Session | Output | Returns |
| --- | --- | --- | --- |
| [`chat()`](#chat) | Starts or continues one | AI SDK UI message stream | `ChatResult` |
| [`continueChat()`](#continue-chat) | Resumes one after tool approvals | AI SDK UI message stream | `ChatResult` |
| [`completion()`](#completion) | None | Text stream and final text | `CompletionResult` |
| [`object()`](#object) | None | Partial objects and final JSON value | `ObjectResult` |

Every input needs `agentId` and exactly one source: `message` or `messages` for `chat()`, `decisions` for `continueChat()`, or `prompt` for the others, or a saved prompt's `promptId` with optional `variables`. `metadata` labels the turn. The `UserClient` from [`forUser()`](#for-user) has the same four methods and runs the turn as that end user. On the tenant client, `userId` only labels a turn for usage and reporting; leave it out for tenant-level usage. `abortSignal` and `clientRequestId` work as described above.

### `chat()` [#chat]

Starts a session, or continues one when you pass `sessionId`.

**Signature:** `chat(input: ChatInput): Promise<ChatResult>`

In a route that serves a signed-in end user, call `chat()` on the scoped client:

```typescript
const user = client.forUser(verifiedUserId);

const first = await user.chat({
  agentId: "ag_0123456789abcdef",
  message: {
    id: crypto.randomUUID(),
    role: "user",
    parts: [{ type: "text", text: "Remember that my project is Atlas." }],
  },
});

const sessionId = await first.sessionId;
await first.toResponse().text();

const next = await user.chat({
  agentId: "ag_0123456789abcdef",
  sessionId,
  message: {
    id: crypto.randomUUID(),
    role: "user",
    parts: [{ type: "text", text: "What is my project called?" }],
  },
});

const response = next.toResponse(); // return this from your route
```

| Input field | Type | Required | Description |
| --- | --- | --- | --- |
| `agentId` | `string` | yes | Agent ID (`ag_…`) |
| `message` | `UIMessage` | one source | One user AI SDK UI message |
| `messages` | `UIMessage[]` | one source | Several user messages for one turn, each saved separately in order |
| `promptId` | `string` | one source | Saved prompt ID (`prompt_…`) |
| `variables` | `Record<string, string>` | no | Saved prompt variables; only with `promptId` |
| `sessionId` | `string` | no | Session to continue (`ss_…`); omit to start one |
| `trigger` | `"submit-message" \| "regenerate-message"` | no | Defaults to `submit-message`; `regenerate-message` needs `sessionId` |
| `messageId` | `string` | no | Message to regenerate from |
| `userId` | `string` | no | Your end user's ID, for usage and reporting; a scoped client fills it in |
| `metadata` | `Record<string, unknown>` | no | Your labels for the turn |
| `clientRequestId` | `string` | no | Your correlation ID |
| `abortSignal` | `AbortSignal` | no | Cancels the request |

Pass `functions` to attach a map of backend handlers created with `defineFunction()`. The SDK sends their descriptions and schemas, executes approved calls in your backend, and removes private callback events from the browser stream. Supply the handlers on each request. See [backend functions](/agents/tools/backend-functions).

The first turn saves the agent's current configuration. Later turns use that saved configuration. Read it with `sessions.get()`. To regenerate an answer, send `trigger: "regenerate-message"` with a `message` or `promptId` as usual. The transcript is cut from `messageId`, or from the latest assistant message when you omit it, and replaced only if the new turn succeeds.

Returns [`ChatResult`](#types). `sessionId` resolves as soon as the server accepts the turn, before the answer streams, so save it right away. `turnId` resolves at the same time with the ID that [`sessions.stop()`](/sdk/typescript/sessions#stop) takes. A successful turn saves its messages together. A failed or cancelled turn adds nothing to the history. Read the body once, through either `toResponse()` (a `Response` you can return from a route) or `toStream()` (the same bytes as a `ReadableStream`).

Ordinary chat throws `BlazingAgentsError` with `status: 409` and `code: "message_id_conflict"` if any message ID is already saved in the session's history. The entire batch is rejected before model or tool work, including when a reused ID has changed content. Regeneration is exempt. After an unknown response, read the history instead of automatically retrying. See [sessions and turns](/platform/sessions-and-turns#send-while-the-agent-is-working).

Errors before streaming throw from `chat()` itself. Reading the body twice raises `stream_error`. See [`POST /v1/turns/agents/:agentId/sessions`](/api-reference/rest-api/sessions#create-session-turn).

### `defineFunction()` [#define-function]

The exported `defineFunction({ description, inputSchema, execute })` helper declares a backend function. `inputSchema` is a Zod schema for an object. The handler receives the parsed input and a context with `idempotencyKey: string` and `signal: AbortSignal`. It returns a plain JSON value or a promise of one.

Function names start with a letter and contain up to 64 letters, digits, underscores, or hyphens. Built-in names and the `mcp__` prefix are reserved. Functions follow `approvalInChat.default` and are available only in interactive chat. Claims retry transient failures until the call's deadline and result submissions until 30 seconds after it, with the same body; a retry does not run your handler again. See [cancellation and retries](/agents/tools/backend-functions#handle-cancellation-and-retries).

### `continueChat()` [#continue-chat]

**Signature:** `continueChat({ agentId, sessionId, decisions, functions?, abortSignal?, clientRequestId? }): Promise<ChatResult>`

Records one complete tool approval round and streams the rest of the turn. Pass one `{ approvalId, approved, reason? }` decision for every call pending in the round, and attach `functions` when the chat uses [backend functions](/agents/tools/backend-functions). Nothing runs until you make this call, and a dropped continuation stream cannot be rejoined.

```typescript
const continued = await client.continueChat({
  agentId,
  sessionId,
  decisions: [
    { approvalId: "apr_1", approved: true },
    { approvalId: "apr_2", approved: false, reason: "Too risky to run." },
  ],
});
return continued.toResponse();
```

Repeating the same decisions is safe. A missing, duplicate, or mixed round raises `validation_failed`; a changed decision raises `tool_approval_decision_conflict`; a retry while the continuation runs raises `session_busy`; and a finished round raises `tool_approval_continuation_settled`. See [tool approvals](/agents/tools/tool-approvals).

### `completion()` [#completion]

Generates text once, without a session.

**Signature:** `completion(input: CompletionInput): Promise<CompletionResult>`

```typescript
const completion = await client.completion({
  agentId: "ag_0123456789abcdef",
  prompt: "Write one sentence about durable agents.",
});

for await (const text of completion.textStream) {
  process.stdout.write(text);
}
```

| Input field | Type | Required | Description |
| --- | --- | --- | --- |
| `agentId` | `string` | yes | Agent ID (`ag_…`) |
| `prompt` | `string` | one source | The prompt text |
| `promptId` | `string` | one source | Saved prompt ID (`prompt_…`) |
| `variables` | `Record<string, string>` | no | Saved prompt variables; only with `promptId` |
| `userId` | `string` | no | Your end user's ID |
| `metadata` | `Record<string, unknown>` | no | Your labels for the turn |
| `clientRequestId` | `string` | no | Your correlation ID |
| `abortSignal` | `AbortSignal` | no | Cancels the request |

Returns [`CompletionResult`](#types). `textStream` yields text as it arrives and `text` resolves to the whole output. `toResponse()` returns a plain-text streaming `Response` and works once. A broken stream or a second `toResponse()` call raises `stream_error`. See [`POST /v1/turns/agents/:agentId/generation`](/api-reference/rest-api/generation#generate).

### `object()` [#object]

Generates one JSON value that matches your JSON Schema, without a session.

**Signature:** `object(input: ObjectInput): Promise<ObjectResult>`

```typescript
const result = await client.object({
  agentId: "ag_0123456789abcdef",
  prompt: "Return a concise article title.",
  schema: {
    type: "object",
    properties: { title: { type: "string" } },
    required: ["title"],
    additionalProperties: false,
  },
});

console.log(await result.object);
```

Takes the same fields as [`completion()`](#completion) plus a required `schema: Record<string, unknown>`.

Returns [`ObjectResult`](#types). `partialObjectStream` yields partial values while the JSON forms, and `object` resolves to the final value as `unknown`, so check its shape before you use it. `toResponse()` streams the JSON text as plain text and works once. A broken stream, invalid final JSON, or a second `toResponse()` call raises `stream_error`. See [structured output](/agents/output/structured-output).

## Types [#types]

```typescript
interface ChatResult {
  requestId?: string;
  sessionId: Promise<string>;
  turnId: Promise<string>;
  toResponse: () => Response;
  toStream: () => ReadableStream<Uint8Array>;
}

interface CompletionResult {
  requestId?: string;
  textStream: AsyncIterable<string>;
  text: Promise<string>;
  toResponse: () => Response;
}

interface ObjectResult {
  requestId?: string;
  partialObjectStream: AsyncIterable<unknown>;
  object: Promise<unknown>;
  toResponse: () => Response;
}
```

`requestId` identifies the HTTP request. The turn's own `turnId`, which your usage records use, arrives at the end of the stream in `metadata.blazingAgents.usage.turnId` on the final message.

Input types are unions, so TypeScript rejects a call that passes both `prompt` and `promptId`, or `variables` without `promptId`:

| Exported type | Shape |
| --- | --- |
| `ChatInput` | `ChatMessageInput \| ChatMessagesInput \| ChatPromptInput` |
| `CompletionInput` | `CompletionPromptInput \| CompletionPromptIdInput` |
| `ObjectInput` | `ObjectPromptInput \| ObjectPromptIdInput`, each with `schema` |
| `AttributionInput` | Optional `userId` and `metadata` |
| `UserClient` | Client returned by `forUser()` with user-owned operations |
| `ChatTrigger` | `"submit-message" \| "regenerate-message"` |
| `TerminalStreamResult` | `requestId`, `toStream()`, and `toResponse()`; the stream-result shape `ChatResult` also provides |
| `ContinueChatInput` | `agentId`, `sessionId`, `decisions`, and optional `functions` for [`continueChat()`](#continue-chat) |
| `BlazingAgentsUIMessage` / `BlazingAgentsUIMessageChunk` | AI SDK message types with Blazing Agents metadata |
| `UIMessage` | Re-export of the AI SDK `UIMessage` type |

## Next [#next]

- [Generation and streaming](/agents/output/generation-and-streaming)
- [Chat transport and relays](/sdk/typescript/chat-transport)
- [Sessions and turns](/platform/sessions-and-turns)
- [Streaming protocol](/api-reference/protocols/streaming)

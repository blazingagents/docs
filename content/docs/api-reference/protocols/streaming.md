---
title: Streaming protocol
description: Consume Session, text, object, and Tool approval streams with the correct headers and failure semantics.
---

# Streaming protocol

Agent output streams to you as it is generated. Session turns stream AI SDK UI
message events over SSE, and stateless generation streams plain text. Use this
page when you relay a stream to a browser, read one in the SDK, or handle
cancellation and failures.

## Contract [#contract]

| Surface                           | HTTP response                                                                                           | Body                          | SDK result                                              |
| --------------------------------- | ------------------------------------------------------------------------------------------------------- | ----------------------------- | ------------------------------------------------------- |
| New Session Turn                  | `201`; `Location` contains the new Session ID; `X-BA-Turn-Id`; `text/event-stream`; `x-vercel-ai-ui-message-stream: v1` | AI SDK `UIMessageChunk` SSE   | `sessionId`, `turnId`, `toResponse()`                   |
| Resumed Session Turn              | `200`; no `Location`; `X-BA-Turn-Id`; same stream headers                                               | AI SDK `UIMessageChunk` SSE   | same, using the supplied Session ID                     |
| Text generation                   | `200`; `text/plain; charset=utf-8`                                                                      | chunked text                  | `textStream`, awaited `text`, `toResponse()`            |
| Object generation                 | `200`; `text/plain; charset=utf-8`                                                                      | chunked partial JSON text     | `partialObjectStream`, awaited `object`, `toResponse()` |
| Tool approval continuation        | `200`; `X-BA-Turn-Id`; UI-message SSE headers                                                           | AI SDK `UIMessageChunk` SSE   | `continueChat()` result                                 |
| Session steer submission          | `202`; `application/json`                                                                               | steer receipt and activity    | `submitInput()` resolved value                          |
| Session turn stop                 | `200`; `application/json`                                                                               | stopped turn ID and activity  | `sessions.stop()` resolved value                        |


UI-message streams are `data:` records, each holding an AI SDK
`UIMessageChunk`, and end with `data: [DONE]`. They are not OpenAI-style delta
streams. Object generation uses the same plain-text format as text generation;
the SDK parses the partial and final JSON for you.

Starting a new session returns its `ss_...` ID in the `Location` header, so
`result.sessionId` is available before you read the body. When you continue a
session, it returns the ID you sent. A session is created once its first turn
is accepted, before the model runs. An ordinary failure or cancellation adds
nothing to the history, so the session can be empty and remains usable. A
spending stop keeps the output that finished before it, as described below. A request rejected
before the turn starts creates no session.

You can claim the body of a chat or approval continuation result once,
through `toResponse()` or `toStream()`; a second claim throws `stream_error`.
Completion and object results let you read the iterator, await the final value, and relay the
response from the same result. `toResponse()` builds a relay response that
keeps the original success status, `X-Request-Id`, `Location`, and streaming
headers.

Failures depend on when they happen:

- An abort before any HTTP exchange is `request_aborted`; any other network
  failure is `network_error`.
- A non-2xx response before the stream starts uses the normal
  [error envelope](/api-reference/protocols/errors#error-response).
- After a session stream starts, a failure arrives as a
  `{ "type": "error", "errorText": "safe prose" }` chunk and the HTTP status
  stays successful.
- A broken text or object stream, invalid final JSON, malformed SSE, or an
  invalid `Location` becomes `stream_error`, with the request ID when
  available. Await `text` or `object` when you need the final outcome.

To cancel a chat turn or an approval continuation, abort its `AbortSignal` or
cancel the stream you are reading or relaying. A caller that disconnects from a
chat turn stops it as cancelled, the same as an abort. Completion and object
calls also accept `abortSignal`. A completion or object stream that is silent
notices a client that left only when the model next produces text, so the call
can keep running until then.

An ordinary failed or canceled chat turn leaves the transcript as it was,
including the previous answer when you regenerate. A model spending stop
instead keeps the messages and tool results that finished before the stop.
Both still count toward usage, and tool
side effects already performed are not undone. A turn that reaches the
[turn deadline](/api-reference/protocols/service-limits#turn-deadline) is
stopped like a canceled turn and leaves the transcript as it was.

Tasks behave differently. Each run starts a fresh session and saves the user
message when the run starts. The agent's messages, including any failure, are
saved only when the run ends, so the transcript does not grow while the run
works. Failed or canceled task runs therefore keep their transcript and
failure details.

Deciding a tool approval round and continuing the turn are one call:
`POST /v1/turns/agents/{agentId}/sessions/{sessionId}/tool-approvals/continue` records the round's decisions, then streams
the rest of the turn as an ordinary UI message stream in the same request.
Nothing is saved for replay, so a dropped chat or continuation stream cannot
be rejoined; read its answer from the history with the `after` cursor once
the turn ends.

[Steering a running turn](/platform/sessions-and-turns#steer-a-running-turn)
returns `202` with a JSON receipt, not a stream. Stopping a turn returns
`200` as soon as the stop is recorded; the turn's own stream still runs until
the turn ends, so keep reading the stream you already have.

## Steer events [#steer-events]

When a steering message is picked up, the running turn's stream carries one
transient event for it:

```text
data: {"type":"data-ba-steer-consumed","transient":true,"data":{"requestId":"req_1","turnId":"turn_...","sequence":3,"message":{"id":"m2","role":"user","parts":[{"type":"text","text":"Compare costs too"}]}}}
```

The event means the running turn picked up the message, not that the message
is saved. Render it and deduplicate by `message.id`, then confirm from the history after
the turn ends. The receipt in `GET /inputs` turns `committed` once the message
is saved in the history. In a React app,
[`useBlazingAgentsChat`](/sdk/typescript/use-blazing-agents-chat) reads this
event and confirms the message from the history for you.

## Retried answers [#retried-answers]

When the model's connection breaks partway through an answer, the platform asks the model again and you do not need to resend. A chat or approval-continuation stream first takes back the unfinished answer with one AI SDK chunk:

```text
data: {"type":"reset-step"}
```

Drop everything you rendered since the last `start-step`, then render what follows. The AI SDK's `useChat` and `readUIMessageStream` do this for you. When every retry fails, the turn fails and the stream ends with an error chunk.

Completion and object streams are plain text and cannot take text back. If the model breaks after some text reached you, the stream fails with `stream_error`, so discard the partial text and call again. A break before any text is retried for you.

## Error events [#error-events]

A chat or approval-continuation stream that fails after it starts cannot change its HTTP status, which is already `200`. When the failure has a code, the stream sends one transient `data-ba-error` event, then the AI SDK error chunk, which carries only `errorText`:

```text
data: {"type":"data-ba-error","transient":true,"data":{"code":"session_version_mismatch","message":"Session version mismatch"}}

data: {"type":"error","errorText":"Session version mismatch"}
```

The event's `data` has the shape of the [error envelope](/api-reference/protocols/errors)'s `error` object: `code`, `message`, and optional `details`. It has no `param`. The code is one of the [error codes](/api-reference/protocols/errors) or `turn_interrupted`, which only a stream sends. Treat a code you do not know as you would an unknown HTTP error code. The schema is `TurnStreamErrorEvent` in the OpenAPI document. With the TypeScript SDK, read it through the AI SDK's `onData` callback as the `ba-error` data part. In Python, validate it with `TurnStreamErrorEvent`. A model or tool failure with no code sends only the error chunk.

### Spending stops [#spending-stop-events]

A model spending stop sends the event with `code: "model_spending_limit_exceeded"`. Its `details` are the same as in the HTTP `429` body:

```json
{
  "type": "data-ba-error",
  "transient": true,
  "data": {
    "code": "model_spending_limit_exceeded",
    "message": "The model spending limit was reached. Wait for the next reset or change the limit.",
    "details": {
      "scope": "agent",
      "reason": "exhausted",
      "spentUsd": 5.02,
      "availableUsd": 0,
      "nextResetAt": "2026-11-01T00:00:00Z"
    }
  }
}
```

The scope is `agent`, `tenant`, or `both`. The reason is `exhausted` or `unpriced`;
[handle a spending stop](/platform/usage-and-spending-limits#spending-limit-stops)
says what each one means and what to do. The following error ends the turn.

Completion and object streams use plain text and do not carry this event.
A spending stop after their headers are sent fails the stream; awaiting the
final value raises `stream_error`. A rejection before streaming uses the
normal HTTP error envelope with spending details.

Keep completed output visible and do not automatically retry the request.
Read the [current allowance and reset](/platform/usage-and-spending-limits#model-spending-limits)
before deciding what to do next. The same cost may count against both scopes;
the two limits are not separate charges.

### Outdated approvals [#outdated-approval-events]

An approval continuation sends the event with `code: "tool_approval_outdated"` when a connection, skill, or workspace of the agent changed while the approval waited:

```text
data: {"type":"data-ba-error","transient":true,"data":{"code":"tool_approval_outdated","message":"The Agent's Connections, Skills or Workspace changed while this approval waited, so the approved Tool did not run. Send the message again."}}

data: {"type":"error","errorText":"The Agent's Connections, Skills or Workspace changed while this approval waited, so the approved Tool did not run. Send the message again."}
```

The approved tool did not run, and the approval round ended as failed. Send the message again, and the agent asks for approval again when it calls the tool. No HTTP error returns this code.

### Interruptions [#interruption-events]

A stream can be cut after it starts, for example when the platform restarts mid-turn. When the platform can still write to the stream, it does not end as if the answer were complete. It sends the event with `code: "turn_interrupted"`, then an error chunk, then `data: [DONE]`:

```text
data: {"type":"data-ba-error","transient":true,"data":{"code":"turn_interrupted","message":"The turn was interrupted before it finished. Read the session's messages to see what was saved. The session may stay busy for up to a minute."}}

data: {"type":"error","errorText":"The turn was interrupted before it finished. Read the session's messages to see what was saved. The session may stay busy for up to a minute."}

data: [DONE]
```

`turn_interrupted` is a stream code only. No HTTP error returns it.

A platform fault can also end the connection with no warning. The stream then closes with no `turn_interrupted` event and no `data: [DONE]`. Treat any chat or approval-continuation stream that closes without `data: [DONE]` as interrupted, whatever chunks came before. `data: [DONE]` is sent only once the turn's outcome is recorded, so a stream without it tells you nothing about that outcome.

The turn may have saved its work before the cut. Read the session's messages to see what was saved, as described in [read the history](/platform/sessions-and-turns#read-the-history), and keep the output you already showed. The session can stay busy for up to a minute. A new turn sent in that time returns [`session_busy`](/api-reference/protocols/errors#session_busy) and then [`session_turn_unresponsive`](/api-reference/protocols/errors#session_turn_unresponsive). Wait for the seconds in its `Retry-After` header, then send again under a new message ID.

Completion and object streams use plain text and do not carry this event. A cut stream fails, and awaiting the final value raises `stream_error`.

## Examples [#examples]

A minimal UI-message stream looks like this. Real finish chunks also carry
usage metadata for the message.

```text
data: {"type":"start","messageId":"msg_1"}

data: {"type":"text-start","id":"text_1"}

data: {"type":"text-delta","id":"text_1","delta":"Hello"}

data: {"type":"text-end","id":"text_1"}

data: {"type":"finish","finishReason":"stop"}

data: [DONE]
```

Print text as it arrives, then keep the full answer:

```typescript tab="TypeScript"
const result = await client.completion({
  agentId,
  prompt: "Write a two-sentence release note.",
});

for await (const delta of result.textStream) {
  process.stdout.write(delta);
}

const finalText = await result.text;
```

```python tab="Python"
with client.completion_stream(
    agent_id=agent_id,
    prompt="Write a two-sentence release note.",
) as stream:
    for delta in stream:
        print(delta, end="", flush=True)
    final_text = stream.get_final_text()
```

```rust tab="Rust"
use futures_util::TryStreamExt;
use std::io::Write;

let mut stream = client
    .completion_stream(agent_id, "Write a two-sentence release note.")
    .await?;
let mut stdout = std::io::stdout();
while let Some(delta) = stream.try_next().await? {
    stdout.write_all(delta.as_bytes())?;
    stdout.flush()?;
}
let final_text = stream.final_text().await?;
```

```go tab="Go"
stream, err := client.Generation.CompletionStream(ctx, agentID,
	ba.Text("Write a two-sentence release note."), ba.GenerateParams{})
if err != nil {
	return err
}
defer stream.Close()
for delta, err := range stream.Deltas() {
	if err != nil {
		return err
	}
	os.Stdout.WriteString(delta)
}
finalText, err := stream.Text()
if err != nil {
	return err
}
_ = finalText
return nil
```

Cancel a turn from the caller in TypeScript:

```typescript
const controller = new AbortController();
const result = await client.completion({
  agentId,
  prompt: "Analyze the report.",
  abortSignal: controller.signal,
});

controller.abort();
await result.text;
```

## Next [#next]

- [Generation and streaming](/agents/output/generation-and-streaming) to relay streams into a frontend.
- [Browser chat relay](/api-reference/protocols/browser-relay) to serve the React chat hook from any backend.
- [Sessions and turns](/platform/sessions-and-turns) to continue and stop conversations.
- [Tool approvals](/agents/tools/tool-approvals) to pause for human review.

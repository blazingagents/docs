---
title: Sessions
description: Hold conversations with an agent, read their history, and decide tool approvals.
---

# Sessions

## Overview [#overview]

A session is a conversation Blazing Agents keeps for you, so each new turn continues its saved context. Use these endpoints to start a conversation, continue it, read its history, delete it, and handle tool approvals. A session is saved as soon as its first turn starts, before the model answers. Continuing a session never creates one that is missing.

The operations that run a turn live under `/v1/turns/`: start a session, send a message to one, regenerate an answer, and continue a tool approval round. They stream the answer back. Reading, deleting, forking, steering and stopping use the session's own `/v1/agents/{agentId}/sessions/...` paths.

## Policy-driven approvals [#policy-driven-approvals]

Sessions follow the agent's `approvalInChat` policy. Whether a tool call waits
for a person or is escalated by automatic review, you handle it the same way:
list the pending approvals, then send every decision of the round to
`POST /v1/turns/agents/{agentId}/sessions/{sessionId}/tool-approvals/continue`, which streams the rest of the turn back to
that request. See
[review availability](/agents/tools/tool-approvals#review-availability).

Approval records also carry `tool`, `assistantMessageId`, `createdAt`, and
`decidedAt`. Some of these fields are optional, so do not require them; see
[tool approval metadata](/api-reference/protocols/objects-and-schemas#tool-approval-metadata).

## Fork a session [#fork-a-session]

`POST /v1/agents/{agentId}/sessions/{sessionId}/fork` takes exactly `{ "messageId": "..." }` and a required nonblank `Idempotency-Key` header of at most 200 characters. Select a saved assistant message with top-level `branchable: true` from the transcript. The new idle session includes that reply and earlier history. Earlier saved replies can be selected while the source session runs a turn; streaming replies and pending approvals are ineligible. Pick the reply from the session's messages, not from the live stream. Stream chunks don't include `branchable`, and a reply that is not in the history yet is not eligible.

Save the key and reuse it with the same source and message after a lost response. Creation returns `201`; identical replay returns `200` with the same child, even after source deletion. A changed message under that key returns `idempotency_conflict` (`409`), an unavailable selection returns `session_fork_unavailable` (`409`), and a replay of a deleted child returns `session_fork_deleted` (`410`). A missing or inaccessible source or agent returns `not_found` (`404`).

Forking runs no model or tool and adds no usage. Continue with the returned child's session ID; later turns incur normal usage. The child inherits saved agent configuration, metadata, and user label. Workspace files and memories remain shared and live. Details returned by get and fork include required nullable `forkedFrom`, with `{ sessionId, messageId }` for children and `null` for ordinary sessions. Session lists omit it.

## Session inputs [#session-inputs]

`POST /inputs` steers one user message into the running turn and returns `202`
with a receipt. Retry it with the same `requestId` and body to recover the
receipt; a changed body returns `input_idempotency_conflict`. When no turn can
take a steer, the call returns `steer_not_available` and nothing is saved, so
keep the message in your app and send it as an ordinary chat message after the
turn ends.

`GET /inputs` lists the receipts and the session's `activity`, so poll it from
the first page to follow progress. `POST /stop` takes a `turnId`, records the
stop, and returns immediately; keep reading your existing stream until it ends.
Every response that starts a turn names it in the `X-BA-Turn-Id` header, so the
client that sent the message can stop it without polling. Other clients read
`turnId` from `activity`. See
[send while the agent is working](/platform/sessions-and-turns#send-while-the-agent-is-working).

## Endpoints [#endpoints]

### GET /v1/agents/:agentId/sessions [#list-sessions]

List an agent's sessions.

Lists an agent's sessions, most recently updated first, one page at a time. Each session shows its message count and a preview of its last message. An agent that does not exist in your tenant returns `404 not_found`.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `cursor` | string | query |  | `nextCursor` from the previous page. Leave it out for the first page. |
| `limit` | integer | query |  | Page size, from 1 to 200. Defaults to 50. 1–200. |
| `userId` | string | query |  | Return only this end user's sessions. Send an empty value for sessions without an end user. |

#### Response

Returns `200 OK` as `application/json`. A page of the agent's sessions.

Response schema: `SessionList`.

```json
{
  "data": [
    {
      "id": "ss_6Rt2Mw8KqZ4Nc1Hp",
      "tenantId": "ten_8Hq2Zr5WcY1bJt6D",
      "messageCount": 4,
      "lastMessagePreview": "Open Settings, choose Security, and select Reset password.",
      "userId": "user_42",
      "metadata": {
        "plan": "pro"
      },
      "createdAt": "2026-07-10T10:00:00.000Z",
      "updatedAt": "2026-07-10T10:05:00.000Z"
    }
  ],
  "nextCursor": null
}
```

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed), [`invalid_cursor`](/api-reference/protocols/errors#invalid_cursor) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `402` | [`subscription_required`](/api-reference/protocols/errors#subscription_required) | An active subscription or usage credit is required |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden) | The caller is not allowed to make this request |
| `404` | [`not_found`](/api-reference/protocols/errors#not_found) | The resource was not found |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/sessions" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

### GET /v1/sessions/latest [#list-latest-sessions]

List latest sessions.

Lists your tenant's sessions across all agents, most recently updated first, skipping sessions with no messages. Set `byAgent=true` to get only each agent's latest session, which is handy for an inbox of agents. Each item also shows the agent's current `model`, `thinkingLevel`, and `status`, and disabled agents are included.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `byAgent` | string | query |  | `true` returns at most one session per agent: its latest. Defaults to `false`. One of `true`, `false`. |
| `cursor` | string | query |  | `nextCursor` from the previous page. Leave it out for the first page. |
| `limit` | integer | query |  | Page size, from 1 to 200. Defaults to 50. 1–200. |
| `userId` | string | query |  | Return only this end user's sessions. Send an empty value for sessions without an end user. |

#### Response

Returns `200 OK` as `application/json`. A page of your latest sessions.

Response schema: `LatestSessionList`.

```json
{
  "data": [
    {
      "id": "ss_6Rt2Mw8KqZ4Nc1Hp",
      "tenantId": "ten_8Hq2Zr5WcY1bJt6D",
      "messageCount": 4,
      "lastMessagePreview": "Open Settings, choose Security, and select Reset password.",
      "userId": "user_42",
      "metadata": {
        "plan": "pro"
      },
      "createdAt": "2026-07-10T10:00:00.000Z",
      "updatedAt": "2026-07-10T10:05:00.000Z",
      "agentId": "ag_4kP9sT2vXq7LmN3a",
      "model": "openai/gpt-6-luna",
      "thinkingLevel": null,
      "status": "active"
    }
  ],
  "nextCursor": null
}
```

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed), [`invalid_cursor`](/api-reference/protocols/errors#invalid_cursor) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `402` | [`subscription_required`](/api-reference/protocols/errors#subscription_required) | An active subscription or usage credit is required |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden) | The caller is not allowed to make this request |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl "$BLAZING_AGENTS_BASE_URL/v1/sessions/latest" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

### GET /v1/agents/:agentId/sessions/:sessionId [#get-session]

Get a session and its saved agent configuration.

Returns session details and the agent configuration selected for its first turn. Later agent edits do not change this configuration. Credentials, workspace attachment, skills, and external resources remain live. Functions supplied by a backend belong to individual chat requests and are not part of this configuration. Use the messages endpoint to read the conversation.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `sessionId` | string | path | required | ID of the session. |

#### Response

Returns `200 OK` as `application/json`. The session and its saved configuration.

Response schema: `Session`.

```json
{
  "id": "ss_6Rt2Mw8KqZ4Nc1Hp",
  "tenantId": "ten_8Hq2Zr5WcY1bJt6D",
  "messageCount": 4,
  "lastMessagePreview": "Open Settings, choose Security, and select Reset password.",
  "userId": "user_42",
  "metadata": {
    "plan": "pro"
  },
  "createdAt": "2026-07-10T10:00:00.000Z",
  "updatedAt": "2026-07-10T10:05:00.000Z",
  "agentConfig": {
    "approvalInChat": {
      "default": "full",
      "overrides": []
    },
    "approvalInTasks": {
      "default": "full",
      "overrides": []
    },
    "name": "Support Agent",
    "model": "openai/gpt-6-luna",
    "thinkingLevel": null,
    "providerId": "prv_7Tn4Kd9QwE2sLx5R",
    "autoApprovalModel": null,
    "autoCompaction": true,
    "compactionReserveTokens": 16384,
    "memoryInjectionEnabled": false,
    "tools": [
      "read",
      "grep",
      "glob",
      "write_todos"
    ],
    "instructions": "Answer billing questions clearly and briefly.",
    "mcpConnectionIds": []
  },
  "forkedFrom": null
}
```

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `402` | [`subscription_required`](/api-reference/protocols/errors#subscription_required) | An active subscription or usage credit is required |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden) | The caller is not allowed to make this request |
| `404` | [`not_found`](/api-reference/protocols/errors#not_found) | The resource was not found |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/sessions/ss_1234567890ABCDEF" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

### DELETE /v1/agents/:agentId/sessions/:sessionId [#delete-session]

Delete a session.

Deletes a session. Afterwards it can no longer be read or continued, and every other request for it returns `404`. Set `deleteArtifacts` to choose whether its artifacts are deleted too. Deleting a deleted session again returns `204`, so if a delete fails after the session is gone, for example while deleting its artifacts, send it again to finish. A session cannot be deleted while a turn is running. Deleting a session whose approval round is waiting for a continue call fails that round. If its last turn stopped responding, the call returns `409 session_turn_unresponsive` with a `Retry-After` header that says when the session can be deleted.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). Needs a full [API key](/api-reference/rest-api/authentication#access-levels); a read-only key gets `403 insufficient_scope`. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `sessionId` | string | path | required | ID of the session. |
| `deleteArtifacts` | string | query | required | `true` also deletes the session's artifacts permanently; `false` keeps them. One of `true`, `false`. |

#### Response

Returns `204 No Content`. The session was deleted.

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `402` | [`subscription_required`](/api-reference/protocols/errors#subscription_required) | An active subscription or usage credit is required |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden), [`insufficient_scope`](/api-reference/protocols/errors#insufficient_scope) | The caller is not allowed to make this request |
| `404` | [`not_found`](/api-reference/protocols/errors#not_found) | The resource was not found |
| `409` | [`session_busy`](/api-reference/protocols/errors#session_busy), [`session_turn_unresponsive`](/api-reference/protocols/errors#session_turn_unresponsive) | The request conflicts with the resource's current state |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --request DELETE "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/sessions/ss_1234567890ABCDEF?deleteArtifacts=false" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

### POST /v1/agents/:agentId/sessions/:sessionId/fork [#fork-session]

Fork a session at an accepted assistant message.

Copies the conversation through the selected branchable assistant message, inclusive, into an idle Session. Inherits saved agent configuration, metadata and userId. Runs no model or Tool. Workspace files and Memories remain shared and live. Reuse the same Idempotency-Key after uncertain acknowledgement. A different message with that key conflicts; a deleted child returns 410. An earlier accepted message remains eligible while the source is running. Once `DELETE /v1/agents/{agentId}` returns, or the tenant's scheduled deletion has started, the fork returns `404 not_found`.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication) and a JSON body. A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `sessionId` | string | path | required | ID of the session. |
| `idempotency-key` | string | header | required | Unique key for this fork action. Reuse it when retrying the same request. 1–200 characters. |
| `messageId` | string | body | required | ID of the accepted assistant message to include as the final inherited message. |

#### Response

Returns `200 OK` as `application/json`. The previously created Session.

Response schema: `Session`.

```json
{
  "id": "ss_6Rt2Mw8KqZ4Nc1Hp",
  "tenantId": "ten_8Hq2Zr5WcY1bJt6D",
  "messageCount": 4,
  "lastMessagePreview": "Open Settings, choose Security, and select Reset password.",
  "userId": "user_42",
  "metadata": {
    "plan": "pro"
  },
  "createdAt": "2026-07-10T10:00:00.000Z",
  "updatedAt": "2026-07-10T10:05:00.000Z",
  "agentConfig": {
    "approvalInChat": {
      "default": "full",
      "overrides": []
    },
    "approvalInTasks": {
      "default": "full",
      "overrides": []
    },
    "name": "Support Agent",
    "model": "openai/gpt-6-luna",
    "thinkingLevel": null,
    "providerId": "prv_7Tn4Kd9QwE2sLx5R",
    "autoApprovalModel": null,
    "autoCompaction": true,
    "compactionReserveTokens": 16384,
    "memoryInjectionEnabled": false,
    "tools": [
      "read",
      "grep",
      "glob",
      "write_todos"
    ],
    "instructions": "Answer billing questions clearly and briefly.",
    "mcpConnectionIds": []
  },
  "forkedFrom": {
    "sessionId": "ss_7Rt2Mw8KqZ4Nc1Hp",
    "messageId": "msg_9Kd3Vx7PqT2bLn5W"
  }
}
```

Returns `201 Created` as `application/json`. The new idle Session.

Response schema: `Session`.

```json
{
  "id": "ss_6Rt2Mw8KqZ4Nc1Hp",
  "tenantId": "ten_8Hq2Zr5WcY1bJt6D",
  "messageCount": 4,
  "lastMessagePreview": "Open Settings, choose Security, and select Reset password.",
  "userId": "user_42",
  "metadata": {
    "plan": "pro"
  },
  "createdAt": "2026-07-10T10:00:00.000Z",
  "updatedAt": "2026-07-10T10:05:00.000Z",
  "agentConfig": {
    "approvalInChat": {
      "default": "full",
      "overrides": []
    },
    "approvalInTasks": {
      "default": "full",
      "overrides": []
    },
    "name": "Support Agent",
    "model": "openai/gpt-6-luna",
    "thinkingLevel": null,
    "providerId": "prv_7Tn4Kd9QwE2sLx5R",
    "autoApprovalModel": null,
    "autoCompaction": true,
    "compactionReserveTokens": 16384,
    "memoryInjectionEnabled": false,
    "tools": [
      "read",
      "grep",
      "glob",
      "write_todos"
    ],
    "instructions": "Answer billing questions clearly and briefly.",
    "mcpConnectionIds": []
  },
  "forkedFrom": {
    "sessionId": "ss_7Rt2Mw8KqZ4Nc1Hp",
    "messageId": "msg_9Kd3Vx7PqT2bLn5W"
  }
}
```

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `402` | [`subscription_required`](/api-reference/protocols/errors#subscription_required) | An active subscription or usage credit is required |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden) | The caller is not allowed to make this request |
| `404` | [`not_found`](/api-reference/protocols/errors#not_found) | The resource was not found |
| `409` | [`idempotency_conflict`](/api-reference/protocols/errors#idempotency_conflict), [`session_fork_unavailable`](/api-reference/protocols/errors#session_fork_unavailable) | The request conflicts with the resource's current state |
| `410` | [`session_fork_deleted`](/api-reference/protocols/errors#session_fork_deleted) | The resource was deleted |
| `413` | [`invalid_request`](/api-reference/protocols/errors#invalid_request) | The request body is too large |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --request POST "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/sessions/ss_1234567890ABCDEF/fork" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{"messageId":"msg_9Kd3Vx7PqT2bLn5W"}'
```

### GET /v1/agents/:agentId/sessions/:sessionId/messages [#list-session-messages]

List session messages.

Lists a session's messages as AI SDK `UIMessage` objects. The first page holds the newest messages, and messages within a page are in chronological order. Use `cursor` to walk back to older messages, or save `latestCursor` and pass it as `after` later to fetch only new messages. Send at most one of `cursor` or `after`.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `sessionId` | string | path | required | ID of the session. |
| `after` | string | query |  | A `latestCursor` you saved earlier. Returns messages added after it, to poll for new messages. |
| `cursor` | string | query |  | `nextCursor` from the previous page. Leave it out for the first page. |
| `limit` | integer | query |  | Page size, from 1 to 200. Defaults to 50. 1–200. |

#### Response

Returns `200 OK` as `application/json`. A page of the session's messages.

Response schema: `SessionMessageList`.

```json
{
  "data": [
    {
      "id": "msg_client_1",
      "role": "user",
      "branchable": false,
      "parts": [
        {
          "type": "text",
          "text": "How do I reset my password?"
        }
      ]
    },
    {
      "id": "msg_9Kd3Vx7PqT2bLn5W",
      "role": "assistant",
      "branchable": true,
      "parts": [
        {
          "type": "text",
          "text": "Open Settings, choose Security, and select Reset password."
        }
      ]
    }
  ],
  "nextCursor": null,
  "latestCursor": "eyJzZXEiOjJ9"
}
```

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed), [`invalid_cursor`](/api-reference/protocols/errors#invalid_cursor) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `402` | [`subscription_required`](/api-reference/protocols/errors#subscription_required) | An active subscription or usage credit is required |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden) | The caller is not allowed to make this request |
| `404` | [`not_found`](/api-reference/protocols/errors#not_found) | The resource was not found |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/sessions/ss_1234567890ABCDEF/messages" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

### GET /v1/agents/:agentId/sessions/:sessionId/tool-approvals [#list-tool-approvals]

List tool approvals.

Lists the session's pending and decided tool approvals, with the continuation that resumes the turn once they are decided, if there is one. Listing does not decide or claim any tool call.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `sessionId` | string | path | required | ID of the session. |

#### Response

Returns `200 OK` as `application/json`. The session's tool approvals.

Response schema: `ToolApprovalList`.

```json
{
  "data": [
    {
      "approvalId": "apr_3Fp9Lx2WqD6sNc8J",
      "decision": "pending",
      "tool": {
        "type": "builtin",
        "name": "bash"
      },
      "toolName": "bash",
      "toolCallId": "call_8Hn4Tb1ZrM5kQv2X",
      "input": {
        "command": "rm reports/2025-q4.csv"
      },
      "reason": null,
      "assistantMessageId": "msg_9Kd3Vx7PqT2bLn5W",
      "createdAt": "2026-07-10T10:05:00.000Z",
      "decidedAt": null
    }
  ],
  "continuation": {
    "id": "tac_5Wq8Hn2KxR7mTb4C",
    "state": "waiting"
  }
}
```

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `402` | [`subscription_required`](/api-reference/protocols/errors#subscription_required) | An active subscription or usage credit is required |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden) | The caller is not allowed to make this request |
| `404` | [`not_found`](/api-reference/protocols/errors#not_found) | The resource was not found |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/sessions/ss_1234567890ABCDEF/tool-approvals" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

### POST /v1/turns/agents/:agentId/sessions/:sessionId/tool-approvals/continue [#continue-tool-approvals]

Decide an approval round and continue the turn.

Records every decision in one approval round and streams the rest of the turn in this request. No continuation starts without this call. Pass caller-local functions for this invocation. Identical decisions are idempotent; changed decisions conflict. A running retry returns `session_busy` and a terminal retry returns `tool_approval_continuation_settled`. If the session's previous turn stopped responding, the call returns `session_turn_unresponsive` with a `Retry-After` header, and the decisions stay recorded for the retry. A refusal before the turn starts also leaves the round waiting, and a retry with the same decisions runs it once the cause clears: errors from finding the session, agent or provider, such as `not_found`, `agent_disabled` or `tenant_deleting`, and billing, rate or spending refusals, such as `usage_credit_required`, `rate_limited` or `model_spending_limit_exceeded`. A failure after the turn starts fails the round, and a retry returns `tool_approval_continuation_settled`. Output is not replayed.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication) and a JSON body. A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `sessionId` | string | path | required | ID of the session. |
| `decisions` | object[] | body | required | One decision for every approval in the current round. At least 1 items. |
| `decisions[].approvalId` | string | body | required |  |
| `decisions[].approved` | boolean | body | required |  |
| `decisions[].reason` | string | body |  | 1–1000 characters. |
| `functions` | object | body |  | Caller-local functions the model may call during this turn, keyed by name; each entry has a `description` and a JSON Schema `inputSchema`. Your backend claims and answers each call through the function-call endpoints. |

#### Response

Returns `200 OK` as `text/event-stream`. The continuation as an ordinary AI SDK UI message stream. Sets `X-BA-Turn-Id`: ID of the turn this response runs; pass it to Stop to cancel the turn.

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed), [`provider_required`](/api-reference/protocols/errors#provider_required), [`mcp_connection_discovery_failed`](/api-reference/protocols/errors#mcp_connection_discovery_failed) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `402` | [`subscription_required`](/api-reference/protocols/errors#subscription_required), [`usage_credit_required`](/api-reference/protocols/errors#usage_credit_required), [`merchant_subscription_required`](/api-reference/protocols/errors#merchant_subscription_required), [`merchant_balance_required`](/api-reference/protocols/errors#merchant_balance_required) | An active subscription or usage credit is required |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden), [`merchant_customer_unmapped`](/api-reference/protocols/errors#merchant_customer_unmapped) | The caller is not allowed to make this request |
| `404` | [`not_found`](/api-reference/protocols/errors#not_found), [`provider_not_found`](/api-reference/protocols/errors#provider_not_found), [`workspace_not_found`](/api-reference/protocols/errors#workspace_not_found) | The resource was not found |
| `409` | [`session_busy`](/api-reference/protocols/errors#session_busy), [`session_turn_unresponsive`](/api-reference/protocols/errors#session_turn_unresponsive), [`tool_approval_decision_conflict`](/api-reference/protocols/errors#tool_approval_decision_conflict), [`tool_approval_continuation_settled`](/api-reference/protocols/errors#tool_approval_continuation_settled), [`agent_disabled`](/api-reference/protocols/errors#agent_disabled), [`agent_deleting`](/api-reference/protocols/errors#agent_deleting), [`tenant_deleting`](/api-reference/protocols/errors#tenant_deleting), [`mcp_connection_needs_auth`](/api-reference/protocols/errors#mcp_connection_needs_auth) | The request conflicts with the resource's current state |
| `413` | [`invalid_request`](/api-reference/protocols/errors#invalid_request) | The request body is too large |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited), [`model_spending_limit_exceeded`](/api-reference/protocols/errors#model_spending_limit_exceeded) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal), [`mcp_connection_discovery_failed`](/api-reference/protocols/errors#mcp_connection_discovery_failed) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal), [`merchant_eligibility_unavailable`](/api-reference/protocols/errors#merchant_eligibility_unavailable) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --no-buffer --request POST "$BLAZING_AGENTS_BASE_URL/v1/turns/agents/ag_1234567890ABCDEF/sessions/ss_1234567890ABCDEF/tool-approvals/continue" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{"decisions":[{"approvalId":"apr_3Fp9Lx2WqD6sNc8J","approved":true}]}'
```

### POST /v1/agents/:agentId/sessions/:sessionId/function-calls/:functionCallId/claim [#claim-chat-function-call]

Claim a function call.

Claims one caller-local function call announced by a `data-ba-function-call` event, before running its handler. Retrying with the same `claimRequestId` returns the same grant; a different `claimRequestId` never takes the call over. Returns `409 function_call_conflict` when another claimant holds the call, its Turn is no longer active, or its deadline has passed.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication) and a JSON body. A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `sessionId` | string | path | required | ID of the session. |
| `functionCallId` | string | path | required | ID of the function call, from the ready event's `data.id`. |
| `claimRequestId` | string | body | required | A UUID you generate once per call and reuse on every retry of its claim and result. |

#### Response

Returns `200 OK` as `application/json`. The claim was granted to this `claimRequestId`.

```json
{
  "claimed": true
}
```

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `402` | [`subscription_required`](/api-reference/protocols/errors#subscription_required) | An active subscription or usage credit is required |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden) | The caller is not allowed to make this request |
| `404` | [`not_found`](/api-reference/protocols/errors#not_found) | The resource was not found |
| `409` | [`function_call_conflict`](/api-reference/protocols/errors#function_call_conflict) | The request conflicts with the resource's current state |
| `413` | [`invalid_request`](/api-reference/protocols/errors#invalid_request) | The request body is too large |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --request POST "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/sessions/ss_1234567890ABCDEF/function-calls/fc_0123456789abcdef/claim" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{"claimRequestId":"6f9619ff-8b86-4d01-b42d-00cf4fc964ff"}'
```

### POST /v1/agents/:agentId/sessions/:sessionId/function-calls/:functionCallId/result [#resolve-chat-function-call]

Submit a function call result.

Submits the outcome of a claimed function call: its JSON output or a sanitized error. Use the `claimRequestId` that won the claim. Retrying an accepted outcome unchanged succeeds even after the Turn ends; a different outcome does not. Returns `409 function_call_conflict` when another claimant holds the call, its Turn is no longer active, or its deadline has passed.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication) and a JSON body. A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `sessionId` | string | path | required | ID of the session. |
| `functionCallId` | string | path | required | ID of the function call, from the ready event's `data.id`. |
| `claimRequestId` | string | body | required | A UUID you generate once per call and reuse on every retry of its claim and result. |
| `outcome` | object | body | required | The handler's JSON output, or a sanitized error message for the model. |
| `outcome.kind` | string | body | required |  |
| `outcome.value` | boolean \| null | body | required | Only when `outcome.kind` is `output`. The function's JSON output: any JSON value. |
| `outcome.message` | string | body | required | Only when `outcome.kind` is `error`. 1–4096 characters. |

#### Response

Returns `200 OK` as `application/json`. The outcome was accepted.

```json
{
  "accepted": true
}
```

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `402` | [`subscription_required`](/api-reference/protocols/errors#subscription_required) | An active subscription or usage credit is required |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden) | The caller is not allowed to make this request |
| `404` | [`not_found`](/api-reference/protocols/errors#not_found) | The resource was not found |
| `409` | [`function_call_conflict`](/api-reference/protocols/errors#function_call_conflict) | The request conflicts with the resource's current state |
| `413` | [`invalid_request`](/api-reference/protocols/errors#invalid_request) | The request body is too large |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --request POST "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/sessions/ss_1234567890ABCDEF/function-calls/fc_0123456789abcdef/result" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{"claimRequestId":"6f9619ff-8b86-4d01-b42d-00cf4fc964ff","outcome":{"kind":"output","value":{"status":"shipped"}}}'
```

### POST /v1/turns/agents/:agentId/sessions [#create-session-turn]

Create a session and run the first turn.

Starts a session and runs its first turn. The new session's URL is in the `Location` header. A rejected request creates no session; a turn that fails while running still leaves a session you can continue. The session saves the agent configuration selected for its first turn and uses it for subsequent turns. `trigger: "regenerate-message"` is not allowed here. Send exactly one of `messages` or `promptId`; `variables` is allowed only with `promptId`. The answer streams back as an AI SDK UI message stream. A failure before the stream starts returns a JSON error. Once the stream has started, a failure arrives as an error chunk; the turn still counts toward usage, and the conversation is left as it was.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication) and a JSON body. A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `messages` | any[] | body |  | Ordered messages for one Turn, each an AI SDK `UIMessage` with `role: "user"`, an `id`, and non-empty `parts`. Parts can be text, or `file` parts with an `image/*` media type and a base64 `data:` URL. Send either `messages` or `promptId`. At least 1 items. |
| `promptId` | string | body |  | ID of a saved prompt to send instead of `messages`. |
| `variables` | object | body |  | Values for the saved prompt's variables. Allowed only with `promptId`, and must name exactly the prompt's variables. |
| `trigger` | string | body |  | `submit-message` (the default) sends a new message. `regenerate-message` generates the answer again and is allowed only when continuing a session. One of `submit-message`, `regenerate-message`. Defaults to `submit-message`. |
| `messageId` | string | body |  | With `regenerate-message`, the message to cut the conversation back to before the answer is generated again. |
| `userId` | string | body |  | Your end user's ID. Starting a session records it on the session, and every turn in that session keeps the session's end user. Defaults to `""`. |
| `metadata` | object | body |  | Your own key-value data. Recorded on a new session and on the turn's usage. An omitted value records the session's metadata on the turn's usage. At most 128 KiB as JSON. |
| `functions` | object | body |  | Caller-local functions the model may call during this turn, keyed by name; each entry has a `description` and a JSON Schema `inputSchema`. Your backend claims and answers each call through the function-call endpoints. |

#### Response

Returns `201 Created` as `text/event-stream`. Server-sent events, each carrying one AI SDK UI message chunk. Sets `X-BA-Turn-Id`: ID of the turn this response runs; pass it to Stop to cancel the turn. Sets `Location`: URL of the new session.

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed), [`provider_required`](/api-reference/protocols/errors#provider_required), [`prompt_variable_missing`](/api-reference/protocols/errors#prompt_variable_missing), [`prompt_variable_unknown`](/api-reference/protocols/errors#prompt_variable_unknown), [`mcp_connection_discovery_failed`](/api-reference/protocols/errors#mcp_connection_discovery_failed) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `402` | [`subscription_required`](/api-reference/protocols/errors#subscription_required), [`usage_credit_required`](/api-reference/protocols/errors#usage_credit_required), [`merchant_subscription_required`](/api-reference/protocols/errors#merchant_subscription_required), [`merchant_balance_required`](/api-reference/protocols/errors#merchant_balance_required) | An active subscription or usage credit is required |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden), [`merchant_customer_unmapped`](/api-reference/protocols/errors#merchant_customer_unmapped) | The caller is not allowed to make this request |
| `404` | [`not_found`](/api-reference/protocols/errors#not_found), [`provider_not_found`](/api-reference/protocols/errors#provider_not_found), [`workspace_not_found`](/api-reference/protocols/errors#workspace_not_found) | The resource was not found |
| `409` | [`agent_disabled`](/api-reference/protocols/errors#agent_disabled), [`agent_deleting`](/api-reference/protocols/errors#agent_deleting), [`tenant_deleting`](/api-reference/protocols/errors#tenant_deleting), [`mcp_connection_needs_auth`](/api-reference/protocols/errors#mcp_connection_needs_auth) | The request conflicts with the resource's current state |
| `413` | [`invalid_request`](/api-reference/protocols/errors#invalid_request) | The request body is too large |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited), [`model_spending_limit_exceeded`](/api-reference/protocols/errors#model_spending_limit_exceeded) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal), [`mcp_connection_discovery_failed`](/api-reference/protocols/errors#mcp_connection_discovery_failed) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal), [`merchant_eligibility_unavailable`](/api-reference/protocols/errors#merchant_eligibility_unavailable) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --no-buffer --request POST "$BLAZING_AGENTS_BASE_URL/v1/turns/agents/ag_1234567890ABCDEF/sessions" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{"messages":[{"id":"msg_client_1","role":"user","parts":[{"type":"text","text":"How do I reset my password?"}]}],"userId":"user_42","metadata":{"plan":"pro"}}'
```

### POST /v1/turns/agents/:agentId/sessions/:sessionId [#resume-session-turn]

Resume a session with the next turn.

Continues a session with a new turn. A session that does not exist or was deleted returns `404`; it is never created. The session keeps its saved agent configuration. To generate an answer again, set `trigger: "regenerate-message"` and optionally `messageId`; the conversation is cut back to that message (by default, the last answer) and the answer is generated again, and a failed regeneration keeps the previous answer. An ordinary submission containing any message ID already in accepted history returns `409 message_id_conflict` before model or tool work, including when its text changes or its batch also contains new IDs. Regeneration can reuse existing IDs. Returns `409 session_busy` while another turn is running or a tool approval is waiting for a decision. A turn that stopped responding keeps the session busy for up to a minute. Once it is clear that the turn stopped, the request returns `409 session_turn_unresponsive` with a `Retry-After` header that says when to send it again. A session with no saved history state whose messages pass 4 MiB outside image attachments, or 8 MiB in all, returns `409 session_history_too_large`; continue in a new session. Send exactly one of `messages` or `promptId`; `variables` is allowed only with `promptId`. The answer streams back as an AI SDK UI message stream. A failure before the stream starts returns a JSON error. Once the stream has started, a failure arrives as an error chunk; the turn still counts toward usage, and the conversation is left as it was.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication) and a JSON body. A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `sessionId` | string | path | required | ID of the session. |
| `messages` | any[] | body |  | Ordered messages for one Turn, each an AI SDK `UIMessage` with `role: "user"`, an `id`, and non-empty `parts`. Parts can be text, or `file` parts with an `image/*` media type and a base64 `data:` URL. Send either `messages` or `promptId`. At least 1 items. |
| `promptId` | string | body |  | ID of a saved prompt to send instead of `messages`. |
| `variables` | object | body |  | Values for the saved prompt's variables. Allowed only with `promptId`, and must name exactly the prompt's variables. |
| `trigger` | string | body |  | `submit-message` (the default) sends a new message. `regenerate-message` generates the answer again and is allowed only when continuing a session. One of `submit-message`, `regenerate-message`. Defaults to `submit-message`. |
| `messageId` | string | body |  | With `regenerate-message`, the message to cut the conversation back to before the answer is generated again. |
| `userId` | string | body |  | Your end user's ID. Starting a session records it on the session, and every turn in that session keeps the session's end user. Defaults to `""`. |
| `metadata` | object | body |  | Your own key-value data. Recorded on a new session and on the turn's usage. An omitted value records the session's metadata on the turn's usage. At most 128 KiB as JSON. |
| `functions` | object | body |  | Caller-local functions the model may call during this turn, keyed by name; each entry has a `description` and a JSON Schema `inputSchema`. Your backend claims and answers each call through the function-call endpoints. |

#### Response

Returns `200 OK` as `text/event-stream`. Server-sent events, each carrying one AI SDK UI message chunk. Sets `X-BA-Turn-Id`: ID of the turn this response runs; pass it to Stop to cancel the turn.

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed), [`provider_required`](/api-reference/protocols/errors#provider_required), [`prompt_variable_missing`](/api-reference/protocols/errors#prompt_variable_missing), [`prompt_variable_unknown`](/api-reference/protocols/errors#prompt_variable_unknown), [`mcp_connection_discovery_failed`](/api-reference/protocols/errors#mcp_connection_discovery_failed) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `402` | [`subscription_required`](/api-reference/protocols/errors#subscription_required), [`usage_credit_required`](/api-reference/protocols/errors#usage_credit_required), [`merchant_subscription_required`](/api-reference/protocols/errors#merchant_subscription_required), [`merchant_balance_required`](/api-reference/protocols/errors#merchant_balance_required) | An active subscription or usage credit is required |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden), [`merchant_customer_unmapped`](/api-reference/protocols/errors#merchant_customer_unmapped) | The caller is not allowed to make this request |
| `404` | [`not_found`](/api-reference/protocols/errors#not_found), [`provider_not_found`](/api-reference/protocols/errors#provider_not_found), [`message_not_found`](/api-reference/protocols/errors#message_not_found), [`workspace_not_found`](/api-reference/protocols/errors#workspace_not_found) | The resource was not found |
| `409` | [`agent_disabled`](/api-reference/protocols/errors#agent_disabled), [`agent_deleting`](/api-reference/protocols/errors#agent_deleting), [`session_busy`](/api-reference/protocols/errors#session_busy), [`session_turn_unresponsive`](/api-reference/protocols/errors#session_turn_unresponsive), [`session_history_too_large`](/api-reference/protocols/errors#session_history_too_large), [`message_id_conflict`](/api-reference/protocols/errors#message_id_conflict), [`tenant_deleting`](/api-reference/protocols/errors#tenant_deleting), [`mcp_connection_needs_auth`](/api-reference/protocols/errors#mcp_connection_needs_auth) | The request conflicts with the resource's current state |
| `413` | [`invalid_request`](/api-reference/protocols/errors#invalid_request) | The request body is too large |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited), [`model_spending_limit_exceeded`](/api-reference/protocols/errors#model_spending_limit_exceeded) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal), [`mcp_connection_discovery_failed`](/api-reference/protocols/errors#mcp_connection_discovery_failed) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal), [`merchant_eligibility_unavailable`](/api-reference/protocols/errors#merchant_eligibility_unavailable) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --no-buffer --request POST "$BLAZING_AGENTS_BASE_URL/v1/turns/agents/ag_1234567890ABCDEF/sessions/ss_1234567890ABCDEF" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{"messages":[{"id":"msg_client_2","role":"user","parts":[{"type":"text","text":"What if I no longer have my email?"}]}]}'
```

### GET /v1/agents/:agentId/sessions/:sessionId/inputs [#list-session-inputs]

List steer receipts.

Lists steer receipts in arrival order. accepted means a running turn still holds the message, so wait. committed means the message is saved in history. not_placed means it was not saved because its turn ended or its owner was lost, so send it again as ordinary chat; if the turn read it and then failed, a resend may repeat tool effects, as any resend can. The running turn stream reports a steer the agent read as data-ba-steer-consumed.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `sessionId` | string | path | required | ID of the session. |
| `includeCompleted` | string | query |  | Also return terminal receipts. Defaults to `false`. One of `true`, `false`. |
| `limit` | integer | query |  | Page size, from 1 to 200. Defaults to 100. 1–200. |
| `cursor` | string | query |  | The previous page's nextCursor. |

#### Response

Returns `200 OK` as `application/json`. Inputs in arrival order and the session's activity.

```json
{
  "data": [
    {
      "requestId": "request_1",
      "sequence": 1,
      "message": {
        "id": "message_1",
        "role": "user",
        "parts": [
          {
            "type": "text",
            "text": "Compare costs too"
          }
        ]
      },
      "state": "accepted",
      "turnId": "turn_4kP9sT2vXq7LmN3a",
      "createdAt": "2026-10-04T12:00:00Z",
      "updatedAt": "2026-10-04T12:00:00Z",
      "reason": null
    }
  ],
  "nextCursor": null,
  "activity": {
    "state": "running",
    "turnId": "turn_4kP9sT2vXq7LmN3a"
  }
}
```

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed), [`invalid_cursor`](/api-reference/protocols/errors#invalid_cursor) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `402` | [`subscription_required`](/api-reference/protocols/errors#subscription_required) | An active subscription or usage credit is required |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden) | The caller is not allowed to make this request |
| `404` | [`not_found`](/api-reference/protocols/errors#not_found) | The resource was not found |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/sessions/ss_1234567890ABCDEF/inputs" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

### POST /v1/agents/:agentId/sessions/:sessionId/inputs [#submit-session-input]

Steer a running turn.

Submits one user message to the running turn. Returns steer_not_available if it cannot accept steering; no message is saved for a future turn. Retry with the same requestId and message to recover the original receipt. A changed payload returns input_idempotency_conflict.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication) and a JSON body. A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `sessionId` | string | path | required | ID of the session. |
| `requestId` | string | body | required | Unique retry identity, excluding the exact values `.` and `..`. 1–128 characters. |
| `message` | any | body | required | An AI SDK user UIMessage containing text or images. |

#### Response

Returns `202 Accepted` as `application/json`. The steer receipt and the session's activity.

```json
{
  "input": {
    "requestId": "request_1",
    "sequence": 1,
    "message": {
      "id": "message_1",
      "role": "user",
      "parts": [
        {
          "type": "text",
          "text": "Compare costs too"
        }
      ]
    },
    "state": "accepted",
    "turnId": "turn_4kP9sT2vXq7LmN3a",
    "createdAt": "2026-10-04T12:00:00Z",
    "updatedAt": "2026-10-04T12:00:00Z",
    "reason": null
  },
  "activity": {
    "state": "running",
    "turnId": "turn_4kP9sT2vXq7LmN3a"
  }
}
```

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `402` | [`subscription_required`](/api-reference/protocols/errors#subscription_required) | An active subscription or usage credit is required |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden), [`insufficient_scope`](/api-reference/protocols/errors#insufficient_scope) | The caller is not allowed to make this request |
| `404` | [`not_found`](/api-reference/protocols/errors#not_found) | The resource was not found |
| `409` | [`input_idempotency_conflict`](/api-reference/protocols/errors#input_idempotency_conflict), [`steer_not_available`](/api-reference/protocols/errors#steer_not_available) | The request conflicts with the resource's current state |
| `413` | [`invalid_request`](/api-reference/protocols/errors#invalid_request) | The request body is too large |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --request POST "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/sessions/ss_1234567890ABCDEF/inputs" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{"requestId":"request_1","message":{"id":"message_1","role":"user","parts":[{"type":"text","text":"Compare costs too"}]}}'
```

### POST /v1/agents/:agentId/sessions/:sessionId/stop [#stop-session-turn]

Stop a session turn.

Records cancellation for the named turn and returns immediately. The existing turn stream reports when the turn ends. Retrying with the same turnId never stops a later turn.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication) and a JSON body. A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `sessionId` | string | path | required | ID of the session. |
| `turnId` | string | body | required | The running turn's ID, from the `X-BA-Turn-Id` header of the response that started it or from the session's activity. |

#### Response

Returns `200 OK` as `application/json`. The stopped turn's ID and the session's activity.

```json
{
  "stoppedTurnId": "turn_4kP9sT2vXq7LmN3a",
  "activity": {
    "state": "stopping",
    "turnId": "turn_4kP9sT2vXq7LmN3a"
  }
}
```

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden) | The caller is not allowed to make this request |
| `404` | [`not_found`](/api-reference/protocols/errors#not_found) | The resource was not found |
| `413` | [`invalid_request`](/api-reference/protocols/errors#invalid_request) | The request body is too large |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --request POST "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/sessions/ss_1234567890ABCDEF/stop" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{"turnId":"turn_4kP9sT2vXq7LmN3a"}'
```

## Next [#next]

- [Sessions and turns](/platform/sessions-and-turns) to continue, stop, and reload conversations.
- [Streaming protocol](/api-reference/protocols/streaming) to read the SSE stream.
- [Tool approvals](/agents/tools/tool-approvals) to choose which calls need review.

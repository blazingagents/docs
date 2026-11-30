---
title: Task runs
description: Start a task run, watch its progress and transcript, and cancel it.
---

# Task runs

## Overview [#overview]

A task run is one execution of a task. Start a run on demand, poll its status and transcript while it works, and ask it to stop. Runs keep going if your connection drops.

## Tool approval policy [#tool-approval-policy]

Task runs follow the configuration saved when queued, including its `approvalInTasks` policy. Nobody is
there to approve a tool call during a run, so calls that need manual approval,
or that automatic review escalates to a person, are denied. The agent is told
which actions were blocked and keeps going with what it is allowed to do. If a
run ends up waiting for a person anyway, it fails. See
[Tool approvals](/agents/tools/tool-approvals).

## Endpoints [#endpoints]

### GET /v1/tasks/:taskId/runs [#list-task-runs]

List a task's runs.

Lists a task's runs, newest first, one page at a time. Pass `nextCursor` as `cursor` to get the next page.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `taskId` | string | path | required | ID of the task. |
| `cursor` | string | query |  | `nextCursor` from the previous page. Leave it out for the first page. |
| `limit` | integer | query |  | Page size, from 1 to 200. Defaults to 50. 1–200. |

#### Response

Returns `200 OK` as `application/json`. A page of task runs.

Response schema: `TaskRunList`.

```json
{
  "data": [
    {
      "id": "tr_9Jd4Ks7NbV2xQm6P",
      "taskId": "tk_6Wq3Hn8ZpL2vRt5C",
      "tenantId": "ten_8Hq2Zr5WcY1bJt6D",
      "agentId": "ag_4kP9sT2vXq7LmN3a",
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
      "sessionId": "ss_5Ty8Lr2GhW4nZc7F",
      "turnId": "turn_3Xp6Mv9QdB1sKe4H",
      "status": "succeeded",
      "error": null,
      "errorCode": null,
      "userId": "",
      "metadata": {
        "team": "support"
      },
      "startedAt": "2026-07-10T10:00:01.000Z",
      "finishedAt": "2026-07-10T10:03:00.000Z",
      "cancelRequestedAt": null,
      "canceledAt": null,
      "createdAt": "2026-07-10T10:00:00.000Z",
      "updatedAt": "2026-07-10T10:03:00.000Z"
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
curl "$BLAZING_AGENTS_BASE_URL/v1/tasks/tk_1234567890ABCDEF/runs" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

### POST /v1/tasks/:taskId/runs [#create-task-run]

Start a task run.

Queues a run of the task now, whether or not it has a schedule. The run starts as `queued`; poll it to follow its progress. A task runs one run at a time, so this returns `409` while another run is queued or running. Send an `Idempotency-Key` header to make retries safe: repeating the request with the same key returns the same run. The key is remembered for as long as the task exists.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `taskId` | string | path | required | ID of the task. |
| `idempotency-key` | string | header |  | Unique key for this run. Retry with the same key to get the same run back instead of starting another. 1–200 characters. |

#### Response

Returns `202 Accepted` as `application/json`. The ID of the queued run.

Response schema: `CreatedTaskRun`.

```json
{
  "runId": "tr_9Jd4Ks7NbV2xQm6P"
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
| `409` | [`task_active_run_exists`](/api-reference/protocols/errors#task_active_run_exists), [`agent_disabled`](/api-reference/protocols/errors#agent_disabled), [`agent_deleting`](/api-reference/protocols/errors#agent_deleting), [`tenant_deleting`](/api-reference/protocols/errors#tenant_deleting) | The request conflicts with the resource's current state |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --request POST "$BLAZING_AGENTS_BASE_URL/v1/tasks/tk_1234567890ABCDEF/runs" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

### GET /v1/tasks/:taskId/runs/:runId [#get-task-run]

Get a task run.

Returns a task run's current state and the agent configuration captured when it was queued. `status` moves from `queued` to `running` and ends as `succeeded`, `failed`, `canceled`, or `blocked`. `blocked` means the run was not allowed to start, for example because usage credit ran out or a spending limit was reached; `error` says why and `errorCode` names the reason as an API error code. `error` also describes a failed run, and `errorCode` is set when the failure has a code, such as `provider_required`. `sessionId` and `turnId` stay `null` until the run starts its session, so a blocked run never gets them, nor does a run that fails before starting, such as one whose saved agent configuration has no provider and model. Every final status sets `finishedAt` and lets the task start another run.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `taskId` | string | path | required | ID of the task. |
| `runId` | string | path | required | ID of the task run. |

#### Response

Returns `200 OK` as `application/json`. The task run.

Response schema: `TaskRun`.

```json
{
  "id": "tr_9Jd4Ks7NbV2xQm6P",
  "taskId": "tk_6Wq3Hn8ZpL2vRt5C",
  "tenantId": "ten_8Hq2Zr5WcY1bJt6D",
  "agentId": "ag_4kP9sT2vXq7LmN3a",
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
  "sessionId": "ss_5Ty8Lr2GhW4nZc7F",
  "turnId": "turn_3Xp6Mv9QdB1sKe4H",
  "status": "succeeded",
  "error": null,
  "errorCode": null,
  "userId": "",
  "metadata": {
    "team": "support"
  },
  "startedAt": "2026-07-10T10:00:01.000Z",
  "finishedAt": "2026-07-10T10:03:00.000Z",
  "cancelRequestedAt": null,
  "canceledAt": null,
  "createdAt": "2026-07-10T10:00:00.000Z",
  "updatedAt": "2026-07-10T10:03:00.000Z"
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
curl "$BLAZING_AGENTS_BASE_URL/v1/tasks/tk_1234567890ABCDEF/runs/tr_1234567890ABCDEF" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

### GET /v1/tasks/:taskId/runs/:runId/messages [#list-task-run-messages]

List a task run's messages.

Returns a task run's transcript with the run's `status`, `error`, and `finishedAt`, so one request tells you both what the agent said and whether the run is done. Pages come newest first, with messages in chronological order inside each page, the same as session messages. While the run works, the transcript holds only its prompt; the agent's messages appear all at once when the run ends, so poll `status` to follow progress. Save `latestCursor` and pass it as `after` to get only messages newer than an earlier page. Send `cursor` or `after`, not both. The page is empty until the run starts its session.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `taskId` | string | path | required | ID of the task. |
| `runId` | string | path | required | ID of the task run. |
| `after` | string | query |  | `latestCursor` from an earlier response. Returns only messages newer than it. |
| `cursor` | string | query |  | `nextCursor` from the previous page. Leave it out for the first page. |
| `limit` | integer | query |  | Page size, from 1 to 200. Defaults to 50. 1–200. |

#### Response

Returns `200 OK` as `application/json`. A page of messages with the run's state.

Response schema: `TaskRunMessageList`.

```json
{
  "data": [
    {
      "id": "msg_7Rk2Wq9TdN4vLb3X",
      "role": "assistant",
      "branchable": false,
      "parts": [
        {
          "type": "text",
          "text": "Yesterday had 14 open cases. Two are overdue: a refund request and a login issue."
        }
      ]
    }
  ],
  "nextCursor": null,
  "latestCursor": "eyJzZXEiOjEyfQ",
  "status": "succeeded",
  "error": null,
  "finishedAt": "2026-07-10T10:03:00.000Z"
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
curl "$BLAZING_AGENTS_BASE_URL/v1/tasks/tk_1234567890ABCDEF/runs/tr_1234567890ABCDEF/messages" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

### POST /v1/tasks/:taskId/runs/:runId/cancel [#cancel-task-run]

Cancel a task run.

Asks a queued or running task run to stop. A queued run ends before it starts; a running run stops shortly after, not immediately. Poll the run for its `canceled` status. You get `204` whenever the task exists, even if the run is missing or has already finished, so the response never reveals which runs exist.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `taskId` | string | path | required | ID of the task. |
| `runId` | string | path | required | ID of the task run. |

#### Response

Returns `204 No Content`. Cancellation was requested.

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden) | The caller is not allowed to make this request |
| `404` | [`not_found`](/api-reference/protocols/errors#not_found) | The resource was not found |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --request POST "$BLAZING_AGENTS_BASE_URL/v1/tasks/tk_1234567890ABCDEF/runs/tr_1234567890ABCDEF/cancel" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

## Next [#next]

- [Tasks and schedules](/automation/tasks) to plan background work.
- [Pagination and filtering](/api-reference/protocols/pagination-and-filtering) to poll a run's transcript.

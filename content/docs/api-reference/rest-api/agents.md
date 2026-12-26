---
title: Agents
description: Create, inspect, update, disable, and extend Agents.
---

# Agents

## Overview [#overview]

An agent holds the configuration Blazing Agents uses to run a turn: its
provider and model, instructions, tools, workspace, and attachments. Use these
endpoints to create and change agents, attach MCP
servers, and turn an agent off and on again. `userId` is fixed once the agent
is created. Names are display labels and can repeat. List results use `data`
and `nextCursor`; pass the cursor with the same filters to read another page.

## Automatic context compaction [#automatic-context-compaction]

`POST` and `PUT` accept `autoCompaction` (default `true` on create) and
`compactionReserveTokens` (default `16384` on create, a nonnegative safe
integer). Leave them out of an update to keep the saved values. Agents return them. See
[context compaction](/agents/agents#automatic-context-compaction) for how
summaries work, what they cost, and what happens when they fail.

## Thinking configuration [#thinking-configuration]

`POST` and `PUT` accept `thinkingLevel: string | null`. It defaults to `null`
on create. Leave it out of an update to keep it, or send `null` to clear it. A
non-null value must be non-empty and needs a configured provider and model.
Agent responses include it. A level the model cannot be sent returns
`400 invalid_request` with `param` set to `/thinkingLevel` and the valid
choices in `details.supportedLevels`, and nothing is saved. A model whose levels
are unknown accepts any string on an `openai`, `anthropic`, `openrouter` or
`custom` provider. On a `google` or `vercel_ai_gateway` provider it takes only
`off`, `minimal`, `low`, `medium` and `high`. On the
[admin agent](/agents/agents#the-admin-agent) you can change the thinking level
along with its provider and model, but nothing else.

## Tool approval configuration [#tool-approval-configuration]

`POST` and `PUT` accept `approvalInChat` and `approvalInTasks`, each an
[ApprovalPolicy](/api-reference/protocols/objects-and-schemas#approval-policy).
Agent responses include both. Each defaults to
`{"default":"full","overrides":[]}` on create. Leave a policy out of an update
to keep it; send one to replace it, and a missing or empty `overrides` clears
the list. Neither accepts `null`. Built-in tools you name must be available.
New or changed MCP tools must be found on an MCP connection attached to the
agent in your tenant. Naming the same tool twice is invalid, and later
configuration or attachment changes must keep every rule valid. See
[policy examples and validation](/agents/tools/tool-approvals#approval-policies).

## Endpoints [#endpoints]

### GET /v1/agents/:agentId/spending-limit [#get-agent-spending-limit]

Get an agent model spending limit.

A USD allowance for model tokens, priced from the built-in model price list or the provider's reported cost. It excludes platform compute, storage, workspace and network charges. Each running turn may finish one model request past the limit. A request whose cost is unknown when it ends, such as a response with no reported cost, a stopped stream or a failed request the provider still charged, counts only once its usage is looked up after the turn, so each such request can also go past the limit. While a limit applies, models without a price are refused, and a turn stops when a response has no reported cost. Resets happen at midnight UTC on the schedule anchored to resetStartDate; a future date applies the limit at once until then. Saving takes effect immediately and keeps the spending already counted in the current period. Requires a tenant API key; a user-scoped request gets forbidden.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. A tenant operation: it refuses an [end-user scope](/api-reference/rest-api/authentication#end-user-scope) with `403 forbidden`.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |

#### Response

Returns `200 OK` as `application/json`. Model spending configuration and current UTC period.

Response schema: `ModelSpendingLimitStatus`.

```json
{
  "spendingLimit": null,
  "period": null,
  "nextResetAt": null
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
curl "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/spending-limit" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

### PUT /v1/agents/:agentId/spending-limit [#update-agent-spending-limit]

Set an agent model spending limit.

A USD allowance for model tokens, priced from the built-in model price list or the provider's reported cost. It excludes platform compute, storage, workspace and network charges. Each running turn may finish one model request past the limit. A request whose cost is unknown when it ends, such as a response with no reported cost, a stopped stream or a failed request the provider still charged, counts only once its usage is looked up after the turn, so each such request can also go past the limit. While a limit applies, models without a price are refused, and a turn stops when a response has no reported cost. Resets happen at midnight UTC on the schedule anchored to resetStartDate; a future date applies the limit at once until then. Saving takes effect immediately and keeps the spending already counted in the current period. Requires a tenant API key; a user-scoped request gets forbidden.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication) and a JSON body. Needs a full [API key](/api-reference/rest-api/authentication#access-levels); a read-only key gets `403 insufficient_scope`. A tenant operation: it refuses an [end-user scope](/api-reference/rest-api/authentication#end-user-scope) with `403 forbidden`.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `spendingLimit` | object \| null | body | required | Model-only USD allowance and UTC reset schedule. Set null to disable the limit. |
| `spendingLimit.amountUsd` | number | body | required | More than 0, up to 1000000000. |
| `spendingLimit.resetStartDate` | string | body | required | A `YYYY-MM-DD` date. |
| `spendingLimit.resetInterval` | string | body | required | One of `daily`, `weekly`, `biweekly`, `monthly`. |

#### Response

Returns `200 OK` as `application/json`. Model spending configuration and current UTC period.

Response schema: `ModelSpendingLimitStatus`.

```json
{
  "spendingLimit": null,
  "period": null,
  "nextResetAt": null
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
| `413` | [`invalid_request`](/api-reference/protocols/errors#invalid_request) | The request body is too large |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --request PUT "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/spending-limit" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{"spendingLimit":{"amountUsd":10,"resetStartDate":"2026-10-01","resetInterval":"monthly"}}'
```

### GET /v1/agents [#list-agents]

List agents.

Lists your agents, newest first. Filter by end user or by workspace. Pass `nextCursor` as `cursor` for older agents.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `userId` | string | query |  | Return only agents for this end user. Send an empty string for tenant-level agents, or leave it out for all agents. |
| `workspaceId` | string | query |  | Return only agents that use this workspace. |
| `cursor` | string | query |  | `nextCursor` from the previous page. |
| `limit` | integer | query |  | Maximum number of agents to return. 1–100. Defaults to `50`. |

#### Response

Returns `200 OK` as `application/json`. The tenant's agents.

Response schema: `AgentList`.

```json
{
  "data": [
    {
      "approvalInChat": {
        "default": "full",
        "overrides": []
      },
      "approvalInTasks": {
        "default": "full",
        "overrides": []
      },
      "id": "ag_4kP9sT2vXq7LmN3a",
      "tenantId": "ten_8Hq2Zr5WcY1bJt6D",
      "name": "Support Agent",
      "model": "openai/gpt-6-luna",
      "thinkingLevel": null,
      "providerId": "prv_7Tn4Kd9QwE2sLx5R",
      "autoApprovalModel": null,
      "workspaceId": "ws_3Vb8Ny6HpU1cGf4M",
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
      "userId": "",
      "metadata": {
        "team": "support"
      },
      "mcpConnectionIds": [],
      "avatarUrl": null,
      "createdAt": "2026-07-10T10:00:00.000Z",
      "updatedAt": "2026-07-10T10:00:00.000Z",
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
| `404` | [`not_found`](/api-reference/protocols/errors#not_found) | The resource was not found |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl "$BLAZING_AGENTS_BASE_URL/v1/agents" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

### POST /v1/agents [#create-agent]

Create an agent.

Creates an agent. `providerId` and `model` go together: send both to give the agent a model, or leave both out. Leave out `workspaceId` to create a new workspace for the agent.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication) and a JSON body. Needs a full [API key](/api-reference/rest-api/authentication#access-levels); a read-only key gets `403 insufficient_scope`. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `workspaceTier` | string | body |  | Tier for a new Workspace. Defaults to Core. Cannot be combined with workspaceId. One of `core`, `plus`. |
| `approvalInChat` | object | body |  | Which tool calls need approval in sessions and stateless generation. Defaults to `{"default":"full","overrides":[]}`. |
| `approvalInChat.default` | string | body | required | One of `full`, `deny`, `manual`, `auto`. |
| `approvalInChat.overrides` | object[] | body |  | Defaults to `[]`. |
| `approvalInChat.overrides[].tool` | object | body | required |  |
| `approvalInChat.overrides[].tool.type` | string | body | required |  |
| `approvalInChat.overrides[].tool.name` | string | body | required | Only when `approvalInChat.overrides[].tool.type` is `builtin`. One of `read`, `write`, `edit`, `grep`, `glob`, `bash`, `publish_artifacts`, `write_todos`, `save_memory`, `get_memory`, `search_memories`, `update_memory`, `delete_memory`, `web_search`, `web_fetch`, `activate_skill`. |
| `approvalInChat.overrides[].tool.name` | string | body | required | Only when `approvalInChat.overrides[].tool.type` is `mcp`. |
| `approvalInChat.overrides[].tool.connectionId` | string | body | required | Only when `approvalInChat.overrides[].tool.type` is `mcp`. `mcp_…` ID. |
| `approvalInChat.overrides[].decision` | string | body | required | One of `full`, `deny`, `manual`, `auto`. |
| `approvalInTasks` | object | body |  | Which tool calls need approval in task runs. Defaults to `{"default":"full","overrides":[]}`. |
| `approvalInTasks.default` | string | body | required | One of `full`, `deny`, `manual`, `auto`. |
| `approvalInTasks.overrides` | object[] | body |  | Defaults to `[]`. |
| `approvalInTasks.overrides[].tool` | object | body | required |  |
| `approvalInTasks.overrides[].tool.type` | string | body | required |  |
| `approvalInTasks.overrides[].tool.name` | string | body | required | Only when `approvalInTasks.overrides[].tool.type` is `builtin`. One of `read`, `write`, `edit`, `grep`, `glob`, `bash`, `publish_artifacts`, `write_todos`, `save_memory`, `get_memory`, `search_memories`, `update_memory`, `delete_memory`, `web_search`, `web_fetch`, `activate_skill`. |
| `approvalInTasks.overrides[].tool.name` | string | body | required | Only when `approvalInTasks.overrides[].tool.type` is `mcp`. |
| `approvalInTasks.overrides[].tool.connectionId` | string | body | required | Only when `approvalInTasks.overrides[].tool.type` is `mcp`. `mcp_…` ID. |
| `approvalInTasks.overrides[].decision` | string | body | required | One of `full`, `deny`, `manual`, `auto`. |
| `name` | string | body | required | Display name. 1–80 characters. |
| `model` | string \| null | body |  | The provider's own model ID, such as `openai/gpt-6-luna`. Send it together with `providerId`. Defaults to `null`. |
| `thinkingLevel` | string \| null | body |  | How much reasoning to request from the model, such as `high`. Needs a provider and model, and must be a level the model supports. Defaults to `null`. |
| `providerId` | string \| null | body |  | ID of the provider whose key runs the model. Send it together with `model`. Defaults to `null`. |
| `autoApprovalModel` | string \| null | body |  | Model ID, on the agent's provider, that reviews tool calls whose approval is `auto`. `null` uses the agent's model. Needs a provider and model. Changing `providerId` without sending this sets it to `null`. Defaults to `null`. |
| `workspaceId` | string | body |  | ID of the workspace the agent reads and writes files in. Leave it out to create a new workspace for the agent, or send an existing one to share it. |
| `autoCompaction` | boolean | body |  | Summarize older context automatically when a conversation nears the model's context limit. Defaults to `true`. |
| `compactionReserveTokens` | integer | body |  | Tokens to keep free for the model's reply when deciding whether to compact. Minimum 0. Defaults to `16384`. |
| `memoryInjectionEnabled` | boolean | body |  | Add the agent's saved memories to every turn automatically. Defaults to `false`. |
| `tools` | string[] | body |  | Built-in tools the agent can use. Each tool is enabled individually and is off until listed. File tools such as `read` and `bash` run in the attached workspace. Defaults to `[]`. |
| `instructions` | string | body |  | Instructions the agent follows on every turn. Up to 3000 characters. Defaults to `""`. |
| `userId` | string | body |  | Your end user's ID, used for attribution. An empty string means a tenant-level agent. It cannot change after creation. Defaults to `""`. |
| `metadata` | object | body |  | Your own key-value data, returned unchanged. At most 128 KiB as JSON. Defaults to `{}`. |
| `mcpConnectionIds` | string[] | body |  | IDs of the MCP connections attached to the agent. Up to 10 items. Defaults to `[]`. |

#### Response

Returns `201 Created` as `application/json`. The created agent.

Response schema: `Agent`.

```json
{
  "approvalInChat": {
    "default": "full",
    "overrides": []
  },
  "approvalInTasks": {
    "default": "full",
    "overrides": []
  },
  "id": "ag_4kP9sT2vXq7LmN3a",
  "tenantId": "ten_8Hq2Zr5WcY1bJt6D",
  "name": "Support Agent",
  "model": "openai/gpt-6-luna",
  "thinkingLevel": null,
  "providerId": "prv_7Tn4Kd9QwE2sLx5R",
  "autoApprovalModel": null,
  "workspaceId": "ws_3Vb8Ny6HpU1cGf4M",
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
  "userId": "",
  "metadata": {
    "team": "support"
  },
  "mcpConnectionIds": [],
  "avatarUrl": null,
  "createdAt": "2026-07-10T10:00:00.000Z",
  "updatedAt": "2026-07-10T10:00:00.000Z",
  "status": "active"
}
```

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed), [`agent_mcp_connections_invalid`](/api-reference/protocols/errors#agent_mcp_connections_invalid), [`mcp_connection_discovery_failed`](/api-reference/protocols/errors#mcp_connection_discovery_failed) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `402` | [`subscription_required`](/api-reference/protocols/errors#subscription_required) | An active subscription or usage credit is required |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden), [`insufficient_scope`](/api-reference/protocols/errors#insufficient_scope) | The caller is not allowed to make this request |
| `404` | [`provider_not_found`](/api-reference/protocols/errors#provider_not_found), [`workspace_not_found`](/api-reference/protocols/errors#workspace_not_found), [`mcp_connection_not_found`](/api-reference/protocols/errors#mcp_connection_not_found) | The resource was not found |
| `413` | [`invalid_request`](/api-reference/protocols/errors#invalid_request) | The request body is too large |
| `422` | [`model_not_found`](/api-reference/protocols/errors#model_not_found) | The request was understood but rejected |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal), [`model_validation_unavailable`](/api-reference/protocols/errors#model_validation_unavailable) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --request POST "$BLAZING_AGENTS_BASE_URL/v1/agents" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{"name":"Support Agent","providerId":"prv_7Tn4Kd9QwE2sLx5R","model":"openai/gpt-6-luna","tools":["read","grep","glob","write_todos"],"instructions":"Answer billing questions clearly and briefly.","metadata":{"team":"support"}}'
```

### GET /v1/agents/:agentId/mcp-attachments [#list-agent-mcp-attachments]

List agent MCP attachments.

Lists the MCP connections attached to an agent and what the agent forwards to each one.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |

#### Response

Returns `200 OK` as `application/json`. The agent's MCP attachments.

Response schema: `McpAttachmentList`.

```json
{
  "data": [
    {
      "mcpConnectionId": "mcp_2Rk7Wm4XsQ9dHv1B",
      "forwardUserId": true,
      "forwardedMetadataKeys": [
        "plan"
      ],
      "createdAt": "2026-07-10T10:00:00.000Z",
      "updatedAt": "2026-07-10T10:05:00.000Z"
    }
  ]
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
curl "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/mcp-attachments" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

### PATCH /v1/agents/:agentId/mcp-attachments/:mcpConnectionId [#update-agent-mcp-attachment]

Update an agent MCP attachment.

Changes what an agent forwards to one of its attached MCP connections. Send at least one field.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication) and a JSON body. Needs a full [API key](/api-reference/rest-api/authentication#access-levels); a read-only key gets `403 insufficient_scope`. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `mcpConnectionId` | string | path | required | ID of an MCP connection attached to the agent. |
| `forwardUserId` | boolean | body |  | Send the session's `userId` to the MCP server with every tool call. |
| `forwardedMetadataKeys` | string[] | body |  | Session metadata keys whose values are sent to the MCP server with every tool call. Replaces the current list. Up to 32 items. |

#### Response

Returns `200 OK` as `application/json`. The updated MCP attachment.

Response schema: `McpAttachment`.

```json
{
  "mcpConnectionId": "mcp_2Rk7Wm4XsQ9dHv1B",
  "forwardUserId": true,
  "forwardedMetadataKeys": [
    "plan"
  ],
  "createdAt": "2026-07-10T10:00:00.000Z",
  "updatedAt": "2026-07-10T10:05:00.000Z"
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
| `413` | [`invalid_request`](/api-reference/protocols/errors#invalid_request) | The request body is too large |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --request PATCH "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/mcp-attachments/mcp_1234567890ABCDEF" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{"forwardUserId":true,"forwardedMetadataKeys":["plan"]}'
```

### GET /v1/agents/:agentId [#get-agent]

Get an agent.

Returns an agent's current configuration, including a short-lived `avatarUrl` when the agent has an avatar.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). A read-only or full [API key](/api-reference/rest-api/authentication#access-levels) can call it. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |

#### Response

Returns `200 OK` as `application/json`. The agent.

Response schema: `Agent`.

```json
{
  "approvalInChat": {
    "default": "full",
    "overrides": []
  },
  "approvalInTasks": {
    "default": "full",
    "overrides": []
  },
  "id": "ag_4kP9sT2vXq7LmN3a",
  "tenantId": "ten_8Hq2Zr5WcY1bJt6D",
  "name": "Support Agent",
  "model": "openai/gpt-6-luna",
  "thinkingLevel": null,
  "providerId": "prv_7Tn4Kd9QwE2sLx5R",
  "autoApprovalModel": null,
  "workspaceId": "ws_3Vb8Ny6HpU1cGf4M",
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
  "userId": "",
  "metadata": {
    "team": "support"
  },
  "mcpConnectionIds": [],
  "avatarUrl": null,
  "createdAt": "2026-07-10T10:00:00.000Z",
  "updatedAt": "2026-07-10T10:00:00.000Z",
  "status": "active"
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
curl "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

### PATCH /v1/agents/:agentId [#update-agent]

Update an agent.

Updates the current agent configuration. New sessions and future task runs use these settings; existing sessions and queued runs keep their saved configuration. Send at least one field. Fields you leave out keep their values, and arrays replace the current list. Changing `providerId` requires `model` in the same request, and sending both as `null` clears them. On the platform-managed agent, only `providerId`, `model`, and `thinkingLevel` can change.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication) and a JSON body. Needs a full [API key](/api-reference/rest-api/authentication#access-levels); a read-only key gets `403 insufficient_scope`. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `approvalInChat` | object | body |  | Which tool calls need approval in sessions and stateless generation. |
| `approvalInChat.default` | string | body | required | One of `full`, `deny`, `manual`, `auto`. |
| `approvalInChat.overrides` | object[] | body |  | Defaults to `[]`. |
| `approvalInChat.overrides[].tool` | object | body | required |  |
| `approvalInChat.overrides[].tool.type` | string | body | required |  |
| `approvalInChat.overrides[].tool.name` | string | body | required | Only when `approvalInChat.overrides[].tool.type` is `builtin`. One of `read`, `write`, `edit`, `grep`, `glob`, `bash`, `publish_artifacts`, `write_todos`, `save_memory`, `get_memory`, `search_memories`, `update_memory`, `delete_memory`, `web_search`, `web_fetch`, `activate_skill`. |
| `approvalInChat.overrides[].tool.name` | string | body | required | Only when `approvalInChat.overrides[].tool.type` is `mcp`. |
| `approvalInChat.overrides[].tool.connectionId` | string | body | required | Only when `approvalInChat.overrides[].tool.type` is `mcp`. `mcp_…` ID. |
| `approvalInChat.overrides[].decision` | string | body | required | One of `full`, `deny`, `manual`, `auto`. |
| `approvalInTasks` | object | body |  | Which tool calls need approval in task runs. |
| `approvalInTasks.default` | string | body | required | One of `full`, `deny`, `manual`, `auto`. |
| `approvalInTasks.overrides` | object[] | body |  | Defaults to `[]`. |
| `approvalInTasks.overrides[].tool` | object | body | required |  |
| `approvalInTasks.overrides[].tool.type` | string | body | required |  |
| `approvalInTasks.overrides[].tool.name` | string | body | required | Only when `approvalInTasks.overrides[].tool.type` is `builtin`. One of `read`, `write`, `edit`, `grep`, `glob`, `bash`, `publish_artifacts`, `write_todos`, `save_memory`, `get_memory`, `search_memories`, `update_memory`, `delete_memory`, `web_search`, `web_fetch`, `activate_skill`. |
| `approvalInTasks.overrides[].tool.name` | string | body | required | Only when `approvalInTasks.overrides[].tool.type` is `mcp`. |
| `approvalInTasks.overrides[].tool.connectionId` | string | body | required | Only when `approvalInTasks.overrides[].tool.type` is `mcp`. `mcp_…` ID. |
| `approvalInTasks.overrides[].decision` | string | body | required | One of `full`, `deny`, `manual`, `auto`. |
| `name` | string | body |  | Display name. 1–80 characters. |
| `model` | string \| null | body |  | The provider's own model ID, such as `openai/gpt-6-luna`. Send it together with `providerId`. |
| `thinkingLevel` | string \| null | body |  | How much reasoning to request from the model, such as `high`. Needs a provider and model, and must be a level the model supports. |
| `providerId` | string \| null | body |  | ID of the provider whose key runs the model. Send it together with `model`. |
| `autoApprovalModel` | string \| null | body |  | Model ID, on the agent's provider, that reviews tool calls whose approval is `auto`. `null` uses the agent's model. Needs a provider and model. Changing `providerId` without sending this sets it to `null`. |
| `workspaceId` | string | body |  | ID of the workspace the agent reads and writes files in. |
| `autoCompaction` | boolean | body |  | Summarize older context automatically when a conversation nears the model's context limit. |
| `compactionReserveTokens` | integer | body |  | Tokens to keep free for the model's reply when deciding whether to compact. Minimum 0. |
| `memoryInjectionEnabled` | boolean | body |  | Add the agent's saved memories to every turn automatically. |
| `tools` | string[] | body |  | Built-in tools the agent can use. Each tool is enabled individually and is off until listed. File tools such as `read` and `bash` run in the attached workspace. |
| `instructions` | string | body |  | Instructions the agent follows on every turn. Up to 3000 characters. |
| `metadata` | object | body |  | Your own key-value data, returned unchanged. At most 128 KiB as JSON. |
| `mcpConnectionIds` | string[] | body |  | IDs of the MCP connections attached to the agent. Up to 10 items. |

#### Response

Returns `200 OK` as `application/json`. The updated agent.

Response schema: `Agent`.

```json
{
  "approvalInChat": {
    "default": "full",
    "overrides": []
  },
  "approvalInTasks": {
    "default": "full",
    "overrides": []
  },
  "id": "ag_4kP9sT2vXq7LmN3a",
  "tenantId": "ten_8Hq2Zr5WcY1bJt6D",
  "name": "Support Agent",
  "model": "openai/gpt-6-luna",
  "thinkingLevel": null,
  "providerId": "prv_7Tn4Kd9QwE2sLx5R",
  "autoApprovalModel": null,
  "workspaceId": "ws_3Vb8Ny6HpU1cGf4M",
  "autoCompaction": true,
  "compactionReserveTokens": 16384,
  "memoryInjectionEnabled": false,
  "tools": [
    "read",
    "grep",
    "glob",
    "web_search"
  ],
  "instructions": "Answer billing and refund questions clearly and briefly.",
  "userId": "",
  "metadata": {
    "team": "support"
  },
  "mcpConnectionIds": [],
  "avatarUrl": null,
  "createdAt": "2026-07-10T10:00:00.000Z",
  "updatedAt": "2026-07-10T10:15:00.000Z",
  "status": "active"
}
```

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed), [`agent_mcp_connections_invalid`](/api-reference/protocols/errors#agent_mcp_connections_invalid), [`mcp_connection_discovery_failed`](/api-reference/protocols/errors#mcp_connection_discovery_failed) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `402` | [`subscription_required`](/api-reference/protocols/errors#subscription_required) | An active subscription or usage credit is required |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden), [`insufficient_scope`](/api-reference/protocols/errors#insufficient_scope) | The caller is not allowed to make this request |
| `404` | [`not_found`](/api-reference/protocols/errors#not_found), [`provider_not_found`](/api-reference/protocols/errors#provider_not_found), [`workspace_not_found`](/api-reference/protocols/errors#workspace_not_found), [`mcp_connection_not_found`](/api-reference/protocols/errors#mcp_connection_not_found) | The resource was not found |
| `409` | [`admin_agent_managed`](/api-reference/protocols/errors#admin_agent_managed) | The request conflicts with the resource's current state |
| `413` | [`invalid_request`](/api-reference/protocols/errors#invalid_request) | The request body is too large |
| `422` | [`model_not_found`](/api-reference/protocols/errors#model_not_found) | The request was understood but rejected |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal), [`model_validation_unavailable`](/api-reference/protocols/errors#model_validation_unavailable) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --request PATCH "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{"instructions":"Answer billing and refund questions clearly and briefly.","tools":["read","grep","glob","web_search"]}'
```

### DELETE /v1/agents/:agentId [#delete-agent]

Delete an agent.

Permanently deletes an agent. Its workspace is kept. Set `deleteArtifacts` to choose whether its artifacts are deleted too. The platform-managed agent cannot be deleted. An agent cannot be deleted while it has a running turn or a queued or running task run: the call returns `409 agent_busy`, so stop that work or wait for it to finish, then delete again. Once the call returns, agent reads no longer find the agent, and new turns and task runs for it fail with `409 agent_deleting`. Its sessions and their history, and its artifacts when `deleteArtifacts` is `true`, are deleted in the background: within seconds for most agents, and within minutes for an agent with thousands of sessions. The deletion finishes without another call.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). Needs a full [API key](/api-reference/rest-api/authentication#access-levels); a read-only key gets `403 insufficient_scope`. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `deleteArtifacts` | string | query | required | `true` also deletes the agent's artifacts; `false` keeps them. One of `true`, `false`. |

#### Response

Returns `204 No Content`. The agent was deleted; its sessions are deleted in the background.

#### Errors

| Status | Codes | Description |
| --- | --- | --- |
| `400` | [`invalid_request`](/api-reference/protocols/errors#invalid_request), [`validation_failed`](/api-reference/protocols/errors#validation_failed) | The request is invalid |
| `401` | [`unauthorized`](/api-reference/protocols/errors#unauthorized) | The credential is missing or invalid |
| `402` | [`subscription_required`](/api-reference/protocols/errors#subscription_required) | An active subscription or usage credit is required |
| `403` | [`forbidden`](/api-reference/protocols/errors#forbidden), [`insufficient_scope`](/api-reference/protocols/errors#insufficient_scope) | The caller is not allowed to make this request |
| `404` | [`not_found`](/api-reference/protocols/errors#not_found) | The resource was not found |
| `409` | [`admin_agent_managed`](/api-reference/protocols/errors#admin_agent_managed), [`agent_busy`](/api-reference/protocols/errors#agent_busy) | The request conflicts with the resource's current state |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --request DELETE "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF?deleteArtifacts=false" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

### POST /v1/agents/:agentId/disable [#disable-agent]

Disable an agent.

Turns an agent off. New turns for a disabled agent fail with `agent_disabled` until you enable it again. The platform-managed agent cannot be disabled.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). Needs a full [API key](/api-reference/rest-api/authentication#access-levels); a read-only key gets `403 insufficient_scope`. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |

#### Response

Returns `200 OK` as `application/json`. The updated agent.

Response schema: `Agent`.

```json
{
  "approvalInChat": {
    "default": "full",
    "overrides": []
  },
  "approvalInTasks": {
    "default": "full",
    "overrides": []
  },
  "id": "ag_4kP9sT2vXq7LmN3a",
  "tenantId": "ten_8Hq2Zr5WcY1bJt6D",
  "name": "Support Agent",
  "model": "openai/gpt-6-luna",
  "thinkingLevel": null,
  "providerId": "prv_7Tn4Kd9QwE2sLx5R",
  "autoApprovalModel": null,
  "workspaceId": "ws_3Vb8Ny6HpU1cGf4M",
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
  "userId": "",
  "metadata": {
    "team": "support"
  },
  "mcpConnectionIds": [],
  "avatarUrl": null,
  "createdAt": "2026-07-10T10:00:00.000Z",
  "updatedAt": "2026-07-10T10:00:00.000Z",
  "status": "disabled"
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
| `409` | [`admin_agent_managed`](/api-reference/protocols/errors#admin_agent_managed) | The request conflicts with the resource's current state |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --request POST "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/disable" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

### POST /v1/agents/:agentId/enable [#enable-agent]

Enable an agent.

Turns a disabled agent back on.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). Needs a full [API key](/api-reference/rest-api/authentication#access-levels); a read-only key gets `403 insufficient_scope`. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |

#### Response

Returns `200 OK` as `application/json`. The updated agent.

Response schema: `Agent`.

```json
{
  "approvalInChat": {
    "default": "full",
    "overrides": []
  },
  "approvalInTasks": {
    "default": "full",
    "overrides": []
  },
  "id": "ag_4kP9sT2vXq7LmN3a",
  "tenantId": "ten_8Hq2Zr5WcY1bJt6D",
  "name": "Support Agent",
  "model": "openai/gpt-6-luna",
  "thinkingLevel": null,
  "providerId": "prv_7Tn4Kd9QwE2sLx5R",
  "autoApprovalModel": null,
  "workspaceId": "ws_3Vb8Ny6HpU1cGf4M",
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
  "userId": "",
  "metadata": {
    "team": "support"
  },
  "mcpConnectionIds": [],
  "avatarUrl": null,
  "createdAt": "2026-07-10T10:00:00.000Z",
  "updatedAt": "2026-07-10T10:00:00.000Z",
  "status": "active"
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
| `409` | [`admin_agent_managed`](/api-reference/protocols/errors#admin_agent_managed) | The request conflicts with the resource's current state |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --request POST "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/enable" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

### POST /v1/agents/:agentId/avatar [#upload-agent-avatar]

Upload an agent avatar.

Sets the agent's avatar, replacing any current one. Send the image as the `file` field of a multipart form. The platform-managed agent's avatar cannot change.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication) and a multipart form body. Needs a full [API key](/api-reference/rest-api/authentication#access-levels); a read-only key gets `403 insufficient_scope`. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |
| `file` | file | form | required | PNG, JPEG, or WebP image of 512 KiB or smaller. Its file extension must match its type. |

#### Response

Returns `200 OK` as `application/json`. The updated agent.

Response schema: `Agent`.

```json
{
  "approvalInChat": {
    "default": "full",
    "overrides": []
  },
  "approvalInTasks": {
    "default": "full",
    "overrides": []
  },
  "id": "ag_4kP9sT2vXq7LmN3a",
  "tenantId": "ten_8Hq2Zr5WcY1bJt6D",
  "name": "Support Agent",
  "model": "openai/gpt-6-luna",
  "thinkingLevel": null,
  "providerId": "prv_7Tn4Kd9QwE2sLx5R",
  "autoApprovalModel": null,
  "workspaceId": "ws_3Vb8Ny6HpU1cGf4M",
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
  "userId": "",
  "metadata": {
    "team": "support"
  },
  "mcpConnectionIds": [],
  "avatarUrl": "https://files.example.com/avatars/ag_4kP9sT2vXq7LmN3a.webp",
  "createdAt": "2026-07-10T10:00:00.000Z",
  "updatedAt": "2026-07-10T10:00:00.000Z",
  "status": "active"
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
| `409` | [`admin_agent_managed`](/api-reference/protocols/errors#admin_agent_managed) | The request conflicts with the resource's current state |
| `413` | [`invalid_request`](/api-reference/protocols/errors#invalid_request) | The request body is too large |
| `415` | [`invalid_request`](/api-reference/protocols/errors#invalid_request) | The request body has an unsupported media type |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --request POST "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/avatar" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY" \
  --form "file=@./file"
```

### DELETE /v1/agents/:agentId/avatar [#delete-agent-avatar]

Delete an agent avatar.

Removes the agent's avatar and returns the updated agent. The platform-managed agent's avatar cannot change.

#### Request

Requires [bearer authentication](/api-reference/rest-api/authentication). Needs a full [API key](/api-reference/rest-api/authentication#access-levels); a read-only key gets `403 insufficient_scope`. Accepts an [end-user scope](/api-reference/rest-api/authentication#end-user-scope), which limits the request to that end user's records.

| Field | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| `agentId` | string | path | required | ID of the agent. |

#### Response

Returns `200 OK` as `application/json`. The updated agent.

Response schema: `Agent`.

```json
{
  "approvalInChat": {
    "default": "full",
    "overrides": []
  },
  "approvalInTasks": {
    "default": "full",
    "overrides": []
  },
  "id": "ag_4kP9sT2vXq7LmN3a",
  "tenantId": "ten_8Hq2Zr5WcY1bJt6D",
  "name": "Support Agent",
  "model": "openai/gpt-6-luna",
  "thinkingLevel": null,
  "providerId": "prv_7Tn4Kd9QwE2sLx5R",
  "autoApprovalModel": null,
  "workspaceId": "ws_3Vb8Ny6HpU1cGf4M",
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
  "userId": "",
  "metadata": {
    "team": "support"
  },
  "mcpConnectionIds": [],
  "avatarUrl": null,
  "createdAt": "2026-07-10T10:00:00.000Z",
  "updatedAt": "2026-07-10T10:00:00.000Z",
  "status": "active"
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
| `409` | [`admin_agent_managed`](/api-reference/protocols/errors#admin_agent_managed) | The request conflicts with the resource's current state |
| `429` | [`rate_limited`](/api-reference/protocols/errors#rate_limited) | Too many requests |
| `500` | [`internal`](/api-reference/protocols/errors#internal) | The request failed on our side |
| `502` | [`internal`](/api-reference/protocols/errors#internal) | An upstream service failed |
| `503` | [`service_unavailable`](/api-reference/protocols/errors#service_unavailable), [`internal`](/api-reference/protocols/errors#internal) | The service is temporarily unavailable |

See [REST errors](/api-reference/protocols/errors) for the error envelope and shared codes.

#### cURL

```bash
curl --request DELETE "$BLAZING_AGENTS_BASE_URL/v1/agents/ag_1234567890ABCDEF/avatar" \
  --header "Authorization: Bearer $BLAZING_AGENTS_API_KEY"
```

## Next [#next]

- [Agents](/agents/agents) to decide what each setting does.
- [Configuration snapshots and lifecycle](/agents/configuration-snapshots) to inspect saved settings.
- [Sessions API](/api-reference/rest-api/sessions) to start a conversation with the agent.

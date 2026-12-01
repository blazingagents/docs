---
title: Errors
description: Look up any error code to see what happened and how to fix it, and handle errors from REST, the SDKs, and streams.
---

# Errors

Every failed request gives you an HTTP status and a stable `code` you can
branch on, plus a readable `message` for logs. Codes never change meaning;
messages can. Find your code below to see what happened and what to do, or read
on to handle errors in your client.

## Find a code [#find-a-code]

Each code links to its own entry. You can link straight to one, for example
`/api-reference/protocols/errors#session_busy`.

<!-- error-index:start -->

| Area | Codes |
| --- | --- |
| [Auth and access](#auth-and-access) | [`unauthorized`](#unauthorized), [`forbidden`](#forbidden), [`insufficient_scope`](#insufficient_scope), [`api_key_limit_reached`](#api_key_limit_reached), [`tenant_deleting`](#tenant_deleting), [`tenant_deletion_in_progress`](#tenant_deletion_in_progress), [`tenant_deletion_not_ready`](#tenant_deletion_not_ready), [`tenant_not_deleting`](#tenant_not_deleting) |
| [Requests and validation](#requests-and-validation) | [`invalid_request`](#invalid_request), [`idempotency_conflict`](#idempotency_conflict), [`validation_failed`](#validation_failed), [`not_found`](#not_found), [`invalid_cursor`](#invalid_cursor) |
| [Agents and providers](#agents-and-providers) | [`agent_disabled`](#agent_disabled), [`admin_agent_managed`](#admin_agent_managed), [`agent_busy`](#agent_busy), [`agent_deleting`](#agent_deleting), [`provider_required`](#provider_required), [`provider_in_use`](#provider_in_use), [`provider_historical_use`](#provider_historical_use), [`provider_limit_reached`](#provider_limit_reached), [`provider_name_conflict`](#provider_name_conflict), [`provider_not_found`](#provider_not_found), [`model_discovery_unsupported`](#model_discovery_unsupported), [`model_not_found`](#model_not_found), [`model_validation_unavailable`](#model_validation_unavailable), [`prompt_variable_missing`](#prompt_variable_missing), [`prompt_variable_unknown`](#prompt_variable_unknown) |
| [Sessions and turns](#sessions-and-turns) | [`session_busy`](#session_busy), [`session_turn_unresponsive`](#session_turn_unresponsive), [`function_call_conflict`](#function_call_conflict), [`session_version_mismatch`](#session_version_mismatch), [`input_idempotency_conflict`](#input_idempotency_conflict), [`steer_not_available`](#steer_not_available), [`message_id_conflict`](#message_id_conflict), [`message_not_found`](#message_not_found), [`tool_approval_continuation_settled`](#tool_approval_continuation_settled), [`tool_approval_decision_conflict`](#tool_approval_decision_conflict), [`tool_approval_outdated`](#tool_approval_outdated), [`session_fork_unavailable`](#session_fork_unavailable), [`session_fork_deleted`](#session_fork_deleted), [`session_history_too_large`](#session_history_too_large) |
| [Tools and MCP](#tools-and-mcp) | [`mcp_connection_not_found`](#mcp_connection_not_found), [`agent_mcp_connections_invalid`](#agent_mcp_connections_invalid), [`mcp_connection_limit_reached`](#mcp_connection_limit_reached), [`mcp_connection_name_conflict`](#mcp_connection_name_conflict), [`mcp_connection_stale_credential_version`](#mcp_connection_stale_credential_version), [`mcp_connection_invalid`](#mcp_connection_invalid), [`mcp_connection_authentication_failed`](#mcp_connection_authentication_failed), [`mcp_connection_in_use`](#mcp_connection_in_use), [`mcp_connection_unreachable`](#mcp_connection_unreachable), [`mcp_connection_discovery_failed`](#mcp_connection_discovery_failed), [`mcp_connection_needs_auth`](#mcp_connection_needs_auth), [`skill_invalid_archive`](#skill_invalid_archive), [`skill_invalid_markdown`](#skill_invalid_markdown), [`skill_limit_reached`](#skill_limit_reached), [`skill_name_conflict`](#skill_name_conflict), [`skill_too_many_files`](#skill_too_many_files), [`skill_uncompressed_too_large`](#skill_uncompressed_too_large), [`chat_webhook_conflict`](#chat_webhook_conflict), [`chat_webhook_registration_failed`](#chat_webhook_registration_failed) |
| [Tasks](#tasks) | [`task_active_run_exists`](#task_active_run_exists) |
| [Plan and billing](#plan-and-billing) | [`rate_limited`](#rate_limited), [`subscription_required`](#subscription_required), [`usage_credit_required`](#usage_credit_required), [`subscription_already_paid`](#subscription_already_paid), [`subscription_not_cancelled`](#subscription_not_cancelled), [`merchant_connection_in_use`](#merchant_connection_in_use), [`merchant_credential_invalid`](#merchant_credential_invalid), [`merchant_provider_unavailable`](#merchant_provider_unavailable), [`merchant_customer_not_found`](#merchant_customer_not_found), [`merchant_account_mismatch`](#merchant_account_mismatch), [`merchant_event_state_conflict`](#merchant_event_state_conflict), [`merchant_customer_unmapped`](#merchant_customer_unmapped), [`merchant_subscription_required`](#merchant_subscription_required), [`merchant_balance_required`](#merchant_balance_required), [`merchant_eligibility_unavailable`](#merchant_eligibility_unavailable), [`model_spending_limit_exceeded`](#model_spending_limit_exceeded) |
| [Workspaces and artifacts](#workspaces-and-artifacts) | [`workspace_not_found`](#workspace_not_found), [`workspace_in_use`](#workspace_in_use), [`workspace_busy`](#workspace_busy), [`artifact_session_cap_reached`](#artifact_session_cap_reached) |
| [Service](#service) | [`internal`](#internal), [`service_unavailable`](#service_unavailable) |

<!-- error-index:end -->

## Error response [#error-response]

A request that fails before any streaming starts returns a non-2xx status and
this JSON body:

```json
{
  "error": {
    "code": "not_found",
    "message": "Not found"
  }
}
```

`code` and `message` are always present. `param` is a JSON Pointer to the
request value at fault, when there is one. `details` is an object whose shape
depends on the code. Fields with nothing to say are left out rather than sent
as `null` or `{}`. New fields and new codes can appear, so keep anything you do
not recognize.

For [`validation_failed`](#validation_failed), `details.issues` lists every
problem. Each issue has a string `code`, a `location` of `body`, `path`,
`query`, or `header`, a JSON Pointer `path`, and a `message`. An empty `path`
means the whole body, path, query, or header set.

A few codes add the resources you need to act on:
[`provider_in_use`](#provider_in_use) and
[`workspace_in_use`](#workspace_in_use) include `details.agentIds`, and
[`provider_historical_use`](#provider_historical_use) includes
`details.sessionIds` and `details.taskRunIds`. Details
only list your own tenant's resources, but redact any values your users
supplied before you log them.

## SDK error classes [#sdk-error-classes]

In TypeScript, every failure is a `BlazingAgentsError`. Check for it with
`BlazingAgentsError.isInstance(error)` rather than `instanceof`, which fails
when two copies of the package are installed. It exposes `code`, `status`,
`message`, `param`, `details`, `requestId`, `headers`, and `cause`. For a
response the SDK could not read, `responseBody` holds a size-limited copy for
diagnosis, and `responseBodyTruncated` says whether it was cut short.

`message` is the API's message as it is, such as
`Provider model discovery is unavailable`, so you can show it to a user.
`error.code` holds the code, such as `model_validation_unavailable`.

`error.code` has the type `BlazingAgentsErrorCode`: every code on this page,
plus five codes the SDK raises itself, plus any other string. The known codes
alone are `KnownBlazingAgentsErrorCode`. Treat the code as an open string so a
code added after you wrote your client still reaches your handler.

| Code | `status` | What happened |
| --- | ---: | --- |
| `credential_echo` | response status | A provider, MCP connection, chat connection, or merchant connection response contains a credential field. `details.field` names it, and the body is discarded. |
| `invalid_response` | response status | The response body is not a valid error or result. |
| `network_error` | `undefined` | The request failed before any response arrived, and you did not cancel it. |
| `request_aborted` | `undefined` | Your `AbortSignal` cancelled the request. |
| `stream_error` | `undefined` | A stream failed after it started, or sent something invalid. |

The SDK keeps the exact code from a valid error body, even one it does not
know, and never guesses a code from the status.

In Python, an error response raises `APIStatusError` with `code`,
`status_code`, `details`, `param`, `request_id`, `headers`, and `retry_after`.
A network failure raises `APIConnectionError` (or `APITimeoutError`), and a
failure after a stream starts raises `StreamError`. A provider, MCP connection,
chat connection, or merchant connection response that contains a credential
raises `CredentialEchoError`, without the body. All of them extend
`BlazingAgentsError`. As in TypeScript, `str(error)` for an `APIStatusError`
starts with the bracketed code, and `error.code` holds the bare code.

## Streaming boundary [#streaming-boundary]

Once a stream starts, its status and headers are already sent, so a later
failure cannot change them. A chat stream reports the failure as an AI SDK
error chunk. Completion and object results raise `stream_error` when you await
the final value. When the failure has a code, a chat stream first sends a
transient `data-ba-error` event whose `data` has the shape of this page's
`error` object, with the same `code`, `message`, and `details`. A model
spending stop sends `model_spending_limit_exceeded` with its scope, balances,
and reset time in `details`. A stream that is cut after it starts usually sends
`turn_interrupted`, which no HTTP error returns. A platform fault can also close
the stream with no event and no `data: [DONE]`, which also means the turn was
interrupted. Model and tool failures carry
no code. See [error events](/api-reference/protocols/streaming#error-events).
Relay responses built by the SDK keep the original request ID.

Each entry on this page says whether retrying the same request can succeed.
That does not make a retry safe: a request that timed out may still have taken
effect. The SDK does not retry ordinary requests, but it does retry a backend
function's claim and result submission after a network error, HTTP 408, HTTP 429,
or a 5xx, honoring `Retry-After`, without running your handler again: the claim
until the call's deadline, the result until 30 seconds after it. Retry only calls that are
safe to repeat, and wait for the `Retry-After` header when it is present. See
[decide whether to retry](/platform/limits-and-reliability#decide-whether-to-retry).

## Request correlation [#request-correlation]

Every response has an `X-Request-Id` header. It is not in the JSON body. With
the SDK, read `error.requestId` (`error.request_id` in Python), and use
`error.headers` for other response headers. Log the status, code, request ID,
and resource IDs, and include the request ID when you contact support. Never
log credentials, authorization headers, raw prompts, or tool data.

## Examples [#examples]

Branch on the codes you handle and rethrow the rest:

```typescript tab="TypeScript"
import { BlazingAgentsError } from "@blazingagents/sdk";

async function inspectTaskError() {
  try {
    await client.tasks.get({ taskId });
  } catch (error) {
    if (!BlazingAgentsError.isInstance(error)) throw error;

    console.error({
      code: error.code,
      requestId: error.requestId,
      status: error.status,
    });

    if (error.code === "model_spending_limit_exceeded") return;
    if (error.code === "request_aborted") return;
    throw error;
  }
}
```

```python tab="Python"
from blazing_agents import APIStatusError


def inspect_task_error() -> None:
    try:
        client.tasks.get(task_id)
    except APIStatusError as error:
        print(
            {
                "code": error.code,
                "request_id": error.request_id,
                "status": error.status_code,
            }
        )
        if error.code != "model_spending_limit_exceeded":
            raise
```

```rust tab="Rust"
use blazing_agents::error::{Error, ErrorCode};

async fn inspect_task_error(
    client: &blazing_agents::Client,
    task_id: &str,
) -> Result<(), Box<dyn std::error::Error + Send + Sync>> {
    match client.tasks().get(task_id).await {
        Err(Error::Api(error)) => {
            println!(
                "{}",
                serde_json::json!({
                    "code": error.code(),
                    "request_id": error.request_id(),
                    "status": error.status(),
                })
            );
            if error.code() != &ErrorCode::ModelSpendingLimitExceeded {
                return Err(error.into());
            }
            Ok(())
        }
        result => {
            result?;
            Ok(())
        }
    }
}
```

```go tab="Go"
inspectTaskError := func(taskID ba.TaskID) error {
	_, err := client.Tasks.Get(ctx, taskID)
	var apiErr *ba.APIError
	if !errors.As(err, &apiErr) {
		return err
	}
	slog.Error("task lookup failed",
		"code", apiErr.Code,
		"requestId", apiErr.Meta.RequestID,
		"status", apiErr.Status,
	)
	if apiErr.Code == ba.ErrorCodeModelSpendingLimitExceeded {
		return nil
	}
	return err
}
return inspectTaskError("tk_0123456789abcdef")
```

Await the final value to catch a failure after the response starts:

```typescript tab="TypeScript"
const result = await client.completion(input);

try {
  console.log(await result.text);
} catch (error) {
  if (BlazingAgentsError.isInstance(error) && error.code === "stream_error") {
    console.error({ code: error.code, requestId: error.requestId });
  } else {
    throw error;
  }
}
```

```python tab="Python"
from blazing_agents import StreamError

try:
    with client.completion_stream(agent_id=agent_id, prompt=prompt) as stream:
        print(stream.get_final_text())
except StreamError as error:
    print({"request_id": error.request_id})
```

```rust tab="Rust"
use blazing_agents::error::Error;

let prompt = "Summarize this.";
match client
    .completion_stream(agent_id, prompt)
    .await?
    .final_text()
    .await
{
    Ok(text) => println!("{text}"),
    Err(Error::Stream(error)) => println!(
        "{:?}",
        serde_json::json!({ "request_id": error.meta().request_id() })
    ),
    Err(error) => return Err(error.into()),
}
```

```go tab="Go"
stream, err := client.Generation.CompletionStream(ctx, agentID, ba.Text("Summarize this."), ba.GenerateParams{})
if err != nil {
	return err
}
defer stream.Close()

text, err := stream.Text()
var streamErr *ba.StreamError
switch {
case errors.As(err, &streamErr):
	slog.Error("stream failed", "requestId", streamErr.Meta.RequestID)
case err != nil:
	return err
default:
	fmt.Println(text)
}
return nil
```

<!-- error-catalog:start -->

## Auth and access [#auth-and-access]

Credentials, API keys, and your account's deletion state.

### `unauthorized` [#unauthorized]

**The request has no valid credential.**

The `Authorization` header is missing, or it holds an API key that is revoked, expired, or mistyped. A turn request with no Bearer token, or with a token that has the shape of neither an API key nor a dashboard sign-in, is refused before its body is read. Dashboard-only endpoints, such as creating API keys, checkout, and account deletion, also return this code when you call them with an API key.

HTTP `401`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Send `Authorization: Bearer <key>` with a current key from the [API keys page](https://www.blazingagents.com/app/keys).
- Check that your backend reads the key from the environment you expect and that it was copied in full.
- Call dashboard-only endpoints from the dashboard instead of with an API key.

### `forbidden` [#forbidden]

**This request needs tenant authority.**

The request used an end-user scope for an operation that only a tenant administrator can perform, or sent a user scope with dashboard authentication.

HTTP `403`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Use a tenant API key without X-BA-User-Id for tenant administration.
- Use a user-scoped client only for that user's agents, sessions, tasks, and other owned resources.

### `insufficient_scope` [#insufficient_scope]

**This API key is read-only.**

A read-only API key called an operation that creates, changes, or deletes part of your setup, such as an agent, skill, prompt, workspace, task, provider, or setting, or tried to steer a turn that a full key started. Read-only keys can still read and run agents. The request was refused before it ran, so nothing changed and nothing was charged. The response carries `WWW-Authenticate: Bearer error="insufficient_scope"`.

HTTP `403`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Make this call with a full API key (`ba_full_...`).
- To let a workload change your setup, create a full key on the [API keys page](https://www.blazingagents.com/app/keys). A key's access level cannot be changed.

### `api_key_limit_reached` [#api_key_limit_reached]

**Your tenant already has the maximum number of API keys.**

Creating the key would go past the [API key limit](/api-reference/protocols/service-limits#api-keys-per-tenant). No key was created.

HTTP `400`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Revoke a key you no longer use, then create the new one.

### `tenant_deleting` [#tenant_deleting]

**Your account is scheduled for deletion.**

While a deletion is scheduled, you cannot start turns or task runs, open a checkout, or resume your subscription. Work that was already running finishes.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Cancel the deletion from the dashboard before its scheduled time if you want to keep the account. Your subscription stays cancelled until you resume it in **Settings → Subscription**.
- Otherwise, stop sending new work.

### `tenant_deletion_in_progress` [#tenant_deletion_in_progress]

**Deletion has already started and can no longer be cancelled.**

You tried to cancel an account deletion after its scheduled time passed. The account is being deleted.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Nothing can stop this deletion. Create a new account if you need one.

### `tenant_deletion_not_ready` [#tenant_deletion_not_ready]

**The scheduled deletion time has not arrived yet.**

Account deletion runs at its scheduled time, 24 hours after you request it. This code reports an attempt to finish it early. Public endpoints do not currently return it.

HTTP `409`. Retrying the same request can succeed.

To fix it:

- No action is needed. The deletion completes at its scheduled time, and you can cancel it until then.

### `tenant_not_deleting` [#tenant_not_deleting]

**There is no scheduled deletion to cancel.**

You asked to cancel an account deletion, but none is scheduled. It may already have been cancelled.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Read the account's `deletion` field. `null` means nothing is scheduled and there is nothing to cancel.

## Requests and validation [#requests-and-validation]

Malformed input, missing resources, and pagination.

### `invalid_request` [#invalid_request]

**The request cannot be carried out as sent.**

The request is well formed, but something about it does not make sense for the current state. Examples: a body that is not valid JSON, an API key expiry in the past, a thinking level on an agent with no model, regenerating in a session that does not exist, or an expired MCP sign-in link. A turn request with a malformed `X-BA-User-Id` is also refused with `400`, before its API key is checked. `413` means the body or file is too large, and `415` means the file type is not accepted, such as an agent avatar that is not PNG, JPEG, or WebP.

HTTP `400`, `413`, or `415`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Read `message`, which names the problem.
- Change the request to match, then send it again.

### `idempotency_conflict` [#idempotency_conflict]

**This idempotency key belongs to a different request.**

A task create request reused a key with different task fields, or the original task was deleted. No new task or run was created. A session fork reused a key with a different selected message. A skill create or upload reused a key with different files, or a skill copy reused a key that already made a copy of a different skill on that destination. No skill was created.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Retry with the original request fields, or use a new key for a different task.
- For a fork retry, keep the original source, message ID, and key. Use a new key only for a separate fork request.
- For a skill retry, send the same files, or copy the same source skill, with the original key. Use a new key for a different skill.

### `validation_failed` [#validation_failed]

**One or more request values failed validation.**

A body field, path parameter, query parameter, or header has the wrong type, format, or length, or a required value is missing. Nothing was changed.

HTTP `400`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Read `details.issues`. Each issue gives the `location`, a JSON Pointer `path` to the value, and a `message`.
- Check the value against the endpoint's reference and the [service limits](/api-reference/protocols/service-limits).

### `not_found` [#not_found]

**The resource does not exist in your tenant.**

The ID is wrong, the resource was deleted, or it belongs to another tenant or user scope. You get the same answer in each case, so a missing resource does not reveal who owns it. This is the code for any missing record the request names: the one in the URL path, or, when the path names none, the one in the body or query. A record the request reaches through another one answers its own code, such as `provider_not_found`, `workspace_not_found`, `mcp_connection_not_found`, or `message_not_found`. An unknown URL path also returns this code.

HTTP `404`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Check the ID and its prefix, such as `ag_` or `ss_`.
- Check that you use the API key and user scope that own the resource.
- If the resource was deleted, create it again.

### `invalid_cursor` [#invalid_cursor]

**The pagination cursor cannot be used.**

The `cursor` is not one this list returned, was altered, or came from a list with different filters.

HTTP `400`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Start again from the first page without a cursor.
- Pass the `nextCursor` value back exactly as you received it, with the same filters. See [pagination](/api-reference/protocols/pagination-and-filtering).

## Agents and providers [#agents-and-providers]

Agent configuration, providers, models, and prompts.

### `agent_disabled` [#agent_disabled]

**The agent is disabled.**

A disabled agent cannot start turns or task runs. Its configuration and history are kept.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Enable the agent, then send the request again. See [enable and disable](/agents/configuration-snapshots#enable-and-disable).

### `admin_agent_managed` [#admin_agent_managed]

**Blazing Agents manages this setting on the admin agent.**

The [admin agent](/agents/agents#the-admin-agent), which manages your tenant, accepts changes only to its provider, model, and thinking level. It cannot be renamed, disabled, deleted, given an avatar, assigned to a task, or connected to a Slack or Telegram bot.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Send only `providerId`, `model`, and `thinkingLevel` when you update this agent.
- Use one of your own agents for everything else.

### `agent_busy` [#agent_busy]

**The agent still has work running.**

The agent has a running turn, or a task run that is queued or running. Deleting the agent now would cut that work off, so it was not deleted.

HTTP `409`. Retrying the same request can succeed.

To fix it:

- Stop the running turn or cancel the task run, or wait for them to finish, then delete the agent again.

### `agent_deleting` [#agent_deleting]

**The agent is being deleted.**

This agent was deleted, or a delete of it failed before it finished. A deleted agent refuses new turns and task runs while its sessions are removed in the background.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Stop sending work to this agent.
- If the delete did not finish, send the same delete again. It finishes the deletion. See [delete an agent](/agents/agents#delete-an-agent).

### `provider_required` [#provider_required]

**The agent configuration has no provider and model.**

A turn needs a model, and the agent configuration saved for this work has none. Nothing ran and nothing was billed.

HTTP `400`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Set `providerId` and `model` together on the agent. New sessions and task runs will use the updated settings.

### `provider_in_use` [#provider_in_use]

**An agent still uses this provider.**

You cannot delete a provider that an agent's current configuration uses. `details.agentIds` lists those agents.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Move each listed agent to another provider, sending `providerId` and `model` together.
- Delete the provider again.

### `provider_historical_use` [#provider_historical_use]

**Saved sessions or task runs still use this provider.**

No current agent uses the provider, but saved sessions or queued or running task runs do. `details.sessionIds` and `details.taskRunIds` list them.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Keep the provider while that work needs it.
- Or delete with `confirmSnapshotInvalidation=true` (`confirm_snapshot_invalidation=True` in Python). Saved configuration stays readable, but work that needs the deleted provider fails with [`provider_not_found`](#provider_not_found).

### `provider_limit_reached` [#provider_limit_reached]

**Your tenant already has the maximum number of providers.**

Creating the provider would go past the [provider limit](/api-reference/protocols/service-limits#providers-per-tenant). No provider was created.

HTTP `400`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Delete a provider you no longer use, then create the new one.

### `provider_name_conflict` [#provider_name_conflict]

**Another provider already uses this name.**

Provider names are unique within your tenant. Nothing was created or changed.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Choose a different name.

### `provider_not_found` [#provider_not_found]

**The provider does not exist in your tenant.**

The `providerId` is wrong or the provider was deleted. A session or task run whose saved configuration names a deleted provider fails when it needs that provider.

HTTP `404`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- List your providers and use an existing ID.
- Update the agent to use an existing provider for new sessions and task runs.

### `model_discovery_unsupported` [#model_discovery_unsupported]

**This provider cannot list its models.**

Custom providers do not offer a model list to Blazing Agents.

HTTP `422`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Enter the model ID your provider documents when you create or update the agent.

### `model_not_found` [#model_not_found]

**The provider does not offer this model.**

Blazing Agents checks the model ID against the provider when you create an agent with a model or change its model. The ID is not in the provider's current list.

HTTP `422`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- List the provider's models and pick one. Check the spelling and any prefix, such as `openai/`.
- If the key, provider type, or base URL changed, create a new provider.

### `model_validation_unavailable` [#model_validation_unavailable]

**The provider's model list could not be read.**

Blazing Agents asked the provider for its models, to list them or to check a model ID before saving an agent, and got no usable answer. The provider may be down or slow, or it may have rejected the stored key. Nothing was saved.

HTTP `503`. Retrying the same request can succeed.

To fix it:

- Retry after a short wait.
- If it keeps failing, check the provider's status and that its key is still valid. A key cannot change, so create a new provider with a working key and move your agents to it.

### `prompt_variable_missing` [#prompt_variable_missing]

**The prompt needs a variable you did not send.**

The prompt template uses a variable that the request's `variables` object does not include. `message` names the missing variables. Nothing ran.

HTTP `400`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Add every variable the template uses to `variables`. See [prompts](/agents/prompts).

### `prompt_variable_unknown` [#prompt_variable_unknown]

**You sent a variable the prompt does not use.**

The request's `variables` object includes a name the prompt template does not contain. `message` names the unknown variables. Nothing ran.

HTTP `400`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Remove the extra variables, or check them for typos against the template.

## Sessions and turns [#sessions-and-turns]

Running turns, regenerating answers, and tool approvals.

### `session_busy` [#session_busy]

**The session is busy with another operation.**

A turn is running, a tool approval is waiting for a decision, or an approval continuation is already running, so the session cannot start new work. New chat turns and regeneration are refused until that work ends. Deleting the session is refused only while a turn or a continuation is running. Retrying an approval continuation that is already running also returns this code. `details.reason` names the cause: `turn_running` when another turn holds the session, `approval_pending` when a tool approval waits for a decision, or `continuation_waiting` when an approval round is decided but its continuation has not run. A turn that stopped responding looks busy for a short time, then the session returns [`session_turn_unresponsive`](#session_turn_unresponsive).

HTTP `409`. Retrying the same request can succeed.

To fix it:

- `turn_running`: wait for the running turn to finish, then send again, or [stop it](/platform/sessions-and-turns#stop-a-turn). To send while it runs, steer the message into it. See [send while the agent is working](/platform/sessions-and-turns#send-while-the-agent-is-working).
- `approval_pending`: decide the pending tool approvals. See [tool approvals](/agents/tools/tool-approvals).
- `continuation_waiting`: continue the decided round by sending its decisions again in one `continueChat()` call. See [retries and busy sessions](/agents/tools/tool-approvals#retries-and-busy-sessions).

### `session_turn_unresponsive` [#session_turn_unresponsive]

**The previous turn in this session stopped responding.**

The session's previous turn stopped responding without releasing the session. The session is available again within a minute. Until then, new chat turns, regeneration, tool approval continuations, and deletion return this code. The response has a `Retry-After` header and `details.retryAfterSeconds`, both holding the whole seconds until the session is free. Sending the request again before then fails the same way.

HTTP `409`. Retrying the same request can succeed.

To fix it:

- Wait for the number of seconds in the `Retry-After` header.
- Read the session's messages to see what the stopped turn saved.
- Send the turn again under a new message ID, because the stopped turn may have saved the old one. Repeat a tool approval continuation or a deletion as it was. A continuation keeps the decisions you already recorded.

### `function_call_conflict` [#function_call_conflict]

**The backend function call cannot accept this claim or result.**

The call expired, its turn ended, another backend claimed it, or a different result was already accepted.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Use the SDK to claim calls and submit results. It retries with the same call ID and `claimRequestId`.
- Do not run a handler after a rejected claim. If an operation may have completed, check your application records before repeating it. See [backend functions](/agents/tools/backend-functions).

### `session_version_mismatch` [#session_version_mismatch]

**The session changed while this turn was being saved.**

Another change to the session was saved first, so this turn was not saved. This is rare, because a second chat call normally gets `session_busy` first.

HTTP `409`. Retrying the same request can succeed.

To fix it:

- Read the session's messages to see what was saved.
- Send one turn at a time per session, and resend this one if you still need it.

### `input_idempotency_conflict` [#input_idempotency_conflict]

**This request ID or message ID was already used for a different input.**

A steer receipt with this `requestId` already exists with a different message, or this `message.id` was already sent under another `requestId`. The original receipt is unchanged.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- To retry a send whose outcome you do not know, resend the original message with the original `requestId`.
- For a new message, use a new `requestId` and a new `message.id`. See [steer a running turn](/platform/sessions-and-turns#steer-a-running-turn).

### `steer_not_available` [#steer_not_available]

**No running turn can take this steer.**

The session has no turn that can read the message now: the turn finished, is stopping, or is waiting for a tool approval decision. The message was not saved anywhere.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Keep the message in your app and send it as an ordinary chat message once the turn ends. See [send while the agent is working](/platform/sessions-and-turns#send-while-the-agent-is-working).
- Check the session's activity to see whether a turn is still running.

### `message_id_conflict` [#message_id_conflict]

**A submitted message ID is already in this session's history.**

An ordinary chat request reused the ID of a message already saved in this session, even if its content changed. The entire batch was rejected before any model or tool work, including messages with new IDs. Regeneration is exempt. The same ID can be used in another session.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Read the session's messages to recover a saved answer after an unknown response. Do not automatically resend the batch.
- Use a fresh ID for a new user submission, or explicitly regenerate an existing answer. See [sessions and turns](/platform/sessions-and-turns).

### `message_not_found` [#message_not_found]

**The message to regenerate does not exist.**

A regenerate request named a `messageId` that is not an assistant message in this session, or the session has no assistant answer yet.

HTTP `404`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Read the session's messages and use the ID of an assistant message.
- Leave out `messageId` to regenerate the latest answer.

### `tool_approval_continuation_settled` [#tool_approval_continuation_settled]

**This approval round already finished.**

The continuation for these approvals already succeeded or failed. The decisions are not recorded again, and the work does not run again.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Read the session's approvals and messages for the saved outcome.
- Send new decisions only when a new approval round is waiting.

### `tool_approval_decision_conflict` [#tool_approval_decision_conflict]

**The approval decision conflicts with the saved state.**

You tried to change a decision that was already recorded for this approval. Repeating the same decision is safe.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Read the session's approvals and messages to see the saved decision. Treat a saved decision as final. See [tool approvals](/agents/tools/tool-approvals#retries-and-busy-sessions).

### `tool_approval_outdated` [#tool_approval_outdated]

**The agent changed while the approval waited.**

A connection, skill, or workspace of the agent changed after the agent asked for this approval. The approved tool did not run, and the approval round ended as failed.

Sent only in a stream's [error event](/api-reference/protocols/streaming#error-events). No HTTP response returns it. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Send the message again. The agent asks for approval again when it calls the tool. See [tool approvals](/agents/tools/tool-approvals#retries-and-busy-sessions).

### `session_fork_unavailable` [#session_fork_unavailable]

**The selected reply cannot be forked.**

The selected message was removed, is not an assistant reply, or cannot be forked yet because it is still streaming or waiting for a tool approval.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Reload the transcript and select a message with `branchable: true`.

### `session_fork_deleted` [#session_fork_deleted]

**The child from this fork request was deleted.**

You retried a successful fork whose child session has since been deleted. The retry does not recreate it.

HTTP `410`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Stop retrying this request. Use a new key only if you intend to create another fork from an eligible source.

### `session_history_too_large` [#session_history_too_large]

**The session is too long to continue.**

The session has no saved history state, so the next turn would rebuild it from every message, and those messages pass 4 MiB outside image attachments, or 8 MiB in all.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Start a new session and carry over what the conversation needs. Retrying this session returns the same error.

## Tools and MCP [#tools-and-mcp]

MCP connections, skills, and chat integrations.

### `mcp_connection_not_found` [#mcp_connection_not_found]

**The agent references an MCP connection that does not exist.**

An ID in `mcpConnectionIds` is wrong, deleted, or belongs to another tenant. The agent was not changed.

HTTP `404`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- List your MCP connections and use existing IDs.

### `agent_mcp_connections_invalid` [#agent_mcp_connections_invalid]

**The agent's MCP connections could not be saved.**

The change would leave the agent with more than the [per-agent limit](/api-reference/protocols/service-limits#mcp-connections-per-agent) of MCP connections, usually because another change attached one at the same time. A request that repeats an ID or lists too many is rejected earlier with [`validation_failed`](#validation_failed). The agent was not changed.

HTTP `400`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Read the agent to see its current `mcpConnectionIds`.
- Send a list within the limit.

### `mcp_connection_limit_reached` [#mcp_connection_limit_reached]

**Your tenant already has the maximum number of MCP connections.**

Creating the connection would go past the [MCP connection limit](/api-reference/protocols/service-limits#mcp-connections-per-tenant). No connection was created.

HTTP `400`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Delete a connection you no longer use, then create the new one.

### `mcp_connection_name_conflict` [#mcp_connection_name_conflict]

**Another MCP connection already uses this name.**

MCP connection names are unique within your tenant. Nothing was created or changed.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Choose a different name.

### `mcp_connection_stale_credential_version` [#mcp_connection_stale_credential_version]

**The connection's credential changed during your reconnect.**

Another reconnect or sign-in replaced the credential while yours was in progress, so yours was not saved.

HTTP `409`. Retrying the same request can succeed.

To fix it:

- Read the connection to see its current state.
- Reconnect again if it still needs a new credential.

### `mcp_connection_invalid` [#mcp_connection_invalid]

**The MCP connection settings are not valid.**

Blazing Agents checks a connection before saving it, and the URL could not be used. Nothing was saved.

HTTP `400`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Check that `url` is the full `https://` address of the MCP server's endpoint.

### `mcp_connection_authentication_failed` [#mcp_connection_authentication_failed]

**The MCP server rejected the credential.**

The bearer token or OAuth sign-in was refused when Blazing Agents connected to the server. Nothing was saved.

HTTP `400`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Check the token with the server's owner, or sign in again.
- Reconnect with the new credential. See [MCP tools](/agents/tools/mcp-tools#choose-how-to-sign-in).

### `mcp_connection_in_use` [#mcp_connection_in_use]

**An agent still uses this MCP connection.**

You cannot delete a connection while it is attached to an agent.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Remove the connection from each agent's `mcpConnectionIds`, then delete it.

### `mcp_connection_unreachable` [#mcp_connection_unreachable]

**The MCP server could not be reached.**

Blazing Agents could not connect to the URL in time. The server may be down, the address may be wrong, or it may not accept connections from the internet. Nothing was saved.

HTTP `400`. Retrying the same request can succeed.

To fix it:

- Check the URL and that the server is running and reachable from the public internet.
- Try again once the server responds.

### `mcp_connection_discovery_failed` [#mcp_connection_discovery_failed]

**The MCP server's tools or sign-in could not be discovered.**

`400` when you save a connection or an agent: Blazing Agents reached the server, but listing its tools or finding its OAuth sign-in failed, so nothing was saved. `400` on a turn: an approval rule the turn uses names a tool that its connection no longer lists, so the turn was refused before the model ran, and `details.issues` names the rule, the connection, and the tool. The issue's `path` is the rule's position in the approval policy the turn ran under, such as `/approvalInChat/overrides/1/tool`. For a session, that is the policy in its saved `agentConfig`. `502`: a turn could not load the tools of an MCP connection attached to the agent, so the turn did not start. When one connection caused it, the message names that connection, and `details.connections` lists it as `connectionId` with `status` `error`. When the agent's connections together expose more than 256 tools, the message says so, `details` names no connection, and retrying does not help.

HTTP `400`, or `502`. Retrying the same request can succeed.

To fix it:

- Test the connection to see its current result. See [check a connection](/agents/tools/mcp-tools#check-a-connection).
- Check that the server implements tool listing, and OAuth discovery if you use OAuth.
- For a `502` on a turn, retry once the connection tests cleanly, or detach it from the agent.
- For a `400` on a turn, have the server list the tool again, or change the approval rule and start a new session. An existing session keeps its saved rule, so detach the connection to let it run without those tools. See [approval rules and server changes](/agents/tools/mcp-tools#approval-rules-and-server-changes).
- Over the 256-tool limit, detach an MCP connection from the agent, or remove tools from its server. See [service limits](/api-reference/protocols/service-limits#mcp-tools).

### `mcp_connection_needs_auth` [#mcp_connection_needs_auth]

**An MCP connection attached to the agent needs to be reconnected.**

A turn could not start because an MCP connection attached to the agent has status `needs_auth`: its sign-in has not finished, or it no longer works. The message names the connection, and `details.connections` lists each such connection as `connectionId` with `status` `needs_auth`. The model did not run. A task run that fails this way ends as `blocked`.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Reconnect each connection in `details.connections`. For `oauth_authorization_code`, a tenant administrator signs in from the MCP connections page in the dashboard; otherwise call `reconnect()` with new credentials. See [sign in with an authorization code](/agents/tools/mcp-tools#sign-in-with-an-authorization-code).
- To keep the agent working meanwhile, detach the connection from the agent.

### `skill_invalid_archive` [#skill_invalid_archive]

**The skill archive cannot be read.**

The upload is not a valid zip or tar.gz file, or it contains unsafe paths, duplicate paths, links, or special files. No skill was created.

HTTP `400`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Rebuild the archive with regular files only and relative paths inside the skill folder.

### `skill_invalid_markdown` [#skill_invalid_markdown]

**The skill's `SKILL.md` is not valid.**

`SKILL.md` is missing, or its frontmatter lacks a required field or goes past a [length limit](/api-reference/protocols/service-limits#skill-frontmatter).

HTTP `400`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Add `SKILL.md` at the skill root with `name` and `description` in its frontmatter, within the limits. See [skills](/agents/skills).

### `skill_limit_reached` [#skill_limit_reached]

**The agent already has the maximum number of skills.**

Adding the skill would go past the [per-agent skill limit](/api-reference/protocols/service-limits#skills-per-agent). No skill was added.

HTTP `400`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Delete a skill the agent no longer needs, then add the new one.

### `skill_name_conflict` [#skill_name_conflict]

**The agent already has a skill with this name.**

Skill names are unique within each agent. Nothing was created or changed.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Rename the skill, or update the existing skill instead.
- If you are retrying a create that timed out or failed with a `5xx`, the first request may have created the skill. Send an `Idempotency-Key` header with each create so a retry returns that skill. See [retry a create safely](/agents/skills#retry-a-create).

### `skill_too_many_files` [#skill_too_many_files]

**The skill has too many files.**

The skill goes past the [file count limit](/api-reference/protocols/service-limits#skill-bundle). No skill was created or changed.

HTTP `400`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Remove files the skill does not need, or combine small files.

### `skill_uncompressed_too_large` [#skill_uncompressed_too_large]

**The skill is too large.**

The upload, or the skill's files after extraction, go past the [size limit](/api-reference/protocols/service-limits#skill-bundle). No skill was created or changed.

HTTP `413`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Remove large files from the skill, such as datasets or binaries, and upload again.

### `chat_webhook_conflict` [#chat_webhook_conflict]

**The Telegram bot already sends its messages somewhere else.**

The bot has a webhook registered by another service, and Blazing Agents does not overwrite it.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Remove the other webhook from the bot, or create a new bot for Blazing Agents.
- Enable the connection again. See [connect Telegram](/platform/chat-integrations#connect-telegram).

### `chat_webhook_registration_failed` [#chat_webhook_registration_failed]

**Telegram did not accept the webhook.**

Your change to the connection was saved, but registering the webhook with Telegram failed, so messages may not arrive yet.

HTTP `502`. Retrying the same request can succeed.

To fix it:

- Check that the bot token is still valid.
- Enable the connection again to retry the registration, then check its health.

## Tasks [#tasks]

Task runs.

### `task_active_run_exists` [#task_active_run_exists]

**The task already has an active run.**

A task runs one at a time. A new run cannot start, and the task cannot be deleted, while another run is queued or running.

HTTP `409`. Retrying the same request can succeed.

To fix it:

- Wait for the active run to finish, or cancel it, then try again. See [task runs](/automation/task-runs).

## Plan and billing [#plan-and-billing]

Your plan, your usage credit, and billing your own users.

### `rate_limited` [#rate_limited]

**Too many requests at once.**

More turns are running at once than your plan's [concurrent turn limit](/api-reference/protocols/service-limits#concurrent-turns) allows, you created agents, tasks, or workspaces faster than the [creation rate limit](/api-reference/protocols/service-limits#tenant-resource-creation-rate) allows, one credential sent requests faster than its [request rate](/api-reference/protocols/service-limits#turn-request-rate) allows in 10 seconds, or your client address failed authentication too many times in 10 seconds, after which every credential from that address is refused for up to 10 seconds. The limits are set from platform capacity and can differ between environments, so read `Retry-After` rather than counting. A key that works never counts against its address. Any route can answer this code. Concurrent turn overflow has no `Retry-After`. The others send `Retry-After` with the whole seconds to wait.

HTTP `429`. Retrying the same request can succeed.

To fix it:

- For creation-rate overflow, a credential's request rate, or a blocked address, wait for the time in the `Retry-After` header.
- For concurrent turn overflow, or when `Retry-After` is absent, retry with backoff and jitter, and limit how many turns you run at once. See [limit and capacity outcomes](/platform/usage-and-spending-limits#limit-and-capacity-outcomes).
- For a blocked address, replace the made-up or revoked key your client keeps sending.

### `subscription_required` [#subscription_required]

**Your account has no active paid plan.**

Most endpoints and every turn need an active plan. Account, billing, and API key endpoints still work without one, and you can still stop a turn or cancel a task run. The [BA MCP server](/mcp#errors) returns this code as a tool error.

HTTP `402`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Choose a plan in the [dashboard](https://www.blazingagents.com/app), then send the request again.

### `usage_credit_required` [#usage_credit_required]

**Your account has no usage credit left.**

Your plan is active, but its usage credit balance is used up, so the turn did not start.

HTTP `402`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Add credit or change plan in the [dashboard](https://www.blazingagents.com/app).

### `subscription_already_paid` [#subscription_already_paid]

**Your account already pays for a plan.**

Your account already has an active plan, so no new checkout was opened and you were not charged again. Checkout never changes a plan.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Reload the dashboard. A payment that is still processing shows up within a minute.
- Contact support to change your plan.

### `subscription_not_cancelled` [#subscription_not_cancelled]

**Cancel your subscription before you delete your account.**

You asked to delete your account while its subscription still renews. No deletion was scheduled.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Cancel the subscription in **Settings → Subscription** in the [dashboard](https://www.blazingagents.com/app). Your plan stays active until your next billing date, and the current period is not refunded. Then request the deletion again.

### `merchant_connection_in_use` [#merchant_connection_in_use]

**Your billing connection still has running requests or pending usage.**

You cannot remove or replace your merchant connection while a turn or task run that started on this connection is still running, or while one of its usage events is `pending`. Removing the connection now would lose that usage.

HTTP `409`. Retrying the same request can succeed.

To fix it:

- Wait for running turns and task runs to finish and for pending events to be delivered, then try again.
- If a `pending` event's `nextAction` is `retry`, its delivery stopped. Blazing Agents retries it on its own after 5, 10, 20 and 40 minutes, and you can retry it sooner. After the fourth automatic retry it blocks until you retry it. A retried event ends `accepted` or `failed`, and a `failed` event no longer blocks removal.

### `merchant_credential_invalid` [#merchant_credential_invalid]

**Your billing provider rejected the credential.**

Blazing Agents checks the credential with Polar or Dodo before saving it, and the provider refused it. Nothing was saved.

HTTP `422`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Create a new credential with the permissions listed in [set up monetization](/platform/monetization#set-up-monetization), in the mode that matches `environment`.

### `merchant_provider_unavailable` [#merchant_provider_unavailable]

**Your billing provider could not be reached.**

Blazing Agents needed to check something with Polar or Dodo, such as a credential or a customer, and the provider did not answer. Nothing was saved.

HTTP `503`. Retrying the same request can succeed.

To fix it:

- Retry after a short wait, and check the provider's status page if it keeps failing.

### `merchant_customer_not_found` [#merchant_customer_not_found]

**Your billing provider has no such customer.**

You linked a user to a `customerId` that Polar or Dodo does not know in the connected account and environment. Nothing was linked.

HTTP `422`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Create the customer in your provider first, then link the user with its ID.
- Check that the connection's environment matches where the customer lives.

### `merchant_account_mismatch` [#merchant_account_mismatch]

**The new credential belongs to a different billing account.**

A connection stays tied to the Polar or Dodo account it was created with. The replacement credential is for another account, so it was not saved.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Use a credential from the account you first connected.
- To move to another account, remove the connection and create a new one.

### `merchant_event_state_conflict` [#merchant_event_state_conflict]

**The usage event's status does not allow this action.**

Retry works on `failed` events and on `pending` events whose delivery stopped, which have `nextAction` `retry`. Discard works only on events your provider has not accepted.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Read the event's `status` and `nextAction`, and take the suggested action. See [delivery states](/platform/monetization#delivery-states).

### `merchant_customer_unmapped` [#merchant_customer_unmapped]

**This user is not linked to a customer, so the guard refused the turn.**

Your monetization guard is on, and the turn's `userId` has no linked customer. The turn did not start. Task runs in the same situation end as `blocked`.

HTTP `403`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Link the user to a customer in your billing provider, then start the turn again.

### `merchant_subscription_required` [#merchant_subscription_required]

**Your customer has no active subscription to a required product.**

Your monetization guard requires one of its `productIds`, and your provider reports no active subscription to any of them for this user's customer. The turn did not start.

HTTP `402`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Ask your user to subscribe to a listed product, or change the guard's `productIds`. See [guard rules](/platform/monetization#guard-rules).

### `merchant_balance_required` [#merchant_balance_required]

**Your customer's balance is used up.**

Your monetization guard requires a positive balance on its `meterId`, and your provider reports none for this user's customer. The turn did not start.

HTTP `402`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Ask your user to top up or upgrade in your billing provider. See [guard rules](/platform/monetization#guard-rules).

### `merchant_eligibility_unavailable` [#merchant_eligibility_unavailable]

**Your customer could not be checked with your billing provider.**

Your monetization guard is on and your billing provider did not answer in time, or your merchant connection was replaced or removed while the request ran. Blazing Agents refuses the request rather than guess.

HTTP `503`. Retrying the same request can succeed.

To fix it:

- Retry after a short wait. A retry checks the customer against your current merchant connection.
- If it keeps failing, check your provider's status page.

### `model_spending_limit_exceeded` [#model_spending_limit_exceeded]

**A model spending limit stopped the request.**

The agent's or the account's dollar limit for model tokens has no allowance left for this request. `details.scope` names the limit (`agent`, `tenant`, or `both`). `details.reason` says why: the period's spending reached the limit (`exhausted`), or the cost of the model or of one of its responses is unknown (`unpriced`).

HTTP `429`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Do not retry automatically. Read the limit to see `spentUsd`, `availableUsd`, and `nextResetAt`.
- For `exhausted`, wait for the next reset or raise the amount.
- For `unpriced`, switch the agent to a model with a known price, or turn off the limit. See [handle a spending stop](/platform/usage-and-spending-limits#spending-limit-stops).

## Workspaces and artifacts [#workspaces-and-artifacts]

Workspace attachment and deletion, and artifact limits.

### `workspace_not_found` [#workspace_not_found]

**The workspace does not exist in your tenant.**

The `workspaceId` is wrong, the workspace was deleted, or the agent has no workspace for its workspace tools to use.

HTTP `404`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- List your workspaces and use an existing ID.
- Attach a workspace to the agent before it uses workspace tools. See [workspaces](/agents/workspaces).

### `workspace_in_use` [#workspace_in_use]

**Agents still use this workspace.**

You cannot delete a workspace while agents are attached to it. `details.agentIds` lists them.

HTTP `409`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Move each listed agent to another workspace, or delete those agents, then delete the workspace.

### `workspace_busy` [#workspace_busy]

**Another operation on this workspace has not finished.**

The workspace could not be deleted because other work on it is still in progress.

HTTP `409`. Retrying the same request can succeed.

To fix it:

- Wait a moment, then delete the workspace again.

### `artifact_session_cap_reached` [#artifact_session_cap_reached]

**The session already has the maximum number of artifacts.**

The agent tried to publish an artifact past the [per-session artifact limit](/api-reference/protocols/service-limits#artifacts-per-session). That artifact was not saved, and the agent sees the error as its tool result.

HTTP `400`. Retrying the same request fails the same way until you fix the cause.

To fix it:

- Start a new session for more artifacts, or have the agent bundle files into fewer artifacts.

## Service [#service]

Failures on the Blazing Agents side.

### `internal` [#internal]

**Something failed on the Blazing Agents side.**

The failure has no specific code you can act on. The status hints at the cause: `500` is an unexpected error, and `502` and `503` mean a part of the service did not respond.

HTTP `500`, `502`, or `503`. Retrying the same request can succeed.

To fix it:

- Retry with backoff if the call is safe to repeat.
- If it keeps failing, contact support with the `X-Request-Id` header value.

### `service_unavailable` [#service_unavailable]

**Blazing Agents cannot take this request right now.**

The service is restarting, or a part it needs, such as billing status or file storage, is briefly unavailable. The request did not run.

HTTP `503`. Retrying the same request can succeed.

To fix it:

- Retry after a short wait with backoff.

<!-- error-catalog:end -->

## Next [#next]

- [Limits and reliability](/platform/limits-and-reliability) for retries and timeouts.
- [Service limits](/api-reference/protocols/service-limits) for every limit and the code it returns.
- [TypeScript client](/sdk/typescript/client), [Python client](/sdk/python/client), [Rust client](/sdk/rust/client), and [Go client](/sdk/go/client) for SDK error handling.

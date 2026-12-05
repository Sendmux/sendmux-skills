---
name: qubrics-gateway
description: "Use when an agent needs to find or call Qubrics Gateway capabilities through https://api.qubrics.com, including email validation, search, execute, supplier order, usage, prepaid-wallet 402 responses, partner failover, idempotency, or Gateway rate limits. Do not use for Sending, Mailbox, Management, or hosted MCP setup workflows."
license: Apache-2.0
metadata:
  author: qubrics
  version: "1.0"
---

# Qubrics Gateway

Use Qubrics Gateway when an application needs one API host for partner capabilities. This skill describes the Gateway release contract. Authenticate with a team API key, scoped OAuth access token, agent token or MCP grant token in the `Authorization: Bearer` header and keep the credential in the process environment or an authorised secret store.

## Host and request envelope

The public host is:

```text
https://api.qubrics.com
```

The currently documented Gateway calls use JSON request bodies. `search`, `execute`, supplier-order calls and usage calls are `POST` requests. Treat response `meta.request_id` as the support reference. Other moved categories keep the body and response rules in their own public contract.

## Discover before calling

Use `POST /v1/search` with `query` and optional `category` and `detail`. Search is free and returns the best five to eight endpoints the key can call. Each result has an `id`, one-line `description`, `price`, `required_parameters` and `access` value of `read` or `write`. Set `detail: true` to receive each match's input schema.

```bash
curl https://api.qubrics.com/v1/search \
  -H "Authorization: Bearer $QUBRICS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"check whether an email can receive mail","category":"enrichment","detail":true}'
```

Use `POST /v1/execute` with the returned `endpoint_id` and a `params` object. `execute` adds no wrapper fee. The selected endpoint keeps its own permission, rate class, response, charge and error behaviour. A missing scope returns `403`, while a paid call with too little wallet balance returns `402`.

```bash
curl https://api.qubrics.com/v1/execute \
  -H "Authorization: Bearer $QUBRICS_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: gateway-call-001" \
  -d '{"endpoint_id":"enrichment.validate_email","params":{"email":"person@example.com"}}'
```

## Validate email

Call `POST /v1/enrichment/validate-email` with `email` and optional `waterfall`. Use an `Idempotency-Key` for a paid call. Reusing the same key within 24 hours returns the previous result. After `supplier_rate_limited`, wait for `Retry-After` and use a new key.

The current partner order and starting self-serve prices are:

| Partner ID | Price per billable result |
| --- | ---: |
| `millionverifier` | `$0.0039` |
| `zerobounce` | `$0.0195` |

Every result except `unknown` is charged at the price of the partner that answered. Outages fail over to the next partner in the team's order. With `waterfall: true`, `unknown` advances to the next partner. The first non-`unknown` result decides the response and charge. An all-`unknown`, failed or timed-out call costs `$0`.

The success data includes the submitted `email`, a `result` of `valid`, `invalid`, `catch_all`, `disposable` or `unknown`, `served_by` and `served_by_fallback`. A partner cap returns `429` with `supplier_rate_limited`, `Retry-After` and a `$0` charge.

## Choose partner order

Use `POST /v1/account/get-supplier-order` with `endpoint_id` to read the team's order. Use `POST /v1/account/set-supplier-order` with `endpoint_id` and a unique `supplier_order` array to replace it.

The array is the complete failover chain. A partner omitted from the array is never used. Submit only partners supported by that endpoint.

```bash
curl https://api.qubrics.com/v1/account/set-supplier-order \
  -H "Authorization: Bearer $QUBRICS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"endpoint_id":"enrichment.validate_email","supplier_order":["zerobounce","millionverifier"]}'
```

## Read paid usage

Use `POST /v1/account/usage` with an inclusive `start_at`, an exclusive `end_at` no more than 31 days later, and optional `limit` and `cursor`. `limit` is from 1 to 100 and defaults to 25. Keep the same time range when following `pagination.next_cursor`.

The response contains paid `calls` and `daily_totals`. Each call includes `endpoint`, `served_by`, `price_microdollars`, `result_class` and `time`.

## Handle wallet and limits

The wallet is prepaid. A paid call is held before the partner request and settled at the serving partner's price. A low balance returns `402` with:

- `balance_microdollars`
- `amount_needed_microdollars`
- `top_up_url`

Ownerless teams also receive `owner_invite_url` when an owner must be invited before top-up.

A key spend cap returns `402` with `limit_microdollars`, `spent_microdollars` and `resets_at`. Do not retry until the balance or key policy allows the call.

Team limits are shared across keys and measured per second:

| Call class | Limit |
| --- | ---: |
| Paid calls | 50 per second |
| Other free calls | 100 per second |
| Email and Mailbox calls | 1,000 per second |

Team-limit and partner-cap `429` responses include `Retry-After` and cost `$0`. A temporarily unavailable Gateway dependency returns `503` with `Retry-After` and costs `$0`. Follow the header instead of using a blind retry loop. A paid endpoint requires its documented paid scope.

## Routing

- Email validation, supplier order and usage: this skill.
- Sending, mailbox, account administration or hosted MCP setup: use the matching Qubrics skill.
- Generated SDK and CLI helpers: use the release that matches the current public OpenAPI document.

---
title: SSF event streams and receivers
description: Push CAEP and RISC security events to MCP servers and APIs when sessions are revoked, users are disabled or passwords change, and receive such events from Google, Microsoft Entra ID and Okta.
keywords: [SSF, Shared Signals, CAEP, RISC, security event token, SET, revocation, MCP]
authors: [hsluoyz]
---

An MCP server or an API that checks Casdoor's tokens often caches them, and keeps accepting a token until it expires. With the [Shared Signals Framework (SSF)](https://openid.net/specs/openid-sharedsignals-framework-1_0.html), Casdoor pushes a signed event to it as soon as access ends, so that it can drop the user's sessions at once.

Casdoor is the transmitter. Each **SSF stream** sends the events of one application to one receiver: a system that trusts the tokens of that application.

## Events

| Event | When Casdoor sends it |
|---|---|
| CAEP `session-revoked` | A user revokes an application under **AI apps** or **Consents**, an administrator revokes it under [AI connections](/docs/agent/ai-connections), or an administrator disables the [agent](/docs/agent/overview) of the application or sets an expire time that has passed. |
| CAEP `credential-change` | A user's password changes. |
| RISC `account-disabled` | A user is forbidden to sign in, or is [soft-deleted](/docs/organization/overview#soft-deletion). |
| RISC `account-enabled` | A forbidden user may sign in again, or a soft-deleted user is restored. |
| RISC `account-purged` | A user is removed from the database for good. |

The subject of an event names the user by `iss` and `sub` (the user's ID), and the application by its client ID when the event is about one application.

## Create a stream

Open **LLM AI > SSF Streams** and add a stream:

| Field | Description |
|---|---|
| **Application** | The application whose tokens the receiver accepts. Casdoor signs the events with its certificate, and its client ID is the audience. |
| **Endpoint URL** | Where Casdoor posts the events (push delivery, RFC 8935). |
| **Authorization header** | Optional, sent as the `Authorization` header of each push, for example `Bearer <secret>`. |
| **Events requested** | The events to send. |
| **Status** | `enabled`, `paused` or `disabled`. |

**Send verification event** checks that the receiver accepts the events. The stream page shows how many events were delivered and the last error.

Casdoor doesn't post to private network addresses, except for streams of the `built-in` organization or with `ssfAllowIntranet = true` in `conf/app.conf`.

## Receive the events

Each event is a Security Event Token (RFC 8417): a JWT with the header `typ: secevent+jwt`, posted with the content type `application/secevent+jwt`. Verify it with the keys at `https://<casdoor-host>/.well-known/jwks`, check that `aud` is the client ID of the application, and answer `202 Accepted`.

```json
{
  "iss": "https://<casdoor-host>",
  "aud": "<client-id>",
  "jti": "2b2d3215-9cae-43d9-b3cd-ef14044fb153",
  "iat": 1796488247,
  "sub_id": {
    "format": "complex",
    "user": {"format": "iss_sub", "iss": "https://<casdoor-host>", "sub": "<user-id>"},
    "application": {"format": "opaque", "id": "<client-id>"}
  },
  "events": {
    "https://schemas.openid.net/secevent/caep/event-type/session-revoked": {
      "event_timestamp": 1796488247,
      "initiating_entity": "user",
      "reason_user": {"en": "the access of my-agent was revoked"}
    }
  }
}
```

## Receive events from other providers {#receivers}

Casdoor can also be the receiver. When users sign in through Google, Microsoft Entra ID or Okta, these providers can tell Casdoor that a session was revoked, a password changed or an account was disabled. Casdoor then ends the user's access, including what agents hold for them.

Open **LLM AI > SSF Receivers** and add a receiver:

| Field | Description |
|---|---|
| **Enabled** | Turn on to accept events. |
| **Issuer** | The `iss` of the transmitter's events, for example `https://accounts.google.com`. |
| **Audience** | The `aud` that the transmitter puts in the events. |
| **JWKS URI** | The keys that sign the events. Leave it empty to discover them from `/.well-known/ssf-configuration` or `/.well-known/risc-configuration` of the issuer, or paste a JWKS document. |
| **Authorization header** | Optional. When set, each push must carry this `Authorization` header. |
| **Subject provider** | The provider whose accounts the subjects are, for example the Google provider. |
| **Revoke tokens**, **Revoke vault grants**, **Sign out sessions** | What Casdoor does for the user. |
| **Disable the user when the account is disabled** | Forbid the user on RISC `account-disabled` and `account-purged`. |

Give the **Endpoint URL** of the receiver, `https://<casdoor-host>/api/ssf/receive/<organization>/<name>`, to the transmitter as the push delivery endpoint of its stream. Casdoor answers `202 Accepted`, or `400` with `err` and `description` (RFC 8935) when the signature, the issuer or the audience is wrong.

Casdoor acts on CAEP `session-revoked`, `credential-change` and `token-claims-change`, and on RISC `sessions-revoked`, `tokens-revoked`, `account-credential-change-required`, `account-disabled`, `account-purged` and `credential-compromise`. It expires the user's tokens, deletes their [connected accounts](/docs/agent/token-vault), ends their sessions, and sends `session-revoked` on to the receivers of its own [streams](#create-a-stream). It finds the user from a subject of the format `email`, `phone_number`, `iss_sub` (the account at the subject provider, or a Casdoor user ID) or `opaque`, and also reads the older RISC `subject_type`. An event with a `jti` that was received before is acknowledged without acting again.

The receiver page shows the latest events: the event types, the user, what Casdoor did and the result.

## Manage the stream from the receiver

Receivers can manage their stream with the SSF API, using an access token of the application from the [client credentials grant](/docs/how-to-connect/oauth#client-credentials-grant). Casdoor describes the API at `https://<casdoor-host>/.well-known/ssf-configuration`.

| Endpoint | Description |
|---|---|
| `GET /api/ssf/stream?stream_id=<name>` | Read the stream configuration. Without `stream_id`, list the streams of the application. |
| `POST /api/ssf/stream` | Create a stream with `delivery` (`method` must be push, `endpoint_url`) and `events_requested`. |
| `PATCH` / `PUT /api/ssf/stream?stream_id=<name>` | Change the stream. |
| `DELETE /api/ssf/stream?stream_id=<name>` | Delete the stream. |
| `GET` / `POST /api/ssf/status` | Read the status, or set it to `enabled`, `paused` or `disabled` with a `reason`. |
| `POST /api/ssf/verify` | Ask for a verification event, with an optional `state` that the event carries back. |

---
title: "MCP Server"
linkTitle: "MCP Server"
description: Let AI assistants and other Model Context Protocol clients work with Spinnaker through Gate.
---

Gate can expose Spinnaker as a [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server. An MCP
client, such as an AI assistant, can then list applications, inspect and trigger pipelines, work with canaries and
managed delivery, and so on, as the user it authenticates as.

The MCP server is **off by default**, and when on it is **read-only by default**.

## Configuration

```yaml
mcp:
  server:
    enabled: true
    # Mutating tools (create/delete application, trigger pipeline, judge a stage, ...) fail until this is false.
    read-only: true
    # Public URL clients use to reach Gate. Set it behind a TLS-terminating proxy.
    external-url: https://gate.example.com
    # Issuer of the authorization server whose tokens Gate accepts, advertised to clients.
    authorization-servers:
      - https://login.microsoftonline.com/<tenant>/v2.0
    scopes-supported:
      - access
    # Optional. Expose only these tools. When unset every tool is exposed.
    # allowed-tools:
    #   - get_application
    #   - trigger_pipeline
```

| Property | Default | Meaning |
|---|---|---|
| `mcp.server.enabled` | `false` | Exposes the MCP endpoint at `/mcp`. |
| `mcp.server.read-only` | `true` | Rejects every mutating tool. Set to `false` to let them run. |
| `mcp.server.allowed-tools` | all | Names of the tools to register. Others are absent from `tools/list` and cannot be called. This applies on top of `read-only`. |
| `mcp.server.external-url` | derived from the request | The protected-resource identifier in the `WWW-Authenticate` challenge and metadata. Behind a proxy, set it or set `server.forward-headers-strategy: framework`. |
| `mcp.server.authorization-servers` | none | Issuer URLs published in the metadata so a client can find where to get a token. |
| `mcp.server.scopes-supported` | none | Scopes published in the metadata. |
| `mcp.server.audit-log-size` | `500` | Mutating calls kept in memory for the `spinnaker://mcp/audit-log` resource. |
| `mcp.server.audit-echo-events` | `true` | Also publishes each mutating call to Echo when Echo is enabled. |

Gate serves the Streamable HTTP transport (`spring.ai.mcp.server.protocol: STREAMABLE`, the default). Only that transport is
supported. The legacy SSE transport is not covered by Gate's authentication challenge or tests.

## Authentication

MCP requests go through Gate's normal authentication, and tools run as the authenticated user, so Fiat permissions
apply to each call. A client can authenticate with:

* **An OAuth 2.0 bearer token.** See
  [Authenticating API clients with bearer tokens](/docs/setup/other_config/security/authentication/oauth/#authenticating-api-clients-with-bearer-tokens).
  When a request has no valid token, Gate answers `401` with `WWW-Authenticate: Bearer resource_metadata="..."`.
  The URL points to the [RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728) protected-resource metadata at
  `/.well-known/oauth-protected-resource`, which an MCP client uses to find the authorization server. That document
  is readable without authentication.
* **An API token** (`spk_...`) sent as `X-Spinnaker-Token` or `Authorization: Bearer spk_...`. This works with every
  login mechanism, for clients with no OAuth 2.0 flow.
* **The method Gate already uses,** such as the IAP header or an X.509 certificate.

Streamed responses are authorized again on the async dispatch. A valid JWT keeps working through it.

## Tools and resources

Tools cover applications, pipeline configs and executions, tasks and orchestrations, manual judgments, canaries,
managed delivery, search, global banners and the admin tools. The `spinnaker://mcp/audit-log` resource lists the
recent mutating calls, and `spinnaker://mcp/audit-log/{application}` filters them to one application.

Use `allowed-tools` to expose only what your clients need, and leave `read-only` on until you have decided which
mutating tools you want.

---
title: 'Next Release Preview'
linkTitle: 'Next Release Preview'
weight: 2
description:
---

Please make a pull request to describe any changes you wish to highlight
in the next release of Spinnaker. These notes will be prepended to the release
changelog.

## Coming Soon in Release 2027.0.0

## Breaking Changes

### Pipeline template writes require Fiat administrator access

By default, creating, updating, or deleting v1 and v2 pipeline templates now
requires an authenticated Fiat administrator in both Gate and Front50. When Fiat
is disabled, these writes are denied. Template reads and plan endpoints are
unchanged.

Deployments that need the previous write access can set
`pipeline-templates.write.require-admin: false` in both Gate and Front50:

```yaml
pipeline-templates:
  write:
    require-admin: false
```

This disables only the administrator check; other authentication rules and
template safeguards still apply. Where anonymous access is allowed, this may
allow anonymous callers to change shared templates.

Updates to v1 templates are rejected when a pipeline or child template depends
on them. V2 writes are rejected when they would change a version or `latest`
alias referenced by a pipeline. Orca no longer plans and updates dependent
pipelines when updating a v1 template.

See [spinnaker/spinnaker#8606](https://github.com/spinnaker/spinnaker/pull/8606).

### Gate session cookie properties now take effect

Gate now uses Spring Boot's session autoconfiguration to manage the `SESSION` cookie, and the
custom cookie serializers in Gate's SAML, Basic, OAuth2 and LDAP modules have been removed.
As a result, the `server.servlet.session.cookie.*` properties (`same-site`, `secure`,
`http-only`, `name`, `domain`, `path`, `max-age`, `partitioned`) are honored for every Gate
authentication flow. Previously they were ignored, or honored only for SAML.

Defaults are unchanged: the `SameSite` attribute is omitted, `HttpOnly` is enabled, and
`Secure` follows whether the request is secure. If you already set any of these properties
in `gate-local.yml` and they had no effect, review them before upgrading. To choose a SameSite
policy explicitly, for example for a cross-site SAML POST, set:

```yaml
server:
  servlet:
    session:
      cookie:
        same-site: none
        secure: true
```

### Gate bearer-token authentication uses Spring Security: `external-auth-token-filter` properties renamed

Gate's custom bearer-token filter (`ExternalAuthTokenFilter`) is replaced by Spring Security's OAuth2 resource server.
The `security.oauth2.external-auth-token-filter.*` properties, which were never documented but can be found in the
source, **are removed and no longer have any effect**. Rename them before upgrading, or bearer-token requests will use the defaults (user-info only, no JWT
validation).

| Before | After |
|---|---|
| `security.oauth2.external-auth-token-filter.connect-timeout-ms` | `security.oauth2.resource-server.connect-timeout-ms` |
| `security.oauth2.external-auth-token-filter.read-timeout-ms` | `security.oauth2.resource-server.read-timeout-ms` |
| `security.oauth2.external-auth-token-filter.jwt.issuer-uri` | `spring.security.oauth2.resourceserver.jwt.issuer-uri` |
| `security.oauth2.external-auth-token-filter.jwt.jwk-set-uri` | `spring.security.oauth2.resourceserver.jwt.jwk-set-uri` |
| `security.oauth2.external-auth-token-filter.jwt.audiences` | `spring.security.oauth2.resourceserver.jwt.audiences` |
| `security.oauth2.external-auth-token-filter.jwt.required-scopes` | `security.oauth2.resource-server.required-scopes` |
| `security.oauth2.external-auth-token-filter.jwt.user-info-fallback` | `security.oauth2.resource-server.user-info-fallback` |

The `jwt.*` keys were added after 2026.4.0, so only deployments running from the development branch can have them. The
two timeout keys have existed since the filter was introduced. See
[Authenticating API clients with bearer tokens](/docs/setup/other_config/security/authentication/oauth/#authenticating-api-clients-with-bearer-tokens).

### Gate IAP authentication uses Spring Security

`IapAuthenticationFilter` is replaced by Spring Security's JWT support. The `google.iap.*` properties are unchanged,
but behavior changes:

* **An invalid or expired IAP token now gets `401`.** Before, it was treated as an anonymous request (`403` on API
  calls, an empty `200` on `/auth/user`); it was never redirected. Deck's IAP session refresh reacts to a `401` by
  refreshing the session and retrying once, but only when `feature.iapRefresherEnabled` is set in Deck's settings
  (off by default). Enable it for IAP deployments.
* Gate now requires the token to have `sub` and `exp` claims, which IAP tokens already carry. The `email` claim
  is still the user.
* Gate verifies `iat` and `exp` with `issuedAtTimeAllowedSkew` and `expirationTimeAllowedSkew`, both in milliseconds.

See [Google IAP](/docs/setup/other_config/security/authentication/iap/).

### Other Gate authentication changes

* An invalid or expired bearer token now gets `401` with a `WWW-Authenticate` header, instead of a redirect to the
  login page or an anonymous pass-through. Clients that relied on the redirect need to handle the `401`.
* `/.well-known/oauth-protected-resource` (the [MCP](/docs/setup/other_config/features/mcp/) protected-resource
  metadata) returns `resource` equal to Gate's base URL when `mcp.server.external-url` is not set.
* Interactive logins, `/auth/user`, `/auth/redirect`, `/auth/logout` and Deck are unchanged.

## Removals and Deprecations

## Features

* Gate accepts JWT bearer tokens through Spring's resource server, including an explicit `jwk-set-uri`, a list of
  accepted `audiences`, scopes from `scp` or `scope`, and `user-info-fallback: false` for providers such as
  Microsoft Entra ID whose user-info endpoint can't validate Gate's tokens. See
  [Authenticating API clients with bearer tokens](/docs/setup/other_config/security/authentication/oauth/#authenticating-api-clients-with-bearer-tokens).
* New documentation for [Google IAP](/docs/setup/other_config/security/authentication/iap/) and the
  [MCP server](/docs/setup/other_config/features/mcp/).
* Basic authentication uses a Spring `UserDetailsService` built from `spring.security.user.*`, with the password
  hashed at startup.

## Fixes

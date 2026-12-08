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

### Gate bearer-token and IAP authentication now use Spring Security

Gate's custom bearer-token filter (`ExternalAuthTokenFilter`) and IAP filter are replaced by Spring Security's
OAuth2 resource server. Interactive logins, `/auth/user`, `/auth/redirect`, `/auth/logout` and Deck are unchanged.

* **JWT validation keys are renamed** from `security.oauth2.external-auth-token-filter.*` to Spring Boot's
  standard keys. This only affects deployments that already configured JWT validation from the development branch.

  | Before | After |
  |---|---|
  | `security.oauth2.external-auth-token-filter.jwt.issuer-uri` | `spring.security.oauth2.resourceserver.jwt.issuer-uri` |
  | `security.oauth2.external-auth-token-filter.jwt.jwk-set-uri` | `spring.security.oauth2.resourceserver.jwt.jwk-set-uri` |
  | `security.oauth2.external-auth-token-filter.jwt.audiences` | `spring.security.oauth2.resourceserver.jwt.audiences` |
  | `security.oauth2.external-auth-token-filter.jwt.required-scopes` | `security.oauth2.resource-server.required-scopes` |
  | `security.oauth2.external-auth-token-filter.jwt.user-info-fallback` | `security.oauth2.resource-server.user-info-fallback` |
  | `security.oauth2.external-auth-token-filter.connect-timeout-ms` / `read-timeout-ms` | `security.oauth2.resource-server.connect-timeout-ms` / `read-timeout-ms` |

* **An invalid or expired bearer token or IAP token now gets `401`.** Before, it was redirected to the login page
  or treated as anonymous. Bearer responses carry a `WWW-Authenticate` header. Clients that relied on the redirect
  need to handle the `401`. Deck's IAP session refresh already reacts to a `401`.
* **`/.well-known/oauth-protected-resource`** (the MCP protected-resource metadata) now returns `resource` equal to
  Gate's base URL when `mcp.server.external-url` is not set.
* **IAP:** the `google.iap.*` keys are unchanged. The token is now checked with Spring Security's JWT decoder, which
  verifies the `sub` and `exp` claims, and logs the `email` claim in to Fiat once per session.

## Removals and Deprecations

## Features

* Gate accepts JWT bearer tokens through Spring's resource server, including an explicit `jwk-set-uri`, a list of
  accepted `audiences`, scopes from `scp` or `scope`, and `user-info-fallback: false` for providers such as
  Microsoft Entra ID whose user-info endpoint can't validate Gate's tokens. See
  [Authenticating API clients with bearer tokens](/docs/setup/other_config/security/authentication/oauth/#authenticating-api-clients-with-bearer-tokens).
* Basic authentication uses a Spring `UserDetailsService` built from `spring.security.user.*`, with the password
  hashed at startup.

## Fixes

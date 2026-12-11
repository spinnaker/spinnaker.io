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

## Removals and Deprecations

## Features

## Fixes

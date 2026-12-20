---
title: "Google Identity-Aware Proxy (IAP)"
linkTitle: "Google IAP"
description: Authenticate users with the signed header that Google Cloud Identity-Aware Proxy adds to each request.
---

If Gate runs behind [Google Cloud Identity-Aware Proxy](https://cloud.google.com/iap/docs/concepts-overview),
IAP authenticates the user and adds a signed JWT to every request it forwards. Gate verifies that JWT and uses its
`email` claim as the user.

Gate checks the token itself with Spring Security's JWT support. It does not trust the header without a valid
signature, so a request that reaches Gate without going through IAP is rejected.

## Configuration

Set these in `gate-local.yml`:

```yaml
google:
  iap:
    enabled: true
    # Required. The expected `aud` claim, which depends on what IAP protects:
    #   /projects/<project-number>/global/backendServices/<service-id>
    #   /projects/<project-number>/apps/<project-id>
    audience: /projects/123456789/global/backendServices/987654321
```

Halyard users can use [`hal config security authn iap`](/docs/reference/halyard/commands/#hal-config-security-authn-iap).

| Property | Default | Meaning |
|---|---|---|
| `google.iap.enabled` | `false` | Turns IAP authentication on. |
| `google.iap.audience` | none, required | The `aud` the token must contain. Gate fails to start without it. |
| `google.iap.jwtHeader` | `x-goog-iap-jwt-assertion` | Header that carries the token. |
| `google.iap.issuerId` | `https://cloud.google.com/iap` | The `iss` the token must have. |
| `google.iap.iapVerifyKeyUrl` | `https://www.gstatic.com/iap/verify/public_key-jwk` | JWK set used to verify the signature (ES256). |
| `google.iap.issuedAtTimeAllowedSkew` | `30000` | Milliseconds an `iat` in the future is tolerated. |
| `google.iap.expirationTimeAllowedSkew` | `30000` | Milliseconds an expired token is still accepted. |

## How requests are authenticated

* The token must have a valid signature, the configured issuer and audience, a `sub`, and an `exp`. It must not be
  expired or issued in the future, apart from the allowed skew.
* The user is the token's `email` claim. A token without one is rejected.
* On a new session Gate logs the user in to Fiat to load their roles, once. Later requests that carry the same
  user on the same session do not repeat the login. A different user on the same cookie is logged in again.
* Service accounts are not logged in to Fiat.
* An invalid or expired token gets `401`. Before 2027.0.0 Gate treated it as an anonymous request, which answered
  `403` on API calls and an empty `200` on `/auth/user`. A request with no token is still anonymous. Deck refreshes the
  IAP session and retries once on a `401` when `feature.iapRefresherEnabled` is set in its settings. It is off by
  default, so enable it when Gate runs behind IAP.

{{% alert title="Upgrading to 2027.0.0" color="warning" %}}
The `google.iap.*` properties are unchanged. A token that is invalid or expired now gets `401`, and Gate now also
requires the `sub` and `exp` claims, which IAP tokens already carry. See the
[next release preview](/docs/releases/next-release-preview/).
{{% /alert %}}

## Other authentication methods

API tokens (`spk_...`) and [X.509](/docs/setup/other_config/security/authentication/x509/) can be used next to IAP, for
clients that cannot go through the proxy.

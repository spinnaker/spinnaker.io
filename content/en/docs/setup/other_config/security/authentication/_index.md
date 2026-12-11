---
title: 'Authentication'
linkTitle: 'Authentication'
mermaid: true
weight:
description: Spinnaker's authentication mechanism supports a variety of different login sources.
---

There are a lot of moving parts involved with getting authentication to work.  This page describes the basics and tools that make setup easier to configure and test.  

## Introduction

There are three basic systems involved with Spinnaker's authentication workflow: your identity provider, Gate, and Deck.  The changes will primarily be made to either your identity provider or Gate.  Deck itself will not require changes or updates, but it's useful to understand how all three parts interact.

{{< mermaid >}}
graph LR
classDef default fill:#d8e8ec,stroke:#7a8288;
linkStyle default stroke:#7a8288, stroke-width:2px, fill:none;

gate(Gate)
idp(IdentityProvider)
deck(Deck/Browser)

deck-->gate
gate-->deck
deck-->idp
idp-->deck
{{< /mermaid >}}

1. **Deck**: Spinnaker's UI. Consists of a set of static HTML, JavaScript, and CSS files. Generally
 served from an Apache server, but there is nothing special about Apache that makes Deck work.
 Replace with your favorite HTTP(S) server if you'd like.  The Javascript being an SPA [Single Page Application](https://en.wikipedia.org/wiki/Single-page_application) is going to do 
 the communication with your identity provider.  Which IDP is determined by Gate.

1. **Gate**: Spinnaker's API Gateway. All traffic (including traffic generated from Deck) flows
through Gate. It is the point at which _authentication_ is confirmed and one point (of several)
where _authorization_ is enforced.  

1. **Identity Provider**: Your organization's OAuth 2.0, SAML 2.0, or LDAP service. X.509
client certificates can be used in addition to any of these services, or used standalone.

## Incognito mode

![Incognito logo](./incognito.png){:width="50px"}

Getting the authentication working rarely happens on the first try. Each login attempt
 during configuration (or development) causes a new session to be established in Gate's session
 repository. Re-using these sessions is undesirable when testing configuration changes.

We highly recommend using Google Chrome's [Incognito
mode](https://support.google.com/chrome/answer/95464?source=gsearch&hl=en)
when working with configuration changes.

1. Open a new Incognito window.
1. Navigate to your Spinnaker's Deck endpoint.
1. Observe behavior and make configuration change. Restart affected Spinnaker service.
1. Close Incognito window.
1. Repeat from step 1.

A common issue with Incognito windows is that they _all share the same cookie jar_. This means that
 when you want to test a new configuration change, you need to close **_all_** Incognito windows.
 Otherwise, the session cookie will not be deleted.


## Available Options
* Methods
    * [OAuth 2.0/OIDC](/docs/setup/other_config/security/authentication/oauth/) - The main examples are Google & GitHub endpoints.  
    * [SAML](/docs/setup/other_config/security/authentication/saml/) - Lots of examples on this with one of the most prevalent being Okta.  
    * [LDAP](/docs/setup/other_config/security/authentication/ldap/) - This covers Active Directory and other LDAP servers, such as OpenLDAP.
    * [Google IAP](/docs/setup/other_config/security/authentication/iap/) - When Gate runs behind Google Cloud Identity-Aware Proxy.
    * [X.509](/docs/setup/other_config/security/authentication/x509/) - Often used for client or application communications.  Can operate in conjunction with other authentication methods.  

## Next steps

Set up [Authorization](/docs/setup/other_config/security/authorization/).

Learn how to configure Spinnaker to communicate over [SSL](/docs/setup/other_config/security/ssl).

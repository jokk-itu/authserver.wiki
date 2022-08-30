```mermaid
sequenceDiagram
actor EndUser
participant RelayingParty as RP
participant ProtectedResource as PR
participant OpenIDProvider as OP
EndUser->>RelayingParty: Open App
RelayingParty->>ProtectedResource: Get data
ProtectedResource->>RelayingParty: Challenge 401
RelayingParty->>OpenIDProvider: Authorize endpoint
EndUser->>OpenIDProvider: Login
OpenIDProvider->>RelayingParty: Redirect 302 with code
RelayingParty->>OpenIDProvider: Post Token endpoint
OpenIDProvider->>RelayingParty: Ok 200 with tokens
RelayingParty->>ProtectedResource: Get data
ProtectedResource->>RelayingParty: Ok 200 with data
```

## Core

Implemented as depicted in the [OAuth 2.0 Specification](https://datatracker.ietf.org/doc/html/rfc6749#section-4.1).
<br>
Implemented as depicted in the [OAuth 2.1 Specification](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-05).

The flow is initiated by requesting the authorize endpoint, then receive an authorizatio code, at last request the token endpoint with the authorization code, at last receive access and refresh tokens.

## PKCE

Implemented as it is depicted in the [PKCE Specification](https://datatracker.ietf.org/doc/html/rfc7636).

The logic is used in the authorization code flow, and it is <b>required</b>.

## OpenId Connect

Implemented as depicted in the [OpenId Connect v1.0 Specification](https://openid.net/specs/openid-connect-core-1_0.html#CodeFlowAuth).

The logic is used in the authorization code flow, and it is <b>required</b>.
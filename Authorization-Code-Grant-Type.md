```mermaid
sequenceDiagram
actor EndUser
participant RelayingParty as RP
participant ProtectedResource as PR
participant OpenIDProvider as OP
EndUser->>RelayingParty: Open App
RelayingParty->>ProtectedResource: GET data
ProtectedResource->>RelayingParty: Challenge 401
RelayingParty->>OpenIDProvider: Authorize endpoint
EndUser->>OpenIDProvider: Login
OpenIDProvider->>RelayingParty: Code response
RelayingParty->>OpenIDProvider: Token endpoint
OpenIDProvider->>RelayingParty: Token response
RelayingParty->>ProtectedResource: Get data
ProtectedResource->>RelayingParty: data Response
```

## Core

Implemented as depicted in the [OAuth 2.0 Specification](https://datatracker.ietf.org/doc/html/rfc6749#section-4.1).
Implemented as depicted in the [OAuth 2.1 Specification](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-05).

The flow is initiated by requesting the authorize endpoint, then receive an authorizatio code, at last request the token endpoint with the authorization code, at last receive access and refresh tokens.

## PKCE

Implemented as it is depicted in the [PKCE Specification](https://datatracker.ietf.org/doc/html/rfc7636).

The logic is used in the authorization code flow, and it is <b>required</b>.

### CodeChallengeMethod

The value must be S256.
It is sent to the authorize endpoint as a query parameter.

### CodeChallenge

The code verifier is hashed using the codechallengemethod, and becomes the codechallenge.
It is sent to the authorize endpoint as a query parameter.

### CodeVerifier

The code verifier is sent to the token endpoint in the client's backchannel.

## OpenId Connect

Implemented as depicted in the [OpenId Connect v1.0 Specification](https://openid.net/specs/openid-connect-core-1_0.html#CodeFlowAuth).

The logic is used in the authorization code flow, and it is <b>required</b>.

### Nonce

A value which it used globally once, and is sent to the authorize endpoint.
It is then stored in the database, and thus making sure it is never used again.
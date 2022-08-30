```mermaid
sequenceDiagram
actor EndUser
participant RelayingParty as RP
participant ProtectedResource as PR
participant OpenIDProvider as OP
EndUser->>RelayingParty: Open App
RelayingParty->>ProtectedResource: Get data using expired access token
ProtectedResource->>RelayingParty: Challenge 401
RelayingParty->>OpenIDProvider: Post Token endpoint
OpenIDProvider->>RelayingParty: Ok 200 with tokens
RelayingParty->>ProtectedResource: Get data
ProtectedResource->>RelayingParty: Ok 200 with data
```

## Core

Implemented by the [OAuth 2.0 specification](https://datatracker.ietf.org/doc/html/rfc6749#section-6).
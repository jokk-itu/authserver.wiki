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

1. The EndUser opens the app and navigates to a protected resource. Whether, it is protected on its own or requests a protected resource externally.
Then a response 401 is returned, indicating the access token is expired.
2. The client requests the token endpoint, with the stored refresh token.
3. The OpenIdProvider returns a response 200 with new tokens.
4. The client sends a new request to the protected resource and receives a response 200 with the data.

## Core

Implemented by the [OAuth 2.0 specification](https://datatracker.ietf.org/doc/html/rfc6749#section-6).
## Introduction

Allows confidential clients which do not use resource owners, to allow themselves authorization without interaction, by simply requesting the token endpoint for access tokens using client credentials.

## Specifications

[OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749).

## Client Credentials Flow

```mermaid
sequenceDiagram
participant RelayingParty as RP
participant OpenIDProvider as OP
RelayingParty->>OpenIDProvider: Request token endpoint
OpenIDProvider->>RelayingParty: Response with access token
```
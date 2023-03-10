## Introduction

The standard grant type and preferred in most use cases. In short the client redirects the user to the authorize endpoint,
after login an authorization code is sent back to the client, at last the client requests the token endpoint for tokens.

## Specifications

[PKCE Specification](https://datatracker.ietf.org/doc/html/rfc7636).
<br>
[OpenId Connect v1.0 Specification](https://openid.net/specs/openid-connect-core-1_0.html#CodeFlowAuth).
<br>
[OAuth 2.0 Specification](https://datatracker.ietf.org/doc/html/rfc6749#section-4.1).
<br>
[OAuth 2.1 Specification](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-05).
<br>
[Authorization Server Issuer Identification](https://datatracker.ietf.org/doc/html/rfc9207).

## Authorization Code Flow

```mermaid
sequenceDiagram
actor EndUser
participant RelayingParty as RP
participant OpenIDProvider as OP
EndUser->>RelayingParty: Open App
RelayingParty->>OpenIDProvider: Authorize endpoint
EndUser->>OpenIDProvider: Login
OpenIDProvider->>RelayingParty: Formpost authorization code
RelayingParty->>OpenIDProvider: Post token endpoint
OpenIDProvider->>RelayingParty: Ok 200 with tokens
```

1. The Relaying Party requests the authorize endpoint of the OpenId provider
The request can look like the following:
```
GET /connect/authorize?client_id=test&state=beewbfw&nonce=njenweewcwecknoiv&code_challenge=bwebowebcew&code_challenge_method=S256&redirect_uri=https://localhost:5000/callback&response_mode=form_post
```
2. The OpenId Provider returns an HTML form, where the user posts a username and password to authenticate. An authorization code is generated and sent back to the Relaying Party, according to the response_mode parameter.
3. The Relaying Party then requests the OpenId Provider's token endpoint. The request can look like the following: 
```
POST /connect/token HTTP/1.1
Content-Type: application/x-www-form-urlencoded
Accept: application/json

client_id=test
&client_secret=secret
&code=bjhberhbehvber
&grant_type=code
&code_verifier=bgwebuwbefibewfiuwebi
&redirect_uri=http://localhost:5002/callback
```

4. The OpenId Provider then returns a response with three tokens: id, refresh and access. The response can look like the following:
```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "access_token": "eyngnworngoweinowng",
  "refresh_token": "eybvnwonvwoenoiewnf",
  "id_token": "eyfbovnrewovnwoinoiewfn",
  "expires_at": "2022-09-03 01:10:15:00000",
  "token_type": "Bearer"
}
```
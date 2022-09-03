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

1. EndUser opens app and tries to access protected content, which requires an autenticated user.
2. A challenge is then returned, which is either returned from a Protected Resource or directly in the Relaying Party.
3. The Relaying Party then requests the authorize endpoint of the OpenId provider. The OpenId Provider returns an HTML form, where the user posts a username and password to authenticate. An authorization code is generated and redirected back to the Relaying Party.
The post request can look like the following:
```
POST /connect/v1/authorize?response_type=code&client_id=test&redirect_uri=http://localhost:5002/callback&scope=openid&state=nwieoniewf&code_challenge=nenwioenfoiewnfoio&code_challenge_method=S256&nonce=noienoiwnefoiwenf HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=nwefinwfiuewnf&passwordniufiuwebfiuewf
```

The redirect request can look like the following:
```
HTTP/1.1 302 FOUND
Location: http://localhost:5002/callback?code=wjebfwefwnf&state=nwefwnfjewnf
```
4. The Relaying Party then requests the OpenId Provider's token endpoint. The request can look like the following: 
```
POST /connect/v1/token HTTP/1.1
Content-Type: application/x-www-form-urlencoded
Accept: application/json

client_id=test
&client_secret=secret
&code=bjhberhbehvber
&grant_type=code
&code_verifier=bgwebuwbefibewfiuwebi
&redirect_uri=http://localhost:5002/callback
```

5. The OpenId Provider then returns a response with three tokens: id, refresh and access. The response can look like the following:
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
6. The Relaying party then requests the Protected Resource and sends along the access token. The request can look like the following:
```
GET /secret HTTP/1.1
Accept: application/json
```
7. The Protected Resource returns a response with the protected data. The response can look like the following:
```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "secret": "secret"
}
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
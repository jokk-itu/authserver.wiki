```mermaid
sequenceDiagram
actor EndUser
participant RelayingParty as RP
participant OpenIDProvider as OP
EndUser->>RelayingParty: Open app
RelayingParty->>OpenIDProvider: Get UserInfo endpoint
OpenIDProvider->>RelayingParty: Ok 200 with claims
```

1. The EndUser opens the app, and must be logged in and in possession of a valid access token.
2. The RP then requests the OP on the UserInfo endpoint with an access token in the authorization header. The get request can look like the following:
```
GET /connect/v1/userinfo HTTP/1.1
Authorization: Bearer eynvwnvoiewvnwvbovow
Accept: application/json
```
3. The OP then returns an Ok 200 response with json encoded data, and the claims vary depending on the scopes in the access token. The response can look like the following, if the profile, email and phone scopes are present in the access_token:
```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "nameidentifier": "DCC090A3-7555-4D86-9105-BEFC315A9288",
  "name": "John Doe",
  "givenname": "John",
  "surname": "Doe",
  "streetaddress": "Baker Street, 41",
  "role": "Administrator",
  "role": "Default",
  "dateofbirth": "01-01-2000",
  "locality": "en-GB",
  "email": "johndoe@gmail.com",
  "mobilephone": "12345678"
}
```

List of possible claims:
| ClaimType           | Scope                | Description                           |
|:--------------------|:---------------------|:--------------------------------------|
|NameIdentifier       |                      | A unique identifier of the user       |
|Name                 | Profile              | The full name                         |
|SurName              | Profile              | The last name                         |
|GivenName            | Profile              | The first name                        |
|StreetAddress        | Profile              |                                       | 
|Role                 | Profile              | There can occur multiple entries of a role object in the claims object|
|DateOfBirth          | Profile              | In the format YYYY-MM-DD|
|Locality             | Profile              | Location of the end user
|Email                | Email                ||
|MobilePhone          | Phone                ||


Implemented as depicted in the [OpenId Connect Core Specification](https://openid.net/specs/openid-connect-core-1_0.html#UserInfo)
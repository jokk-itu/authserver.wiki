## Introduction

Used for owners of the relaying party, to manage information regarding the relaying party, such as scopes, grant types and so on.

The OP will expose four endpoints. Create, Update, Read and Delete clients.

## Specifications

Implemented as depicted in the [Client Registration Specification OpenId Connect](https://openid.net/specs/openid-connect-registration-1_0.html).

Implemented as depicted in the [Client Management Specification OAuth 2.0](https://datatracker.ietf.org/doc/html/rfc7592).

Implemented as depicted in the [Client Registration Specification OAuth 2.0](https://datatracker.ietf.org/doc/html/rfc7591).

## Terminology

### Client Registration Endpoint

Endpoint where a client can be registered.

### Client Configuration Endpoint

Endpoint where the client owner can update, read and delete the client.

### Registration Access Token

JWT which is returned upon completing registration of a client.
It can be used to edit the information of the client afterwards.

### Initial Access Token

JWT which is used to access the client registration endpoint.

## Detailed Design of Creating a Client

The flow of creating a client is as follows:
```mermaid
sequenceDiagram
actor EndUser
participant OpenIDProvider as OP
EndUser->>OpenIDProvider: Post client registration endpoint
OpenIDProvider->>EndUser: Created 201 with client information
```

1. The EndUser sends an HTTP Put request to the configuration client endpoint with a registration access token as an authorization header. The Get request can look like the following:
```
POST /connect/client/register HTTP/1.1
Accept: application/json
Authorization: Bearer eynwenbovibwwib

{
    "redirect_uris": ["http://localhost:5002/callback],
    "response_types": ["code"],
    "grant_types": ["authorization_code", "refresh_token"],
    "application_type": "web",
    "contacts": ["test@gmail.com"],
    "client_name": "test",
    "policy_uri": "http://localhost:5002/policy",
    "tos_uri": "http://localhost:5002/tos",
    "subject_type": "public",
    "token_endpoint_auth_method": "client_secret_post",
    "scope": "openid api1 identity-provider"
}
```

2. The OP response with a 200 Ok response with client information in json format. The response can look like the following:
```
HTTP/1.1 201 Created
Content-Type: application/json
Location: http://localhost:5000/connect/client/configuration

{
    "client_id": "test",
    "client_secret": "secret",
    "client_secret_expires_at": 0m
    "registration_access_token": "eywbbwoenoewnigfo",
    "registration_client_uri": "http://localhost:5000/connect/client/configuration"
}
```

## Detailed Design of Updating a Client

The flow of updating a client is as follows:
```mermaid
sequenceDiagram
actor EndUser
participant OpenIDProvider as OP
EndUser->>OpenIDProvider: Put client configuration endpoint
OpenIDProvider->>EndUser: Ok 200 with client information
```

1. The EndUser sends an HTTP Put request to the configuration client endpoint with a registration access token as an authorization header. The Get request can look like the following:
```
PUT /connect/client/configuration HTTP/1.1
Authorization: Bearer eynwenbovibwwib

{
    "redirect_uris": ["http://localhost:5002/callback],
    "response_types": ["code"],
    "grant_types": ["authorization_code", "refresh_token"],
    "application_type": "web",
    "contacts": ["test@gmail.com"],
    "client_name": "test",
    "policy_uri": "http://localhost:5002/policy",
    "tos_uri": "http://localhost:5002/tos",
    "subject_type": "public",
    "token_endpoint_auth_method": "client_secret_post",
    "scope": "openid api1"
}
```

2. The OP response with a 200 Ok response with client information in json format. The response can look like the following:
```
HTTP/1.1 204 No Content
```


## Detailed Design of Reading a Client

```mermaid
sequenceDiagram
actor EndUser
participant OpenIDProvider as OP
EndUser->>OpenIDProvider: Get read client endpoint with registration access token
OpenIDProvider->>EndUser: Ok 200 with client information
```

1. The EndUser sends an HTTP Get request through a browser to the read client endpoint with a registration access token as an authorization header. The Get request can look like the following:
```
GET /connect/client/configuration HTTP/1.1
Accept: application/json
Authorization: Bearer eynwenbovibwwib
```
2. The OP response with a 200 Ok response with client information in json format. The response can look like the following:
```
HTTP/1.1 200 OK
Content-Type: application/json

{
  redirect_uris: ["http://localhost:5002/callback"],
  "token_endpoint_auth_method": "client_secret_post",
  "grant_types": ["authorization_code", "refresh_token"],
  "response_types": ["code"],
  "client_name": "test",
  "scope": "openid identity-provider api1",
  "contacts": ["test@gmail.com"],
  "tos_uri": "http://localhost:5002/tos",
  "policy_uri": "http://localhost:5002/policy_uri",
  "application_type": "web",
  "subject_type": "public",
  "client_id": "client_id",
  "client_secret": "secret",
  "client_secret_expires_at": 0
}
```

## Detailed Design of Deleting a Client

```mermaid
sequenceDiagram
actor EndUser
participant OpenIDProvider as OP
EndUser->>OpenIDProvider: Delete client endpoint with registration access token
OpenIDProvider->>EndUser: No Content 204
```

1. The EndUser sends an HTTP Delete reuqest through a browser to delete client endpoint with a registration access token as an authorization header. The Delete request can look like the following:
```
DELETE /connect/client/configuration HTTP/1.1
Authorization: Bearer eybwoinbwevbewui
```
2. The OpenIDProvider returns a 204 No Content response. The response can look like the following:
```
HTTP/1.1 204 No Content
```
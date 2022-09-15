## Introduction

Used for owners of the relaying party, to manage information regarding the relaying party, such as scopes, grant types and so on.

The OP will expose three endpoints. Create, Update and Read clients.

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
EndUser->>OpenIDProvider: Get client registration endpoint
OpenIDProvider->>EndUser: Ok 200 with html form
EndUser->>OpenIDProvider: Post client registration endpoint
OpenIDProvider->>EndUser: Created 201 with client information
```

1. The EndUser sends an HTTP Get request through the browser to the registration client endpoint with an initial access token as an authorization header. The Get request can look like the following:
```
GET /connect/client/create HTTP/1.1
Accept: application/html
Authorization: Bearer eywoeinwonv
```

2. The OP sends an HTTP Ok response with a client registration form in html.
The Ok response can look like the following:
```
HTTP/1.1 200 OK
Content-Type: application/html

<html><head>...</head><body>...</body></html>
```

3. The EndUser sends an HTTP Put request through a browser to the configuration client endpoint with a registration access token as an authorization header. The Get request can look like the following:
```
POST /connect/client/create HTTP/1.1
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
    "token_endpoint_auth_method": "client_secret_post"
}
```

4. The OP response with a 200 Ok response with client information in json format. The response can look like the following:
```
HTTP/1.1 201 Created
Content-Type: application/json
Location: http://localhost:5000/connect/client/

{
    "client_id": "test",
    "client_secret": "secret",
    "client_secret_expires_at": 0m
    "registration_access_token": "eywbbwoenoewnigfo"
}
```

<br>

List of input fields to fill out, resulting in registrating the client.

### Redirect Uris

A text input field, allowing for multiple redirect uris.

### Response Types

A disabled text input field, which is of value "code".
It is the only allowed response type.

### Grant Types

A select input field, allowing for multiple grant types.
The options are: authorization_code and refresh_token.

### Application Type

A group of radio buttons, allowing for one option to be picked.
The options are: web, native and user-agent.

### Contacts

A text input field, allowing for multiple email addresses to be written.

### Client Name

A text input field, allowing for a unique name to be specified for the client.

### Policy Uri

A text input field, allowing for a uri to be specified, pointing to a privacy policy site of the client.

### TOS Uri

A text input field, allowing for a uri to be specified, pointing to a terms of service site of the client.

### Subject Type

A disabled text input field, which shows the value "public".

### Token Endpoint Auth Method

A disabled text input field, which shows the value "client_secret_post".


## Detailed Design of Updating a Client

The flow of updating a client is as follows:
```mermaid
sequenceDiagram
actor EndUser
participant OpenIDProvider as OP
EndUser->>OpenIDProvider: Get client configuration endpoint
OpenIDProvider->>EndUser: Ok 200 with html form
EndUser->>OpenIDProvider: Put client configuration endpoint
OpenIDProvider->>EndUser: Ok 200 with client information
```

1. The EndUser sends an HTTP Get request through the browser to the configuration client endpoint with a registration access token as an authorization header. The Get request can look like the following:
```
GET /connect/client/update HTTP/1.1
Accept: application/html
Authorization: Bearer eywoeinwonv
```

2. The OP sends an HTTP Ok response with a client configuration form in html.
The Ok response can look like the following:
```
HTTP/1.1 200 OK
Content-Type: application/html

<html><head>...</head><body>...</body></html>
```

3. The EndUser sends an HTTP Put request through a browser to the configuration client endpoint with a registration access token as an authorization header. The Get request can look like the following:
```
PUT /connect/client/update HTTP/1.1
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
    "token_endpoint_auth_method": "client_secret_post"
}
```

4. The OP response with a 200 Ok response with client information in json format. The response can look like the following:
```
HTTP/1.1 204 No Content
```

The following fields will be displayed in the same format as when registrating the client. The fields which allow for update will not be disabled, unless specified otherwise further in the design.

### Redirect Uris

A text input field, allowing for multiple redirect uris.

### Response Types

A disabled text input field, which is of value "code".
It is the only allowed response type.

### Grant Types

A select input field, allowing for multiple grant types.
The options are: authorization_code and refresh_token.

### Application Type

A group of radio buttons, allowing for one option to be picked.
The options are: web, native and user-agent.

### Contacts

A text input field, allowing for multiple email addresses to be written.

### Client Name

A text input field, allowing for a unique name to be specified for the client.

### Policy Uri

A text input field, allowing for a uri to be specified, pointing to a privacy policy site of the client.

### TOS Uri

A text input field, allowing for a uri to be specified, pointing to a terms of service site of the client.

### Subject Type

A disabled text input field, which shows the value "public".

### Token Endpoint Auth Method

A disabled text input field, which shows the value "client_secret_post".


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
  "jwks_uri": "http://localhost:5000/.well-known/jwks",
  "application_type": "web",
  "subject_type": "public",
  "client_id": "client_id",
  "client_secret": "secret",
  "registration_access_token": "eywiebwiebvwebvewovn",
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
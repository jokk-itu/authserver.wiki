## Introduction

## Specifications

[RP Initiated Logout](https://openid.net/specs/openid-connect-rpinitiated-1_0.html).

## Terminology

## RP Initiated Logout

The endpoint for initiating logout is defined in the discovery document in the property 'end_session_endpoint'.
It is defined as a GET and POST endpoint.

A GET request can look like the following:
```

```

A POST request can look like the following:
```
```

### Supported Parameters

* IdTokenHint
dd
* ClientId
d
* State
d
* PostLogoutRedirectUri
d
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

During logout no interaction is needed by the end user, and a request to the end session endpoint always results in ending the session at the OP and all authorized clients.

### Supported Parameters

<table>
<tr>
<th>Parameter Name</th>
<th>Is required</th>
<th>Description</th>
</tr>
<tr>
<td>IdTokenHint</td>
<td>Yes</td>
<td>The id_token from a successful token request.</td>
</tr>
<tr>
<td>ClientId</td>
<td>Yes</td>
<td></td>
</tr>
<tr>
<td>State</td>
<td>Yes</td>
<td></td>
</tr>
<tr>
<td>PostLogoutRedirectUri</td>
<td>Yes</td>
<td></td>
</tr>
</table>
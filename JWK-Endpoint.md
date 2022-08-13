The JWK endpoint is an HTTP GET endpoint to return a JSON encoded array of JWK.
The JWK is formatted as depicted in the [JWK Specification](https://datatracker.ietf.org/doc/html/rfc7517).

The array always returns three keys. The first is the newest key which has expired. This is important for resources which has received a JWT which is signed by an expired key. 
The second JWK is the currently used for signing JWT.
The third JWK is the next in line, when the current JWK expires.

The format of a JWK is as follows:
```
{
  "kty": "RSA",
  "use": "sig",
  "kid": 1,
  "alg": "RS256",
  "n": "RANDOM MODULUS",
  "e": "AQAB"
}
```

kty is used to identify the type of the JWK, and will always be "RSA".
<br>
use is used to identify the usage of the JWK, and will always be "sig".
<br>
kid is used as an identifier for the JWK, and is dynamic.
<br>
alg is used to identify the used algorithm for signing JWT, and will always be "RS256".
<br><br>

n is the modulus of the RSA public key. It is BASE64URL encoded and follows the [JWA specification](https://datatracker.ietf.org/doc/html/rfc7518#section-6.3.1.1).
<br>
e is the exponent of the RSA public key. It is BASE64URL encoded and follows the [JWA specification](https://datatracker.ietf.org/doc/html/rfc7518#section-6.3.1.2).
<br>
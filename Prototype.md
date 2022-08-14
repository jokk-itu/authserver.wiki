In the folder 'TestSystem', there resides a WebApp which acts as a confidential client and a WebApi which acts as a protected resource.

## WebApp

The WebApp uses OpenId Connect as middleware to authenticate.
It has two pages. One to show anonymous data, which does not require an authenticated user, 
and a secret page which requires an authenticated user.

## WebApi

The WebApi uses JwtBearer middleware to handle the validity of access tokens.
It has two endpoints. One which is anonymous and one which requires an access token.
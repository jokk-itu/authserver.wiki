In the folder 'TestSystem', there resides a WebApp which acts as a confidential client and a WebApi which acts as a protected resource.

## WebApp

It consists of a single MVC ASPNET Core WebApp.
The App uses OpenId Connect as middleware to authenticate.
It has two pages. One to show anonymous data, which does not require an authenticated user, 
and a secret page which requires an authenticated user.

## SinglePageApp

It consists of a ASPNET Core API hosting a WASM app.
The API utilizes the BFF pattern. It controls the authorization code flow with the OP and acts as a reverse-proxy using YARP.
The WASM client only communicates with the BFF API. It has two pages, one page to show anonymous data and another to show protected data.

## ProtectedResources

### WeatherService
The Api uses JwtBearer middleware to handle the validity of access tokens.
It has an anonymous endpoint with random weather, and a protected endpoint with random insane weather.
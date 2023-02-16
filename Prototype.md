## Clients

### WebApp

It consists of a single MVC ASPNET Core WebApp.
The App uses OpenId Connect as middleware to authenticate.
It has two pages. One to show anonymous data, which does not require an authenticated user, 
and a secret page which requires an authenticated user.

### Blazor.BFF

It consists of a ASPNET Core API hosting a WASM app.
The API utilizes the BFF pattern. It controls the authorization code flow with the OP and acts as a reverse-proxy using YARP.
The WASM app only communicates with the BFF API.

### Svelte.BFF

It consists of a ASPNET Core API hosting Svelte static files.
The API utilizes the BFF pattern. It controls the authorization code flow with the OP and acts as a reverse-proxy using YARP.
The Svelte app only communicates with the BFF API.

### Hybrid Blazor App

It consists of a Hybrid Blazor App for Windows. It acts a native client, and uses the authorization code flow with the OP.

### WorkerService

It consists of a .NET Worker service and uses the client credentials flow with the OP.

## ProtectedResources

### WeatherService
The Api uses JwtBearer middleware to handle the validity of access tokens.
It has an anonymous endpoint with random weather, and a protected endpoint with random insane weather.
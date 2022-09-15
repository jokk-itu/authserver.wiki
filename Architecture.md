## AuthorizationServer

The Authorizationserver is an MVC webapp and webapi.
It both serves razorpage views, eg. when signing in users, or during sign up.
It also exposes a discovery page, with no views, hence it is also a webapi.

The internals are build on the principles of clean architecture.

### Domain

Contains entities of the domain model and constants regarding the domain of OpenId and OAuth.

### Infrastructure

Contains logic to communicate with the database and the construction of codes and tokens.

### WebApp

Contains endpoints and views.
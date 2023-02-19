## AuthorizationServer

The Authorizationserver is an MVC webapp and webapi.

The internals are build on the principles of clean architecture.

### Infrastructure

Uses the MediatR design pattern to abstract logic away from the endpoints on the API.
The main focal point is the RequestHandler when handling one thing, thus utilizing the Single Responsibility Pattern.
This way an endpoint can call several RequestHandlers.
If RequestHandlers use the same logic, then that logic is placed inside a Service or a Builder.

A RequestHandler is built with a Command or Query to request the handler, a Response to return data and a validator to validate the request and business rules.
It is therefore a presumption that when executing the RequestHandler, everything has already been validated.


### WebApi

Handles endpoints and views.
Requests handlers through MediatR and transforms responses into OAuth compliant responses.

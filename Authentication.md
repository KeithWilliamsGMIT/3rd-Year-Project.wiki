This page describes how authentication was implemented in this project

### JSON Web Tokens
JSON Web Tokens (JWT) were used to authenticate users for this project due to their small footprint. A JWT is made up of three parts separated by periods. Each part is encoded in base 64. The three parts to a JWT are the
+ Header
+ Payload
+ Signature

### JWT authentication process
The following explains how JWT authentication works.
1. When the user logs in a JWT is created.
1. This JWT is then sent back to the client in the response body.
1. This JWT is stored on the client side.
1. The JWT is then sent in every subsequent request in the `Authorization` header with the `Bearer` schema.
1. Only requests with a valid JWT in the `Authorization` header can access restricted API endpoints.

### JWT authentication in Flask
The [JWT-Flask-Extended](https://github.com/vimalloc/flask-jwt-extended) library was used to handle JWT authentication for the back end. This library provided a very easy way to restrict certain API endpoints using the @jwt_required annotation.

### JWT authentication in Angular 2
An NPM library called [angular2-jwt](https://github.com/auth0/angular2-jwt) by OAuth was used to handle JWT authentication for the front end. This library was chosen because it provided a clear way of adding an authorised header to every HTTP request. It also came with other useful functions such as decoding JWT, checking their expiry date and getting the identity, or the current users username in this case.
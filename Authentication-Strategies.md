# Authentication Strategies

Authentication is the act of confirming that the claim of a single piece of data is true. There are various strategies and protocols in order to authenticate a user such as OAuth, WebADE, JWT Bearer, Kerberos and OpenID Connect. Each strategy has its own means of verifying the truth in claims.

## Strategies

Below are some of the commonly used authentication strategies.

* [JSON Web Token](JWT-Overview)
* [OAuth2](OAuth2-Overview)
* [WebADE](WebADE-Access)

### OpenID Connect

OpenID Connect, or OIDC, is an authentication layer on top of the OAuth2 authorization framework ([RFC 3749](https://tools.ietf.org/html/rfc6749)). OIDC provides computing clients the ability to verify an identity as well as acquire basic profile information about the user through RESTful network traffic. A relatively quick introduction to OIDC can be found [here](https://openid.net/connect) and the full core specification can be found [here](https://openid.net/specs/openid-connect-core-1_0-final.html).

## OIDC/Stateless JWT Authentication Flow

A good strategy for handling authentication is using a combination of OpenID Connect and JWTs as a method of requesting an access token as well as allowing for stateless client authorization to protected API resources ([RFC 7523](https://tools.ietf.org/html/rfc7523)). As such, using an OIDC flow to acquire a JWT access token, and then using the JWT access token for authorized resources is a solid strategy for handling both authentication and authorization. Likewise, using a refresh token to refresh expired JWT access tokens also allows for seamless session refreshing and improves security by minimizing the window of time a JWT access token is valid. The following apps currently use this flow:

* [GETOK](https://github.com/bcgov/nr-get-token/)

### Login

![OpenID Connect Flow](images/oidc-flow.png)

### Stateless Authorization

![JWT Access](images/jwt-access.png)

### Refresh Token Flow

![JWT Refresh](images/jwt-refresh.png)

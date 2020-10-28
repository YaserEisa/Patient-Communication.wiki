Notes on tokens for authorization and authentication.

# Project Usage
Will be using JSON Web Tokens (JWT), RFC 7519 - https://jwt.io/introduction/

Ruby gems work with Devise, current candidate is devise-jwt: https://github.com/waiting-for-dev/devise-jwt

Implement [stateless authentication](https://medium.com/@marcus.cavalcanti/stateless-authentication-for-microservices-9914c3529663).

# Introduction

Token, digitally signed. Service uses it to authenticate/authorize. Note that no secret information should be in the token, since it's readable by all.

Three parts for xxxxx.yyyyy.zzzzz:
1. Header
2. Payload
3. Signature

It's three Base64-URL strings separated by dots that can be easily passed in HTML and HTTP:
![Encoded JTW Example](https://cdn.auth0.com/content/jwt/encoded-jwt3.png)

There are online debuggers that can interpret the Base64 into JSON.

Use by sending the JWT, typically in the Authorization header using the Bearer schema.
![Diagram how JWT obtained and used to access APIs](https://cdn2.auth0.com/docs/media/articles/api-auth/client-credentials-grant.png)

# Token Info

Tokens claims:
* fill out registered claims
* figure out other claims (unique identifier and/or login, user type/permission level) 

API expects:
1. UUID
2. User profile and/or user type
3. Token

API returns:
1. Valid/Invalid
2. Expiration time (?)

# To Do
* What are the claims? Probably correspond with model/database info
* How long should tokens be good for?

# References:
* https://emediadesign.co/rails-devise-and-jwt/
* https://medium.com/@nandhae/2019-how-i-set-up-authentication-with-jwt-in-just-a-few-lines-of-code-with-rails-5-api-devise-9db7d3cee2c0


# Concepts
- authentication vs authorization - https://auth0.com/intro-to-iam/authentication-vs-authorization/
  - **Authentication** is the process of confirming the identity of a user or a device (i.e., an entity) by showing "credentials"/"factors":
    - presenting a hard to fake object: ID, passport, papers, sigil, ring, badge
    - you own a device (like a mobile phone so you can receive an SMS with a code)
    - showing the system that you know something
      - username and password
      - some tokes printed (like in two factor auth where you generate a list)
      - responding questions about your account (bank) your history(windows asking your pet name)
  - **Authorization** refers to the process of verifying what resources entities (users or devices) can access, or what actions they can perform, i.e., their access rights.
    - usually authorization is handled by tickets/security tokens.
    - security tokens
      - <img src="https://images.ctfassets.net/cdy7uua7fh8z/3sf7RRsy81bt3zcXMnHUSe/2171fdab4ffeb0987c329aa897038abc/rt-and-at.png" width="300"> ([from][tokens-diagram]) - In the diagram above, SPA = Single-Page Application; AS = Authorization Server; RS = Resource Server; AT = Access Token; RT = Refresh Token.
      - oauth2 uses access and refresh tokens that are opaque
      - oidc (open id connect) uses ID tokens that contain identity data
      - **Access tokens** are issued to third-party clients by an authorization server with the approval of the resource owner. The client uses the access token to access the protected resources hosted by the resource server.
        - some are JSON Web Token (JWT)
      - **Refresh Tokens** are credentials used to obtain access tokens. Refresh tokens are issued to the client by the authorization server and are used to obtain a new access token when the current access token becomes invalid or expires, or to obtain additional access tokens with identical or narrower scope.
        - https://auth0.com/learn/refresh-tokens/
      - https://auth0.com/docs/security/tokens
      - https://developer.okta.com/blog/2020/12/21/beginners-guide-to-jwt
      - https://openid.net/specs/openid-connect-core-1_0.html#OfflineAccess
      - https://stackoverflow.com/questions/38986005/what-is-the-purpose-of-a-refresh-token
      - https://www.rfc-editor.org/rfc/rfc6749#section-1.4
      - http://www.ietf.org/mail-archive/web/oauth/current/msg06687.html
      - [refresh-tokens-what-are-they-and-when-to-use-them][tokens-diagram]
  - types of tokens
    - JWT - JSON Web Token - https://jwt.io/introduction
      - JSON Web Token (JWT) - https://datatracker.ietf.org/doc/html/rfc7519
      - JSON Web Token Best Current Practices - https://datatracker.ietf.org/doc/html/rfc8725
      - claims - statements about an entity (typically, the user) and additional data
        - registered claims - iss (issuer), exp (expiration time), sub (subject), aud (audience), see rfc7519
        - public claims - https://www.iana.org/assignments/jwt/jwt.xhtml
        - private claims - rest
    - SWT - Simple Web Tokens - can only be symmetrically signed by a shared secret using the HMAC algorithm
    - SAML - Security Assertion Markup Language Tokens - xml
- PKI - Public Key Infrastructure

[tokens-diagram]: https://auth0.com/blog/refresh-tokens-what-are-they-and-when-to-use-them/

# Implementation spec
- [ ] The server should report that the **access token expired** (now it just fails with 500 - `Failed to create XUserInfo from token` caused by `Token is not active` )
- [x] The client should use it's refresh token to get a new access token
- [ ] strategies to get new access token **from best to worst**
  1. [ ] client decodes jwt token and find outs the expiration moment
  2. [ ] server returns 401 - upon the expiration message returned by server with 401 - https://stackoverflow.com/questions/8855297/token-expired-json-rest-api-error-code
  3. [x] client has an expiration policy - automatically via a configurable timeout in client
     - is already implemented like that but we should let the authorization server to decide the expiration policy that will be used to set the expiration inside **jwt token**
  4. [ ] client uses refresh token - the server could return a new access token directly => only if it receives a refresh token => but this is a bad practice

# Tools
- https://jwt.io/ online token decoding
- https://token.dev/
- https://www.ssllabs.com/ssltest/analyze.html?d=roweb-iam-stage.revomatico.com
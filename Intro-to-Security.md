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
      - **Access Tokens vs Refresh Tokens**
        - It looks like the essential distinction between them (in 2021) is that **Refresh Tokens are revokable**. For this reason they are not so efficient to be obtained (think numberOfUsers multiplied by numberOfCallsPerSecond) and they behave like session tokens that must be maintained and distributed. This state support revocability: you can delete all existing sessions for a user or for all users and force a complete re-authentication if in doubt. Meanwhile the access tokens can be checked on the spot (with a lesser network effort) but they plant a non-revokable window that must be as short as possible.
        - The initial difference (2007-2014ish?) was in the fact that refresh tokens where laying in a backend server that needed to do actions in background on behalf of a user. The refresh token in that case was safer and couldn't be stolen by a client app and was paired also with a client id and client secret.
        - The best analysis on topic are
          - https://pragmaticwebsecurity.com/articles/oauthoidc/refresh-token-protection-implications.html
          - and https://auth0.com/blog/refresh-tokens-what-are-they-and-when-to-use-them/
          - https://mailarchive.ietf.org/arch/msg/oauth/vSmJ0zjQzZFjeFbRz_qpvjfpAeU/
      - Maybe we should switch the talk to **Revokable Tokens** vs **NonRevokable Tokens**
        - Since the **refresh and access tokens** are terms loaded with a lot of semantics a terminology shift could help?
          - **Revokable Tokens** - tokens that must be checked with authorization server
            - could be chained (see RTR - refresh token rotation)
            - can be used to create NonRevokable Tokens, but can also be used directly (when volumes are small and the check doesn't become a burden)
            - can be long lived but that depends on how often the user must be bothered with credentials (username/password) to get a new one
            - can be invalidated on RTR or any other suspect behavior
          - **NonRevokable Tokens** - tokens that are self contained and do not need to be checked with authorization server
            - are useful for big data, distributed servers/api calls to scale horizontally
            - should be short lived (since are non revokable)
          - ---
          - In 2020 it become accepted that refresh token can also exist in the browser (initially was offered for backend systems) - see https://pragmaticwebsecurity.com/articles/oauthoidc/refresh-token-protection-implications. Because of this the focus was switched from the "refreshability" (how would a backend in absence of a user prolong the access to an api) to "revokability".
          - So, to me it looks safer to read the **refresh tokens** as **Revokable Tokens** and **access tokens** as **Non-Revokable Tokens** (maybe **Fast Expiring Non Revokable Tokens**) .
          - As a side note about good practice in 2021 a system can always start with revokable tokens and move to non-revokable when the pressure on authorization server increases. 
      - References about tokens
        - https://auth0.com/docs/security/tokens
        - https://developer.okta.com/blog/2020/12/21/beginners-guide-to-jwt
        - https://openid.net/specs/openid-connect-core-1_0.html#OfflineAccess
        - https://stackoverflow.com/questions/38986005/what-is-the-purpose-of-a-refresh-token
        - https://www.rfc-editor.org/rfc/rfc6749#section-1.4
        - http://www.ietf.org/mail-archive/web/oauth/current/msg06687.html
        - [refresh-tokens-what-are-they-and-when-to-use-them][tokens-diagram]
  - types of tokens
    - JWT - JSON Web Token - https://jwt.io/introduction
      - JSON Web Signature (JWS) - https://datatracker.ietf.org/doc/html/rfc7515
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
# Analysis2
There are a lot of discussions related to what to do with access and refresh token.
The latest and clearest explanations I found are at 
- https://pragmaticwebsecurity.com/articles/oauthoidc/refresh-token-protection-implications.html

It looks like there is convergence on the fact that:
- both reach the client app (browser)
- refresh token should be sent only when a new access token is needed and only to the authorization server (so a specific path if is the same server)
- they could be stored in memory, cookies or storage (but will be accessible from javascript)
  - in memory is the most secure but they are lost when tab/browser is closed
  - as cookies - if used as cookies the client code doesn't need to know anything
    - **httpOnly** cookies to limit their use
    - refresh token should be only for authorization server and specific path
  - you must be careful to the javascript that you have
- if used as local storage the client must intercept calls and add them to header as **Bearer** tokens.
- Initially RefreshTokens where released to backend servers to be able to access resources on behalf of the user. But the backends were more secure. When used in browser they must be used with RTR.
- Also refresh tokens submits to revoking (also more expensive) meaning they must be checked by authorization server
  - a change of client-id and client-secret will invalidate them automatically
  - a clear of the valid refresh tokens will also invalidate the further use

Additional hints:
- **Refresh Token Rotation (RTR)** you could minimise the steal and use of refresh tokens by chaining them one after another. whenever someone wants to fork your chain you will discover by having an invalidated refresh token that will force a complete reauthentication
  - a refresh token should be used only once when a new refresh token is generated
  - when a bad refresh token is used all refresh tokens could be invalidated and the user forced to reauthenticate on all devices
   "There is a scalability reason, in that the access_token could be verifiable on the resource server without DB lookup or a call out to a central server, then the refresh token serves as the means for revoking in the "an access token good for an hour, with a refresh token good for a year or good-till-revoked."

There is a security reason, the refresh_token is only ever exchanged with authorization server whereas the access_token is exchanged with resource servers.  This mitigates the risk of a long-lived access_token leaking (query param in a log file on an insecure resource server, beta or poorly coded resource server app, JS SDK client on a non https site that puts the access_token in a cookie, etc) in the "an access token good for an hour, with a refresh token good for a year or good-till-revoked" vs "an access token good-till-revoked without a refresh token." - https://mailarchive.ietf.org/arch/msg/oauth/vSmJ0zjQzZFjeFbRz_qpvjfpAeU/ 


## Analysis1
In connection with #4295 . Now that the authorization token verification is done, after 1min, the token will expire.
- [ ] The server should report that the **access token expired** (now it just fails with 500 - `Failed to create XUserInfo from token` caused by `Token is not active` )
- [x] The client should use it's refresh token to get a new access token
  - [ ] current implementation (@maku2 ) returns only the access token while ignores refresh token.
    - From here https://auth0.com/docs/secure/tokens/refresh-tokens/get-refresh-tokens I deduce that both can be returned to the client app:
      - Access token will be used to call the resource server (in our case the backend server but all urls) - and it will be checked fast without further presure on the authorization server (keycloak)
      - Refresh token will be used to call the authorization server (in our case the backend server getAccess tokens) - and it will be slower since will translate into a call to the authorization serve (keycloak) and could also lead to a reauthentication
    - Anyway **both** are needed in the client, otherwise we will need a "session" mechanism in the intermediate layer that will create a 3rd token: session token and will keep in memory the connection between refresh token and session token.
- [ ] strategies to get new access token **from best to worst**
  - These strategies are analyzed extensively in oauth and are named **authorization flows**.
  - See more references on refresh vs access tokens
  - Considered Strategies/Options/Flows from best to worst:
  1. [ ] client decodes jwt token and find outs the expiration moment
  2. [ ] server returns 401 - upon the expiration message returned by server with 401 - https://stackoverflow.com/questions/8855297/token-expired-json-rest-api-error-code
     - [ ] #4356 if access token expires (or any 401) reason the userinfo is not called anymore, a refresh token should be called
  3. [x] client has an expiration policy - automatically via a configurable timeout in client
     - is already implemented like that but we should let the authorization server to decide the expiration policy that will be used to set the expiration inside **jwt token**
  4. [ ] client uses refresh token - the server could return a new access token directly => only if it receives a refresh token => but this is a bad practice

## References
- https://github.com/raisercostin/software-wiki/wiki/Intro-to-Security
- https://courses.pragmaticwebsecurity.com/courses/introduction-to-oauth-2-0-and-openid-connect
- https://openid.net/specs/openid-connect-core-1_0.html#OfflineAccess
- https://auth0.com/learn/refresh-tokens/
- authorization flows - https://auth0.com/docs/get-started/authentication-and-authorization-flow/which-oauth-2-0-flow-should-i-use
- refresh vs access tokens 
  - https://stackoverflow.com/questions/69800098/whats-the-whole-point-of-a-jwt-refresh-token
  - Common sense response - https://stackoverflow.com/questions/49290819/why-are-refresh-tokens-considered-insecure-for-an-spa
  - https://stackoverflow.com/questions/57650692/where-to-store-the-refresh-token-on-the-client
  - https://security.stackexchange.com/questions/194774/how-to-handle-refresh-tokens
  - Password Grant Auth flow ?
  - Authorization Code flow with PKCE - better
    - https://medium.com/@sadnub/simple-and-secure-api-authentication-for-spas-e46bcea592ad
  - https://auth0.com/blog/refresh-tokens-what-are-they-and-when-to-use-them/
  - https://stackoverflow.com/questions/3487991/why-does-oauth-v2-have-both-access-and-refresh-tokens/7209263#7209263
  - interesting response from a practical perspective https://stackoverflow.com/a/37901106/99248

# Tools
- https://jwt.io/ online token decoding
- https://token.dev/
- https://www.ssllabs.com/ssltest/analyze.html?d=roweb-iam-stage.revomatico.com
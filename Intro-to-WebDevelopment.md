# Concepts
- etag
# Web technologies:
  - tcp/ip
    - https://en.wikipedia.org/wiki/Internet_protocol_suite
    - https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers
    - https://eu.udacity.com/course/networking-for-web-developers--ud256
    - http://microchipdeveloper.com/tcpip:tcp-ip-five-layer-model
  - http
    - https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol
    - http - https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
    - https://code.tutsplus.com/tutorials/http-the-protocol-every-web-developer-must-know-part-1--net-31177
    - http rfc - https://www.w3.org/Protocols/rfc2616/rfc2616.html
  - html & browsers
    - https://developers.google.com/web/fundamentals/
- web tools
  - https://search.google.com
  - https://www.google.com/webmasters/tools
  - http://hotjar.com
  - https://analytics.google.com/

# Technology selection
- styling
  - http://csspre.com/compare/

# Http Headers - Content-Type
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type#Content-Type_in_HTML_forms

## MVC
- Model - View - Controller
  - `/routes`

    ```javascript
    users/profile/:id = Users.getProfile(id)
    ```
  - `/controllers`

    ```javascript
    class Users{
        function getProfile(id){
            profile = this.UserModel.getProfile(id)
            renderView('users/profile', profile)
    }
    ```
  - `/models`

    ```javascript
    class UserModel{
        function getProfile(id){
            data = this.db.get('SELECT * FROM users WHERE id = id')
            return data;
    }
    ```
  - `/views`
    - `/users`
      - `/profile`

        ```html
        <h1>{{profile.name}}</h1>
        <ul>
            <li>Email: {{profile.email}}</li>
            <li>Phone: {{profile.phone}}</li>
        </ul>
        ```
All middleware listed can be used as global or per route. Given division is just an example possible setup.

# For global use
- [logger.LogRequest](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/log/http.go#L9) Log request info
- [response.XSS](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/http/response/nosniff.go#L6) Add **xss** response header types
- [response.HSTS](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/http/response/hsts.go#L8) Add **Strict-Transport-Security** header
- [response.JSON](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/http/response/json.go#L9) Wraps handler and parse payload to **json** response
- [auth.BasicAuth(BasicAuthFunc)](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/auth/basic.go#L14) If **token** authorization header provided add**identity** to context
- [auth.Bearer("API", jwtService.Decode)](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/auth/token.go#L16) If **token** authorization header provided adds **identity** to context
- [auth.Query("authToken", jwtService.Decode)](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/auth/token.go#L51) If **authToken** query parameter provided adds **identity** to context
- [auth.Cookie("cookieName", jwtService.Decode)](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/auth/token.go#L74) If **authToken** cookie provided adds **identity** to context
- [recover.WithLogger(recover.New(), logger).WrapHandler]() Recovers from panic and logs error

# Per route
- [auth.Firewall("ADMIN")](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/auth/firewall.go#L12) Restricts given route for users with role **ADMIN**
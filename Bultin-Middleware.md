All middleware listed can be used as global or per route. Given division is just an example possible setup.
For use example please check [cmd/server/main.go](https://github.com/vardius/go-api-boilerplate/blob/master/cmd/server/main.go).

# For global use
- [logger.LogRequest](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/log/http.go#L9) Log request info
- [response.XSS](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/http/response/nosniff.go#L6) Add **xss** response header types
- [response.HSTS](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/http/response/hsts.go#L8) Add **Strict-Transport-Security** header
- [response.JSON](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/http/response/json.go#L9) Parse payload to **json** response
- [auth.BasicAuth](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/auth/basic.go#L14) If basic auth provided adds **identity** to context
- [auth.Bearer](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/auth/token.go#L16) If auth token within authorization header provided adds **identity** to context
- [auth.Query](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/auth/token.go#L51) If auth token within query parameter provided adds **identity** to context
- [auth.Cookie](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/auth/token.go#L74) If auth token within cookie provided adds **identity** to context
- [recover.WrapHandler](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/http/recover/panic_recover.go#L27) Recovers from panic

# Per route
- [auth.Firewall](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/auth/firewall.go#L12) Restricts given route for users with given role
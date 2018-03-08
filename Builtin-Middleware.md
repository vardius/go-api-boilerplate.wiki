All middleware listed can be used as global or per route. Given division is just an example possible setup.
For use example please check [cmd/proxy/main.go](https://github.com/vardius/go-api-boilerplate/blob/master/cmd/proxy/main.go).

# For global use
- [logger.LogRequest](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/common/log/http.go#L9) Log request info
- [response.XSS](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/common/http/response/nosniff.go#L6) Add **xss** response header types
- [response.HSTS](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/common/http/response/hsts.go#L8) Add **Strict-Transport-Security** header
- [response.JSON](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/common/http/response/json.go#L9) Parse payload to **json** response
- [authenticator.FromBasicAuth](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/common/security/authenticator/credential.go#L25) If basic auth provided adds **identity** to context
- [authenticator.FromHeader](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/common/security/authenticator/token.go#L31) If auth token within authorization header provided adds **identity** to context
- [authenticator.FromQuery](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/common/security/authenticator/token.go#L701) If auth token within query parameter provided adds **identity** to context
- [authenticator.FromCookie](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/common/security/authenticator/token.go#L96) If auth token within cookie provided adds **identity** to context
- [calm.RecoverHandler](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/common/calm/calm.go#L30) Recovers from panic

# Per route
- [firewall.GrantAccessFor](https://github.com/vardius/go-api-boilerplate/blob/master/pkg/common/security/firewall/firewall.go#L14) Restricts given route for users with given role
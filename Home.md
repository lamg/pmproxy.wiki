# PMProxy

- login
	- user: HTTP POST to /api/auth with `{"user":USER,"pass":PASSWORD}` in body
	- developer: `LocalHn.logXHF` at `local_handler.go`
- logout
	- user: HTTP DELETE to /api/auth
	- developer: `LocalHn.logXHF` at `local_handler.go`
- user info:
	- user: POST `/api/userInfo`
	- developer: `LocalHn.userInfoHF` at `local_handler.go` 
- reset consumption manually
- reset consumptions cyclically
- proxy limiting download in a period of time and limiting bandwidth
	- user: use host machine as HTTP proxy at `:8080`
	- developer: `PMProxy.ServeHTTP` at `proxy.go`
- start
	- admin: deploy according [instructions](#)
	- developer: main at `cmd/main.go`

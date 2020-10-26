# DuoGG API

현재는 로컬 기준입니다.

---

## POST - `/Login?name={name}`

### Argument
* name: 로그인 시도할 닉네임

### Riot Response Errors
* 400 : Bad Request
* 401 : Unauthorized
* 403 : Forbidden
* 404 : Data not found
* 405 : Method not allowed
* 415 : Unsupported media type
* 429 : Rate limit exceeded
* 500 : Internal server error
* 502 : Bad gateway
* 503 : Service unavailable
* 504 : Gateway timeout

### Custom Response Errors
* 512 : Invalid Object
* 513 : Invalid Argument
* 514 : Already Added
* 515 : Not Found
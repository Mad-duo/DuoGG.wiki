## POST - `/Auth/Login?name={name}`

### Argument
* name: Summoner Name

### Return Value
* id (String) : Encrypted summoner ID. Max length 63 characters.
* puuid (String) : Encrypted PUUID. Exact length of 78 characters.
* accountId (String) : Encrypted account ID. Max length 56 characters.
* name (String) : Summoner name.
* leagues (League Array) : Summoner Leagues Info
  * leagueId (String)
  * summonerId (String) : Player's encrypted summonerId.
  * summonerName (String)
  * queueType (String)
  * tier (String)
  * rank (String)
  * leaguePoints (Int)
  * wins (Int) : Winning team on Summoners Rift.
  * losses (Int) Losing team on Summoners Rift.
  * hotStreak (Boolean)
  * veteran (Boolean)
  * freshBlood (Boolean)
  * inactive (Boolean)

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
* 514 : Already Login
* 515 : Already Added
* 516 : Not Found

---

## POST - `/Auth/Logout`

### Return Value
* 200 : Ok

### Response Errors
* 400 : Bad Request
* 401 : Unauthorized
* 512 : Invalid Object
* 516 : Not Found
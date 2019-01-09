# .search(name, _params_)
> <https://xivapi.com/docs/Character#search>

***

# .get(id, _params_)
> <https://xivapi.com/docs/Character#character>

***

# .verification(id, _token_)
> <https://xivapi.com/docs/Character#verification>

Check a user's lodestone bio. If no token is provided, will simply return the bio text.
If a token is provided, will return true if the token matches the bio, and false if it doesn't.

Parameter | Type | Optional | Description
--- | --- | --- | ---
id | int | ✕ | The ID of the user to look for.
token | string | ✓ | The token to test against.

Example:
```
> character.verification(8354659)
'Hello!'
```
> Returns: string OR boolean

***

# .update(id)
> <https://xivapi.com/docs/Character#update>

Request for a character to be put at the front of the update queue. Returns `true` if successful, `false` otherwise.

More info on what this does [on XIVAPI](https://xivapi.com/docs/Character#update).

> Returns: boolean
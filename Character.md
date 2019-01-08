# .search(_name_, _params_)
> <https://xivapi.com/docs/Character#search>

# .get(_id_, _params_)
> <https://xivapi.com/docs/Character#character>

# .verification(_id_, _token_)
> <https://xivapi.com/docs/Character#verification>

Check a user's lodestone bio. If no token is provided, will simply return the bio text.
If a token is provided, will return true if the token matches the bio, and false if it doesn't.

Parameter | Type | Optional | Description
--- | --- | --- | ---
id | int | ✕ | The ID of the user to look for.
token | string | ✓ | The token to test against.

Returns: string OR bool

Example:
```
> character.verification(8354659)
'Hello!'
```

# .update(_id_)
> <https://xivapi.com/docs/Character#update>


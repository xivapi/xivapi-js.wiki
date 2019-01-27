```js
xiv.character
```

# .search(name, _params_)
> <https://xivapi.com/docs/Character#search>

Search for a character by name.

Params object:

Parameter | Type | Description
--- | --- | ---
server | string | The server to search in.
page | string | The page to navigate to. See [[Pagination\|Home#pagination]].

> Returns: { [[Pagination|Home#Pagination]], Results: Array }

***

# .get(id, _params_)
> <https://xivapi.com/docs/Character#character>

Get a character from their id.

Params object:

Parameter | Type | Description
--- | --- | ---
extended | boolean | Extend out data IDs to useful objects.
data | **CSV*** | Request more data types.
columns | **CSV*** | Results will only contain specific data. [See more](https://xivapi.com/docs/Common-Features#columns).

> *CSV: accepts either string (e.g. `'Entry1,Entry2,Entry3'`) or array (e.g. `['Entry1', 'Entry2', 'Entry3']`)

See params section on the [XIVAPI entry](https://xivapi.com/docs/Character#character) for more.

> Returns: { Character, [[status|Home#Status]], [[Info|Home#Info]] }

***

# .verification(id, _token_)
> <https://xivapi.com/docs/Character#verification>

Check a user's lodestone bio. If no token is provided, will simply return the bio text.
If a token is provided, will return true if the token matches the bio, and false if it doesn't.

Example:
```js
> character.verification(8354659)
'Hello!'
> character.verification(8354659, 'Test string')
false
```
> Returns: string OR boolean

***

# .update(id)
> <https://xivapi.com/docs/Character#update>

Request for a character to be put at the front of the update queue. Returns `true` if successful, `false` otherwise.

More info on what this does [on XIVAPI](https://xivapi.com/docs/Character#update).

> Returns: boolean
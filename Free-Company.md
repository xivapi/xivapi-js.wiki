# .search(name, _params_)
> <https://xivapi.com/docs/Free-Company#search>

Search for a Free Company by name.

Params object:

Parameter | Type | Optional | Description
--- | --- | --- | ---
server | string | ✓ | The server to search in.
page | string | ✓ | The page to navigate to. See [[Pagination\|API#pagination]].

> Returns: { Pagination, Results }

***

# .get(id, _params_)
> <https://xivapi.com/docs/Free-Company#free-company>

Get a Free Company from its id.

Params object:

Parameter | Type | Optional | Description
--- | --- | --- | ---
extended | boolean | ✓ | 
data | array | ✓ | 

> Returns: { FreeCompany, Info }

***
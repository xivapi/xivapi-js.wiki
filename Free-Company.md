# .search(name, _params_)
> <https://xivapi.com/docs/Free-Company#search>

Search for a Free Company by name.

Params object:

Parameter | Type | Optional | Description
--- | --- | --- | ---
server | string | ✓ | The server to search in.
page | string | ✓ | The page to navigate to. See [[Pagination\|API#pagination]].

> Returns: { [[Pagination|API#Pagination]], Results: Array }

***

# .get(id, _params_)
> <https://xivapi.com/docs/Free-Company#free-company>

Get a Free Company from its id.

Params object:

Parameter | Type | Description
--- | --- | ---
extended | boolean | Extend out the data IDs to useful objects.
data | **CSV*** | Request more data types.

> *CSV: accepts either string (e.g. `'Entry1,Entry2,Entry3'`) or array (e.g. `['Entry1', 'Entry2', 'Entry3']`)

See params section on the [XIVAPI entry](https://xivapi.com/docs/Free-Company#free-company) for more.

> Returns: { FreeCompany, [[status|API#Status]], [[Info|API#Info]] }

***
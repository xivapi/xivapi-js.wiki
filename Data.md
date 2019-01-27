```js
xiv.data
```

# .content()
> <https://xivapi.com/docs/Game-Data#content>

Get an array of all content names.

> Returns: [ string ]

***

# .list(name, _params_)
> <https://xivapi.com/docs/Game-Data#lists>

Get a paginated list of content for the specified content name.

Params object:

Parameter | Type | Description
--- | --- | ---
limit | number | Limit the number of results.
ids | **CSV*** | Filter results down to specific ids.
page | string | The page to navigate to. See [[Pagination\|Home#pagination]].

> *CSV: accepts either string (e.g. `'35,67,201'`) or array (e.g. `[35, 67, 201]`)

> Returns: { [[Pagination|Home#Pagination]], Results }

***

# .schema(name)
> <https://xivapi.com/docs/Game-Data#schema>

Get information on the columns and schema of the given content name.

> Returns: { ColumnCount: number, Columns: Array }

***

# .get(name, id)
> <https://xivapi.com/docs/Game-Data#data>

Get a specific object from the given content name with the specified ID.

> Returns: Object

***

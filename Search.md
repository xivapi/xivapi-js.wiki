```js
xiv.search()
```

# .search(input, _params_)
> <https://xivapi.com/docs/Search>

Search all game content (not characters, FCs, etc). There are two ways to do this:

### String method

Simply use a string as the input to search for. All of the params detailed below apply with this method.

### JSON method

By passing an object instead of a string as the input, you can use XIVAPI's Advanced ElasticSearch query method for finer control over your searches. You can find more info on how to construct this object on the `Advanced ElasticSearch Queries` section of [the XIVAPI doc entry](https://xivapi.com/docs/Search), and using [the Search Playground](https://xivapi.com/play/search). Note that using this method means that only a few of the entries in the param object will have an effect, as outlined below.

## Params:

Parameter | Type | Methods | Description
--- | --- | --- | ---
lore | boolean | String & JSON | Only search using the [lore endpoint](https://xivapi.com/docs/Search#lore).
indexes | **CSV*** | String & JSON | Search a specific series of indexes.
filters | **CSV*** | String | Search using a comma-separated list of filters. [See more](https://xivapi.com/docs/Search#filters).
columns | **CSV*** | String | Results will only contain specific data. [See more](https://xivapi.com/docs/Common-Features#columns).
string_algo | string | String | Search algorithm to use for string matching.
string_column | string | String | Column to use in string searches.
sort_field | string | String | Field to sort results by.
sort_order| string | String | Order the sort_field by a specific direction, either `asc` or `desc`.
limit | int | String | Limit the number of results (1 to 100).

> *CSV: accepts either string (e.g. `'Achievement,Title,Action,CraftAction'`) or array (e.g. `['Achievement', 'Title', 'Action', 'CraftAction']`)

See the Params section in [the XIVAPI doc page](https://xivapi.com/docs/Search#search) for more on the different parameters, including possible values.

> Returns: { [[Pagination|Home#pagination]], Results }
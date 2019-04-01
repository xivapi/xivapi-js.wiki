```js
xiv.market
```
# .get(ids, _params_)
> <https://xivapi.com/docs/Market>

Get current listings for one or multiple items, from one or multiple servers.

Params:

Parameter | Type | Description
--- | --- | ---
servers | **CSV*** | One or more servers. Mandatory, unless if `dc` is defined.
dc | string | A single datacenter, by name. Can be given instead of `servers`.
max_history | number | Limit the number of history results returned.

> *CSV: accepts either string (e.g. `'Excalibur,Shiva,Zodiark'`) or array (e.g. `['Excalibur', 'Shiva', 'Zodiark']`)

Output will be different depending on whether you provide one item id and one server, one item and multiple servers, or multiple items. Check the [XIVAPI market docs](https://xivapi.com/docs/Market) for more on that.

> Returns: Varies

***

# .categories(_params_)
> <https://xivapi.com/docs/Market#categories>

Get an array of all market categories, the ID field of which you can use in the history method.

> Returns: [ Category ]
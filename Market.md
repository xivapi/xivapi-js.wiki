```js
xiv.market
```
# .prices(id, server, _params_)
> <https://xivapi.com/docs/Market#prices>

Get current listings for an item, based on id and server.

> Returns: { Item, Lodestone, Prices: Array }

***

# .history(id, server, _params_)
> <https://xivapi.com/docs/Market#history>

Get the price history for an item, based on id and server.

> Returns: { Item, History: Array }

***

# .stock(category, server, _params_)
> <https://xivapi.com/docs/Market#stock>

Get the list of items and their sale quantity, based on category and server.

> Returns: [ { ID, Item } ]

***

# .categories(_params_)
> <https://xivapi.com/docs/Market#categories>

Get an array of all market categories, the ID field of which you can use in the history method.

> Returns: [ Category ]
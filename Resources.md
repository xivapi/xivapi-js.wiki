```js
xiv.resources
```
# .languages
> <https://xivapi.com/docs/Common-Features#language>

List available language codes.

```js
> xiv.resources.languages
[ 'en', 'ja', 'de', 'fr', 'cn', 'kr' ]
```

***

# .datacenters
> <https://xivapi.com/docs/Game-Data#data-center>

List servers grouped by datacenter.

```js
> xiv.resources.datacenters
{
  Aether: [Array],
  Chaos: [Array],
  Elemental: [Array],
  Gaia: [Array],
  Mana: [Array],
  Primal: [Array]
}
```

***

# .servers
> <https://xivapi.com/docs/Game-Data#servers>

List all servers.

```js
> xiv.resources.servers
[ 'Adamantoise',
  'Aegis',
  'Alexander',
  'Anima',
  'Asura',
  ...
]
```
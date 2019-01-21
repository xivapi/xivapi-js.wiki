# Resources
Path: `xiv.resources`

## .languages
> <https://xivapi.com/docs/Common-Features#language>

List available language codes.

```
> xiv.resources.languages
[ 'en', 'ja', 'de', 'fr', 'cn', 'kr' ]
```

***

## .datacenters
> <https://xivapi.com/docs/Game-Data#data-center>

List servers grouped by datacenter.

```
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

## .servers
> <https://xivapi.com/docs/Game-Data#servers>

List all servers.

```
> xiv.resources.servers
[ 'Adamantoise',
  'Aegis',
  'Alexander',
  'Anima',
  'Asura',
  ...
]
```
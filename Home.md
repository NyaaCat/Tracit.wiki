Tracit is a spigot plugin, designed to manage large amount of items and keep them in order.

# Configuration

File `config.yml`

```
update:
  enable: true
  item: true
  name: true
  lore: true
  enchant: true
  attr: true
database: items.db
check: NAME_LORE
# available value for `check`
#- NAME
#- FIRST_LORE
#- NAME_LORE
#- EXACT
items_per_page: 10
import_mode: false
ignore_rpgitem: true
```

This configuration file indicates:

* An item will be updated on all attributes automatically.
* The used SQLite database file is `items.db`.
* Item detection based on name and lore.
* When listing items, limited to 10 items every page. Set to `0` or negative value to disable pagination.
* `import_mode` matches every item that player used with records in database, once exact item detected, the item will be updated with corresponding key so it will be tracked in future.
* Ignore RPGItem as this plugin can track items by itself.

# Database

Table `items`

Attribute | Type | Comment
--- | --- | ---
`id` | INTEGER | AUTOINCREMENT ID used in commands to specify an item, starts from `1`.
`key` | TEXT | 8 random chars in `0..f` used in name and lore detection. Like RPGItems.
`itemdata` | TEXT | item data in NBT format.
`active` | BOOLEAN | Item status, if set to `false`, detected item will be destroyed.
`updateid` | INTEGER | updated item id, defaults to `0` for no update on this item.

# Commands

All commands permissions defaults to `op`.

Command | Permission Node | Comment
--- | --- | ---
`/tr create` | `tr.create` | Creates an item record for the item in main hand.
`/tr import` | `tr.import` | Import a chest of items (right click a chest after executed command), automatically skip existing items in database. Require `import_mode` to `false`.
`/tr give [id] [player\|optional] [amount\|optional]` | `tr.give` | Give `amount` of specified item to `player`. `player` defaults to executor, `amount` defaults to `1`.
`/tr list [page\|optional]` | `tr.list` | List items on records, only with id and name. Use tooltip to show item details when mouse hover.
`/tr search [n:value] [l:value] [e:value]` | `tr.search` | Full text search in name, lore and enchant, at least one argument is required to perform search. Checkout HEH's market search for more details.
`/tr update [id]` | `tr.update` | Update specified item with new item in main hand. This creates a row of item data, and set origin item `updateid` to new item id. Once item with valid `updateid` detected, this item will be updated to new item, follow the rules defined in config file.
`/tr merge [id_1] [id_2]` | `tr.merge` | Merge item with `id_1` and `id_2` as one item (`id_2`) while keep every single item unchanged - only treat all these items as `id_2`.
`/tr destroy [id]` | `tr.destroy` | Set item `active` value to `false`. Item detected with `active` to be `false`, this item will be removed.
`/tr reload` | `tr.reload` | Reload configuration.

# Other

When every new record created, update the item in executor's hand with generated key added to name, lore or NBT tag, ensure this item can be directly tracked by plugin.

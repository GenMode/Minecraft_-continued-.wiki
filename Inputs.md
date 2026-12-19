- *Main article: [GenMode](https://github.com/GenMode/Minecraft/wiki)*



<br></br>
<br></br>
## Actions

### Data Actions

| Action | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| append | string | Append data onto the end of the pointed-to list or array | `/data` | "append" |
| insert | string | Insert data into the pointed-to list or array as element `<index>` | `/data` | "insert <index>" |
| merge | string | Merge data into the pointed-to object. | `/data` | "merge" |
| prepend | string | Prepend data onto the beginning of the pointed-to list or array. | `/data` | "prepend" |
| set | string | Set the tag specified by `<targetPath>`. | `/data` | "set" |

### Math Actions

| MC Version | DP Update | Selector | Type | Origin | Values |
| :-: | :-: | :-: | :-: | :-: | :- |
| `1.20.2+` | `v1.3.0+` | add  | string | `/scoreboard` | "add" |
| `1.20.2+` | `v1.3.0+` | divide  | string | `/scoreboard` | "divide" |
| `1.21+` | `v1.6.0+` | mean  | string | `data_api` | "mean" |
| `1.21+` | `v1.6.0+` | median  | string | `data_api` | "median" |
| `1.21+` | `v1.6.0+` | mode  | string | `data_api` | "mode" |
| `1.20.2+` | `v1.3.0+` | multiply  | string | `/scoreboard` | "multiply" |
| `1.21+` | `v1.6.0+` | range  | string | `data_api` | "range" |
| `1.20.2+` | `v1.3.0+` | square  | string | `data_api` | "square" |
| `1.20.2+` | `v1.3.0+` | square_root  | string | `data_api` | "square_root" |
| `1.20.2+` | `v1.3.0+` | subtract  | string | `/scoreboard` | "subtract" |



<br></br>
<br></br>
## Parameters

### Damage

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| break | string | Sets if the [item](https://minecraft.wiki/w/Item) breaks when reaching 0 durability | `data_api` | "`<false \| force \| true>`" |
| max_damage | int | Defines the max damage of the [item](https://minecraft.wiki/w/Item) `(defaults to max_damage component)` | `data_api` | ... |
| value | int | Defines the damage dealt to the [item's](https://minecraft.wiki/w/Item) durability `(defaults to 1)` | `data_api` | ... |

### Item

| Selector | Type | Description | Values |
| :-: | :-: | :- | :- |
| components | compound | Sets [item](https://minecraft.wiki/w/Item) components | {`#ITEM_COMPONENTS`} <br></br><br>Inputs:</br><br>- [ITEM_COMPONENTS](https://minecraft.wiki/w/Item_components)</br> |
| count | int | Sets count of an [item](https://minecraft.wiki/w/Item) | ... |
| id | string | Sets the id of an [item](https://minecraft.wiki/w/Item) | "..." |

### Range

| Selector | Type | Description | Values |
| :-: | :-: | :- | :- |
| min | int | Sets the minimum value in a range | {`min: ...`} <br>[`..., #MAX`]</br> |
| max | int | Sets the maximum value in a range | {`max: ...`} <br>[`#MIN, ...`]</br> |

### Summon

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| nbt | string | Specifies the NBT to set for entity | `/summon` | "..." |
| position | string | Specifies location to summon at | `/summon` | "..." |
| type | string | Specifies entity type | `/summon` | "..." |



<br></br>
<br></br>
## Selectors

### Data Selectors

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| nbt | string | Specifies the NBT to retrieve or remove | `/data` | "..." |
| target | entity, position, or storage | Specifies a target whose NBT is to be operated on | `/data` | "..." |
| type | string | Specifies the type of target to operate on | `/data` | "`#TYPE_SELECTORS`" <br></br><br>Inputs:</br><br>- [TYPE_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#type-selectors)</br> |

### Export Selectors

| Selector | Type | Origin | Values |
| :-: | :-: | :-: | :- |
| #DATA_SELECTORS  | compound | `/data` | {`#DATA_SELECTORS`} <br></br><br>Inputs:</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br> |
| #NBT_SELECTORS | compound | `/tellraw` | {`#NBT_SELECTORS`} <br></br><br>Inputs:</br><br>- [NBT_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#nbt-selectors)</br> |
| #SCORE_SELECTORS | compound | `data_api` | {`#SCORE_SELECTORS`} <br></br><br>Inputs:</br><br>- [SCORE_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#scoreboard-selectors)</br> |
| #SLOT_SELECTORS | compound | `data_api` | {`#SLOT_SELECTORS`} <br></br><br>Inputs:</br><br>- [SLOT_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#slot-selectors)</br> |
| chiseled_bookshelf | position | `data_api` | {`chiseled_bookshelf: "..."`} |
| container | position or entity | `data_api` | {`container: "..."`} |
| ender_chest | entity | `data_api` | {`ender_chest: "..."`} |
| inventory | entity | `data_api` | {`inventory: "..."`} |

### Import Selectors

| MC Version | DP Update | Selector | Type | Origin | Values |
| :-: | :-: | :-: | :-: | :-: | :- |
| `1.21.5+` | `v1.9.0+` | #DATA_SELECTORS  | compound | `/data` | {`#DATA_SELECTORS`} <br></br><br>Inputs:</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br> |
| `1.20.2+` | `v1.3.0+` | #NBT_SELECTORS | compound | `/tellraw` | {`#NBT_SELECTORS`} <br></br><br>Inputs:</br><br>- [NBT_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#nbt-selectors)</br> |
| `1.20.2+` | `v1.3.0+` | #SCORE_SELECTORS | compound | `data_api` | {`#SCORE_SELECTORS}` <br></br><br>Inputs:</br><br>- [SCORE_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#scoreboard-selectors)</br> |
| `1.21.5+` | `v1.9.0+` | #SLOT_SELECTORS | compound | `data_api` | {`#SLOT_SELECTORS`} <br></br><br>Inputs:</br><br>- [SLOT_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#slot-selectors)</br> |
| `1.21.5+` | `v1.10.4+` | biome | string | `position` | {biome: "..."} |
| `1.21.5+` | `v1.10.0+` | chance | int/double/float | `predicate` | {chance: `<0.0 to 1.0>`} |
| `1.21.5 to 26.1.2` | `v1.10.0 to v1.10.3` | color | color_id/dec/hex/rgb | `data_api` | {`color: <... \| "..." \| {...} \| [...], "random">`, `return: "<color_id \| dec \| hex \| rgb>" (optional)`} |
| `1.21.5+` | `v1.10.4+` | color | color_id/dec/hex/rgb | `data_api` | {color: `<... \| "...", \| {...}, \| [...] \| {value: <... \| "...", \| {...}, \| [...]>, pool: "..." (optional), return: "<color_id \| dec \| hex \| rgb>" (optional)}>`} |
| `1.21.5+` | `v1.10.4+` | dimension | string | `position` | {dimension: "..."} |
| `1.21.5+` | `v1.9.0+` | entity_id | entity | `data_api` | {`entity_id: "..."`} |
| `1.21.5+` | `v1.10.4+` | looking_at | compound/int/string | `data_api` | <"`#ENTITY`" \| `#INT` \| {distance: `#INT`, target: `"#ENTITY"`}> |
| `1.20.2+` | `v1.3.0+` | loot | string | `data_api` | {`loot: "..."`} <br>{`loot_table: "..."`}</br> |
| `1.20.2 to 1.21.11` | `v1.3.0 to v1.9.7` | range | int | `data_api` | {`min: ...`, `max: ...`} |
| `1.21.5+` | `v1.10.0+` | range | compound | `data_api` | {`min: ...`, `max: ...`} <br>{range: `#RANGE_PARAMETERS`}</br> <br></br><br>Inputs:</br><br>- [RANGE_PARAMETERS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#range)</br> |
| `1.21.5+` | `v1.10.4+` | rarity | compound/string | `/data` | {`#ITEM_SELECTORS`} <br></br><br>Inputs:</br><br>- [ITEM_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#item-selectors)</br> |

### Item Selectors

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| #IMPORT_SELECTORS  | compound | | `data_api` | {`#IMPORT_SELECTORS`} <br></br><br>Inputs:</br><br>- [IMPORT_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#import-selectors)</br> |
| id | string | Name of [item](https://minecraft.wiki/w/Item) | `/give` | "..." |
| item | compound | Internal data of [item](https://minecraft.wiki/w/Item) | `N/A` | {`#ITEM_PARAMETERS`} <br></br><br>Inputs:</br><br>- [ITEM_PARAMETERS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#item)</br> |

### NBT Selectors

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| [block](https://minecraft.wiki/w/Block_entity) | position | Specifies a block to retrieve or remove NBT from | `/tellraw` | {`block: "..."`, `nbt: "..."`} |
| [entity](https://minecraft.wiki/w/Entity) | entity | Specifies an entity to retrieve or remove NBT from | `/tellraw` | {`entity: "..."`, `nbt: "..."`} |
| [storage](https://minecraft.wiki/w/Command_storage_format) | storage | Specifies a storage to retrieve or remove NBT from | `/tellraw` | {`storage: "..."`, `nbt: "..."`} |

### Scoreboard Selectors

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| name | string | Scoreboard entry of player | `/tellraw` | {score: {`nbt: "..."`}} |
| objective | string | Name of scoreboard objective to target | `/tellraw` | {score: {`objective: "..."`}} |

### Slot Selectors

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| slot | string | Specifies the slot to retrieve or remove from | `/item` | "..." |
| target | entity, position, or storage | Specifies a target whose NBT is to be operated on | `/item` | "..." |
| type | string | Specifies the type of target to operate on | `/item` | "`#TYPE_SELECTORS`" <br></br><br>Inputs:</br><br>- [TYPE_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#type-selectors)</br> |

### Type Selectors

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| [block](https://minecraft.wiki/w/Block_entity) | string | An object associated with certain [blocks](https://minecraft.wiki/w/Block) | `/data` | "block" |
| [entity](https://minecraft.wiki/w/Entity) | string | A dynamic moving object. | `/data` | "entity" |
| [storage](https://minecraft.wiki/w/Command_storage_format) | string | Stores information about the /[data](https://minecraft.wiki/w/Commands/data) command storage in the world | `/data` | "storage" |
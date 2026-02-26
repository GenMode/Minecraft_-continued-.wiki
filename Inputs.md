## Actions

### Data Actions

| Action | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| append | string | Append data onto the end of the pointed-to list or array | `/data` | "append" |
| insert | string | Insert data into the pointed-to list or array as element `<index>` | `/data` | "insert <index>" |
| merge | string | Merge data into the pointed-to object. | `/data` | "merge" |
| prepend | string | Prepend data onto the beginning of the pointed-to list or array. | `/data` | "prepend" |
| set | string | Set the tag specified by `<targetPath>`. | `/data` | "set" |




<br></br>
<br></br>
## Selectors

<br></br>
### Data Selectors

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| nbt | string | Specifies the NBT to retrieve or remove | `/data` | "..." |
| target | entity, position, or storage | Specifies a target whose NBT is to be operated on | `/data` | "..." |
| type | string | Specifies the type of target to operate on | `/data` | "<`#TYPE_SELECTORS`>" <br></br><br>Inputs:</br><br>- [TYPE_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#type-selectors)</br> |

<br></br>
### Export Selectors

| Selector | Type | Origin | Values |
| :-: | :-: | :-: | :- |
| #NBT_SELECTORS | compound | `/tellraw` | <`#NBT_SELECTORS`> <br></br><br>Inputs:</br><br>- [NBT_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#nbt-selectors)</br> |
| #SCORE_SELECTORS | compound | `data_api` | <`#SCORE_SELECTORS`> <br></br><br>Inputs:</br><br>- [SCORE_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#scoreboard-selectors)</br> |
| #SLOT_SELECTORS | compound | `data_api` | <`#SLOT_SELECTORS`> <br></br><br>Inputs:</br><br>- [SLOT_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#slot-selectors)</br> |
| #TARGET_SELECTORS  | compound | `/data` | <`TARGET_SELECTORS`> <br></br><br>Inputs:</br><br>- [TARGET_SECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br> |
| chiseled_bookshelf | position | `data_api` | {`chiseled_bookshelf: "..."`} |
| container | position or entity | `data_api` | {`container: "..."`} |
| ender_chest | entity | `data_api` | {`ender_chest: "..."`} |
| inventory | entity | `data_api` | {`inventory: "..."`} |

<br></br>
### Import Selectors

| MC Version | DP Update | Selector | Type | Origin | Values |
| :-: | :-: | :-: | :-: | :-: | :- |
| `1.21.5+` | `v1.9.0+` | #NBT_SELECTORS | compound | `/tellraw` | <`#NBT_SELECTORS`> <br></br><br>Inputs:</br><br>- [NBT_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#nbt-selectors)</br> |
| `1.21.5+` | `v1.9.0+` | #SCORE_SELECTORS | compound | `data_api` | <`#SCORE_SELECTORS`> <br></br><br>Inputs:</br><br>- [SCORE_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#scoreboard-selectors)</br> |
| `1.21.5+` | `v1.9.0+` | #SLOT_SELECTORS | compound | `data_api` | <`#SLOT_SELECTORS`> <br></br><br>Inputs:</br><br>- [SLOT_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#slot-selectors)</br> |
| `1.21.5+` | `v1.9.0+` | #TARGET_SELECTORS  | compound | `/data` | <`TARGET_SELECTORS`> <br></br><br>Inputs:</br><br>- [TARGET_SECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br> |
| `1.21.5+` | `v1.10.0+` | color | color_id/string `(returns rgb)` | `data_api` | {`color: "..."`} |
| `1.21.5+` | `v1.9.0+` | entity_id | entity | `data_api` | {`entity_id: "..."`} |
| `1.21.5+` | `v1.9.0+` | loot | string | `data_api` | {`loot: "..."`} <br>{`loot_table: "..."`}</br> |
| `1.21.5+` | `v1.9.0+` | range | compound | `data_api` | {`max: ...`, `min: ...`} |


<br></br>
### NBT Selectors

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| [block](https://minecraft.wiki/w/Block_entity) | position | Specifies a block to retrieve or remove NBT from | `/tellraw` | {`block: "..."`, `nbt: "..."`} |
| [entity](https://minecraft.wiki/w/Entity) | entity | Specifies an entity to retrieve or remove NBT from | `/tellraw` | {`entity: "..."`, `nbt: "..."`} |
| [storage](https://minecraft.wiki/w/Command_storage_format) | storage | Specifies a storage to retrieve or remove NBT from | `/tellraw` | {`storages: "..."`, `nbt: "..."`} |

<br></br>
### Scoreboard Selectors

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| name | string | Scoreboard entry of player | `/tellraw` | {score: {`nbt: "..."`}} |
| objective | string | Name of scoreboard objective to target | `/tellraw` | {score: {`objective: "..."`}} |

<br></br>
### Slot Selectors

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| slot | string | Specifies the slot to retrieve or remove from | `/item` | "..." |
| target | entity, position, or storage | Specifies a target whose NBT is to be operated on | `/item` | "..." |
| type | string | Specifies the type of target to operate on | `/item` | "<`#TYPE_SELECTORS`>" <br></br><br>Inputs:</br><br>- [TYPE_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#type-selectors)</br> |

<br></br>
### Type Selectors

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| [block](https://minecraft.wiki/w/Block_entity) | string | An object associated with certain [blocks](https://minecraft.wiki/w/Block) | `/data` | "block" |
| [entity](https://minecraft.wiki/w/Entity) | string | A dynamic moving object. | `/data` | "entity" |
| [storage](https://minecraft.wiki/w/Command_storage_format) | string | Stores information about the /[data](https://minecraft.wiki/w/Commands/data) command storage in the world | `/data` | "storage" |



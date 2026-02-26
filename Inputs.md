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

### Export Selectors

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| #NBT_SELECTORS | | | `data_api` | <`#NBT_SELECTORS`> <br></br><br>Inputs:</br><br>- [TARGET_SECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#target-selectors)</br> |
|  | | | `data_api` | |
|  | | | `data_api` | |
|  | | | `data_api` | |
|  | | | `data_api` | |

<br></br>
### NBT Selectors

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| [block](https://minecraft.wiki/w/Block_entity) | string | Specifies a block to retrieve or remove NBT from | `/tellraw` | {`block: "..."`, `nbt: "..."`} |
| [entity](https://minecraft.wiki/w/Entity) | string | Specifies an entity to retrieve or remove NBT from | `/tellraw` | {`entity: "..."`, `nbt: "..."`} |
| [storage](https://minecraft.wiki/w/Command_storage_format) | string | Specifies a storage to retrieve or remove NBT from | `/tellraw` | {`storages: "..."`, `nbt: "..."`} |

<br></br>
### Target Selectors

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| nbt | string | Specifies the NBT to retrieve or remove | `/data` | "..." |
| target | string | Specifies a target whose NBT is to be operated on | `/data` | "..." |
| type | string | Specifies the type of target to operate on | `/data` | "<`#TYPE_SELECTORS`>" <br></br><br>Inputs:</br><br>- [TYPE_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#type-selectors)</br> |

<br></br>
### Type Selectors

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :- |
| [block](https://minecraft.wiki/w/Block_entity) | string | An object associated with certain [blocks](https://minecraft.wiki/w/Block) | `/data` | "block" |
| [entity](https://minecraft.wiki/w/Entity) | string | A dynamic moving object. | `/data` | "entity" |
| [storage](https://minecraft.wiki/w/Command_storage_format) | string | Stores information about the /[data](https://minecraft.wiki/w/Commands/data) command storage in the world | `/data` | "storage" |



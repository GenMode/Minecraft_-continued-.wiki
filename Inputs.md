## Actions

### Data Actions

| Action | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :-: |
| append | string | Append the source data or direct value data onto the end of the pointed-to list or array | `/data` command | "append" |
| insert | string | Insert the source data or direct value data into the pointed-to list or array as element `<index>`, then shift higher elements one position upward | `/data` command | "insert <index>" |
| merge | string | Merge the source data or direct value data into the pointed-to object. | `/data` command | "merge" |
| prepend | string | Prepend the source data or direct value data onto the beginning of the pointed-to list or array. | `/data` command | "prepend" |
| set | string | Set the tag specified by `<targetPath>` to the source data or direct value data. | `/data` command | "set" |




<br></br>
<br></br>
## Selectors

### Target Selectors

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :-: |
| nbt | string | Specifies the NBT to retrieve or remove | `/data` command | "..." |
| target | string | Specifies a target whose NBT is to be operated on | `/data` command | "..." |
| type | string | Specifies the type of target to operate on | `/data` command | "<#TYPE_SELECTORS>" <br></br><br>Inputs:</br><br>- [Type Selectors](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#type_selectors)</br> |

<br></br>
### Type Selectors

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :-: |
| [block](https://minecraft.wiki/w/Block_entity) | string | An object associated with certain [blocks](https://minecraft.wiki/w/Block) | `/data` command | "block" |
| [entity](https://minecraft.wiki/w/Entity) | string | A dynamic moving object. | `/data` command | "entity" |
| [storage](https://minecraft.wiki/w/Command_storage_format) | string | Stores information about the /[data](https://minecraft.wiki/w/Commands/data) command storage in the world | `/data` command | "storage" |



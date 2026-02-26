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

### Selector Types

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :-: |
| block | string | Specifies the NBT to retrieve or remove | `/data` command | "..." |
| entity | string | Specifies a target whose NBT is to be operated on | `/data` command | "..." |
| storage | string | Specifies the type of target to operate on | `/data` command | "<block \| entity \| storage>" |

<br></br>
### Target Selectors

| Selector | Type | Description | Origin | Values |
| :-: | :-: | :- | :-: | :-: |
| nbt | string | Specifies the NBT to retrieve or remove | `/data` command | "..." |
| target | string | Specifies a target whose NBT is to be operated on | `/data` command | "..." |
| type | string | Specifies the type of target to operate on | `/data` command | "<#SELECTOR_TYPES>" |



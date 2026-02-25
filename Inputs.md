## Actions

### Data Actions

| Value | Type | Description | Origin |
| :-: | :-: | :- | :-: |
| `append` | string | Append the source data or direct value data onto the end of the pointed-to list or array | `/data` command |
| `insert <index>` | string | Insert the source data or direct value data into the pointed-to list or array as element `<index>`, then shift higher elements one position upward | `/data` command |
| `merge` | string | Merge the source data or direct value data into the pointed-to object. | `/data` command |
| `prepend` | string | Prepend the source data or direct value data onto the beginning of the pointed-to list or array. | `/data` command |
| `set` | string | Set the tag specified by `<targetPath>` to the source data or direct value data. | `/data` command |
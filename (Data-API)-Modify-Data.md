# About

- *Main article: [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API)*

<br></br>
Replaces data based on specifications



<br></br>
<br></br>
# Features

### Convert Data

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.5 to 26.1.2` | `v1.9.0 to v1.10.3` | data_api:command/modify_data/`convert` | Converts data based on specifications <br></br><br>Can return the following data types:</br><br>`array`, `boolean`, `byte`, `compound`, `double`, `float`, `int`, `item`, `long`, `short`, `string`</br>  | {`return: "..."`, `#DATA_SELECTORS`} <br></br><br>Inputs:</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br> |
| `1.21.5+` | `v1.10.4+` | data_api:command/modify_data/`convert` | Converts data based on specifications <br></br><br>Can return the following data types:</br><br>`array`, `boolean`, `byte`, `compound`, `double`, `entity`, `float`, `int`, `item`, `long`, `short`, `string`</br>  | {`return: "..."`, `#DATA_SELECTORS`} <br></br><br>Inputs:</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br> |

<br></br>
### Export Data

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.5+` | `v1.9.0+` | data_api:command/modify_data/`export` | Exports data based on specifications | {from: `<... \| {... \| #DATA_SELECTORS}>`, to: {`#EXPORT_SELECTORS`}}</br> <br></br><br>Inputs:</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br><br>- [EXPORT_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#export-selectors)</br> |

<br></br>
### Import Data

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.5+` | `v1.9.0+` | data_api:command/modify_data/`import` | Imports data based on specifications | {from: {`#IMPORT_SELECTORS`}, to: {`#DATA_SELECTORS`}`} <br></br><br>Inputs:</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br><br>- [IMPORT_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#import-selectors)</br> |


<br></br>
### Modify Array

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.5 to 1.21.8` | `v1.9.0 to v1.9.2` | data_api:command/modify_data/array/`...` | Modifies array based on specifications <br></br><br>Provides the following functions:</br><br></br>`reverse_order`, `shuffle_order`,`to_compound`, `to_string`</br> | {`#DATA_SELECTORS`}</br> <br></br><br>Inputs:</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br> |
| `1.21.5 to 1.21.11` | `v1.9.3 to v1.9.7` | data_api:command/modify_data/array/`...` | Modifies array based on specifications <br></br><br>Provides the following functions:</br><br></br>`replace`, `reverse_order`, `shuffle_order`,`to_compound`, `to_string`</br>  | {`#DATA_SELECTORS`} <br></br><br>replace -> {`index: ...`, `value: ...`, `#DATA_SELECTORS`}</br> <br></br><br>Inputs:</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br> |
| `1.21.5 to 26.1.2` | `v1.10.0 to v1.10.3` | data_api:command/modify_data/array/`...` | Modifies array based on specifications <br></br><br>Provides the following functions:</br><br></br>`merge`, `replace`, `reverse_order`, `shuffle_order`,`to_compound`, `to_string`</br> | {`#DATA_SELECTORS`} <br></br><br>merge -> {action: "`#DATA_ACTIONS`", `value: [...]`, `#DATA_SELECTORS`}</br> <br></br><br>replace -> {`index: ...`, `value: ...`, `#DATA_SELECTORS`}</br> <br></br><br>Inputs:</br><br>- [DATA_ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-actions)</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br> |
| `1.21.5+` | `v1.10.4+` | data_api:command/modify_data/array/`...` | Modifies array based on specifications <br></br><br>Provides the following functions:</br><br></br>`merge`, `remove`, `replace`, `reverse_order`, `shuffle_order`, `to_compound`, `to_string`</br> | {`#DATA_SELECTORS`} <br></br><br>merge -> {action: "`#DATA_ACTIONS`", `value: [...]`, `#DATA_SELECTORS`}</br> <br></br><br>replace -> {`index: ...`, `value: ...`, `#DATA_SELECTORS`}</br> <br></br><br>Inputs:</br><br>- [DATA_ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-actions)</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br> |

<br></br>
### Modify Boolean

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.5+` | `v1.10.4+` | data_api:command/modify_data/boolean/`...` | Modifies boolean based on specifications <br></br><br>Provides the following functions:</br><br></br>`toggle`</br> | {`#DATA_SELECTORS`} <br></br><br>Inputs:</br><br>- [DATA_ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-actions)</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br> |


<br></br>
### Modify Color

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.5+` | `v1.10.0+` | data_api:command/modify_data/color/`...` | Replaces color based on specifications <br></br><br>Provides the following functions:</br><br></br>`dec_to_<hex \| id \| rgb>`, `hex_to_<dec \| id \| rgb>`, `id_to_<dec \| hex \| rgb>`, `rgb_to_<dec \| hex \| id>`</br> | {`#DATA_SELECTORS`} <br></br><br>`...`_to_id -> {`pool: "<all \| dye \| effect \| text \| trim>"`, `#DATA_SELECTORS`}</br> <br></br><br>Inputs:</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br> |

<br></br>
### Modify Number Values

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.5 to 1.21.8` | `v1.9.0 to v1.9.2` | data_api:command/modify_data/integer/`...` | Modifies integer based on specifications <br></br><br>Provides the following functions:</br><br></br>`add`, `divide`, `modify`, `restrict`, `square`, `square_root`</br> | {`value: ...`, `#DATA_SELECTORS`} <br></br><br>restrict -> {`range: #RANGE_PARAMETERS`, `#DATA_SELECTORS`}</br> <br></br><br>square & square_root -> {`#DATA_SELECTORS`}</br> <br></br><br>Inputs:</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br><br>- [RANGE_PARAMETERS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#range)</br> |
| `1.21.5 to 1.21.11` | `v1.9.3 to v1.9.7` | data_api:command/modify_data/integer/`...` | Modifies integer based on specifications <br></br><br>Provides the following functions:</br><br></br>`absolute_value`, `add`, `divide`, `modify`, `restrict`, `square`, `square_root`</br> | {`value: ...`, `#DATA_SELECTORS`} <br></br></br><br>restrict -> {`range: #RANGE_PARAMETERS`, `#DATA_SELECTORS`}</br> <br></br><br>square & square_root -> {`#DATA_SELECTORS`}</br> <br></br><br>Inputs:</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br><br>- [RANGE_PARAMETERS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#range)</br> |
| `1.21.5+` | `v1.10.0+` | data_api:command/modify_data/number/`...` | Modifies integer based on specifications <br></br><br>Provides the following functions:</br><br></br>`absolute_value`, `add`, `divide`, `modify`, `remainder`, `restrict`, `square`, `square_root`</br> | {`value: ...`, `#DATA_SELECTORS`} <br></br></br><br>restrict -> {`range: #RANGE_PARAMETERS`, `#DATA_SELECTORS`}</br> <br></br><br>square & square_root -> {`#DATA_SELECTORS`}</br> <br></br><br>Inputs:</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br><br>- [RANGE_PARAMETERS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#range)</br> |

<br></br>
### Modify Player

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.4` | `v1.8.0 to v1.8.4` | data_api:command/`set_player_data` | Modifies player data similar to the [/data](https://minecraft.wiki/w/Commands/data) command <br></br><br>Can modify the following data:</br><br></br>`EnderItems`, `Dimension`, `Inventory`, `playerGameType`, `Pos`, `Rotation`, `SelectedItem`, `XpLevel`</br> | {`nbt: "..."`, `value: ...`} |
| `1.21.5` | `v1.8.5` | data_api:command/`modify_player_data` | Modifies player data similar to the [/data](https://minecraft.wiki/w/Commands/data) command <br></br><br>Can modify the following data:</br><br></br>`Dimension`, `EnderItems`, `equipment`, `Inventory`, `playerGameType`, `Pos`, `Rotation`, `respawn`, `SelectedItem`, `XpLevel`</br> | {action: "`#DATA_ACTIONS`", `nbt: "..."`, `value: ...`} <br></br><br>Inputs:</br><br>- [DATA_ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-actions)</br> |
| `1.21.5 to 1.21.11` | `v1.9.0 to v1.9.7` | data_api:command/modify_data/`player` | Modifies player data similar to the [/data](https://minecraft.wiki/w/Commands/data) command <br></br><br>Can modify the following data:</br><br>`Dimension`, `EnderItems`, `equipment`, `Inventory`, `playerGameType`, `Pos`, `respawn`, `Rotation`, `SelectedItem`, `XpLevel`</br> | {action: "`#DATA_ACTIONS`", `nbt: "..."`, `value: ...`}</br> <br></br><br>Inputs:</br><br>- [DATA_ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-actions)</br> |
| `1.21.5+` | `v1.10.0+` | data_api:command/modify_data/`player` | Modifies player data similar to the [/data](https://minecraft.wiki/w/Commands/data) command <br></br><br>Can modify the following data:</br><br></br>`active_effects`, `Dimension`, `EnderItems`, `equipment`, `Inventory`, `Health`, `playerGameType`, `previousPlayerGameType`, `Pos`, `recipeBook`, `respawn`, `Rotation`, `SelectedItem`, `Tags`, `XpLevel`</br> | {action: "`#DATA_ACTIONS`", `nbt: "..."`, `value: ...`} <br></br><br>Inputs:</br><br>- [DATA_ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-actions)</br> |

<br></br>
### Modify String

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.5 to 1.21.11` | `v1.9.0 to v1.9.7` | data_api:command/modify_data/string/`...` | Modifies string based on specifications <br></br><br>Provides the following functions:</br><br></br>`to_array`, `to_lowercase`, `to_uppercase`</br>  | {`#DATA_SELECTORS`} <br></br><br>Inputs:</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br> |
| `1.21.5+` | `v1.10.0+` | data_api:command/modify_data/string/`...` | Modifies string based on specifications <br></br><br>Provides the following functions:</br><br></br>`count`, `split` `to_array`, `to_case`</br> | {`#DATA_SELECTORS`} <br></br><br>count & split -> {`chars: ["..."]`, `#DATA_SELECTORS`}</br> <br></br><br>to_case -> {`case: "<lower \| upper>"`, `#DATA_SELECTORS`}</br> <br></br><br>Inputs:</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br>  |

<br></br>
### Return Value Type

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.5 to 1.21.11` | `v1.9.0 to v1.9.7` | data_api:command/modify_data/`return` | Returns a `string` based on data type provided  | {`#DATA_SELECTORS`} <br></br><br>Inputs:</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br> |
| `1.21.5+` | `v1.10.0+` | data_api:command/modify_data/`return` | Returns an `array` based on data type provided | {`#DATA_SELECTORS`} <br></br><br>Inputs:</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br> |

<br></br>
### Trim Data

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.5+` | `v1.9.0+` | data_api:command/modify_data/`trim` | Trims data path, removes empty `nbt` along the way | {`nbt: ["..."]`, `target: "..."`, `type: "..."`} |
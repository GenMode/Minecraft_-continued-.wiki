# About
*Welcome to the Data API wiki*

| Data API |
| :-: |
| [![](https://i.imgur.com/72Cmru1.png "Title card for Data API")](https://i.imgur.com/SJ2MbW1) <br></br><br>**Edition:** [Java Edition](https://minecraft.wiki/w/Java_Edition)</br>  <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Type:** [Datapack](https://minecraft.wiki/w/Data_Pack), [Mod](https://minecraft.wiki/w/Mods)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Release Date:** `June 6, 2023`</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Latest Update:** [v1.9.7](https://modrinth.com/project/ZS3lIxKu/version/1.9.7)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Versions:**</br> <br>[1.16](https://minecraft.wiki/w/Java_Edition_1.16) - [1.21](https://minecraft.wiki/w/Java_Edition_1.21)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Dependencies:**</br><br>`None`</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Downloads:**</br> <br>• [CurseForge](https://curseforge.com/minecraft/mc-mods/data-api)</br><br>• [Modrinth](https://modrinth.com/project/ZS3lIxKu)</br><br>• [Planet Minecraft](https://www.planetminecraft.com/data-pack/gen-s-developer-resources/)</br><br>• [Smithed](https://smithed.net/packs/data_api)</br> |

Replaces data based on specifications



<br></br>
<br></br>
# Features


<details open>
<summary> Convert Data </summary>

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.5 to 1.21.8` | `v1.9.0 to v1.9.2` | data_api:command/modify_data/`...` | Replaces data based on specifications <br></br><br>Uses the following parameters:</br><br></br>`convert`, `export`, `import`, `integer/<#INTEGER_ACTIONS>`, `return`, `string/<#STRING_ACTIONS>`, `trim`</br> | <br></br><br>#DATA_TYPES:</br><br></br>`array`, `boolean`, `byte`, `compound`, `double`, `float`, `int`, `item`, `long`, `short`, `string`</br> <br></br><br>#EXPORT_SELECTORS:</br><br></br>`block`, `chiseled_bookshelf`, `container`, `ender_chest`, `entity`, `inventory`, `nbt`, `score`, `slot`, `storage`</br> <br></br><br>#IMPORT_SELECTORS:</br><br></br>`block`, `entity`, `entity_id`, `function`, `loot`, `loot_table`, `nbt`, `range`, `score`, `slot`, `storage`</br> <br></br><br>#INTEGER_ACTIONS:</br><br>`add`, `divide`, `modify`, `restrict`, `square`, `square_root`</br> <br></br><br>#RANGE_SELECTORS:</br><br>`{max: ..., min: ...}`, `[..., ...]`</br> <br></br><br>#STRING_ACTIONS:</br><br>`to_array`, `to_lowercase`, `to_uppercase`</br>  | {`nbt: "..."`,  `target: "..."`, `type: "..."`} <br></br><br>convert -> {`...`, `return: "<#DATA_TYPES>"`}</br> <br></br><br>export -> {`from: <...\|{#/DATA_SELECTORS}>`, `to: {<#EXPORT_SELECTORS>}`}</br> <br></br><br>import -> {`from: {<#IMPORT_SELECTORS>}`, `to: {<#/DATA_SELECTORS>}`}</br> <br></br><br>integer/... -> {`...`, `value: ...`}</br><br>integer/restrict -> {`...`, `range: <#RANGE_SELECTORS>`}</br><br>integer/square & integer/square_root -> {`...`}</br> <br></br><br>trim -> {`nbt: ["..."]`, `target: "..."`, `type: "..."`}</br> |

| `1.21.5 to 1.21.11` | `v1.9.3 to v1.9.7` | data_api:command/modify_data/`...` | Replaces data based on specifications <br></br><br>Uses the following parameters:</br><br></br>`convert`, `export`, `import`, `integer/<#INTEGER_ACTIONS>`, `return`, `string/<#STRING_ACTIONS>`, `trim`</br> | <br></br><br>#DATA_TYPES:</br><br></br>`array`, `boolean`, `byte`, `compound`, `double`, `float`, `int`, `item`, `long`, `short`, `string`</br> <br></br><br>#EXPORT_SELECTORS:</br><br></br>`block`, `chiseled_bookshelf`, `container`, `ender_chest`, `entity`, `inventory`, `nbt`, `score`, `slot`, `storage`</br> <br></br><br>#IMPORT_SELECTORS:</br><br></br>`block`, `entity`, `entity_id`, `function`, `loot`, `loot_table`, `nbt`, `range`, `score`, `slot`, `storage`</br> <br></br><br>#INTEGER_ACTIONS:</br><br>`absolute_value`, `add`, `divide`, `modify`, `restrict`, `square`, `square_root`</br> <br></br><br>#RANGE_SELECTORS:</br><br>`{max: ..., min: ...}`, `[..., ...]`</br> <br></br><br>#STRING_ACTIONS:</br><br>`to_array`, `to_lowercase`, `to_uppercase`</br>  | {`nbt: "..."`,  `target: "..."`, `type: "..."`} <br></br><br>convert -> {`...`, `return: "<#DATA_TYPES>"`}</br> <br></br><br>export -> {`from: <...\|{#/DATA_SELECTORS}>`, `to: {<#EXPORT_SELECTORS>}`}</br> <br></br><br>import -> {`from: {<#IMPORT_SELECTORS>}`, `to: {<#/DATA_SELECTORS>}`}</br> <br></br><br>integer/... -> {`...`, `value: ...`}</br><br>integer/restrict -> {`...`, `range: <#RANGE_SELECTORS>`}</br><br>integer/square & integer/square_root -> {`...`}</br> <br></br><br>trim -> {`nbt: ["..."]`, `target: "..."`, `type: "..."`}</br> |

| `1.21.5+` | `v1.10.0+` | data_api:command/modify_data/`...` | Replaces data based on specifications <br></br><br>Uses the following parameters:</br><br></br>`color/<#COLOR_ACTIONS>`, `convert`, `export`, `import`, `integer/<#INTEGER_ACTIONS>`, `return`, `string/<#STRING_ACTIONS>`, `trim`</br> | <br></br><br>#COLOR_ACTIONS:</br><br>`dec_to_<hex \| id \| rgb>`, `hex_to_<dec \| id \| rgb>`, `id_to_<dec \| hex \| rgb>`, `rgb_to_<dec \| hex \| id>`</br> <br></br><br>#DATA_TYPES:</br><br></br>`array`, `boolean`, `byte`, `compound`, `double`, `float`, `int`, `item`, `long`, `short`, `string`</br> <br></br><br>#EXPORT_SELECTORS:</br><br></br>`block`, `chiseled_bookshelf`, `container`, `ender_chest`, `entity`, `inventory`, `nbt`, `score`, `slot`, `storage`</br> <br></br><br>#IMPORT_SELECTORS:</br><br></br>`block`, `color`, `entity`, `entity_id`, `function`, `loot`, `loot_table`, `nbt`, `range`, `score`, `slot`, `storage`</br> <br></br><br>#INTEGER_ACTIONS:</br><br>`absolute_value`, `add`, `divide`, `modify`, `restrict`, `square`, `square_root`</br> <br></br><br>#RANGE_SELECTORS:</br><br>`{max: ..., min: ...}`, `[..., ...]`</br> <br></br><br>#STRING_ACTIONS:</br><br>`to_array`, `to_case`</br> | {`nbt: "..."`,  `target: "..."`, `type: "..."`} <br></br><br>color/..._to_id -> {`...`, `pool: "<all \| dye \| effect \| text \| trim>"`}</br><br>integer/restrict -> {`...`, `range: <#RANGE_SELECTORS>`}</br> <br></br><br>convert -> {`...`, `return: "<#DATA_TYPES>"`}</br> <br></br><br>export -> {`from: <...\|{#/DATA_SELECTORS}>`, `to: {<#EXPORT_SELECTORS>}`}</br> <br></br><br>import -> {`from: {<#IMPORT_SELECTORS>}`, `to: {<#/DATA_SELECTORS>}`}</br> <br></br><br>integer/... -> {`...`, `value: ...`}</br><br>integer/restrict -> {`...`, `range: <#RANGE_SELECTORS>`}</br><br>integer/square & integer/square_root -> {`...`}</br> <br></br><br>string/to_case -> {`...`, `case: "<lower \| upper>"`}</br><br>string/count & string/split -> {`...`, `chars: ["..."]`}</br> <br></br><br>trim -> {`nbt: ["..."]`, `target: "..."`, `type: "..."`}</br> |


</details>

<details>
<summary> Modify Array </summary>

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.5 to 1.21.8` | `v1.9.0 to v1.9.2` | data_api:command/modify_data/array/`...` | Modifies array based on specifications <br></br><br>Provides the following functions:</br><br></br>`reverse_order`, `shuffle_order`,`to_compound`, `to_string`</br> | {`<#TARGET_SELECTORS>`}</br> <br></br><br>Inputs:</br><br>- [TARGET_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#target_selectors)</br> |
| `1.21.5 to 1.21.11` | `v1.9.3 to v1.9.7` | data_api:command/modify_data/array/`...` | Modifies array based on specifications <br></br><br>Provides the following functions:</br><br></br>`replace`, `reverse_order`, `shuffle_order`,`to_compound`, `to_string`</br>  | {`<#TARGET_SELECTORS>`} <br></br><br>replace -> {`<#TARGET_SELECTORS>`, `index: ...`, `value: ...`}</br> <br></br><br>Inputs:</br><br>- [TARGET_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#target_selectors)</br> |
| `1.21.5+` | `v1.10.0+` | data_api:command/modify_data/array/`...` | Modifies array based on specifications <br></br><br>Provides the following functions:</br><br></br>`merge`, `replace`, `reverse_order`, `shuffle_order`,`to_compound`, `to_string`</br> | {`<#TARGET_SELECTORS>`} <br></br><br>merge -> {`<#TARGET_SELECTORS>`,`action: "<#DATA_ACTIONS>"`, `value: [...]`}</br></br><br>replace -> {`<#TARGET_SELECTORS>`, `index: ...`, `value: ...`}</br> <br></br><br>Inputs:</br><br>- [DATA_ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-actions)</br><br>- [TARGET_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#target_selectors)</br> |
</details>

<details open>
<summary> Modify Color </summary>

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.5+` | `v1.10.0+` | data_api:command/modify_data/color/`...` | Replaces color based on specifications <br></br><br>Provides the following functions:</br><br></br>`dec_to_<hex \| id \| rgb>`, `hex_to_<dec \| id \| rgb>`, `id_to_<dec \| hex \| rgb>`, `rgb_to_<dec \| hex \| id>`</br> | {`<#TARGET_SELECTORS>`} <br></br><br>`...`_to_id -> {`<#TARGET_SELECTORS>`, `pool: "<all \| dye \| effect \| text \| trim>"`}</br> <br></br><br>Inputs:</br><br>- [TARGET_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#target_selectors)</br> |
</details>

<details>
<summary> Modify Player </summary>

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.4` | `v1.8.0 to v1.8.4` | data_api:command/`set_player_data` | Modifies player data similar to the [/data](https://minecraft.wiki/w/Commands/data) command <br></br><br>Can modify the following data:</br><br></br>`EnderItems`, `Dimension`, `Inventory`, `playerGameType`, `Pos`, `Rotation`, `SelectedItem`, `XpLevel`</br> | {`nbt: "..."`, `value: ...`} |
| `1.21.5` | `v1.8.5` | data_api:command/`modify_player_data` | Modifies player data similar to the [/data](https://minecraft.wiki/w/Commands/data) command <br></br><br>Can modify the following data:</br><br></br>`Dimension`, `EnderItems`, `equipment`, `Inventory`, `playerGameType`, `Pos`, `Rotation`, `respawn`, `SelectedItem`, `XpLevel`</br> | {`action: "<#DATA_ACTIONS>"`, `nbt: "..."`, `value: ...`} <br></br><br>Inputs:</br><br>- [DATA_ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-actions)</br> |
| `1.21.5 to 1.21.11` | `v1.9.0 to v1.9.7` | data_api:command/modify_data/`player` | Modifies player data similar to the [/data](https://minecraft.wiki/w/Commands/data) command <br></br><br>Can modify the following data:</br><br>`Dimension`, `EnderItems`, `equipment`, `Inventory`, `playerGameType`, `Pos`, `respawn`, `Rotation`, `SelectedItem`, `XpLevel`</br> | {`action: "<#DATA_ACTIONS>"`, `nbt: "..."`, `value: ...`}</br> <br></br><br>Inputs:</br><br>- [DATA_ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-actions)</br> |
| `1.21.5+` | `v1.10.0+` | data_api:command/modify_data/`player` | Modifies player data similar to the [/data](https://minecraft.wiki/w/Commands/data) command <br></br><br>Can modify the following data:</br><br></br>`active_effects`, `Dimension`, `EnderItems`, `equipment`, `Inventory`, `playerGameType`, `previousPlayerGameType`, `Pos`, `recipeBook`, `respawn`, `Rotation`, `SelectedItem`, `Tags`, `XpLevel`</br> | {`action: "<#DATA_ACTIONS>"`, `nbt: "..."`, `value: ...`} <br></br><br>Inputs:</br><br>- [DATA_ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-actions)</br> |

</details>






















| MC Version | DP Update | Function | Description | Key | Macro Args |
| :-: | :-: | :- | :- | :- | :- |
| `1.21.5 to 1.21.8` | `v1.9.0 to v1.9.2` | data_api:command/modify_data/`...` | Replaces data based on specifications <br></br><br>Uses the following parameters:</br><br></br>`convert`, `export`, `import`, `integer/<#INTEGER_ACTIONS>`, `return`, `string/<#STRING_ACTIONS>`, `trim`</br> | <br></br><br>#DATA_TYPES:</br><br></br>`array`, `boolean`, `byte`, `compound`, `double`, `float`, `int`, `item`, `long`, `short`, `string`</br> <br></br><br>#EXPORT_SELECTORS:</br><br></br>`block`, `chiseled_bookshelf`, `container`, `ender_chest`, `entity`, `inventory`, `nbt`, `score`, `slot`, `storage`</br> <br></br><br>#IMPORT_SELECTORS:</br><br></br>`block`, `entity`, `entity_id`, `function`, `loot`, `loot_table`, `nbt`, `range`, `score`, `slot`, `storage`</br> <br></br><br>#INTEGER_ACTIONS:</br><br>`add`, `divide`, `modify`, `restrict`, `square`, `square_root`</br> <br></br><br>#RANGE_SELECTORS:</br><br>`{max: ..., min: ...}`, `[..., ...]`</br> <br></br><br>#STRING_ACTIONS:</br><br>`to_array`, `to_lowercase`, `to_uppercase`</br>  | {`nbt: "..."`,  `target: "..."`, `type: "..."`} <br></br><br>convert -> {`...`, `return: "<#DATA_TYPES>"`}</br> <br></br><br>export -> {`from: <...\|{#/DATA_SELECTORS}>`, `to: {<#EXPORT_SELECTORS>}`}</br> <br></br><br>import -> {`from: {<#IMPORT_SELECTORS>}`, `to: {<#/DATA_SELECTORS>}`}</br> <br></br><br>integer/... -> {`...`, `value: ...`}</br><br>integer/restrict -> {`...`, `range: <#RANGE_SELECTORS>`}</br><br>integer/square & integer/square_root -> {`...`}</br> <br></br><br>trim -> {`nbt: ["..."]`, `target: "..."`, `type: "..."`}</br> |

| `1.21.5 to 1.21.11` | `v1.9.3 to v1.9.7` | data_api:command/modify_data/`...` | Replaces data based on specifications <br></br><br>Uses the following parameters:</br><br></br>`convert`, `export`, `import`, `integer/<#INTEGER_ACTIONS>`, `return`, `string/<#STRING_ACTIONS>`, `trim`</br> | <br></br><br>#DATA_TYPES:</br><br></br>`array`, `boolean`, `byte`, `compound`, `double`, `float`, `int`, `item`, `long`, `short`, `string`</br> <br></br><br>#EXPORT_SELECTORS:</br><br></br>`block`, `chiseled_bookshelf`, `container`, `ender_chest`, `entity`, `inventory`, `nbt`, `score`, `slot`, `storage`</br> <br></br><br>#IMPORT_SELECTORS:</br><br></br>`block`, `entity`, `entity_id`, `function`, `loot`, `loot_table`, `nbt`, `range`, `score`, `slot`, `storage`</br> <br></br><br>#INTEGER_ACTIONS:</br><br>`absolute_value`, `add`, `divide`, `modify`, `restrict`, `square`, `square_root`</br> <br></br><br>#RANGE_SELECTORS:</br><br>`{max: ..., min: ...}`, `[..., ...]`</br> <br></br><br>#STRING_ACTIONS:</br><br>`to_array`, `to_lowercase`, `to_uppercase`</br>  | {`nbt: "..."`,  `target: "..."`, `type: "..."`} <br></br><br>convert -> {`...`, `return: "<#DATA_TYPES>"`}</br> <br></br><br>export -> {`from: <...\|{#/DATA_SELECTORS}>`, `to: {<#EXPORT_SELECTORS>}`}</br> <br></br><br>import -> {`from: {<#IMPORT_SELECTORS>}`, `to: {<#/DATA_SELECTORS>}`}</br> <br></br><br>integer/... -> {`...`, `value: ...`}</br><br>integer/restrict -> {`...`, `range: <#RANGE_SELECTORS>`}</br><br>integer/square & integer/square_root -> {`...`}</br> <br></br><br>trim -> {`nbt: ["..."]`, `target: "..."`, `type: "..."`}</br> |

| `1.21.5+` | `v1.10.0+` | data_api:command/modify_data/`...` | Replaces data based on specifications <br></br><br>Uses the following parameters:</br><br></br>`color/<#COLOR_ACTIONS>`, `convert`, `export`, `import`, `integer/<#INTEGER_ACTIONS>`, `return`, `string/<#STRING_ACTIONS>`, `trim`</br> | <br></br><br>#COLOR_ACTIONS:</br><br>`dec_to_<hex \| id \| rgb>`, `hex_to_<dec \| id \| rgb>`, `id_to_<dec \| hex \| rgb>`, `rgb_to_<dec \| hex \| id>`</br> <br></br><br>#DATA_TYPES:</br><br></br>`array`, `boolean`, `byte`, `compound`, `double`, `float`, `int`, `item`, `long`, `short`, `string`</br> <br></br><br>#EXPORT_SELECTORS:</br><br></br>`block`, `chiseled_bookshelf`, `container`, `ender_chest`, `entity`, `inventory`, `nbt`, `score`, `slot`, `storage`</br> <br></br><br>#IMPORT_SELECTORS:</br><br></br>`block`, `color`, `entity`, `entity_id`, `function`, `loot`, `loot_table`, `nbt`, `range`, `score`, `slot`, `storage`</br> <br></br><br>#INTEGER_ACTIONS:</br><br>`absolute_value`, `add`, `divide`, `modify`, `restrict`, `square`, `square_root`</br> <br></br><br>#RANGE_SELECTORS:</br><br>`{max: ..., min: ...}`, `[..., ...]`</br> <br></br><br>#STRING_ACTIONS:</br><br>`to_array`, `to_case`</br> | {`nbt: "..."`,  `target: "..."`, `type: "..."`} <br></br><br>color/..._to_id -> {`...`, `pool: "<all \| dye \| effect \| text \| trim>"`}</br><br>integer/restrict -> {`...`, `range: <#RANGE_SELECTORS>`}</br> <br></br><br>convert -> {`...`, `return: "<#DATA_TYPES>"`}</br> <br></br><br>export -> {`from: <...\|{#/DATA_SELECTORS}>`, `to: {<#EXPORT_SELECTORS>}`}</br> <br></br><br>import -> {`from: {<#IMPORT_SELECTORS>}`, `to: {<#/DATA_SELECTORS>}`}</br> <br></br><br>integer/... -> {`...`, `value: ...`}</br><br>integer/restrict -> {`...`, `range: <#RANGE_SELECTORS>`}</br><br>integer/square & integer/square_root -> {`...`}</br> <br></br><br>string/to_case -> {`...`, `case: "<lower \| upper>"`}</br><br>string/count & string/split -> {`...`, `chars: ["..."]`}</br> <br></br><br>trim -> {`nbt: ["..."]`, `target: "..."`, `type: "..."`}</br> |





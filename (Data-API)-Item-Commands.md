# About
*Welcome to the Data API wiki*

Runs commands when triggered my item



<br></br>
<br></br>
# Actions

### Delete

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.16 to 1.20.4` | `v0.2 to v1.4.1` | {data: {`delete: true`}} | Deletes [item](https://minecraft.wiki/w/Item_(entity)) when dropped or spawned in | | nbt_tag |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {use: {`delete: true`}}} | Deletes [item](https://minecraft.wiki/w/Item) when triggered | `use` | use_command |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {`"#TRIGGERS"`: {`delete: true`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Deletes [item](https://minecraft.wiki/w/Item) when triggered | `attack`, `drop`, `tick`, `use` | item_command |
| `1.21.4+` | `v1.8.3+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `delete: true`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Deletes [item](https://minecraft.wiki/w/Item) when triggered | `"data_api:dropped_item"`, `"data_api:equipped_item"`, `"minecraft:player_hurt_entity"`, `"minecraft:tick"`, `"minecraft:using_item"` | item_command |

<br></br>
### Convert Item

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {copy_data: <`{id: "..." \| #IMPORT_SELECTORS}`>}} <br></br><br>Inputs:</br><br>- [IMPORT_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#import-selectors)</br></br> | Copies from provided data to [item](https://minecraft.wiki/w/Item_(entity)) when dropped or spawned in | | nbt_tag |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {`"#TRIGGERS"`: {convert_item: <{`id: "..." \| #IMPORT_SELECTORS`}>}}} <br></br><br>Inputs:</br><br>- [IMPORT_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#import-selectors)</br></br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Copies data onto [item](https://minecraft.wiki/w/Item) when triggered | `attack`, `drop`, `tick`, `use` | item_command |
| `1.21.4+` | `v1.8.3+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, convert_item: <`{id: "..." \| #IMPORT_SELECTORS}`>}]}} <br></br><br>Inputs:</br><br>- [IMPORT_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#import-selectors)</br></br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Copies data onto [item](https://minecraft.wiki/w/Item) when triggered | `"data_api:dropped_item"`, `"data_api:equipped_item"`, `"minecraft:player_hurt_entity"`, `"minecraft:tick"`, `"minecraft:using_item"` | item_command |

<br></br>
### Run Command

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`run_command: "..."`}} | Runs a [command](https://minecraft.wiki/w/Commands) when the [item](https://minecraft.wiki/w/Item) is dropped or spawned in | | nbt_tag |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`use`: {`run_command: "..."`}}} | Runs a [command](https://minecraft.wiki/w/Commands) when triggered <br></br><br>Can use the following parameters:</br><br>`delete: true`, `disable_riding: true`, `hand: "<mainhand\|offhand>"`, `run_command: "..."` | `use` | use_command |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {`"#TRIGGERS"`: {`run_command: "..."`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs a [command](https://minecraft.wiki/w/Commands) when triggered | any | item_command |
| `1.21.4+` | `v1.8.3+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `run_command: "..."`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered | any | item_command |

<br></br>
### Summon

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.16 to 1.20.2` | `v0.2` | {`summon`: "`...`"} | Summons an [entity](https://minecraft.wiki/w/Entity) when the item is dropped or spawned in |

| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`summon`: <`"..." \| {#SUMMON_PARAMETERS}`>}} | Summons an [entity](https://minecraft.wiki/w/Entity) when the item is dropped or spawned in <br></br><br>Can use the following parameters:</br><br>`{type: "..."}`, `{nbt: "..."}`, `{position: "..."}`</br> |

| `1.20.5 to 1.20.6` | `v1.5.0 to v1.5.6` | {"minecraft:custom_data": {`"#TRIGGERS"`: {summon: <`"..." \| {#SUMMON_PARAMETERS}`>}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters:</br><br>`attack`, `consume`, `drop`, `tick`, `use`</br> <br></br><br>Can use the following parameters:</br><br>`apply_damage: true`, `disable_riding: true (use)`, `entity_data: {...} (!consume, !use)`, `function: "..."`, `hand: "<mainhand\|offhand> (!drop, !tick)"`, `loot: "..."`, `max_uses: ...`, `on_ground: true (drop)`, `on_target: true`, `particle: "..."`, `playsound: "..."`, `predicate: "..."`, `slot: ... (tick)`, `summon: "..."`</br> |

| `1.21 to 1.21.1` | `v1.6.0 to v1.6.3` | {"minecraft:custom_data": {`"#TRIGGERS"`: {summon: <`"..." \| {#SUMMON_PARAMETERS}`>}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters::</br><br>`attack`, `consume`, `drop`, `tick`, `use`</br> <br></br><br>Can use the following parameters:</br><br>`apply_damage: true`, `disable_riding: true (use)`, `entity_data: {...} (!consume, !use)`, `function: "..."`, `hand: "<mainhand\|offhand> (!drop, !tick)"`, `loot: "..."`, `max_uses: ...`, `on_ground: true (drop)`, `on_target: true`, `particle: "..."`, `playsound: "..."`, `predicate: "..."`, `slot: ... (tick)`, `summon: "..."`, `swap: [...] (!consume, !drop)`</br> |

| `1.21.2` | `v1.7.0 to v1.7.1` | {"minecraft:custom_data": {`"#TRIGGERS"`: {summon: <`"..." \| {#SUMMON_PARAMETERS}`>}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters::</br><br>`attack`, `consume`, `drop`, `tick`, `use`</br> <br></br><br>Can use the following parameters:</br><br>`apply_damage: true`, `cooldown: ... (use)`, `disable_riding: true (use)`, `entity_data: {...} (!consume, !use)`, `function: "..."`, `hand: "<mainhand\|offhand> (!drop, !tick)"`, `loot: "..."`, `max_uses: ...`, `on_ground: true (drop)`, `on_target: true`, `particle: "..."`, `playsound: "..."`, `predicate: "..."`, `slot: ... (tick)`, `summon: "..."`, `swap: [...] (!consume, !drop)`</br> |

| `1.21.3 to 1.21.4` | `v1.7.2 to v1.8.2` | {"minecraft:custom_data": {`"#TRIGGERS"`: {summon: <`"..." \| {#SUMMON_PARAMETERS}`>}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters::</br><br>`attack`, `consume`, `drop`, `tick`, `use`</br> <br></br><br>Can use the following parameters:</br><br>`apply_damage: true`, `cooldown: ... (use)`, `disable_riding: true (use)`, `entity_data: {...} (!consume, !use)`, `function: "..."`, `hand: "<mainhand\|offhand> (!drop, !tick)"`, `loot: "..."`, `max_uses: ...`, `on_ground: true (drop)`, `on_target: true`, `particle: "..."`, `predicate: "..."`, `slot: ... (tick)`, `sound: "..."`, `summon: "..."`, `swap: [...] (!consume, !drop)`</br> |

| `1.21.4+` | `v1.8.3+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, summon: <`"..." \| {#SUMMON_PARAMETERS}`>}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters::</br><br>`"data_api:dropped_item"`, `"data_api:equipped_item"`, `"minecraft:consume_item"`, `"minecraft:player_hurt_entity"`, `"minecraft:tick"`, `"minecraft:using_item"`</br> <br></br><br>Can use the following parameters:</br><br>`entity_data: {...} (!consume, !use)`, `function: "..."`, `loot: "..."`, `on_ground: true (drop)`, `on_target: true`, `particle: "..."`, `predicate: "..."`, `slot: ...`, `sound: "..."`, `summon: "..."`, `swap: [...] (!consume, !drop)`</br> |














<br></br>
<br></br>
# Triggers

### 



























<br></br>
<br></br><br></br>
<br></br><br></br>
<br></br><br></br>
<br></br><br></br>
<br></br><br></br>
<br></br><br></br>
<br></br><br></br>
<br></br><br></br>
<br></br>



Notes:
- *The hand of the last `attack|consume|use` [item](https://minecraft.wiki/w/Item) run will be stored on the [scoreboard](https://minecraft.wiki/w/Scoreboard) objective: `item.HandUsed (v1.8.3 and below)`, and `item.hand_used (v1.8.3+)`*
- *The slot of the last `tick` [item](https://minecraft.wiki/w/Item) run will be stored on the [scoreboard](https://minecraft.wiki/w/Scoreboard) objective: `item.SlotUsed (v1.8.2 and below)`, and `item.slot_used (v1.8.3+)`*

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |

| `1.16 to 1.20.2` | `v0.2` | {`summon`: "`...`"} | Summons an [entity](https://minecraft.wiki/w/Entity) when the item is dropped or spawned in |

| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`summon`: {`...`}}} | Summons an [entity](https://minecraft.wiki/w/Entity) when the item is dropped or spawned in <br></br><br>Can use the following parameters:</br><br>`{type: "..."}`, `{nbt: "..."}`, `{position: "..."}`</br> |

| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`use`: {`...`}}} | Sets a use function to an [item](https://minecraft.wiki/w/Item) <br></br><br>Can use the following parameters:</br><br>`delete: true`, `disable_riding: true`, `hand: "<mainhand\|offhand>"`, `run_command: "..."` |

| `1.20.5 to 1.20.6` | `v1.5.0 to v1.5.6` | {"minecraft:custom_data": {`"#TRIGGERS"`: {`...`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters:</br><br>`attack`, `consume`, `drop`, `tick`, `use`</br> <br></br><br>Can use the following parameters:</br><br>`apply_damage: true`, `disable_riding: true (use)`, `entity_data: {...} (!consume, !use)`, `function: "..."`, `hand: "<mainhand\|offhand> (!drop, !tick)"`, `loot: "..."`, `max_uses: ...`, `on_ground: true (drop)`, `on_target: true`, `particle: "..."`, `playsound: "..."`, `predicate: "..."`, `slot: ... (tick)`, `summon: "..."`</br> |

| `1.21 to 1.21.1` | `v1.6.0 to v1.6.3` | {"minecraft:custom_data": {`"#TRIGGERS"`: {`...`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters::</br><br>`attack`, `consume`, `drop`, `tick`, `use`</br> <br></br><br>Can use the following parameters:</br><br>`apply_damage: true`, `disable_riding: true (use)`, `entity_data: {...} (!consume, !use)`, `function: "..."`, `hand: "<mainhand\|offhand> (!drop, !tick)"`, `loot: "..."`, `max_uses: ...`, `on_ground: true (drop)`, `on_target: true`, `particle: "..."`, `playsound: "..."`, `predicate: "..."`, `slot: ... (tick)`, `summon: "..."`, `swap: [...] (!consume, !drop)`</br> |

| `1.21.2` | `v1.7.0 to v1.7.1` | {"minecraft:custom_data": {`"#TRIGGERS"`: {`...`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters::</br><br>`attack`, `consume`, `drop`, `tick`, `use`</br> <br></br><br>Can use the following parameters:</br><br>`apply_damage: true`, `cooldown: ... (use)`, `disable_riding: true (use)`, `entity_data: {...} (!consume, !use)`, `function: "..."`, `hand: "<mainhand\|offhand> (!drop, !tick)"`, `loot: "..."`, `max_uses: ...`, `on_ground: true (drop)`, `on_target: true`, `particle: "..."`, `playsound: "..."`, `predicate: "..."`, `slot: ... (tick)`, `summon: "..."`, `swap: [...] (!consume, !drop)`</br> |

| `1.21.3 to 1.21.4` | `v1.7.2 to v1.8.2` | {"minecraft:custom_data": {`"#TRIGGERS"`: {`...`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters::</br><br>`attack`, `consume`, `drop`, `tick`, `use`</br> <br></br><br>Can use the following parameters:</br><br>`apply_damage: true`, `cooldown: ... (use)`, `disable_riding: true (use)`, `entity_data: {...} (!consume, !use)`, `function: "..."`, `hand: "<mainhand\|offhand> (!drop, !tick)"`, `loot: "..."`, `max_uses: ...`, `on_ground: true (drop)`, `on_target: true`, `particle: "..."`, `predicate: "..."`, `slot: ... (tick)`, `sound: "..."`, `summon: "..."`, `swap: [...] (!consume, !drop)`</br> |

| `1.21.4+` | `v1.8.3+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `...`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters::</br><br>`"data_api:dropped_item"`, `"data_api:equipped_item"`, `"minecraft:consume_item"`, `"minecraft:player_hurt_entity"`, `"minecraft:tick"`, `"minecraft:using_item"`</br> <br></br><br>Can use the following parameters:</br><br>`entity_data: {...} (!consume, !use)`, `function: "..."`, `loot: "..."`, `on_ground: true (drop)`, `on_target: true`, `particle: "..."`, `predicate: "..."`, `slot: ...`, `sound: "..."`, `summon: "..."`, `swap: [...] (!consume, !drop)`</br> |






| MC Version | DP Update | "minecraft:custom_data" | Description |
| :-: | :-: | :- | :- |
| `1.21.4+` | `v1.8.3+` | {`item_command_data`: {`...`}} | Data used for Item Commands <br></br><br>Can use the following parameters:</br><br>`apply_damage: true`, `checked: <true\|false>`, `cooldown: ... (use)`, `disable_riding: true`, `max_uses: ...`, `type: "..."`, `swap_id: ...`</br> |

| `1.21.5 to 1.21.10` | `v1.9.0 to v1.9.5` | {`item_command_data`: {`...`}} | Data used for Item Commands <br></br><br>Can use the following parameters:</br><br>`apply_damage: true`, `checked: <true\|false>`, `cooldown: ... (use)`, `dismount: true`, `max_uses: ...`, `type: "..."`, `swap_id: ...`</br> |
| `1.21.5+` | `v1.9.6+` | {`item_command_data`: {`...`}} | Data used for Item Commands <br></br><br>Can use the following parameters:</br><br>`apply_damage: true`, `checked: <true\|false>`, `cooldown: ... (use)`, `max_uses: ...`, `swap_id: ...`</br> |
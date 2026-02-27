# About

Runs actions when triggered



<br></br>
<br></br>
# Actions

### Apply Damage

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {`#TRIGGERS`: {`apply_damage: <true \| #DAMAGE_PARAMETERS>`}}} <br></br><br>Inputs:</br><br>- [DAMAGE_PARAMETERS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#damage)</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Damages [item](https://minecraft.wiki/w/Item) durability when triggered | any | item_command |
| `1.21.4+` | `v1.8.3+` | {`item_command_data`: {`apply_damage: <true \| #DAMAGE_PARAMETERS>`}} <br></br><br>Inputs:</br><br>- [DAMAGE_PARAMETERS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#damage)</br> | Damages [item](https://minecraft.wiki/w/Item) durability when triggered | any | item_command_data |

### Convert Item

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`copy_data: #ITEM_SELECTORS`>}} <br></br><br>Inputs:</br><br>- [ITEM_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#item-selectors)</br></br> | Copies from provided data to [item](https://minecraft.wiki/w/Item_(entity)) when dropped or spawned in | | nbt_tag |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {`#TRIGGERS`: {`convert_item: #ITEM_SELECTORS`}}} <br></br><br>Inputs:</br><br>- [ITEM_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#item-selectors)</br></br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Copies data onto [item](https://minecraft.wiki/w/Item) when triggered | `attack`, `drop`, `tick`, `use` | item_command |
| `1.21.4 to 1.21.11` | `v1.8.3 to v1.9.7` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `convert_item: #ITEM_SELECTORS`}]}} <br></br><br>Inputs:</br><br>- [ITEM_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#item-selectors)</br></br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Copies data onto [item](https://minecraft.wiki/w/Item) when triggered | `"data_api:dropped_item"`, `"data_api:equipped_item"`, `"minecraft:player_hurt_entity"`, `"minecraft:tick"`, `"minecraft:using_item"` | item_command |
| `1.21.5+` | `v1.10.0+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `convert_item: #ITEM_SELECTORS`}]}} <br></br><br>Inputs:</br><br>- [ITEM_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#item-selectors)</br></br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Copies data onto [item](https://minecraft.wiki/w/Item) when triggered | `"dropped_item"`, `"equipped_item"`, `"player_hurt_entity"`, `"tick"`, `"using_item"` | item_command |

### Delete

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.16 to 1.20.4` | `v0.2 to v1.4.1` | {data: {`delete: true`}} | Deletes [item](https://minecraft.wiki/w/Item_(entity)) when dropped or spawned in | | nbt_tag |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {use: {`delete: true`}}} | Deletes [item](https://minecraft.wiki/w/Item) when triggered | `use` | use_command |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {`#TRIGGERS`: {`delete: true`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Deletes [item](https://minecraft.wiki/w/Item) when triggered | `attack`, `drop`, `tick`, `use` | item_command |
| `1.21.4 to 1.21.11` | `v1.8.3 to v1.9.7` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `delete: true`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Deletes [item](https://minecraft.wiki/w/Item) when triggered | `"data_api:dropped_item"`, `"data_api:equipped_item"`, `"minecraft:player_hurt_entity"`, `"minecraft:tick"`, `"minecraft:using_item"` | item_command |
| `1.21.5+` | `v1.10.0+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `delete: true`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Deletes [item](https://minecraft.wiki/w/Item) when triggered | `"dropped_item"`, `"equipped_item"`, `"player_hurt_entity"`, `"tick"`, `"using_item"` | item_command |

### † Disable Riding

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {use: {`disable_riding: true`}}} | Dismounts player when riding an [entity](https://minecraft.wiki/w/Entity) | `use` | use_command |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {use: {`disable_riding: true`}}} | Dismounts player when riding an [entity](https://minecraft.wiki/w/Entity) | `use` | item_command |
| `1.21.4 to 1.21.5` | `v1.8.3 to v1.8.5` | {"minecraft:custom_data": {item_command_data: {`disable_riding: true`}}} | Dismounts player when riding an [entity](https://minecraft.wiki/w/Entity) | any | item_command_data |
| `1.21.5 to 1.21.10` | `v1.9.0 to v1.9.5` | {"minecraft:custom_data": {item_command_data: {`dismount: true`}}} | Dismounts player when riding an [entity](https://minecraft.wiki/w/Entity) | any | item_command_data |
| `1.21.11+` | `REMOVED` | | `using_item` trigger no longer uses scoreboards to track button inputs |

### Entity Data

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {`#TRIGGERS`: {`entity_data: {...}`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Modifies data of targeted non-player [entity](https://minecraft.wiki/w/Entity) | `attack`, `drop`, `tick` | item_command |
| `1.21.4 to 1.21.11` | `v1.8.3 to v1.9.7` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `entity_data: {...}`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Modifies data of targeted non-player [entity](https://minecraft.wiki/w/Entity) | `"data_api:dropped_item"`, `"minecraft:player_hurt_entity"`, `"minecraft:tick"` | item_command |
| `1.21.5+` | `v1.10.0+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `entity_data: {...}`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Modifies data of targeted non-player [entity](https://minecraft.wiki/w/Entity) | any | item_command |

### Function

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {`#TRIGGERS`: {`function: "..."`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs function when triggered | any | item_command |
| `1.21.4+` | `v1.8.3+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `function: "..."`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs function when triggered | any | item_command |

### Loot

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {`#TRIGGERS`: {`loot: "..."`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Generates [loot](https://minecraft.wiki/w/Loot_table) when triggered | any | item_command |
| `1.21.4+` | `v1.8.3+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `loot: "..."`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Generates [loot](https://minecraft.wiki/w/Loot_table) when triggered | any | item_command |

### Particle

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {`#TRIGGERS`: {`particle: "..."`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Summons [particles](https://minecraft.wiki/w/Particles_(Java_Edition)) when triggered | any | item_command |
| `1.21.4+` | `v1.8.3+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `particle: "..."`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Summons [particles](https://minecraft.wiki/w/Particles_(Java_Edition)) when triggered | any | item_command |

### Particle

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.2` | `v1.5.0 to v1.7.1` | {"minecraft:custom_data": {`#TRIGGERS`: {`playsound: "..."`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered | any | item_command |
| `1.21.3 to 1.21.4` | `v1.7.2 to v1.8.2` | {"minecraft:custom_data": {`#TRIGGERS`: {`sound: "..."`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered | any | item_command |
| `1.21.4+` | `v1.8.3+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `sound: "..."`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered | any | item_command |

### Run Command

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`run_command: "..."`}} | Runs a [command](https://minecraft.wiki/w/Commands) when the [item](https://minecraft.wiki/w/Item) is dropped or spawned in | | nbt_tag |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`use`: {`run_command: "..."`}}} | Runs a [command](https://minecraft.wiki/w/Commands) when triggered <br></br><br>Can use the following parameters:</br><br>`delete: true`, `disable_riding: true`, `hand: "<mainhand\|offhand>"`, `run_command: "..."` | `use` | use_command |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {`#TRIGGERS`: {`run_command: "..."`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs a [command](https://minecraft.wiki/w/Commands) when triggered | any | item_command |
| `1.21.4+` | `v1.8.3+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `run_command: "..."`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered | any | item_command |

### Summon

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.16 to 1.20.2` | `v0.2` | {`summon`: "`...`"} | Summons an [entity](https://minecraft.wiki/w/Entity) when the [item](https://minecraft.wiki/w/Item) is dropped or spawned in | | nbt_tag |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`summon`: `<"..." \| {#SUMMON_PARAMETERS}>`}} <br></br><br>Inputs:</br><br>- [SUMMON_PARAMETERS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#summon)</br> | Summons an [entity](https://minecraft.wiki/w/Entity) when the [item](https://minecraft.wiki/w/Item) is dropped or spawned in | | nbt_tag |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {`#TRIGGERS`: {summon: `<"..." \| {#SUMMON_PARAMETERS}>`}}} <br></br><br>Inputs:</br><br>- [SUMMON_PARAMETERS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#summon)</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Summons an [entity](https://minecraft.wiki/w/Entity) when triggered | any | item_command |
| `1.21.4+` | `v1.8.3+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, summon: `<"..." \| {#SUMMON_PARAMETERS}>`}]}} <br></br><br>Inputs:</br><br>- [SUMMON_PARAMETERS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#summon)</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered | any | item_command |

### Swap

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.21 to 1.21.4` | `v1.6.0 to v1.8.2` | {"minecraft:custom_data": {`#TRIGGERS`: {`swap: [{...}]`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Cycles through a list of [items](https://minecraft.wiki/w/Item) when triggered | `attack`, `tick`, `use` | item_command |
| `1.21.4 to 1.21.11` | `v1.8.3 to 1.9.7` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `swap: [{...}]`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Cycles through a list of [items](https://minecraft.wiki/w/Item) when triggered | `"data_api:equipped_item"`, `"minecraft:player_hurt_entity"`, `"minecraft:tick"`, `"minecraft:using_item" | item_command |
| `1.21.5+` | `v1.10.0+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `swap: [{...}]`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Cycles through a list of [items](https://minecraft.wiki/w/Item) when triggered | `"equipped_item"`, `"player_hurt_entity"`, `"tick"`, `"using_item" | item_command |





<br></br>
<br></br>
# Conditions

### † Max Uses

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {`#TRIGGERS`: {`max_uses: ...`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Stops running commands at 0 | any | item_command |
| `1.21.4 to 1.21.11` | `v1.8.3 to v1.9.7` | {`item_command_data`: {`max_uses: ...`}} | Stops running commands at 0 | any | item_command_data |
| `1.21.11+` | `REMOVED` | | Made obsolete by [apply_damage](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#apply-damage) |

### On Ground

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {`#TRIGGERS`: {`on_ground: true`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs command if [item](https://minecraft.wiki/w/Item) is on the ground | `drop` | item_command |
| `1.21.4 to 1.21.11` | `v1.8.3 to v1.9.7` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `on_ground: true`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs command if [item](https://minecraft.wiki/w/Item) is on the ground | `drop` | item_command |
| `1.21.5+` | `v1.10.0+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `on_ground: true`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs command if [item](https://minecraft.wiki/w/Item) is on the ground | any | item_command |

### On Target

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {`#TRIGGERS`: {`on_target: true`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs command as the targeted entity | any | item_command ||
| `1.21.4+` | `v1.8.3+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `on_target: true`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs command as the targeted entity | any | item_command |

### Predicate

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {`#TRIGGERS`: {`predicate: "..."`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands if predicate returns true | any | item_command |
| `1.21.4+` | `v1.8.3+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `predicate: "..."`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands if predicate returns true | any | item_command |

### Slot

| MC Version | DP Update | NBT Tag | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`use`: {`hand: "<mainhand\|offhand>"`}}} | Runs command if [item](https://minecraft.wiki/w/Item) is in specified hand | `use` | use_command |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {`#TRIGGERS`: {`hand: "<mainhand\|offhand>"`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs command if [item](https://minecraft.wiki/w/Item) is in specified hand | `attack`, `consume`, `use` | item_command |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {"minecraft:custom_data": {`#TRIGGERS`: {`slot: "<armor \| container \| weapon>. ..."`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs command if [item](https://minecraft.wiki/w/Item) is in specified slot | `tick` | item_command |
| `1.21.4+` | `v1.8.3+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `slot: "<armor \| container \| weapon>. ..."`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs command if [item](https://minecraft.wiki/w/Item) is in specified slot | any | item_command |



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
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {use: {`disable_riding: true`}}} | Dismounts player when riding an [entity](https://minecraft.wiki/w/Entity) | `use` | use_command |

| `1.20.5 to 1.20.6` | `v1.5.0 to v1.5.6` | {"minecraft:custom_data": {`#TRIGGERS`: {`...`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters:</br><br>`attack`, `consume`, `drop`, `tick`, `use`</br> | | item_command |









| `1.21 to 1.21.1` | `v1.6.0 to v1.6.3` | {"minecraft:custom_data": {`#TRIGGERS`: {`...`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters::</br><br>`attack`, `consume`, `drop`, `tick`, `use`</br> <br></br><br>Can use the following parameters:</br><br>`swap: [...] (!consume, !drop)`</br> | | item_command |

| `1.21.4` | `v1.7.0 to v1.8.2` | {"minecraft:custom_data": {`#TRIGGERS`: {`...`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters::</br><br>`attack`, `consume`, `drop`, `tick`, `use`</br> <br></br><br>Can use the following parameters:</br><br>`cooldown: ... (use)`, `swap: [...] (!consume, !drop)`</br> | | item_command |

| `1.21.4+` | `v1.8.3+` | {"minecraft:custom_data": {`item_commands`: [{trigger: `"#TRIGGERS"`, `...`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters::</br><br>`"data_api:dropped_item"`, `"data_api:equipped_item"`, `"minecraft:consume_item"`, `"minecraft:player_hurt_entity"`, `"minecraft:tick"`, `"minecraft:using_item"`</br> <br></br><br>Can use the following parameters:</br><br>`cooldown: ... (use)`, `particle: "..."`, `swap: [...] (!consume, !drop)`</br> | | item_command |






| MC Version | DP Update | "minecraft:custom_data" | Description |
| :-: | :-: | :- | :- |
| `1.21.4 to 1.21.5` | `v1.8.3 to v1.8.5` | {`item_command_data`: {`...`}} | Data used for Item Commands <br></br><br>Can use the following parameters:</br><br>`cooldown: ... (use)`</br> | | item_command_data |

| `1.21.5 to 1.21.10` | `v1.9.0 to v1.9.5` | {`item_command_data`: {`...`}} | Data used for Item Commands <br></br><br>Can use the following parameters:</br><br>`cooldown: ... (use)`</br> | | item_command_data |

| `1.21.5+` | `v1.9.6+` | {`item_command_data`: {`...`}} | Data used for Item Commands <br></br><br>Can use the following parameters:</br><br>`cooldown: ... (use)`</br> | | item_command_data |
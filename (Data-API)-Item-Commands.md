# About

Runs actions when triggered



<br></br>
<br></br>
# Features

### NBT Tags

<br></br>
<br></br>
#### Actions

<details>
<summary> Apply Damage </summary>

| MC Version | DP Update | Custom Data Tags | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {`#TRIGGERS`: {apply_damage: `<true \| #DAMAGE_PARAMETERS>`}} <br></br><br>Inputs:</br><br>- [DAMAGE_PARAMETERS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#damage)</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Damages [item](https://minecraft.wiki/w/Item) durability when triggered | any | item_command |
| `1.21.4+` | `v1.8.3+` | {item_command_data: {apply_damage: `<true \| #DAMAGE_PARAMETERS>`}} <br></br><br>Inputs:</br><br>- [DAMAGE_PARAMETERS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#damage)</br> | Damages [item](https://minecraft.wiki/w/Item) durability when triggered | any | item_command_data |
</details>

<details>
<summary> Convert Item </summary>

| MC Version | DP Update | Custom Data Tags | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {copy_data: `#ITEM_SELECTORS`}} <br></br><br>Inputs:</br><br>- [ITEM_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#item-selectors)</br></br> | Copies from provided data to [item](https://minecraft.wiki/w/Item_(entity)) when dropped or spawned in | | nbt_tag |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {`#TRIGGERS`: {convert_item: `#ITEM_SELECTORS`}} <br></br><br>Inputs:</br><br>- [ITEM_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#item-selectors)</br></br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Copies data onto [item](https://minecraft.wiki/w/Item) when triggered | `attack`, `drop`, `tick`, `use` | item_command |
| `1.21.4 to 1.21.11` | `v1.8.3 to v1.9.7` | {item_commands: [{trigger: "`#TRIGGERS`", convert_item: `#ITEM_SELECTORS`}]} <br></br><br>Inputs:</br><br>- [ITEM_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#item-selectors)</br></br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Copies data onto [item](https://minecraft.wiki/w/Item) when triggered | `data_api:dropped_item`, `data_api:equipped_item`, `minecraft:player_hurt_entity`, `minecraft:tick`, `minecraft:using_item` | item_command |
| `1.21.5+` | `v1.10.0+` | {item_commands: [{trigger: "`#TRIGGERS`", convert_item: `#ITEM_SELECTORS`}]} <br></br><br>Inputs:</br><br>- [ITEM_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#item-selectors)</br></br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Copies data onto [item](https://minecraft.wiki/w/Item) when triggered | any | item_command |
</details>

<details>
<summary> † Disable Riding </summary>

| MC Version | DP Update | Custom Data Tags | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {use: {disable_riding: `true`}}} | Dismounts player when riding an [entity](https://minecraft.wiki/w/Entity) | `use` | use_command |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {`#TRIGGERS`: {disable_riding: `true`}} | Dismounts player when riding an [entity](https://minecraft.wiki/w/Entity) | `use` | item_command |
| `1.21.4 to 1.21.5` | `v1.8.3 to v1.8.5` | {item_command_data: {disable_riding: `true`}} | Dismounts player when riding an [entity](https://minecraft.wiki/w/Entity) | any | item_command_data |
| `1.21.5 to 1.21.10` | `v1.9.0 to v1.9.5` | {item_command_data: {dismount: `true`}} | Dismounts player when riding an [entity](https://minecraft.wiki/w/Entity) | any | item_command_data |
| `1.21.11+` | `REMOVED` | | `using_item` trigger no longer uses scoreboards to track button inputs |
</details>

<details>
<summary> Generate Loot </summary>

| MC Version | DP Update | Custom Data Tags | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {`#TRIGGERS`: {loot: `"..."`}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Generates [loot](https://minecraft.wiki/w/Loot_table) when triggered | any | item_command |
| `1.21.4+` | `v1.8.3+` | {item_commands: [{trigger: "`#TRIGGERS`", loot: `"..."`}]} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Generates [loot](https://minecraft.wiki/w/Loot_table) when triggered | any | item_command |
</details>

<details>
<summary> Modify Entity </summary>

| MC Version | DP Update | Custom Data Tags | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {`#TRIGGERS`: {entity_data: `{...}`}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Modifies data of targeted non-player [entity](https://minecraft.wiki/w/Entity) | `attack`, `drop`, `tick` | item_command |
| `1.21.4 to 1.21.11` | `v1.8.3 to v1.9.7` | {item_commands: [{trigger: "`#TRIGGERS`", entity_data: `{...}`}]} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Modifies data of targeted non-player [entity](https://minecraft.wiki/w/Entity) | `data_api:dropped_item`, `minecraft:player_hurt_entity`, `minecraft:tick` | item_command |
| `1.21.5+` | `v1.10.0+` | {item_commands: [{trigger: "`#TRIGGERS`", entity_data: `{...}`}]} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Modifies data of targeted non-player [entity](https://minecraft.wiki/w/Entity) | any | item_command |
</details>

<details>
<summary> Spawn Particles </summary>

| MC Version | DP Update | Custom Data Tags | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {`#TRIGGERS`: {particle: `"..."`}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Summons [particles](https://minecraft.wiki/w/Particles_(Java_Edition)) when triggered | any | item_command |
| `1.21.4+` | `v1.8.3+` | {item_commands: [{trigger: "`#TRIGGERS`", particle: `"..."`}]} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Summons [particles](https://minecraft.wiki/w/Particles_(Java_Edition)) when triggered | any | item_command |
</details>

<details>
<summary> Play Sound </summary>

| MC Version | DP Update | Custom Data Tags | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.2` | `v1.5.0 to v1.7.1` | {`#TRIGGERS`: {playsound: `"..."`}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Plays a [sound](https://minecraft.wiki/w/Sound) when triggered | any | item_command |
| `1.21.3 to 1.21.4` | `v1.7.2 to v1.8.2` | {`#TRIGGERS`: {sound: `"..."`}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Plays a [sound](https://minecraft.wiki/w/Sound) when triggered | any | item_command |
| `1.21.4+` | `v1.8.3+` | {item_commands: [{trigger: "`#TRIGGERS`", sound: `"..."`}]} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Plays a [sound](https://minecraft.wiki/w/Sound) when triggered | any | item_command |
</details>

<details>
<summary> Remove Item </summary>

| MC Version | DP Update | Custom Data Tags | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.16 to 1.20.4` | `v0.2 to v1.4.1` | {data: {delete: `true`}} | Deletes [item](https://minecraft.wiki/w/Item_(entity)) when dropped or spawned in | | nbt_tag |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {use: {delete: `true`}}} | Deletes [item](https://minecraft.wiki/w/Item) when triggered | `use` | use_command |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {`#TRIGGERS`: {delete: `true`}}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Deletes [item](https://minecraft.wiki/w/Item) when triggered | any | item_command |
| `1.21.4 to 1.21.11` | `v1.8.3 to v1.9.7` | {item_commands: [{trigger: "`#TRIGGERS`", delete: `true`}]} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Deletes [item](https://minecraft.wiki/w/Item) when triggered | any | item_command |
| `1.21.5+` | `v1.10.0+` | {item_command_data: {remove: `<true \| ...>`}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Removes from [item](https://minecraft.wiki/w/Item) when triggered | any | item_command_data |
</details>

<details>
<summary> Run Command </summary>

| MC Version | DP Update | Custom Data Tags | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {run_command: `"..."`}} | Runs a [command](https://minecraft.wiki/w/Commands) when the [item](https://minecraft.wiki/w/Item) is dropped or spawned in | | nbt_tag |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`use`: {run_command: `"..."`}}} | Runs a [command](https://minecraft.wiki/w/Commands) when triggered <br></br><br>Can use the following parameters:</br><br>`delete: true`, `disable_riding: true`, `hand: "<mainhand\|offhand>"`, `run_command: "..."` | `use` | use_command |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {`#TRIGGERS`: {run_command: `"..."`}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs a [command](https://minecraft.wiki/w/Commands) when triggered | any | item_command |
| `1.21.4+` | `v1.8.3+` | {item_commands: [{trigger: "`#TRIGGERS`", run_command: `"..."`}]} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered | any | item_command |
</details>

<details>
<summary> Run Function </summary>

| MC Version | DP Update | Custom Data Tags | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {`#TRIGGERS`: {function: `"..."`}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs function when triggered | any | item_command |
| `1.21.4+` | `v1.8.3+` | {item_commands: [{trigger: "`#TRIGGERS`", function: `"..."`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs function when triggered | any | item_command |
</details>

<details>
<summary> Summon Entity </summary>

| MC Version | DP Update | Custom Data Tags | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.16 to 1.20.2` | `v0.2` | {summon: `"..."`} | Summons an [entity](https://minecraft.wiki/w/Entity) when the [item](https://minecraft.wiki/w/Item) is dropped or spawned in | | nbt_tag |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {summon: `<"..." \| {#SUMMON_PARAMETERS}>`}} <br></br><br>Inputs:</br><br>- [SUMMON_PARAMETERS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#summon)</br> | Summons an [entity](https://minecraft.wiki/w/Entity) when the [item](https://minecraft.wiki/w/Item) is dropped or spawned in | | nbt_tag |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {#TRIGGERS: {summon: `<"..." \| {#SUMMON_PARAMETERS}>`}} <br></br><br>Inputs:</br><br>- [SUMMON_PARAMETERS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#summon)</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Summons an [entity](https://minecraft.wiki/w/Entity) when triggered | any | item_command |
| `1.21.4+` | `v1.8.3+` | {item_commands: [{trigger: "`#TRIGGERS`", summon: `<"..." \| {#SUMMON_PARAMETERS}>`}]} <br></br><br>Inputs:</br><br>- [SUMMON_PARAMETERS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#summon)</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands when triggered | any | item_command |
</details>

<details>
<summary> Swap Item </summary>

| MC Version | DP Update | Custom Data Tags | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.21 to 1.21.4` | `v1.6.0 to v1.8.2` | `#TRIGGERS`: {swap: `[{...}]`}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Cycles through a list of [items](https://minecraft.wiki/w/Item) when triggered | `attack`, `tick`, `use` | item_command |
| `1.21.4 to 1.21.11` | `v1.8.3 to 1.9.7` | {item_commands: [{trigger: "`#TRIGGERS`", swap: `[{...}]`}]} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Cycles through a list of [items](https://minecraft.wiki/w/Item) when triggered | `data_api:equipped_item`, `minecraft:player_hurt_entity`, `minecraft:tick`, `minecraft:using_item` | item_command |
| `1.21.5+` | `v1.10.0+` | {item_commands: [{trigger: "`#TRIGGERS`", swap: `[{...}]`}]}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Cycles through a list of [items](https://minecraft.wiki/w/Item) when triggered | any | item_command |
</details>





<br></br>
<br></br>
### Conditions

<details>
<summary> Check Predicate </summary>

| MC Version | DP Update | Custom Data Tags | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {`#TRIGGERS`: {predicate: `"..."`}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands if predicate returns true | any | item_command |
| `1.21.4+` | `v1.8.3+` | {item_commands: [{trigger: "`#TRIGGERS`", predicate: `"..."`}]} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs commands if predicate returns true | any | item_command |
</details>

<details>
<summary> Check Slot </summary>

| MC Version | DP Update | Custom Data Tags | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {use: {hand: "`<mainhand\|offhand>`"}}} | Runs command if [item](https://minecraft.wiki/w/Item) is in specified hand | `use` | use_command |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {`#TRIGGERS`: {hand: "`<mainhand\|offhand>`"}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs command if [item](https://minecraft.wiki/w/Item) is in specified hand | `attack`, `consume`, `use` | item_command |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {`#TRIGGERS`: {slot: "`<armor \| container \| weapon>. ...`"}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs command if [item](https://minecraft.wiki/w/Item) is in specified slot | `tick` | item_command |
| `1.21.4+` | `v1.8.3+` | {item_commands: [{trigger: "`#TRIGGERS`", slot: "`<armor \| container \| weapon>. ...`"}]} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs command if [item](https://minecraft.wiki/w/Item) is in specified slot | any | item_command |
</details>

<details>
<summary> † Limit Uses </summary>

| MC Version | DP Update | Custom Data Tags | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {`#TRIGGERS`: {max_uses: `...`}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Stops running commands at 0 | any | item_command |
| `1.21.4 to 1.21.11` | `v1.8.3 to v1.9.7` | {item_command_data: {max_uses: `...`}} | Stops running commands at 0 | any | item_command_data |
| `1.21.11+` | `REMOVED` | | Made obsolete by [apply_damage](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#apply-damage) |
</details>

<details>
<summary> On Ground </summary>

| MC Version | DP Update | Custom Data Tags | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {`#TRIGGERS`: {on_ground: `true`}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs command if [item](https://minecraft.wiki/w/Item) is on the ground | `drop` | item_command |
| `1.21.4 to 1.21.11` | `v1.8.3 to v1.9.7` | {item_commands: [{trigger: "`#TRIGGERS`", on_ground: `true`}]} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs command if [item](https://minecraft.wiki/w/Item) is on the ground | `drop` | item_command |
| `1.21.5+` | `v1.10.0+` | {item_commands: [{trigger: "`#TRIGGERS`", on_ground: `true`}]} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs command if [item](https://minecraft.wiki/w/Item) is on the ground | any | item_command |
</details>

<details>
<summary> On Target </summary>

| MC Version | DP Update | Custom Data Tags | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {`#TRIGGERS`: {on_target: `true`}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs command as the targeted entity | any | item_command ||
| `1.21.4 to 1.21.5` | `v1.8.3 v1.9.7` | {item_commands: [{trigger: "`#TRIGGERS`", on_target: `true`}]} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs command as the targeted entity | any | item_command |
| `1.21.5+` | `v1.10.0+` | {item_commands: [{trigger: "`#TRIGGERS`", on_target: `<true \| "thrower" \| "victim">`}]} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Runs command as the targeted entity | any | item_command |
</details>

<details>
<summary> Set Cooldown </summary>

| MC Version | DP Update | Custom Data Tags | Description | Compatible Triggers | Type |
| :-: | :-: | :- | :- | :-: | :-: |
| `1.21.4` | `v1.7.0 to v1.8.2` | {`#TRIGGERS`: {cooldown: `...`}} <br></br><br>Inputs:</br><br>- [TRIGGERS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#triggers)</br> | Sets a cooldown for when an [item](https://minecraft.wiki/w/Item) can be triggered again | `use` | item_command |
| `1.21.4 to 1.21.11` | `v1.8.3 to v1.9.7` | {item_command_data: {cooldown: `...`}} | Sets a cooldown for when an [item](https://minecraft.wiki/w/Item) can be triggered again | `minecraft:using_item` | item_command_data |
| `1.21.5+` | `v1.10.0+` | {item_command_data: {cooldown: `...`}} | Sets a cooldown for when an [item](https://minecraft.wiki/w/Item) can be triggered again | `using_item` | item_command_data |
</details>



<br></br>
<br></br>
### Triggers

<details>
<summary> Consumed Item </summary>

| MC Version | DP Update | Custom Data Tags | Description |
| :-: | :-: | :- | :- |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {consume: {`<#ACTIONS \| #CONDITIONS>`}} <br></br><br>Inputs:</br><br>- [ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#actions)</br><br>- [CONDITIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#conditions)</br> | Triggers when [item](https://minecraft.wiki/w/Item) is consumed |
| `1.21.4 to 1.21.11` | `v1.8.3 to v1.9.7` | {item_commands: [{trigger: `"minecraft:consume_item"`, `<#ACTIONS \| #CONDITIONS>`}]} <br></br><br>Inputs:</br><br>- [ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#actions)</br><br>- [CONDITIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#conditions)</br> | Triggers when [item](https://minecraft.wiki/w/Item) is consumed |
| `1.21.5+` | `v1.10.0+` | {item_commands: [{trigger: `"consumed_item"`, `<#ACTIONS \| #CONDITIONS>`}]} <br></br><br>Inputs:</br><br>- [ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#actions)</br><br>- [CONDITIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#conditions)</br> | Triggers when [item](https://minecraft.wiki/w/Item) is consumed |
</details>

<details>
<summary> Dropped Item </summary>

| MC Version | DP Update | Custom Data Tags | Description |
| :-: | :-: | :- | :- |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {drop: {`<#ACTIONS \| #CONDITIONS>`}} <br></br><br>Inputs:</br><br>- [ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#actions)</br><br>- [CONDITIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#conditions)</br> | Triggers when [item](https://minecraft.wiki/w/Item) is thrown |
| `1.21.4 to 1.21.11` | `v1.8.3 to v1.9.7` | {item_commands: [{trigger: `"data_api:dropped_item"`, `<#ACTIONS \| #CONDITIONS>`}]} <br></br><br>Inputs:</br><br>- [ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#actions)</br><br>- [CONDITIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#conditions)</br> | Triggers when [item](https://minecraft.wiki/w/Item) is thrown |
| `1.21.5+` | `v1.10.0+` | {item_commands: [{trigger: `"dropped_item"`, `<#ACTIONS \| #CONDITIONS>`}]} <br></br><br>Inputs:</br><br>- [ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#actions)</br><br>- [CONDITIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#conditions)</br> | Triggers when [item](https://minecraft.wiki/w/Item) is thrown |
</details>

<details>
<summary> Equipped Item </summary>

| MC Version | DP Update | Custom Data Tags | Description |
| :-: | :-: | :- | :- |
| `1.21.4 to 1.21.11` | `v1.8.3 to v1.9.7` | {item_commands: [{trigger: `"data_api:equipped_item"`, `<#ACTIONS \| #CONDITIONS>`}]} <br></br><br>Inputs:</br><br>- [ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#actions)</br><br>- [CONDITIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#conditions)</br> | Triggers when [item](https://minecraft.wiki/w/Item) is equipped |
| `1.21.5+` | `v1.10.0+` | {item_commands: [{trigger: `"data_api:equipped_item"`, `<#ACTIONS \| #CONDITIONS>`}]} <br></br><br>Inputs:</br><br>- [ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#actions)</br><br>- [CONDITIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#conditions)</br> | Triggers when [item](https://minecraft.wiki/w/Item) is equipped |
</details>

<details>
<summary> Hurt Entity </summary>

| MC Version | DP Update | Custom Data Tags | Description |
| :-: | :-: | :- | :- |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {attack: {`<#ACTIONS \| #CONDITIONS>`}} <br></br><br>Inputs:</br><br>- [ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#actions)</br><br>- [CONDITIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#conditions)</br> | Triggers when player hurts an [entity](https://minecraft.wiki/w/Entity) |
| `1.21.4 to 1.21.11` | `v1.8.3 to 1.9.7` | {item_commands: [{trigger: `"minecraft:player_hurt_entity"`, `<#ACTIONS \| #CONDITIONS>`}]} <br></br><br>Inputs:</br><br>- [ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#actions)</br><br>- [CONDITIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#conditions)</br> | Triggers when player hurts an [entity](https://minecraft.wiki/w/Entity) |
| `1.21.5+` | `v1.10.0+` | {item_commands: [{trigger: `"hurt_entity"`, `<#ACTIONS \| #CONDITIONS>`}]} <br></br><br>Inputs:</br><br>- [ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#actions)</br><br>- [CONDITIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#conditions)</br> | Triggers when player hurts an [entity](https://minecraft.wiki/w/Entity) |
</details>

<details>
<summary> Using Item </summary>

| MC Version | DP Update | Custom Data Tags | Description |
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {use: {`<#ACTIONS \| #CONDITIONS>`}}} <br></br><br>Inputs:</br><br>- [ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#actions)</br>- [CONDITIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#conditions)</br> | Triggers when [item](https://minecraft.wiki/w/Item) is right-clicked |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {use: {`<#ACTIONS \| #CONDITIONS>`}} <br></br><br>Inputs:</br><br>- [ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#actions)</br><br>- [CONDITIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#conditions)</br> | Triggers when [item](https://minecraft.wiki/w/Item) is right-clicked |
| `1.21.4 to 1.21.11` | `v1.8.3 to v1.9.7` | {item_commands: [{trigger: `"minecraft:using_item"`, `<#ACTIONS \| #CONDITIONS>`}]} <br></br><br>Inputs:</br><br>- [ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#actions)</br><br>- [CONDITIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#conditions)</br> | Triggers when [item](https://minecraft.wiki/w/Item) is right-clicked |
| `1.21.5+` | `v1.10.11+` | {item_commands: [{trigger: `"using_item"`, `<#ACTIONS \| #CONDITIONS>`}]} <br></br><br>Inputs:</br><br>- [ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#actions)</br><br>- [CONDITIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#conditions)</br> | Triggers when [item](https://minecraft.wiki/w/Item) is right-clicked |
</details>

<details>
<summary> Tick </summary>

| MC Version | DP Update | Custom Data Tags | Description |
| :-: | :-: | :- | :- |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.2` | {tick: {`<#ACTIONS \| #CONDITIONS>`}} <br></br><br>Inputs:</br><br>- [ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#actions)</br><br>- [CONDITIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#conditions)</br> | Triggers every 5 ticks `(1/4th of a second)` |
| `1.21.4 to 1.21.11` | `v1.8.3 to v1.9.7` | {item_commands: [{trigger: `"minecraft:tick"`, `<#ACTIONS \| #CONDITIONS>`}]} <br></br><br>Inputs:</br><br>- [ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#actions)</br><br>- [CONDITIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#conditions)</br> | Triggers every 5 ticks `(1/4th of a second)` |
| `1.21.4+` | `v1.8.3+` | {item_commands: [{trigger: `tick`, `<#ACTIONS \| #CONDITIONS>`}]} <br></br><br>Inputs:</br><br>- [ACTIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#actions)</br><br>- [CONDITIONS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands#conditions)</br> | Triggers every 5 ticks `(1/4th of a second)` |
</details>


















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














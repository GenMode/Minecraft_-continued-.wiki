# About

- *Main article: [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API)*

<br></br>
Creates custom mobs using an invisible entity as a `base mob` and another entity to `display` a [model](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Custom-Mob#entities) with `custom_model_data`



<br></br>
<br></br>
# Features

### Entities

<details>
<summary> Model Entity </summary>

| MC Version | DP Update | Entity | Model Item Path | Description |
| :-: | :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.1 to v0.2` | [Armor Stand](https://minecraft.wiki/w/Armor_Stand) | {ArmorItems: [{}, {}, {}, {`...`}} | The `base mob` and the `display mob` need equal scores on the objectives: `dev.MobUUID` & `dev.MobUUID2` |
| `1.20.2+` | `v1.3.0+` | [Display Entity](https://minecraft.wiki/w/Display) | {item: {`...`}} | The `display mob` needs to be riding the `base mob` |
</details>



<br></br>
### NBT Tags

All `nbt tag` based features should be stored in an item on the [model_entity](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Custom-Mob#entities)

<details>
<summary> Animations </summary>

| MC Version | DP Update | Custom Data Tags | Description | Values |
| :-: | :-: | :- | :- | :- |
| `1.20.2+` | `v1.3.0` | {data: {CustomEntityData: {animations: [`{#MODEL_STATES}`}}} <br></br><br>Inputs:</br><br>- [MODEL_STATES](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Custom-Mob#nbt-tags)</br> | Sets [items](https://minecraft.wiki/w/Item) to swap to based on `base mob` conditions |
| `1.20.2 to 1.20.4` | `v1.3.1 to v1.4.1` | {data: {CustomEntityData: {animations: [`{#MODEL_STATES}`]}}} <br></br><br>Inputs:</br><br>- [MODEL_STATES](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Custom-Mob#nbt-tags) | Sets [items](https://minecraft.wiki/w/Item) to swap to based on `base mob` conditions | |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.4` | {custom_entity_data: {animations: [`{#MODEL_STATES}`]}} <br></br><br>Inputs:</br><br>- [MODEL_STATES](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Custom-Mob#nbt-tags) | Sets [items](https://minecraft.wiki/w/Item) to swap to based on `base mob` conditions | |
| `1.21.2 to 1.21.4` | `v1.7.0 to v1.8.4` | {custom_entity_data: {animations: ["`...`"]}} | Sets which `base mob` data information is stored under the `custom_model_data` component | `crouching`, `dead`, `fallback`, `flying`, `hurt`, `moving`, `sitting`, `sleeping`, `standing`  |
| `1.21.5+` | `v1.8.5+` | {custom_entity_data: {`animate: true`}} | Sets whether `base mob` data information is stored under `{custom_data: {model: {...}}}` | |
</details>

<details>
<summary> Bucket </summary>

| MC Version | DP Update | Custom Data Tags | Description |
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {CustomEntityData: {CustomBucketData: {`#ITEM_SELECTORS`}}}} <br></br><br>Inputs:</br><br>- [ITEM_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#item-selectors)</br> | Sets an [item](https://minecraft.wiki/w/Item) to be returned when a `base mob` has been bucketed |
| `1.20.5 to 1.21.1` | `v1.5.0 to v1.6.3` | {custom_entity_data: {custom_bucket_data: {`#ITEM_SELECTORS`}}} <br></br><br>Inputs:</br><br>- [ITEM_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#item-selectors)</br> | Sets an [item](https://minecraft.wiki/w/Item) to be returned when a `base mob` has been bucketed |
| `1.21.2+` | `v1.7.0+` | {custom_entity_data: {bucket: {`#ITEM_SELECTORS`}}} <br></br><br>Inputs:</br><br>- [ITEM_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#item-selectors)</br> | Sets an [item](https://minecraft.wiki/w/Item) to be returned when a `base mob` has been bucketed |
</details>

<details>
<summary> Dyeing </summary>

| MC Version | DP Update | Custom Data Tags | Description |
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.4` | `v1.3.1 to v1.4.1` | {data: {CustomEntityData: {`track_color: true`}}} | Sets the color of the [item model](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Custom-Mob#entities) from the `base mob` |
| `1.20.5 to 1.21.5` | `v1.5.0 to  v1.8.5` | {custom_entity_data: {`track_color: true`}} | Sets the color of the [item model](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Custom-Mob#entities) from the `base mob` |
| `1.21.5+` | `v1.9.0+` | {custom_entity_data: {track: [`"color"`]}} | Sets the color of the [item model](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Custom-Mob#entities) from the `base mob` |
</details>

<details>
<summary> Model States </summary>

| MC Version | DP Update | NBT Tags | Description | Values |
| :-: | :-: | :- | :- | :- |
| `1.16 to 1.20.2` | `v0.1 to v0.2` | {data: {CustomEntityData: {`...`}}} | Designates [item](https://minecraft.wiki/w/Item) data for [model](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Custom-Mob#entities) states that are swapped to | `death: [{Frame: <1..4>b, ...}]`, `hurt: {...}`, `sitting: {...}`, `standing: {...}`, `walking: {...}` |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {CustomEntityData: {animations: [{`...`}]}}} | Designates [item](https://minecraft.wiki/w/Item) data for [model](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Custom-Mob#entities) states that are swapped to | `item: {...}`, `frames: [{item: {...}, frame: <0-20>}]} (death model only)`, `model: "<crouching \| dead \| fallback \| hurt \| moving \| sitting \| sleeping \| standing>"` |
| `1.20.5 to 1.20.6` | `v1.5.0 to v1.5.6` | {"minecraft:custom_data": {custom_entity_data: {animations: [{`...`}]}}} | Designates [item](https://minecraft.wiki/w/Item) data for [model](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Custom-Mob#entities) states that are swapped to | `item: {...}`, `frames: [{item: {...}, frame: <0-20>}]} (death model only)`, `model: "<crouching \| dead \| fallback \| hurt \| moving \| sitting \| sleeping \| standing>"` |
| `1.21 to 1.21.4` | `v1.6.0 to v1.8.4` | {"minecraft:custom_data": {custom_entity_data: {animations: [{`...`}]}}} | Designates [item](https://minecraft.wiki/w/Item) data for [model](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Custom-Mob#entities) states that are swapped to | `item: {...}`, `frames: [{item: {...}, frame: <0-20>}]} (death model only)`, `model: "<crouching \| dead \| fallback \| flying \| hurt \| moving \| sitting \| sleeping \| standing>"` |
| `1.21.2 to 1.21.3` | `v1.7.0 to v1.7.2` | {"minecraft:custom_model_data": `...`} | Stores `base mob` data values to be detected by the vanilla `item_model` feature | `1 (hurt)`, `2 (death_1)`, `3 (death_2)`, `4 (death_3)`, `5 (death_4)`, `6 (standing)`, `7 (moving)`, `8 (flying)`, `9 (sitting)`, `10 (crouching)`, `11 (sleeping)` |
| `1.21.4` | `v1.8.0 to v1.8.4` | {"minecraft:custom_model_data": {flags: [`...`]}} | Stores `base mob` data values to be detected by the vanilla `item_model` feature | `1 (hurt)`, `2 (death_1)`, `3 (death_2)`, `4 (death_3)`, `5 (death_4)`, `6 (standing)`, `7 (moving)`, `8 (flying)`, `9 (sitting)`, `10 (crouching)`, `11 (sleeping)` |
| `1.21.4` | `v1.8.0 to v1.8.4` | {"minecraft:custom_model_data": {strings: [`...`]}} | Stores `base mob` data values to be detected by the vanilla `item_model` feature | `"crouching"`, `"death_1"`, `"death_2"`, `"death_3"`, `"death_4"`, `"fallback"`, `"flying"`, `"hurt"`, `"moving"`, `"sitting"`, `"sleeping"`, `"standing"` |
| `1.21.5+` | `v1.8.5+` | {"minecraft:custom_model_data": {flags: [`...`]}} | Stores death frame time to be detected by the vanilla `item_model` feature | `1..20` |
| `1.21.5 to 26.1.2` | `v1.8.5 to v1.10.3` | {"minecraft:custom_data": {`model`: {`...`: true}}} | Sets flags based on `base mob` data for `item_models` to detect | `crouching`, `dead`, `hurt`, `moving`, `on_ground`, `scared`, `sitting`, `sleeping` |
| `1.21.5+` | `v1.10.4+` | {"minecraft:custom_data": {`model`: {`...`: true}}} | Sets flags based on `base mob` data for `item_models` to detect | `angry`, `crouching`, `dead`, `has_owner`, `hurt`, `moving`, `on_ground`, `scared`, `sitting`, `sleeping` |


</details>

<details>
<summary> States and Variants </summary>

| MC Version | DP Update | Custom Data Tags | Description | Values |
| :-: | :-: | :- | :- | :- |
| `1.21.5+` | `v1.9.0+` | {custom_entity_data: {track: ["`...`"]}} | Stores `base mob` values to `{custom_model_data: {strings: ["..."]}}` for `item_models` to detect | `state`, `variant`, `type` |
</details>




<br></br>
<br></br>
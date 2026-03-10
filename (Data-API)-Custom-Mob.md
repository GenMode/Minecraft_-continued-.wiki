# About

Creates custom mobs using an invisible entity as a `base mob` and another entity to `display` a [model](https://minecraft.wiki/w/Model) with `custom_model_data`

<br></br>
**Notes:**
- In `v1.8.0 to v1.8.4` the names are saved under `strings: [...]`, and the number values are saved under `floats: [...]`
- In `v1.8.5+` data is now stored in `{"minecraft:custom_data": {model: {...}}}` and `"minecraft:custom_model_data": {flags: [...]}` is used to specify death animation frames
- In `v1.9.0+` `"minecraft:custom_model_data": {strings: ["..."]}` is used to specify state, variant, and type



<br></br>
<br></br>
# Features

### Entities

<details>
<summary> Model Entity </summary>

| MC Version | DP Update | Entity | Model Item Path | Description |
| :-: | :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.1 to v0.2` | [Armor Stand](https://minecraft.wiki/w/Armor_Stand) | {ArmorItems: [{}, {}, {}, {`...`}} | The `base mob` and the `display mob` need equal scores on the objectives: `dev.MobUUID` & `dev.MobUUID2` |
| `1.16 to 1.20.2` | `v0.1 to v0.2` | [Display Entity](https://minecraft.wiki/w/Display) | {item: {`...`}} | The `display mob` needs to be riding the `base mob` |
</details>



<br></br>
### NBT Tags

All `nbt tag` based features should be stored in an item on the `model_entity`

<details>
<summary> Animations </summary>

| MC Version | DP Update | NBT Tag | Description | Values |
| :-: | :-: | :- | :- | :- |




<details>
<summary> Animation Data </summary>

| MC Version | DP Update | NBT Tag | Description | Values |
| :-: | :-: | :- | :- | :- |
| `1.21.2 to 1.21.3` | `v1.7.0 to v1.7.2` | {"minecraft:custom_model_data": `...`} | Stores vehicle data values to be detected by the vanilla `item_model` feature | `1 (hurt)`, `2 (death_1)`, `3 (death_2)`, `4 (death_3)`, `5 (death_4)`, `6 (standing)`, `7 (moving)`, `8 (flying)`, `9 (sitting)`, `10 (crouching)`, `11 (sleeping)` |
| 1.21.4` | `v1.8.0 to v1.8.4` | {"minecraft:custom_model_data": {flags: [`...`]}} | Stores vehicle data values to be detected by the vanilla `item_model` feature | `1 (hurt)`, `2 (death_1)`, `3 (death_2)`, `4 (death_3)`, `5 (death_4)`, `6 (standing)`, `7 (moving)`, `8 (flying)`, `9 (sitting)`, `10 (crouching)`, `11 (sleeping)` |
| `1.21.4` | `v1.8.0 to v1.8.4` | {"minecraft:custom_model_data": {strings: [`...`]}} | Stores vehicle data values to be detected by the vanilla `item_model` feature | `"crouching"`, `"death_1"`, `"death_2"`, `"death_3"`, `"death_4"`, `"fallback"`, `"flying"`, `"hurt"`, `"moving"`, `"sitting"`, `"sleeping"`, `"standing" |
| `1.21.5+` | `v1.8.5+` | {"minecraft:custom_data": {`model`: {`...`: true}}} | Sets flags based on `vehicle` data for `item_models` to detect <br>Provides the following data:</br><br>`crouching`, `dead`, `hurt`, `moving`, `on_ground`, `scared`, `sitting`, `sleeping` |
</details>








<br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br><br></br>











<details>
<summary> Advanced </summary>

| MC Version | DP Update | Custom Data Tag | Description | Display Entity |
| :-: | :-: | :-: | :- | :-: |
| `1.16 to 1.20.2` | `v0.1 to v0.2` | {ArmorItems: [{}, {}, {}, {tag: {data: {CustomEntityData: {`...`}}}}]} | Designates [item](https://minecraft.wiki/w/Item) data for [model](https://minecraft.wiki/w/Model) states that are swapped to <br></br><br>Can use the following parameters:</br> <br>`death: [{Frame: <1-4>b, ...}]`, `hurt: {...}`, `sitting: {...}`, `standing: {...}`, `walking: {...}`</br> | armor_stand |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {item: {tag: {data: {CustomEntityData: {animations: [{`...`}]}}}}} | Designates [item](https://minecraft.wiki/w/Item) data for [model](https://minecraft.wiki/w/Model) states that are swapped to <br></br><br>Can use the following parameters:</br> <br>`item: {...}`, `model: "crouching"`, `model: "dead", frames: [{item: {...}, frame: <0-20>}]}`, `model: "fallback"`, `model: "hurt"`, `model: "moving"`, `model: "sitting"`, `model: "sleeping"`, `model: "standing"` </br> | item_display |
| `1.20.5 to 1.20.6` | `v1.5.0 to v1.5.6` | {item: {components: {"minecraft:custom_data": {custom_entity_data: {animations: [{`...`}]}}}}} | Designates [item](https://minecraft.wiki/w/Item) data for [model](https://minecraft.wiki/w/Model) states that are swapped to <br></br><br>Can use the following parameters:</br> <br>`item: {...}`, `model: "crouching"`, `model: "dead", frames: [{item: {...}, frame: <0-20>}]}`, `model: "fallback"`, `model: "hurt"`, `model: "moving"`, `model: "sitting"`, `model: "sleeping"`, `model: "standing"` </br> | item_display |
| `1.21+` | `v1.6.0+` | {item: {components: {"minecraft:custom_data": {custom_entity_data: {animations: [{`...`}]}}}}} | Designates [item](https://minecraft.wiki/w/Item) data for [model](https://minecraft.wiki/w/Model) states that are swapped to <br></br><br>Can use the following parameters:</br> <br>`item: {...}`, `model: "crouching"`, `model: "dead", frames: [{item: {...}, frame: <0-20>}]}`, `model: "fallback"`, `model: "flying"`, `model: "hurt"`, `model: "moving"`, `model: "sitting"`, `model: "sleeping"`, `model: "standing"` </br> | item_display |
</details>
</details>

**NBT Tags:**

| MC Version | DP Update | Custom Data Tags | Description |
| :-: | :-: | :- | :- |
| `1.20.2+` | `v1.3.0` | {data: {CustomEntityData: {`...`}}} | Other [tags](https://minecraft.wiki/w/Command_NBT_tags) that give functionality to custom [mobs](https://minecraft.wiki/w/Mob) <br></br><br>Can use the following parameters:</br><br>`animations: [{...}]`, `CustomBucketData: {...}` |
| `1.20.2 to 1.20.4` | `v1.3.1 to v1.4.1` | {data: {CustomEntityData: {`...`}}} | Other [tags](https://minecraft.wiki/w/Command_NBT_tags) that give functionality to custom [mobs](https://minecraft.wiki/w/Mob) <br></br><br>Can use the following parameters:</br><br>`animations: [{...}]`, `CustomBucketData: {...}`, `track_color: true` |
| `1.20.5 to 1.21.1` | `v1.5.0 to v1.6.3` | {custom_entity_data: {`...`}} | Other [tags](https://minecraft.wiki/w/Command_NBT_tags) that give functionality to custom [mobs](https://minecraft.wiki/w/Mob) <br></br><br>Can use the following parameters:</br><br>`animations: [{...}]`, `custom_bucket_data: {...}`, `track_color: true` |
| `1.21.2 to 1.21.4` | `v1.7.0 to v1.8.4` | {custom_entity_data: {`...`}} | Other [tags](https://minecraft.wiki/w/Command_NBT_tags) that give functionality to custom [mobs](https://minecraft.wiki/w/Mob) <br></br><br>Can use the following parameters:</br><br>`animations: [...]`, `bucket: {...}`, `track_color: true` |
| `1.21.5` | `v1.8.5` | {custom_entity_data: {`...`}} | Other [tags](https://minecraft.wiki/w/Command_NBT_tags) that give functionality to custom [mobs](https://minecraft.wiki/w/Mob) <br></br><br>Can use the following parameters:</br><br>`animate: true`, `bucket: {...}`, `track_color: true` |
| `1.21.5+` | `v1.9.0+` | {custom_entity_data: {`...`}} | Other [tags](https://minecraft.wiki/w/Command_NBT_tags) that give functionality to custom [mobs](https://minecraft.wiki/w/Mob) <br></br><br>Can use the following parameters:</br><br>`animate: true`, `bucket: {...}`, `track: ["color", "state", "variant", "type"]` |
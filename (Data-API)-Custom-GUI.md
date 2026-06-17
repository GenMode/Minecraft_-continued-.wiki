- *Main article: [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API)*



<br></br>
<br></br>
# About

#### [WARNING]: As of Data API update `1.8.0` this feature has been removed

<br></br>
Makes a functioning custom gui using an inventory([Barrel](https://minecraft.wiki/w/Barrel)) and a [Marker](https://minecraft.wiki/w/Marker) (positioned in the same location as the barrel)
<br>- [Click here for a video demonstration](https://twitter.com/DatapackGen/status/1664710065658511362 "Datapack Gen (Twitter)")</br>

<br></br>
**Notes:**
- In `v1.5.2 to v1.7.2` the same tools can also be used on [Chest Minecarts](https://minecraft.wiki/w/Minecart_with_Chest) `(with minecraft:markers riding them)`
- In `v1.5.2 to v1.7.2` the same tools can also be used on [players](https://minecraft.wiki/w/Player)
- In `v1.6.3 to v1.7.2` [Chest Boats](https://minecraft.wiki/w/Boat_with_Chest) are now supported as well `(with minecraft:markers riding them)`



<br></br>
<br></br>
# Features

### Entities

<details>
<summary> Marker Pages </summary>

| MC Version | DP Update | Marker NBT Tag | Description |
| :-: | :-: | :-: | :- |
| `1.17 to 1.20.2` | `v0.2` | {data: {GUI: [{`...`}]}} | Specifies data for [gui](https://minecraft.wiki/w/Inventory) <br></br><br>Can use the following parameters:</br> <br>`page: 1..9 (REQUIRED!!!)`, `ItemCount: ... (REQUIRED!!!)`, `Items: [...]`, `CustomName`, `ConvertData: true`, `DefaultHome: true`, `KeepItems: true`, `ReturnItems: true`, `StoreItems: true` |
| `1.20.2 to 1.20.6` | `v1.3.0 to v1.5.6` | {data: {GUI: {Pages: [{`...`}]}}}| Specifies data for [gui](https://minecraft.wiki/w/Inventory) <br></br><br>Can use the following parameters:</br> <br>`page: 1.. (REQUIRED!!!)`, `Items: [...]`, `CustomName`, `convert_data: true`, `default_home: true (barrel exclusive)`, `keep_items: true`, `return_items: true (barrel exclusive)`, `store_items: true` |
| `1.21 to 1.21.3` | `v1.6.0 to v1.7.2` | {data: {gui: {pages: [{`...`}]}}}| Specifies data for [gui](https://minecraft.wiki/w/Inventory) <br></br><br>Can use the following parameters:</br> <br>`page: 1.. (REQUIRED!!!)`, `Items: [...]`, `CustomName`, `convert_data: true`, `default_home: true (barrel exclusive)`, `keep_items: true`, `return_items: true (barrel exclusive)`, `store_items: true` |
| `1.21.4+` | `REMOVED` | | Too complex to keep up with |
</details>



<br></br>
### Functions

All functions need to be executed `as` and `at` the [Marker](https://minecraft.wiki/w/Marker) (or [player](https://minecraft.wiki/w/Player)) entity provided

<details>
<summary> Drop All Items </summary>

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.17 to 1.20.2` | `v0.2` | dev:run/blocks/containers/gui/`drop_items` | Clears all [gui](https://minecraft.wiki/w/Inventory) pages and drops stored [items](https://minecraft.wiki/w/Item)  | |
| `1.20.2 to 1.20.5` | `v1.3.0 to v1.5.1` | data_api:run/blocks/containers/gui/commands/`drop_items` | Clears all [gui](https://minecraft.wiki/w/Inventory) pages and drops stored [items](https://minecraft.wiki/w/Item) | |
| `1.20.5 to 1.20.6` | `v1.5.2 to v1.5.6` | data_api:run/containers/commands/`drop_items` | Clears all [gui](https://minecraft.wiki/w/Inventory) pages and drops stored [items](https://minecraft.wiki/w/Item) | |
| `1.21 to 1.21.3` | `v1.6.0 to v1.7.2` | data_api:container/commands/`drop_items` | Clears all [gui](https://minecraft.wiki/w/Inventory) pages and drops stored [items](https://minecraft.wiki/w/Item) | |
| `1.21.4+` | `REMOVED` | | Too complex to keep up with | |
</details>

<details>
<summary> Remove Page </summary>

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.17 to 1.20.2` | `v0.2` | dev:run/blocks/containers/gui/pages/`remove`/page_`1..9` | Remove specified [gui](https://minecraft.wiki/w/Inventory) page | |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | data_api:run/blocks/containers/gui/commands/`remove_page` | Remove specified [gui](https://minecraft.wiki/w/Inventory) page | {page: `1..`} |
| `1.20.5` | `v1.5.0 to v1.5.1` | data_api:run/blocks/containers/custom_gui/commands/`remove_page` | Remove specified [gui](https://minecraft.wiki/w/Inventory) page | {page: `1..`} |
| `1.20.5 to 1.20.6` | `v1.5.2 to v1.5.6` | data_api:run/containers/commands/`remove_page` | Remove specified [gui](https://minecraft.wiki/w/Inventory) page | {`page: `1..``} |
| `1.21 to 1.21.3` | `v1.6.0 to v1.7.2` | data_api:container/commands/`remove_page` | Remove specified [gui](https://minecraft.wiki/w/Inventory) page | {page: `1..`} |
| `1.21.4+` | `REMOVED` | | Too complex to keep up with | |
</details>

<details>
<summary> Set Page </summary>

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.17 to 1.20.2` | `v0.2` | dev:run/blocks/containers/gui/pages/set_`...` | Specifies a [page](https://minecraft.wiki/w/Inventory) to run a task <br></br><br>Can use the following parameters:</br> <br>`to_convert_nbt/page_<1..9>`, `as_home/page_<1..9>`, `to_keep_items/page_<1..9>`, `to_return_items/page_<1..9>`, `as_storage/page_<1..9>`  | |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | data_api:run/blocks/containers/gui/commands/toggle_`...` | Specifies a [page](https://minecraft.wiki/w/Inventory) to run a task <br></br><br>Can use the following parameters:</br> <br>`convert_data`, `default_home`, `keep_items`, `return_items`, `store_items` | {page: `<1..>`} |
| `1.20.5` | `v1.5.0 to v1.5.1` | data_api:run/blocks/containers/custom_gui/commands/toggle_`...` | Specifies a [page](https://minecraft.wiki/w/Inventory) to run a task <br></br><br>Can use the following parameters:</br> <br>`convert_data`, `default_home`, `keep_items`, `return_items`, `store_items` | {page: `<1..>`} |
| `1.20.5 to 1.20.6` | `v1.5.2 to v1.5.6` | data_api:run/containers/commands/toggle_`...` | Specifies a [page](https://minecraft.wiki/w/Inventory) to run a task <br></br><br>Can use the following parameters:</br> <br>`convert_data (barrel & minecart exclusive)`, `default_home (barrel exclusive)`, `keep_items`, `return_items (barrel exclusive)`, `store_items` | {page: `<1..>`} |
| `1.21 to 1.21.3` | `v1.6.0 to v1.7.2` | data_api:container/commands/toggle_`...` | Specifies a [page](https://minecraft.wiki/w/Inventory) to run a task <br></br><br>Can use the following parameters:</br> <br>`convert_data (barrel & minecart exclusive)`, `default_home (barrel exclusive)`, `keep_items`, `return_items (barrel exclusive)`, `store_items` | {page: `<1..>`} |
| `1.21.4+` | `REMOVED` | | Too complex to keep up with | |
</details>



<br></br>
### NBT Tags

<details>
<summary> GUI Button </summary>

| MC Version | DP Update | Custom Data Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.2` | {data: {GUI: `"button"`}} | Stores slot number of the `GUI Item` to the [dev.GUIbutton](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Custom-GUI#objectives) objective |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {gui: `"button"`}} | Stores slot number of the `GUI Item` to the [gui.Button](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Custom-GUI#objectives) objective |
| `1.20.5 to 1.20.6` | `v1.5.0 to v1.5.6` | {"minecraft:custom_data": {gui: `"button"`}} | Stores slot number of the `GUI Item` to the [gui.Button](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Custom-GUI#objectives) objective |
| `1.21 to 1.21.3` | `v1.6.0 to v1.7.2` | {"minecraft:custom_data": {gui: {`button: true`, `#ITEM_COMMANDS (optional)`}}} <br></br><br>Inputs:</br><br>- [ITEM_COMMANDS](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Item-Commands)</br> | Stores slot number of the `GUI Item` to the [gui.Button](https://github.com/GenMode/Minecraft_-continued-/wiki/(Data-API)-Custom-GUI#objectives) objective and sets actions to run when triggered |
| `1.21.4+` | `REMOVED` | | Too complex to keep up with |
</details>

<details>
<summary> GUI Item </summary>

| MC Version | DP Update | Custom Data Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.2` | {data: {`GUI: true`}} | Marks an [item](https://minecraft.wiki/w/Item) as a "[gui](https://minecraft.wiki/w/Inventory)" item that cannot be taken by the player |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`gui: true`}} | Marks an [item](https://minecraft.wiki/w/Item) as a "[gui](https://minecraft.wiki/w/Inventory)" item that cannot be taken by the player |
| `1.20.5 to 1.20.6` | `v1.5.0 to v1.5.6` | {"minecraft:custom_data": {`gui: true`}} | Marks the an as a "[gui](https://minecraft.wiki/w/Inventory)" item that cannot be taken by the player |
| `1.21 to 1.21.3` | `v1.6.0 to v1.7.2` | {"minecraft:custom_data": {`gui: {}`}} | Marks the an as a "[gui](https://minecraft.wiki/w/Inventory)" item that cannot be taken by the player |
| `1.21.4+` | `REMOVED` | | Too complex to keep up with |
</details>



<br></br>
### Objectives

All scores need to be held by the [Marker](https://minecraft.wiki/w/Marker) (or [player](https://minecraft.wiki/w/Player)) entity provided

<details>
<summary> GUI Button </summary>

| MC Version | DP Update | Objective | Description |
| :-: | :-: | :-: | :- |
| `1.17 to 1.20.2` | `v0.2` | dev.GUIbutton | Is activated when a player interacts with a `GUI: "button"` <br>The score corresponds to the slot the button [item](https://minecraft.wiki/w/Item) was in</br> |
| `1.20.2 to 1.21.3` | `v1.3.0 to v1.7.2` | gui.Button | Is activated when a player interacts with a `gui: "button"` <br>The score corresponds to the slot the button [item](https://minecraft.wiki/w/Item) was in</br> |
| `1.21.4+` | `REMOVED` | | Too complex to keep up with |
</details>

<details>
<summary> GUI Page </summary>

| MC Version | DP Update | Objective | Description |
| :-: | :-: | :-: | :- |
| `1.17 to 1.20.2` | `v0.2` | dev.GUI | `-1` initializes a [gui](https://minecraft.wiki/w/Inventory) page with the [items](https://minecraft.wiki/w/Item) inside <br>`0` sets GUI to an "Editing..." page</br> <br>`<1..9>` swaps to designated page</br> |
| `1.20.2 to 1.21.3` | `v1.3.0 to 1.7.2` | gui.Page | `-1` initializes a [gui](https://minecraft.wiki/w/Inventory) page with the [items](https://minecraft.wiki/w/Item) inside <br>`0` sets GUI to an "Editing..." page</br> <br>`1..` swaps to designated page</br> |
| `1.21.4+` | `REMOVED` | | Too complex to keep up with |
</details>



<br></br>
### Storages

<details>
<summary> Player Pages </summary>

| MC Version | DP Update | Name | Path | Description |
| :-: | :-: | :-: | :-: | :- |
| `1.20.5 to 1.20.6` | `v1.5.2 to v1.5.6` | data:store | PlayerGUI[{UUID: `$(UUID)`}].Pages: [{`...`}] | Specifies data for a player [gui](https://minecraft.wiki/w/Inventory)  <br></br><br>Can use the following parameters:</br> <br>`page: 1.. (REQUIRED!!!)`, `Items: [...]`, `convert_data: true`, `keep_items: true`, `store_items: true` |
| `1.21 to 1.21.3` | `v1.6.0 to v1.7.2` | data_api:store | player_gui[{uuid: `$(UUID)`}].pages: [{`...`}] | Specifies data for a player [gui](https://minecraft.wiki/w/Inventory) <br></br><br>Can use the following parameters:</br> <br>`page: 1.. (REQUIRED!!!)`, `Items: [...]`, `convert_data: true`, `keep_items: true`, `store_items: true` |
| `1.21.4+` | `REMOVED` | | | Too complex to keep up with |
</details>



<br></br>
<br></br>
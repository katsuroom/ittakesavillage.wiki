# server

## global.js
- Defines constants for all games, such as items, possible quests, and various probabilities.
- Contains tables for the chance of each event occuring for each season.

## index.js
- Creates the backend server for hosting the front-end page.
- Receives messages from a client to modify the game state, before propagating the changes to other clients in the same game.
- Manages all active games, and makes calculations between turns.

| Function | Return Type | Description |
| --- | --- | --- |
| `hostGame(socket, playerName)` | void | Creates a new game lobby |
| `joinGame(socket, playerName, roomId)` | void | Joins a game according to the room ID |
| `generateRoomId()` | string | Returns a string of four letters that is currently unused by any game |
| `selectRole(socket, roomId, newRole)` | void | Assigns a player to a role |
| `selectDifficulty(roomId, difficulty)` | void | Sets the difficulty setting for the game |
| `ready(socket, roomId)` | void | Locks a player into their selected role |
| `startGame(roomId)` | void | Initializes and begins a new game |
| `disconnectLobby(game, index)` | void | Handler for when a player disconnects from the lobby |
| `disconnectGame(game, index)` | void | Handler for when a player disconnects from an active game |
| `checkReconnect(socket, _roomId, _socketId)` | bool | Returns whether or not a client is capable of reconnecting to an ongoing game |
| `reconnect(socket, _roomId, _socketId)` | void | Reconnects a player to a game |
| --- | | |
| `generateLoot(player)` | Array | Returns a list of loot items that the current player can choose from |
| `endTurn(_roomId)` | void | Makes calculations for moving on to the next in-game day |

index.js also receives multiple messages from clients. Many of the server messages have an equivalent message on the client side, since each client must first send a message to the server, then the server sends the same message to every other client.

Many server messages also require passing in a room ID, so that only the game with the corresponding ID is updated, and only the players in that game receive the updates.

| Socket Message | Description |
| --- | --- |
| host_game | Calls `hostGame()` |
| join_game | Calls `joinGame()` |
| select_role | Calls `selectRole()` |
| select_difficulty | Calls `selectDifficulty()` |
| ready | Calls `hostGame()` |
| check_reconnect | Calls `checkReconnect()` |
| reconnect | Calls `reconnect()` |
| --- | |
| farm | Updates farmland for all players |
| assign_villager | Assigns a villager to a facility and removes it from any previous one |
| move_villager | Moves a villager to a valid space |
| villager | Updates a single villager |
| facility | Updates a single facility |
| end_turn | Calls `endTurn()` |
| trees | Updates the trees |
| pick_tree | Updates the state of a tree whose apple is picked |
| cut_tree | Updates the state of a tree that is cut |
| budget | Updates the budget |
| reputation | Updates the village's reputation (Chief skill) |
| upgrade_facility | Increments the level of a facility |
| purchase | Makes a purchase from the shop |
| engineer_skill | Carries out the Engineer's skill and updates the corresponding player's inventory |
| disconnect | Handles when a client disconnects |

The remaining messages are for development only and are not needed for the game to run.

## src/*.js

Most classes on the server side are trivial and only used to define objects with similar attributes. These classes do not contain any methods that mutate their attributes.

| File | Description |
| --- | --- |
| Event.js | Class representing an event. |
| Facility.js | Class representing a facility. |
| Farmland.js | Class representing one tile of farmland. |
| Food.js | Class representing a food item. |
| Interactable.js | Interface for an object that can be clicked and selected. |
| Item.js | Interface for items. |
| ItemStack.js | Class representing a stack of an item of some amount. |
| Material.js | Class representing a material item. |
| Player.js | Class representing a player. |
| Quest.js | Class representing a villager quest. |
| RandomTable.js | Class representing a table of items with various probabilties. <br> Used for events and daily loot. |
| Season.js | Class representing a season. |
| Seed.js | Class representing a seed item. |
| ShopItem.js | Class representing an item that can be purchased from the shop. |
| Tree.js | Class representing a tree. |

## src/Game.js

A class that defines all variables for a game. Contains multiple methods for initializing the game, processing actions, and making calculations between turns.

| Method | Return Type | Description |
| --- | --- | --- |
| `initPaths()` | void | Defines which spaces on the map where villagers may occupy. |
| `createVillager()` | Object | Creates and returns a new villager.
| `initVillagers()` | void | Creates all the villagers for the start of the game. |
| `sortVillagers()` | void | Sorts the list of villagers by their Y-position from highest to lowest so that lower villagers are drawn overlapping higher ones. |
| `initFacilitites()` | void | Initializes the facilities. |
| `initBudget()` | void | Initializes the budget based on the number of players. |
| `initInventory()` | Array | Returns a list of items for a player's starting inventory. |
| `initFarmland()` | void | Initializes the farmland. |
| `initTrees()` | void | Initializes the trees. |
| `initEvent()` | void | Sets the first event of the game and the next event. |
| --- | | |
| `pickTree(id)` | void | Changes the state of a tree when its apple has been picked. |
| `cutTree(id)` | void | Changes the state of a tree when it has been cut. |
| `upgradeFacility(facility)` | void | Changes the state of a facility upon being upgraded to a higher level. |
| `addProgress(facility, amount)` | void | Increase the progress of a facility by a specified amount. |
| `updateFacilityProgress()` | void | Updates each facility with the amount of progress that each should receive between turns. |
| `advanceCropGrowth(amount)` | void | Makes every crop and tree grow by one day, sets them to become able to be harvested when necessary. |
| `updateFarmlandAmount()` | void | Updates the maximum number of items that can be produced when a crop is harvested, based on the Farming level. |
| `updateVillagers()` | void | Calculates and updates villager stats between turns. |
| `mutateVillagers()` | void | Change villager stats for a mutation. |
| `checkQuest()` | void | Checks if any villager quests have been completed and gives steel to the player that completed them. |
| `changeTurn()` | void | Changes the turn to the next player. |
| `removeVillagerFromFacility(villager)` | void | Removes a villager from their currently assigned facility. |
| `villagerFlee(villager)` | void | Free up the space in the path where a fled villager was so that other villagers may be moved to that spot. |
| `villagerSick(villager)` | void | Turn a villager sick. |
| `villagerHeal(villager)` | void | Heal a villager. |
| `eventStart(event)` | void | Executes once at the start of an event. |
| `eventUpdate(event)` | void | Executes between turns while an event is active. |
| `eventEnd(event)` | void | Executes when an event ends. |
| `updateEvent()` | void | Countdown the lifetime of an event, calling `eventStart()`, `eventUpdate()`, and `eventEnd()` as necessary. |
| `getNextEvent()` | void | Get the next event to happen based on the season that the event will be active in. |
| `updateSeason()` | void | Change the season based on the in-game day count. |
| `nextDay()` | void | Perform the necessary updates and calculations for when a player ends their turn and moves on to the next player. |

## src/Villager.js

A class representing a villager. Contains functions for initializing a villager's stats upon creation, and changing them as the game progresses.

| Method | Return Type | Description |
| --- | --- | --- |
| `generateGender()` | char | Returns `'m'` for male and `'f'` for female based on the randomly chosen gender for the villager. |
| `generateName(villagers)` | string | Returns a name randomly chosen from a list of names, ensures that the chosen name is not already used by another villager. |
| `generateShirtColor()` | Object | Returns an object with `r`, `g`, `b` attributes for the randomly chosen color for the villager's shirt. |
| `generateHairColor()` | Object | Returns an object with `r`, `g`, `b` attributes for the randomly chosen color for the villager's hair. |
| `generateHairStyle()` | int | Returns an index for the randomly chosen hairstyle for the villager. |
| `generatePosition(paths)` | Object | Returns an object with `x`, `y` attributes for the position on the map where the villager will appear at. |
| `Villager.generateFavoriteFood()` | string | Returns a random possible favorite food for a villager. |
| `Villager.generateTask()` | string | Returns a random facility name that a villager can have as their most/least effective/favorite task. |
| `Villager.generateLeastEffectiveTask(mostEffectiveTask)` | string | Returns a random facility name for the least effective task such that it is different from the villager's most effective task. |
| `Villager.generateLeastFavoriteTask(mostFavoriteTask)` | string | Returns a random facility name for the least favorite task such that it is different from the villager's most favorite task. |
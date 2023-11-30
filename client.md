# client

## assets.js
- Loads all of the required images, audio, and fonts used in the game, and exposes them for other files to use.

## global.js
- Defines variables that will be accessed by multiple files throughout the game.
- Creates the socket for Socket.IO on the client side.
- Initializes the HTML canvas context for drawing.
- Attaches an event listener for tracking the user's mouse position.

| Function              | Return Type   | Description   |
| ---                   | ---           | ---           |
| `buttonClick(button)` | bool       | Returns whether or not the mouse is hovering over a button while the button is clickable |
| `mouseInteract(obj)` | bool        | Returns whether or not the mouse is hovering over an object |
| `drawButton(button)` | void | Draws a button to the screen |
| `drawVillager(villager, x, y, scale)` | void | Draws a villager to the screen at the designated position and scale |
| `drawGrayscale(image, x, y, width, height)` | void | Draws an image in grayscale mode |
| `gameOver(msg)` | void | Displays a popup message with the player's losing condition |

## index.js
- The only JavaScript file linked into `index.html`.
- Handles the initial client connection to the server, prints "connected" along with the client's socket ID into the browser console.
- Uses the Scene Manager to immediately load the menu scene.

## scenes/*.js
- Defines the logic for updating and rendering each scene.
- Every scene implements the following functions:
    - `init()`: Runs once when the game transitions to this scene.
        - Initialize variables
        - Attach event handlers unique for this scene
    - `draw()`: Renders the scene using HTML Canvas API calls.
        - Runs every frame.
    - `exit()`: Runs once when the game transitions away from this scene.
        - Remove event handlers unique for this scene

## scenes/SceneMenu.js
- Displays the main menu.
- Contains logic for entering the player's username, and creating a new game or joining an existing one.
- Handles reconnecting to a game that the player exited but is still ongoing.

## scenes/SceneCredits.js
- Displays the credits for the game.

## scenes/SceneLobby.js
- Displays the lobby code and the players currently in the lobby.
- Allows players to select roles and lock them in by clicking the "Ready" button.
- Allows the player who created the lobby to select the new game's difficulty.

## scenes/SceneGame.js
- Displays the main game during gameplay.
- Handles game logic on the client side as a result from player input.
- Stores local copies of variables that are the same for all players in a game (villagers, facilities, events, etc.) for the sake of displaying them.

SceneGame receives multiple socket messages from the server that call functions and modify variables on the client side. The messages below are listed in alphabetical order but are not in the same order as in the code.

| Socket Message | Description   |
| --- | --- |
| add_shop_item | Adds a new item to the shop |
| budget | Updates the budget value |
| change_turn | Notifies client of when a turn changes (next day or player disconnect) |
| daily_loot | Gives player a list of loot to choose from |
| day | Updates the current day count and the number of days until the next season |
| event | Updates the current event and the next event |
| facilities | Updates the full list of facilities |
| facility | Updates a single facility
| farm | Updates all farmland |
| give_item | Gives an item of a specified amount to the player |
| heal_chances | Updates the amount of villagers that the player can heal |
| inventory | Updates the player's inventory contents |
| max_villagers | Sets the starting number of villagers in the game, based on the difficulty |
| mutate | Triggers a notification for villager stats mutating |
| paths | Updates the available spaces that villagers can be moved to |
| purchase_npc | Removes an NPC from the shop upon being purchased |
| quest_complete | Triggers a notification for when a player completes a quest |
| reputation | Updates the village's reputation (corresponds with the Chief's skill) |
| season | Updates the current season and the next season |
| set_variable | Modifies a variable on the client side, particularly for events |
| shop | Updates the available items in the shop |
| trees | Updates the full list of trees |
| villager | Updates a single villager |
| villager_flee | Triggers a notification for a fled villager |
| villagers | Updates the full list of villagers |

SceneGame also includes many functions, some of which handle user events, update the game state on the client side, send messages to the server, or draw components on the screen.

| Function | Return Type | Description |
| --- | --- | --- |
| `onClick(e)` | void | Event handler for mouse clicks |
| `onKeyDown(e)` | void | Event handler for a key pressed down |
| `onKeyUp(e)` | void | Event handler for a key lifted up |
| `onMouseDown(e)` | void | Event handler for a mouse button held down |
| `onMouseUp(e)` | void | Event handler for a mouse button lifted up |
| --- |  |  |
| `isCurrentTurn()` | bool | Returns whether or not the client has the current turn |
| `triggerNotifications()` | void | Displays all queued Notifications one after another |
| `getActiveWindow()` | string | Returns the highest level window open in the window stack (main game, inventory, shop, etc) |
| `selectedInfoType(infoType)` | bool | Returns whether or not the current object that the player has selected is of the specified type |
| `endTurn()` | void | Ends the current player's turn |
| `openInventory()`<br>`closeInventory()` | void | Opens and closes the inventory |
| `openShop()`<br>`closeShop()` | void | Opens and closes the shop |
| `setLabel(obj)` | void | Sets the currently displayed label for when the mouse hovers over an interactable object |
| `getSellPrice()` | int | Returns the amount of money received for selling one item, based on the current Housing level |
| `useAction(amount)` | void | Deducts action points from the current player, called after completing an action |
| `useSkill(amount)` | void | Carries out the action for the skill, based on the current player's role |
| `plantCrop(farmland)` | void | Plants a crop on a tile of farmland |
| `harvestCrop()` | void | Harvests crops from the currently selected farmland |
| `pickTree()` | void | Pick an apple from the currently selected tree |
| `cutTree()` | void | Cut the currently selected tree |
| `giveItem(item, amount)` | void | Gives an item of a specified amount to the player |
| `startAssign()` | void | Begin the villager task assigning process (Chief only) |
| `finishAssign(facility)` | void | Assign the previously selected villager to the selected facility |
| `isHoldingFood()` | bool | Returns whether or not the player is holding a food item in their cursor |
| `feedVillager(villager)` | void | Feeds the designated villager with the held food item |
| `healVillager()` | void | Heals the currently selected villager |
| `moveVillager()` | void | Moves the selected villager to another space |
| `useMaterial(facility)` | void | Uses the currently held material on the designated facility |
| `useItem(itemStack)` | void | Removes an item from the inventory. |
| `saveInventory()` | void | Saves the player's inventory contents to the browser's local storage in case the player disconnects |
| `sellItem(itemStack)` | void | Sells an item from the inventory
| `upgradeMaterial(itemStack)` | void | Attempts to upgrade a material (Engineer only) |
| `getUpgradeSuccessChance()` | float | Gets the chance of a successful material upgrade, based on the current Education level |
| `spendBudget(amount)` | void | Subtracts an amount from the budget |
| `collectLoot(index)` | void | Takes an item from the daily loot list |
| `purchase(shopItem)` | void | Makes a purchase from the shop |

The remaining functions in SceneGame.js either have the prefix `refresh` or `draw`.
- `refresh` functions check the current state of variables to see if certain buttons should be enabled or disabled. They are usually called when a turn changes, or when the player performs an action and the buttons only remain enabled if the player has enough remaining action points.
- `draw` functions draw various components to the screen. They do not modify any variables or send messages to the server.

## scenes/SceneWin.js
- Shown when players win a game.
- Displays various statistics about the results of the game.

## src/Animation.js
- A class for handling animations.
- Takes an array of images (frames) and a duration for how long each frame should last.
- Calling `Animation.getFrame()` on an instance will get the corresponding image for the current frame.

## src/Button.js
- A class representing a Button UI element.
- Takes an x-position, y-position, width, height, color, and text label.

## src/ItemStack.js
- A class representing a stack of one item.
- Takes an item object and an integer amount.
- This class also exists on the server side.

## src/Notification.js
- An interface for notifications that are displayed on the screen.
- The most basic version takes a message string and a duration for how long the notification should be visible for.
- Other classes extend this class for additional displaying options.
- Calling `Notification.draw()` on an instance of this class or any subclass will draw the notification to the screen.

## src/SceneManager.js
- Manages transitions between all of the scenes.
- Call `loadScene(scene)` and pass in one of the defined enums for `scene` to change to the corresponding scene.

## src/TextField.js
- A class representing a text input UI element.
- Takes an x-position, y-position, width, height, default text, and max character limit.
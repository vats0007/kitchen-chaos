# Kitchen Chaos | Project guide and design reference

**One chef, one kitchen, 3 minutes 20 seconds.** Serve as many requested plates as possible. A burger takes only two ingredients, but the chef can carry just one object. The skill is deciding what to park on the counter, when to start cooking and which ticket to finish first.

[Play a round](#play-a-round) | [Kitchen map](#kitchen-map) | [Recipe book](#recipe-book) | [System flow](#system-flow) | [Source atlas](#source-atlas) | [Verification](#verification) | [GDD prompt](#gdd-prompt)

This is a static reading of the supplied Unity project. Timings and contents come from serialized assets and C# code. Strategies and design interpretations are identified separately. Play Mode, builds, controller compatibility and rendered appearance remain unverified.

## Play a round

1. Open the project in Unity **6000.7.0f1** and start from [MainMenuScene](Assets/Scenes/MainMenuScene.unity). Play routes through [LoadingScene](Assets/Scenes/LoadingScene.unity) to [GameScene](Assets/Scenes/GameScene.unity). Quit calls the application exit path. Build settings enable all three scenes.
2. Read the tutorial. Press Interact to begin the three-second countdown. Each new countdown number triggers animation and sound. The active timer starts after the countdown.
3. Face a supply counter and use Interact with empty hands. Carry the item to a station. Press Interact to place it. Chop manually or leave meat to fry.
4. Collect a plate, gather exactly one of each required ingredient and take it to delivery. Any visible order can be served. Keep working until time expires.
5. Game Over displays successful deliveries. The pause menu provides Resume, Options and Main Menu. The results script only displays the count. A dedicated replay action was not found there.

| Action | Keyboard | Gamepad | Context |
|---|---|---|---|
| Move and aim | WASD or arrows | Left stick | Last nonzero direction persists while stationary |
| Interact | E | South button | Start, collect, place, combine, serve or discard |
| Alternate | F | West button | One cut per performed action on a loaded board |
| Pause | Escape | Start | Toggle scaled time and pause UI |

Defaults come from [PlayerInputActions](Assets/PlayerInputActions.inputactions). Options exposes four primary movement keys and the three actions on both device types. The arrow composite and stick have no separate remapping rows. Binding display and rebinding depend on binding indices. Recheck these after rearranging the action asset.

### Movement and time

Movement uses normalized input on X/Z, speed 7 units per second and smoothed facing. A capsule sweep tests the desired step. When blocked, the player tries X then Z separately to slide around obstacles. A two-unit ray against the counter mask selects the target. The highlight is the best guide to where an action will land.

The scene sets **200 seconds** on KitchenGameManager, overriding the 15-second initializer. The clock reports elapsed fraction, 1 minus remaining time divided by duration. Pause is a separate flag that switches time scale between zero and one. Interaction handlers check GamePlaying. Movement and selection run separately. Test movement before and after play and inputs behind the pause overlay.

## Kitchen map

Local X increases to the right. Rows run from Z +3.5 to -5.5 in 1.5-unit steps. This schematic uses named prefab overrides in GameScene. Dots mark cells without a named counter. They do not guarantee walkability.

```text
Z / X  -4.5   -3   -1.5    0    1.5    3    4.5    6    7.5    9
 3.5     .   Bread  Work  Work Cheese Work  Chop  Heat  Meat   .
 2.0    Work   .     .     .     .     .     .     .     .    Work
 0.5    Work   .     .     .     .     .     .     .     .    Plates
-1.0    Chop   .     .     .     .     .     .     .     .    Work
-2.5    Work   .     .     .     .     .     .     .     .    Trash
-4.0    Work   .     .     .     .     .     .     .     .    Work
-5.5     .   Leaf  Tomato Work  Chop  Work  Heat  Work  Serve  .
```

The 26 named stations include 13 clear worktops, five dispensers, three boards, two stoves, one plate stack, one bin and one delivery point. Leaf means cabbage. The camera uses perspective projection.

**Route ideas.** For salad, use the lower board beside the vegetables and stage the first sliced item on the adjacent worktop. For burgers, the upper stove is close to raw meat. Stage bread before frying so the cross-kitchen trip does not consume the safe pickup window. The right side groups plate pickup, waste and service.

| Station | Empty hands | Carrying an object |
|---|---|---|
| Supply | Spawn the assigned item in hand | No refill while occupied |
| Clear worktop | Retrieve its object | Place on empty surface or combine a plate and ingredient in either orientation |
| Board | Retrieve its contents | Place a supported raw ingredient or collect valid contents with a plate |
| Stove | Retrieve contents at their current stage | Start a compatible raw input or collect a valid item with a plate |
| Plates | Take one if available | Cannot take a second object |
| Trash | No effect | Destroy the entire held object, including plate contents |
| Delivery | No effect | Submit a plate and consume it even on failure. Loose items stay in hand |

## Recipe book

The [active list](Assets/ScriptableObjects/RecipeSO/_RecipeListSO.asset) references five dishes. Ingredient order is irrelevant. Cuts count alternate actions, excluding transfers. Times exclude travel and queue delays.

| Listed name | Exact plate | Cuts | Fry time |
|---|---|---:|---:|
| Burger | Bread + cooked patty | 0 | 5 s |
| Cheese burger | Bread + cooked patty + cheese slices | 3 | 5 s |
| Beast Burger | Bread + cooked patty + cheese slices + cabbage slices + tomato slices | 12 | 5 s |
| Salad | Cabbage slices + tomato slices | 9 | None |
| Cheese Salad | Cabbage slices + tomato slices + cheese slices | 12 | None |

### Preparation and recovery

- Bread is ready immediately. Cheese block takes three cuts, tomato four and cabbage five. The final cut replaces the input with slices. Placing a fresh input resets the board's progress.
- A raw patty fries for about five scaled seconds. The cooked patty then has six seconds on the stove before burning. At halfway through that second interval the warning icon, flashing bar and repeating alert signal roughly three seconds left. Removing the item ends the stove cycle.
- The [plate prefab](Assets/Prefabs/KitchenObjects/Plate.prefab) accepts the five useful prepared ingredients **and burned patty**. Raw meat and whole produce are excluded. Duplicate types are rejected. No ticket includes burned meat. A contaminated plate cannot be repaired by removing individual items.
- A plate with an extra ingredient might still satisfy another ticket. Check the whole queue before throwing it away. A Burger plate with cheese will satisfy a waiting Cheese burger.

### Order economy

DeliveryManager checks every four scaled seconds, adding one random list entry when playing and below four waiting tickets. Repeats are allowed. No expiry or automatic reroll was found. The timer starts at zero and runs during waiting and countdown, so the first ticket has no fixed offset from GO. PlatesCounter independently checks about every four seconds and caps available stock at four. Taking a plate decreases stock. Submitting one does not immediately replenish it.

The matcher scans tickets in list order, checks equal counts, then looks for each required asset reference on the plate. The first match increments the score by one and removes one ticket. Completion refreshes the list before success feedback. A miss signals failure without changing score or tickets. There are no recipe weights for points, individual ticket deadlines, combo bonuses or target score in this path.

**Design interpretation.** A simple Burger and a Beast Burger pay equally. Short orders can improve throughput, but four difficult orders can block further arrivals. Starting both stoves may save waiting time while creating overlapping deadlines. Worktops let the chef separate ingredient preparation from plate availability.

## System flow

```mermaid
flowchart TD
 Menu[Main menu] --> Loading --> Tutorial
 Tutorial -->|Interact| Countdown -->|3 s| Playing
 Playing -->|200 s| Results
 Playing -->|Pause| Paused
 Paused -->|Resume| Playing
 Paused --> Options --> Paused
 Paused -->|Main menu via loader| Menu
 Playing --> Supply --> Prep[Chop or fry] --> Plate
 Supply -->|Bread| Plate
 Plate --> Delivery --> Match{Exact waiting order?}
 Match -->|Yes| Success[Remove one ticket and add one success]
 Match -->|No| Failure[Keep queue and score]
 Success --> Consume[Consume plate]
 Failure --> Consume
```

The diagram shows the usual player route. Pause is implemented independently of the four round states. Loader stores a destination and synchronously loads the intermediate scene. Its callback loads the destination on a later update.

### Follow one Salad through the code

1. GameInput translates an action into an event. Player forwards it to the selected BaseCounter. ContainerCounter spawns cabbage using its KitchenObjectSO prefab.
2. KitchenObject switches its parent from Player to CuttingCounter. Both implement IKitchenObjectParent. The old slot clears, the new slot records the item and the transform follows its anchor.
3. Five alternate actions advance the board. Local events animate that board, a static event informs audio and IHasProgress feeds the bar. The output is a new cabbage slices object.
4. With a plate in hand, interact with the board. PlateKitchenObject stores the ingredient definition. The loose object is destroyed. PlateCompleteVisual and PlateIconsUI reflect the addition. Repeat for tomato with four cuts.
5. DeliveryCounter passes the plate to DeliveryManager. With Salad waiting, the matching ticket disappears, feedback plays and the score rises. With only Cheese Salad waiting, this plate fails because it lacks cheese.

### Project navigation

| Location | What to inspect |
|---|---|
| [Scenes](Assets/Scenes) | Screen hierarchy, manager references, camera, station placement and overrides |
| [Prefabs](Assets/Prefabs) | Counter variants, pickup anchors, plate permissions, feedback components |
| [ScriptableObjects](Assets/ScriptableObjects) | Eleven object definitions including plate, five preparation rules, dishes, master list and sound bank |
| [Animations](Assets/Animations) and [_Assets](Assets/_Assets) | Animation controllers, clips and supporting production assets |
| [Manifest](Packages/manifest.json) and [build settings](ProjectSettings/EditorBuildSettings.asset) | Input System 6.7.0, Universal RP 17.7.0 and enabled scenes |

## Source atlas

Each entry links to its source. Method names include Unity lifecycle hooks and private handlers. Fields identify Inspector dependencies or data definitions. Event links show subscriptions made by the class. Generated code is summarized separately from gameplay logic.

### Round and scene control

#### [KitchenGameManager](Assets/Scripts/KitchenGameManager.cs)

Owns WaitingToStart, CountdownToStart, GamePlaying and GameOver. Interact starts the countdown once. Update advances timers and announces transitions. Pause and unpause have separate events for overlays.

- **Methods**  `Awake`, `Start`, `GameInput_OnInteractAction`, `GameInput_OnPauseAction`, `Update`, `IsGamePlaying`, `IsCountdownToStartActive`, `GetCountdownToStartTimer`, `IsGameOver`, `GetGamePlayingTimerNormalized`, `TogglePauseGame`
- **Inspector or data fields**  `gamePlayingTimerMax`
- **Events**  `OnStateChange`, `OnGamePaused`, `OnGameUnpaused`
- **Listens to**  `GameInput.Instance.OnPauseAction`, `GameInput.Instance.OnInteractAction`

#### [Loader](Assets/Scripts/Loader.cs)

Keeps a static target from the Scene enum across a scene change. Scene names must match the enabled build entries.

- **Methods**  `Load`, `LoaderCallBack`

#### [LoaderCallBack](Assets/Scripts/LoaderCallBack.cs)

Runs the second loading step once from Update. The intermediate scene needs this component to reach the stored target.

- **Methods**  `Update`

#### [DeliveryManager](Assets/Scripts/DeliveryManager.cs)

Maintains the live RecipeSO list and success count. Checks capacity on its spawn timer and validates delivered plates. UI reads the queue and the results view reads the count.

- **Methods**  `Awake`, `Update`, `DeliverRecipe`, `GetWaitingRecipeSOList`, `GetSuccessfulRecipesAmount`
- **Inspector or data fields**  `recipeListSO`
- **Events**  `OnRecipeSpawned`, `OnRecipeCompleted`, `OnRecipeSuccess`, `OnRecipeFailed`

#### [ResetStaticDataManager](Assets/Scripts/Counters/ResetStaticDataManager.cs)

Clears shared cut, placement and trash listeners in Awake so a new kitchen does not keep callbacks into old scene objects.

- **Methods**  `Awake`

### Input and character

#### [PlayerInputActions](Assets/PlayerInputActions.cs)

Generated disposable wrapper around the input asset. Nested PlayerActions exposes the map and callback registration. IPlayerActions defines callbacks for Move, Interact, InteractAlternate and Pause. Edit the action asset to regenerate.


#### [GameInput](Assets/Scripts/GameInput.cs)

Owns the generated wrapper, normalizes movement and publishes performed actions. Binding identifies remappable slots. Interactive rebinding saves overrides as JSON. Awake clears preferences before attempting to restore them.

- **Methods**  `Awake`, `OnDestroy`, `Pause_performed`, `InteractAlternate_performed`, `Interact_performed`, `GetMovementVectorNormalized`, `GetBindingText`, `RebindBinding`
- **Events**  `OnInteractAction`, `OnInteractAlternateAction`, `OnPauseAction`, `OnBindingRebind`
- **Listens to**  `playerInputActions.Player.Interact.performed`, `playerInputActions.Player.InteractAlternate.performed`, `playerInputActions.Player.Pause.performed`

#### [Player](Assets/Scripts/Player.cs)

Tracks one held item and one selected counter. Handles movement, directional selection and dispatch of both interactions. OnSelectedCounterChangedEventArgs carries the newly targeted counter, which may be null.

- **Methods**  `Awake`, `Start`, `GameInput_OnInteractAlternateAction`, `GameInput_OnInteractAction`, `Update`, `IsWalking`, `HandleInteractions`, `HandleMovement`, `SetSelectedCounter`, `GetKitchenObjectFollowTransform`, `SetKitchenObject`, `GetKitchenObject`, `ClearKitchenObject`, `HasKitchenObject`
- **Inspector or data fields**  `selectedCounter`, `moveSpeed`, `gameInput`, `countersLayerMask`, `kitchenObjectHoldPoint`
- **Events**  `OnPickedSomething`, `OnSelectedCounterChanged`
- **Listens to**  `gameInput.OnInteractAction`, `gameInput.OnInteractAlternateAction`

#### [PlayerAnimator](Assets/Scripts/PlayerAnimator.cs)

Reads walking state and updates the Animator boolean for locomotion.

- **Methods**  `Awake`, `Update`
- **Inspector or data fields**  `player`

#### [PlayerSounds](Assets/Scripts/PlayerSounds.cs)

Checks walking on a 0.1-second footstep timer and asks SoundManager for a positional clip.

- **Methods**  `Awake`, `Update`
- **Inspector or data fields**  `volume`

#### [SelectedCounterVisual](Assets/Scripts/SelectedCounterVisual.cs)

Listens to selection changes and toggles the assigned visual objects only for the matching counter.

- **Methods**  `Start`, `Player_OnSelectedCounterChanged`, `Show`, `Hide`
- **Inspector or data fields**  `baseCounter`, `visualGameObjectArray`
- **Listens to**  `Player.Instance.OnSelectedCounterChanged`

#### [LookAtCamera](Assets/Scripts/LookAtCamera.cs)

Uses LateUpdate to orient a transform toward or away from the camera or align it with either camera forward direction. Mode selects the calculation.

- **Methods**  `LateUpdate`
- **Inspector or data fields**  `mode`

### Objects and contracts

#### [IKitchenObjectParent](Assets/Scripts/IKitchenObjectParent.cs)

Defines the follow transform and single-slot get, set, clear and occupancy operations shared by Player and BaseCounter.

- **Methods**  `GetKitchenObjectFollowTransform`, `SetKitchenObject`, `GetKitchenObject`, `ClearKitchenObject`, `HasKitchenObject`

#### [IHasProgress](Assets/Scripts/IHasProgress.cs)

Defines the progress event and nested OnprogressChangedArgs with a normalized float. Boards and stoves share the same UI contract.

- **Inspector or data fields**  `progressNormalized`
- **Events**  `OnProgressChanged`

#### [KitchenObject](Assets/Scripts/KitchenObject.cs)

Owns the link to its definition and current holder. Handles prefab spawning, transfers, plate detection and cleanup. Callers must check destination occupancy before transfer.

- **Methods**  `GetKitchenObjectSO`, `SetKitchenObjectParent`, `GetKitchenObjectParent`, `DestroySelf`, `TryGetPlate`, `SpawnKitchenObject`
- **Inspector or data fields**  `kitchenObjectSO`

#### [PlateKitchenObject](Assets/Scripts/PlateKitchenObject.cs)

Extends the physical object with a list of accepted definitions and current contents. Successful unique additions emit OnIngredientAddedEventArgs containing the definition.

- **Methods**  `Awake`, `TryAddIngredient`, `GetKitchenObjectSOList`
- **Inspector or data fields**  `kitchenObjectSO`, `validKitchenObjectSOList`
- **Events**  `OnIngredientAdded`

#### [PlateCompleteVisual](Assets/Scripts/PlateCompleteVisual.cs)

Maps each ingredient definition to a child model through KitchenObjectSO_GameObject pairs. Hides pieces initially and reveals them as ingredients arrive.

- **Methods**  `Start`, `PlateKitchenObject_OnIngredientAdded`
- **Inspector or data fields**  `kitchenObjectSO`, `gameObject`, `plateKitchenObject`, `kitchenObjectSOGameObjectList`
- **Listens to**  `plateKitchenObject.OnIngredientAdded`

### Stations

#### [BaseCounter](Assets/Scripts/Counters/BaseCounter.cs)

Provides the counter anchor, one-object storage and overridable primary and alternate actions. Its shared placement event drives drop sounds.

- **Methods**  `ResetStaticData`, `Interact`, `InteractAlternate`, `GetKitchenObjectFollowTransform`, `SetKitchenObject`, `GetKitchenObject`, `ClearKitchenObject`, `HasKitchenObject`
- **Inspector or data fields**  `counterTopPoint`
- **Events**  `OnAnyObjectPlacedHere`

#### [ClearCounter](Assets/Scripts/Counters/ClearCounter.cs)

Supports temporary storage and two-way plate assembly. Only destroys the ingredient after the receiving plate accepts it.

- **Methods**  `Interact`
- **Inspector or data fields**  `kitchenObjectSO`

#### [ContainerCounter](Assets/Scripts/Counters/ContainerCounter.cs)

Dispenses a configured prefab into empty hands and signals the pickup to its visual component.

- **Methods**  `Interact`
- **Inspector or data fields**  `kitchenObjectSO`
- **Events**  `OnPlayerGrabbedObject`

#### [ContainerCounterVisual](Assets/Scripts/Counters/ContainerCounterVisual.cs)

Translates a dispenser pickup into an Animator trigger for that container.

- **Methods**  `Awake`, `Start`, `ContainerCounter_OnPlayerGrabbedObject`
- **Inspector or data fields**  `containerCounter`
- **Listens to**  `containerCounter.OnPlayerGrabbedObject`

#### [CuttingCounter](Assets/Scripts/Counters/CuttingCounter.cs)

Looks up a cutting recipe by input, tracks repeated alternate actions and replaces the input at the threshold. Local and global cut events separate animation from shared audio.

- **Methods**  `ResetStaticData`, `Interact`, `InteractAlternate`, `HasRecipeWithInput`, `GetOutputForInput`, `GetCuttingRecipeSOWithInput`
- **Inspector or data fields**  `cuttingRecipeSOArray`
- **Events**  `OnAnyCut`, `OnProgressChanged`, `OnCut`

#### [CuttingCounterVisual](Assets/Scripts/Counters/CuttingCounterVisual.cs)

Listens to the associated board and triggers its cutting animation on each cut.

- **Methods**  `Awake`, `Start`, `CuttingCounter_OnCut`
- **Inspector or data fields**  `cuttingCounter`
- **Listens to**  `cuttingCounter.OnCut`

#### [StoveCounter](Assets/Scripts/Counters/StoveCounter.cs)

Runs Idle, Frying, Fried and Burned states. Looks up conversion assets, swaps objects, resets progress on removal and publishes OnStateChangeEventArgs for presentation.

- **Methods**  `Start`, `Update`, `Interact`, `HasRecipeWithInput`, `GetOutputForInput`, `GetFryingRecipeSOWithInput`, `GetBurningRecipeSOWithInput`, `IsFried`
- **Inspector or data fields**  `state`, `fryingRecipeSOArray`, `burningRecipeSOArray`
- **Events**  `OnProgressChanged`, `OnStateChanged`

#### [StoveCounterVisual](Assets/Scripts/Counters/StoveCounterVisual.cs)

Switches stove lighting or active geometry and particles according to the cooking state.

- **Methods**  `Start`, `StoveCounter_OnStateChanged`
- **Inspector or data fields**  `stoveOnGameObject`, `particlesGameObject`, `stoveCounter`
- **Listens to**  `stoveCounter.OnStateChanged`

#### [StoveCounterSound](Assets/Scripts/StoveCounterSound.cs)

Plays the local cooking AudioSource while frying or fried. Uses normalized burn progress to request a warning every 0.2 seconds during the danger period.

- **Methods**  `Awake`, `Start`, `StoveCounter_OnProgressChanged`, `StoveCounter_OnStateChanged`, `Update`
- **Inspector or data fields**  `stoveCounter`
- **Listens to**  `stoveCounter.OnStateChanged`, `stoveCounter.OnProgressChanged`

#### [StoveBurnFlashigBarUI](Assets/Scripts/StoveBurnFlashigBarUI.cs)

Controls the bar Animator during the latter half of the fried stage. The spelling matches the source file.

- **Methods**  `Awake`, `Start`, `StoveCounter_OnProgressChanged`
- **Inspector or data fields**  `stoveCounter`
- **Listens to**  `stoveCounter.OnProgressChanged`

#### [PlatesCounter](Assets/Scripts/Counters/PlatesCounter.cs)

Accumulates available plates up to capacity and spawns a usable plate on pickup. Stock changes notify the stack visual.

- **Methods**  `Update`, `Interact`
- **Inspector or data fields**  `plateKitchenObjectSO`
- **Events**  `OnPlateSpawned`, `OnPlateRemoved`

#### [PlatesCounterVisual](Assets/Scripts/Counters/PlatesCounterVisual.cs)

Instantiates display pieces with 0.1-unit vertical spacing and removes a piece on pickup. The visible stack represents stock.

- **Methods**  `Awake`, `Start`, `PlatesCounter_OnPlateRemoved`, `PlatesCounter_OnPlateSpawned`
- **Inspector or data fields**  `platesCounter`, `counterTopPoint`, `plateVisualPrefab`
- **Listens to**  `platesCounter.OnPlateSpawned`, `platesCounter.OnPlateRemoved`

#### [DeliveryCounter](Assets/Scripts/Counters/DeliveryCounter.cs)

Accepts a held plate, invokes recipe evaluation then destroys the plate. Its singleton also supplies the location for delivery sounds.

- **Methods**  `Awake`, `Interact`

#### [TrashCounter](Assets/Scripts/Counters/TrashCounter.cs)

Destroys whatever the player holds and raises a shared event for disposal audio.

- **Methods**  `ResetStaticData`, `Interact`
- **Events**  `OnAnyObjectTrashed`

### Menus and feedback

#### [MainMenuUI](Assets/Scripts/UI/MainMenuUI.cs)

Connects Play and Quit and restores normal time scale on entering the menu.

- **Methods**  `Awake`
- **Inspector or data fields**  `playButton`, `quitButton`

#### [TutorialUI](Assets/Scripts/UI/TutorialUI.cs)

Reads current keyboard and controller binding labels, refreshes after changes and hides when countdown begins.

- **Methods**  `Start`, `KitchenGameManager_OnStateChange`, `GameInput_OnBindingRebind`, `UpdateVisual`, `Show`, `Hide`
- **Inspector or data fields**  `keyMoveUpText`, `keyMoveDownText`, `keyMoveLeftText`, `keyMoveRightText`, `keyInteractText`, `keyInteractAltText`, `keyPauseText`, `keyGamepadInteractText`, `keyGamepadInteractAltText`, `keyGamepadPauseText`
- **Listens to**  `GameInput.Instance.OnBindingRebind`, `KitchenGameManager.Instance.OnStateChange`

#### [GameStartCountdownUI](Assets/Scripts/UI/GameStartCountdownUI.cs)

Rounds remaining countdown time upward. Triggers NumberPopUp and audio when the displayed integer changes.

- **Methods**  `Awake`, `Start`, `KitchenGameManager_OnStateChange`, `Update`, `Show`, `Hide`
- **Inspector or data fields**  `countdownText`
- **Listens to**  `KitchenGameManager.Instance.OnStateChange`

#### [GamePlayingClockUI](Assets/Scripts/UI/GamePlayingClockUI.cs)

Updates an image fill using the manager's elapsed fraction.

- **Methods**  `Update`
- **Inspector or data fields**  `timerImage`

#### [GamePauseUI](Assets/Scripts/UI/GamePauseUI.cs)

Shows on pause and selects Resume. Routes the other buttons to the menu loader or OptionsUI with a return callback.

- **Methods**  `Awake`, `Start`, `KitchenGameManager_OnGameUnpaused`, `KitchenGameManager_OnGamePaused`, `Show`, `Hide`
- **Inspector or data fields**  `resumeButton`, `mainMenuButton`, `optionsButton`
- **Listens to**  `KitchenGameManager.Instance.OnGamePaused`, `KitchenGameManager.Instance.OnGameUnpaused`

#### [OptionsUI](Assets/Scripts/UI/OptionsUI.cs)

Connects volume controls and rebinding buttons. Shows a listening prompt during capture, refreshes labels and returns through a stored close callback.

- **Methods**  `Awake`, `Start`, `KitchenGameManager_OnGameUnpaused`, `UpdateVisual`, `Show`, `Hide`, `ShowPressToRebindKey`, `HidePressToRebindKey`, `RebindBinding`
- **Inspector or data fields**  `pressToRebindKeyTransform`, `soundEffectsButton`, `musicButton`, `backButton`, `soundEffectsText`, `musicText`, `moveUpText`, `moveDownText`, `moveLeftText`, `moveRightText`, `interactText`, `interactAltText`, `pauseText`, `gamepadInteractText`, `gamepadInteractAltText`, `gamepadPauseText`, `moveUpButton`, `moveDownButton`, `moveLeftButton`, `moveRightButton`, `interactButton`, `interactAltButton`, `pauseButton`, `gamepadInteractButton`, `gamepadInteractAltButton`, `gamepadPauseButton`
- **Listens to**  `KitchenGameManager.Instance.OnGameUnpaused`

#### [GameOverUI](Assets/Scripts/UI/GameOverUI.cs)

Shows the final successful recipe count on transition to GameOver and hides outside that state.

- **Methods**  `Start`, `KitchenGameManager_OnStateChange`, `Show`, `Hide`
- **Inspector or data fields**  `recipeDeliveredText`
- **Listens to**  `KitchenGameManager.Instance.OnStateChange`

#### [DeliveryManagerUI](Assets/Scripts/UI/DeliveryManagerUI.cs)

Rebuilds the visible order list from waiting recipes when tickets spawn or complete.

- **Methods**  `Awake`, `Start`, `DeliveryManager_OnRecipeCompleted`, `DeliveryManager_OnRecipeSpawned`, `UpdateVisual`
- **Inspector or data fields**  `container`, `recipeTamplate`
- **Listens to**  `DeliveryManager.Instance.OnRecipeSpawned`, `DeliveryManager.Instance.OnRecipeCompleted`

#### [DeliveryManagerSingleUI](Assets/Scripts/UI/DeliveryManagerSingleUI.cs)

Populates one ticket with its recipe name and one sprite per required ingredient.

- **Methods**  `Awake`, `SetRecipeSO`
- **Inspector or data fields**  `recipeNameText`, `iconContainer`, `iconTemplate`

#### [DeliveryResultUI](Assets/Scripts/UI/DeliveryResultUI.cs)

Responds to success or failure with a distinct message, color, icon and popup animation.

- **Methods**  `Awake`, `Start`, `DeliveryManager_OnRecipeFailed`, `DeliveryManager_OnRecipeSuccess`
- **Inspector or data fields**  `backgroundImage`, `iconImage`, `messageText`, `successColor`, `failedColor`, `successSprite`, `failedSprite`
- **Listens to**  `DeliveryManager.Instance.OnRecipeSuccess`, `DeliveryManager.Instance.OnRecipeFailed`

#### [PlateIconsUI](Assets/Scripts/UI/PlateIconsUI.cs)

Rebuilds the plate's ingredient icons after additions using a template and the current contents.

- **Methods**  `Awake`, `Start`, `PlateKitchenObject_OnIngredientAdded`, `UpdateVisual`
- **Inspector or data fields**  `plateKitchenObject`, `iconTemplate`
- **Listens to**  `plateKitchenObject.OnIngredientAdded`

#### [PlateIconsSingleUI](Assets/Scripts/UI/PlateIconsSingleUI.cs)

Assigns the supplied ingredient sprite to one image.

- **Methods**  `SetKitchenObjectSO`
- **Inspector or data fields**  `image`

#### [ProgressBarUI](Assets/Scripts/UI/ProgressBarUI.cs)

Resolves IHasProgress from a referenced object, applies normalized fill and hides the display at zero or one.

- **Methods**  `Start`, `HasProgress_OnProgressChanged`, `Show`, `Hide`
- **Inspector or data fields**  `hasProgressGameObject`, `barImage`
- **Listens to**  `hasProgress.OnProgressChanged`

#### [StoveBurnWarningUI](Assets/Scripts/UI/StoveBurnWarningUI.cs)

Shows a warning only when the stove is fried and progress toward burning reaches halfway.

- **Methods**  `Start`, `StoveCounter_OnProgressChanged`, `Show`, `Hide`
- **Inspector or data fields**  `stoveCounter`
- **Listens to**  `stoveCounter.OnProgressChanged`

### Audio and data assets

#### [SoundManager](Assets/Scripts/SoundManager.cs)

Maps pickup, drop, chopping, trash and delivery events to positional effects. Randomizes clips within a category. Provides footstep, warning and countdown helpers and effects volume control.

- **Methods**  `Awake`, `Start`, `TrashCounter_OnAnyObjectTrashed`, `BaseCounter_OnAnyObjectPlacedHere`, `Player_OnPickedSomething`, `CuttingCounter_OnAnyCut`, `DeliveryManager_OnRecipeFailed`, `DeliveryManager_OnRecipeSuccess`, `PlaySound`, `PlayFootStepsSound`, `PlayCountdownSound`, `PlayWarningSound`, `ChangeVolume`, `GetVolume`
- **Inspector or data fields**  `audioClipRefsSO`
- **Listens to**  `DeliveryManager.Instance.OnRecipeSuccess`, `DeliveryManager.Instance.OnRecipeFailed`, `CuttingCounter.OnAnyCut`, `Player.Instance.OnPickedSomething`, `BaseCounter.OnAnyObjectPlacedHere`, `TrashCounter.OnAnyObjectTrashed`

#### [MusicManager](Assets/Scripts/MusicManager.cs)

Applies a stored volume to its AudioSource with a default of 0.3. Changes in tenths and wraps to zero.

- **Methods**  `Awake`, `ChangeVolume`, `GetVolume`

#### [AudioClipRefsSO](Assets/Scripts/ScriptableObjects/AudioClipRefsSO.cs)

Groups related sound variants for selection by SoundManager. Ensure referenced arrays have playable clips.

- **Inspector or data fields**  `chop`, `deliveryFail`, `deliverySuccess`, `footStep`, `objectDrop`, `objectPickup`, `stoveSizzle`, `trash`, `warning`

#### [KitchenObjectSO](Assets/Scripts/ScriptableObjects/KitchenObjectSO.cs)

Defines the prefab, sprite and display name of a physical item. Asset identity links stations, recipes, plates and UI.

- **Inspector or data fields**  `Prefab`, `sprite`, `objectName`

#### [CuttingRecipeSO](Assets/Scripts/ScriptableObjects/CuttingRecipeSO.cs)

Maps one raw object to its sliced output and stores the required integer cut count.

- **Inspector or data fields**  `input`, `output`, `cuttingProgressMax`

#### [FryingRecipeSO](Assets/Scripts/ScriptableObjects/FryingRecipeSO.cs)

Maps uncooked meat to cooked meat and supplies the frying duration.

- **Inspector or data fields**  `input`, `output`, `fryingTimerMax`

#### [BurningRecipeSO](Assets/Scripts/ScriptableObjects/BurningRecipeSO.cs)

Maps cooked meat to burned meat and supplies the second timer duration.

- **Inspector or data fields**  `input`, `output`, `burningTimerMax`

#### [RecipeSO](Assets/Scripts/ScriptableObjects/RecipeSO.cs)

Describes one ticket through a display name and list of required object definitions.

- **Inspector or data fields**  `kitchenObjectSOList`, `recipeName`

#### [RecipeListSO](Assets/Scripts/ScriptableObjects/RecipeListSO.cs)

Supplies the pool used for random ticket selection. Creating a dish asset alone does not add it to this pool.

- **Inspector or data fields**  `recipeSOList`

### Development example

#### [MyCodeStyle](Assets/Scripts/MyCodingStyle.cs)

Illustrates naming conventions, encapsulation and a sample singleton. The file is MyCodingStyle.cs. Its sample arithmetic has no identified role in scoring or simulation.

- **Methods**  `Awake`, `DoSomething`

## Verification

### Findings to check first

- **Preferences are cleared.** GameInput.Awake calls PlayerPrefs.DeleteAll before checking for binding overrides. This wipes the project's saved keys, including volume preferences. Audio behavior on that load may depend on initialization order. Test with disposable preferences. A possible fix is to reserve deletion for an explicit reset action.
- **Pause and results have separate gates.** Player checks the game state before station actions. Pause changes time scale while leaving that state intact. Stove updates use delta time and have no explicit round-end condition. Check whether actions still fire while paused and whether food continues to burn after time expires.
- **A valid plate ingredient can invalidate every recipe.** Decide whether burned meat should be accepted. If the trap is deliberate, test whether players understand why the plate failed.
- **Debug logging.** KitchenGameManager logs the current state in Update. Review console noise during profiling.

### Play Mode checklist

These are suggested tests, with expected outcomes from source where known.

| Setup and action | Expected result or question |
|---|---|
| Wait on the tutorial, then press E once | Countdown plays, then a 200-second round begins |
| Face a board, stop moving and interact | Selection persists in the last input direction if in range |
| Cut each fresh input one action short, then finish | Cheese, tomato and cabbage convert on actions 3, 4 and 5 respectively |
| Leave a raw patty on a stove | Cooked near 5 s, warning near 8 s, burned near 11 s |
| Add identical slices twice, then try raw meat | Only the first slices are consumed |
| Leave orders and plates untouched for several cycles | Both stop at four. Taking a plate opens a stock slot |
| Serve each of the five dishes against its ticket in reverse ingredient order | Each adds one success. Only one matching ticket disappears |
| Submit an empty plate or extra ingredient with no matching ticket | Failure consumes the plate and preserves the queue and count |
| Pause while frying and press Interact | Timer should freeze. Record whether the item transfers |
| Change bindings and volume, return to menu and play again | Check for erased preferences and duplicated sound listeners |
| Let time expire after two successes | Results show 2. Verify navigation and stove behavior behind the overlay |

### Extending the project

For a new combination of existing ingredients, create a RecipeSO, set its name and unique ingredient references, then add it to the active RecipeListSO. Verify that the ticket fits the HUD and can be served in any order. Repeated copies of one ingredient conflict with plate uniqueness.

For a new ingredient, create its KitchenObjectSO, prefab and sprite. Wire a dispenser or conversion rule, configure the station recipe array, update the plate allowlist and model mapping, then add a dish. Test the entire chain from pickup to disposal and delivery. For timing adjustments, edit the relevant recipe asset or scene override and retest warnings and route feasibility.

## GDD prompt

Attach this guide to the model you want to use and paste the text below. A [standalone copy](KitchenChaos-GDD-Prompt.txt) is included.

Act as a senior game designer and Unity technical writer. Use the attached KitchenChaos-Guide.md as your primary reference. If the Unity project is also attached, cross-check the scene, prefab, input and ScriptableObject values against the guide. Produce a complete, portfolio-ready Game Design Document titled "Kitchen Chaos - Game Design Document" in Markdown. Write the actual document, including tables and diagrams, in one response.

Write for a reviewer who has never seen the game and a developer who needs to maintain it. Open with a one-page overview that explains the player's goal, controls, session length, key decisions and a sample order. Include a linked contents page. Keep the main text player-focused and put implementation detail in appendices.

Distinguish implemented behavior, design interpretation, unverified details and optional proposals. Cite relative project paths beside important rules. Prefer serialized scene and prefab settings over initializer defaults. Explain conflicts. Never claim playtesting or infer commercial plans, release platforms, multiplayer, story, progression, asset ownership or team roles without evidence.

Cover all of these areas in order.

1. High concept, genre, player experience, inferred audience and three design pillars. Tie each pillar to an observable mechanic and a measurable playtest question.
2. Session flow from menu through loading, tutorial, countdown, active play, pause, options and results. Include a Mermaid state diagram and distinguish scaled time from input handling.
3. Moment-to-moment loop, keyboard and controller matrix, movement, targeting, one-item carrying and contextual interactions. Show every station in a table with accepted inputs, actions, outputs, rejection behavior and feedback.
4. Reproduce the kitchen map with a legend. Explain station placement, travel costs, staging space and bottlenecks. Trace one Salad and one Beast Burger with exact steps and recovery from one mistake.
5. List all object types, preparation transformations, cut counts, stove state transitions, warning thresholds, plate permissions and five exact recipe sets. Include a Mermaid ingredient flow and a worked timing example. State assumptions about travel and input speed.
6. Explain order generation, stock limits, duplicates, queue matching, plate consumption, scoring and the end condition. Compare effort versus reward and identify strategies. Separate calculated values from measured results.
7. Describe HUD, menus, rebinding, accessibility, camera, visual feedback, animation and audio. Map player actions to cues. Mark visual details that require screenshots or Play Mode confirmation.
8. Include a technical appendix with engine and package versions, scene responsibilities, prefab and data relationships, event flow, persistence and a compact responsibility table for every class, interface and generated wrapper. Include a sequence diagram for one successful delivery.
9. Give a QA matrix with preconditions, actions and expected results. Cover all recipes, malformed plates, full queues, burning, pause, reload, preferences and game over. Flag implementation risks separately from proposed fixes.
10. Close with open questions and a clearly labeled optional roadmap. Rank proposals by player benefit, effort and testable acceptance criteria. Include a short list of screenshots to capture for a portfolio.

Check the final document against the attached guide for coverage and numerical consistency. If evidence is missing, mark it unknown and identify the file or playtest that could resolve it.
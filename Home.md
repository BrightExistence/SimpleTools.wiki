# SimpleTools

<table>
<tbody>
<tr>
<td><a href="#itemshell">ItemShell</a></td>
<td><a href="#rotation">Rotation</a></td>
</tr>
<tr>
<td><a href="#simpleitem">SimpleItem</a></td>
<td><a href="#dropitem">DropItem</a></td>
</tr>
<tr>
<td><a href="#light">Light</a></td>
<td><a href="#simplerecipe">SimpleRecipe</a></td>
</tr>
<tr>
<td><a href="#simpleresearchable">SimpleResearchable</a></td>
<td><a href="#unlock">Unlock</a></td>
</tr>
<tr>
<td><a href="#specifictexture">SpecificTexture</a></td>
<td><a href="#texturegroup">TextureGroup</a></td>
</tr>
<tr>
<td><a href="#texturepart">TexturePart</a></td>
<td><a href="#utilityfunctions">UtilityFunctions</a></td>
</tr>
<tr>
<td><a href="#variables">Variables</a></td>
</tr>
</tbody>
</table>


## ItemShell

Represents an InventoryItem object without relying on the Variables.itemsMaster to be ready. It's use prevents exceptions.

### Constructor(asThis, amount)



| Name | Description |
| ---- | ----------- |
| asThis | *BrightExistence.SimpleTools.SimpleItem*<br>A SimpleItem object. |
| amount | *System.Int32*<br>Amount of item. |

### Constructor(Key, amount)



| Name | Description |
| ---- | ----------- |
| Key | *System.String*<br>String item key, ex: "planks" |
| amount | *System.Int32*<br>Amount of item. |

### asSimpleItem

Use when this shell represents an Item which is a SimpleItem object rather than a string key.

### intAmount

The amount of the item this shell is representing.

### strItemkey

The item's key in string format. ex: "planks"


## Rotation

Describes the degrees counter-clockwise of an image.

### counter180d

The texture image rotated 180 degrees counter-clockwise.

### counter270d

The texture image rotated 270 degrees counter-clockwise.

### counter90d

The texture image rotated 90 degrees counter-clockwise.

### zero

The texture image face-up like you would look at it without craning your neck.


## SimpleItem

A helper class representing an Item. Self-registering.

### Constructor(strNAMESPACE, strName, blnDropsSelf)

Constructor

| Name | Description |
| ---- | ----------- |
| strNAMESPACE | *System.String*<br>Namespace of mod. Ex: DeveloperHandle.ModName Will be used as a prefix to generate item IDs. |
| strName | *System.String*<br>Name of item excluding any prefixes. Ex: MyItem NOT DeveloperHandle.ModName.MyItem |
| blnDropsSelf | *System.Boolean*<br>Set to true if this item should be automatically configured to drop itself when removed from the world. |

### bottomTexture

Internal variable for storing bottom texture ID.

### debug

Set to true to have generated items for rotatable types to expose their type in-game.

### destructionTime

The amount of time the user must hold down the left mouse button to remove a block of this item.


## DropItem

Helper class used in building ItemTypeRaw JSONs

### Constructor(strType, intAmount, fltChance)



| Name | Description |
| ---- | ----------- |
| strType | *System.String*<br>String item key of the item to be dropped. |
| intAmount | *System.Int32*<br>Number of items to be dropped. |
| fltChance | *System.Single*<br>The chance that this drop will occur when the block is removed from the world, from zero to one. |

### Constructor(strType, intAmount)



| Name | Description |
| ---- | ----------- |
| strType | *System.String*<br>String item key of the item to be dropped. |
| intAmount | *System.Int32*<br>Number of items to be dropped. |

### Constructor(strType)



| Name | Description |
| ---- | ----------- |
| strType | *System.String*<br>String item key of the item to be dropped. |

### amount

Number of items to be dropped.

### asJSONNode

Returns this item in JSON format.

#### Returns

A JSONNode object corresponding to an item's "description" property on the server.

### chance

The chance that this drop will occur when the block is removed from the world, from zero to one.

### type

String item key of the item to be dropped.

### BrightExistence.SimpleTools.SimpleItem.Drops

A list of DropItem objects describing what types are added to inventory when a block of this type is removed, and by what chance.

### BrightExistence.SimpleTools.SimpleItem.dropsSelf

Set to false to remove this item automatically adding itself as a drop.

### BrightExistence.SimpleTools.SimpleItem.enabled

Set to false if you do NOT want this item, and any SimpleRecipe/SimpleResearch objects which know about and depend upon it, registered.

### BrightExistence.SimpleTools.SimpleItem.grpSideBottom

The texture that will be displayed on the bottom (y-) side of the block as a (rotation-compatible) texture group.

### BrightExistence.SimpleTools.SimpleItem.grpSideTop

The texture that will be displayed on the top (y+) side of the block as a (rotation-compatible) texture group.

### BrightExistence.SimpleTools.SimpleItem.Icon

Path to icon .png file Ex: gamedata/textures/icons/vanillaIconName.png or getLocalIcon("myIconFile.png")

### BrightExistence.SimpleTools.SimpleItem.ID

The ID, or name of this item as it will be stored in the server database.

### BrightExistence.SimpleTools.SimpleItem.isCrate

If true, the registerAsCrate method will register this item as a crate (a type of tracked block) when called during the proper callback.

### BrightExistence.SimpleTools.SimpleItem.isDestructible

When a player attempts to remove the block, is it actually removed?

### BrightExistence.SimpleTools.SimpleItem.isFertile

Will things grow on it?

### BrightExistence.SimpleTools.SimpleItem.isPlaceable

Can the item be placed in the world; is it a block?

### BrightExistence.SimpleTools.SimpleItem.isRotatable

Set to true to set this item to register itself as rotatable, and generate all necessary subtypes.

### BrightExistence.SimpleTools.SimpleItem.isSolid

Is it a solid block, or can players and NPCs walk through it?

### BrightExistence.SimpleTools.SimpleItem.itemAsJSON(thisItemJSON)

Returns this item's properties as a JSONNode.

| Name | Description |
| ---- | ----------- |
| thisItemJSON | *Pipliz.JSON.JSONNode*<br>Optional. If provided overwrites the values in provided JSONNode with this object's values and returns provided JSON. |

#### Returns

A JSONNode object containing original data (if provided by thisItemJSON parameter) overwritten by this item's data.

### BrightExistence.SimpleTools.SimpleItem.itrThisItem

Internal variable used to hold an ItemTypeServer.ItemTypeRaw representation of this item.


## Light

Used to store data on what, if any, light the block should emit.

### asJSONNode

This object in JSON format.

#### Returns

A JSONNode containing this data.

### BrightExistence.SimpleTools.SimpleItem.lightSource

Used to make the block glow by using a SimpleItem.Light object.

### BrightExistence.SimpleTools.SimpleItem.maskItem

Replaces an item of this key in the server's item database.

### BrightExistence.SimpleTools.SimpleItem.mesh

The location of a file that is the mesh for this item. If omitted, the item will be a perfect cube.

### BrightExistence.SimpleTools.SimpleItem.meshXM

The mesh file this item should use when rotated 180 degrees counter-clockwise.

### BrightExistence.SimpleTools.SimpleItem.meshZM

The mesh file this item should use when rotated 270 degrees counter-clockwise.

### BrightExistence.SimpleTools.SimpleItem.meshZP

The mesh file this item should use when rotated 90 degrees counter-clockwise.

### BrightExistence.SimpleTools.SimpleItem.minerIsMineable

Can it be mined by NPCs

### BrightExistence.SimpleTools.SimpleItem.minerMiningTime

How quickly do NPCs mine it, if they're allowed to?

### BrightExistence.SimpleTools.SimpleItem.Name

Name of Item, excluding prefix. Ex: myItem instead of myHandle.myMod.myItem

### BrightExistence.SimpleTools.SimpleItem.NAMESPACE

Stores the mod's namespace.

### BrightExistence.SimpleTools.SimpleItem.onPlaceAudio

The name of an audio asset which will be played when a block of this item is placed.

### BrightExistence.SimpleTools.SimpleItem.onRemoveAudio

The name of an audio asset which will be played when a block of this item is removed.

### BrightExistence.SimpleTools.SimpleItem.overwrite

True to overwrite an existing item by the same ID if it is found, is ignored if masking is used.

### BrightExistence.SimpleTools.SimpleItem.parentType

Specify a parent type.

### BrightExistence.SimpleTools.SimpleItem.registerAsCrate

Registers this block as a crate if the isCrate property is set to true. Should be called during the AfterItemTypesDefined callback.

### BrightExistence.SimpleTools.SimpleItem.registerItem(items)

Registers this item in the server's database of items.Should be called during the afterAddingBaseTypes callback.

| Name | Description |
| ---- | ----------- |
| items | *System.Collections.Generic.Dictionary{System.String,ItemTypesServer.ItemTypeRaw}*<br>The server's item database (a Dictionary object). Will be passed to the afterAddingBaseTypes callback method. |

### BrightExistence.SimpleTools.SimpleItem.registerJob\`\`1

Associates a job class to this block.

#### Type Parameters

- T - A class which describes the job being associated with the block, must impliment ITrackableBlock, IBlockJobBase, INPCTypeDefiner, and have a default constructor. Should be called during the AfterDefiningNPCTypes callback.

### BrightExistence.SimpleTools.SimpleItem.Rotate(items)

Populates and registers rotated types. Called by registerItem().

| Name | Description |
| ---- | ----------- |
| items | *System.Collections.Generic.Dictionary{System.String,ItemTypesServer.ItemTypeRaw}*<br>The server's item database (a Dictionary object). Will be passed to the afterAddingBaseTypes callback method. |

### BrightExistence.SimpleTools.SimpleItem.sideAll

The name of the texture that will be displayed on all sides of the block unless otherwise specified.

### BrightExistence.SimpleTools.SimpleItem.sideBack

The name of the texture which will be displayed on the back (x-) side of the block only.

### BrightExistence.SimpleTools.SimpleItem.sideBottom

The ID of a texture that will be displayed on the bottom (y-) side of the block as a (NOT rotation-compatible) texture group.

### BrightExistence.SimpleTools.SimpleItem.sideFront

The name of the texture which will be displayed on the front (x+) side of the block only.

### BrightExistence.SimpleTools.SimpleItem.sideLeft

The name of the texture which will be displayed on the left (z-) side of the block only.

### BrightExistence.SimpleTools.SimpleItem.sideRight

The name of the texture which will be displayed on the right (z+) side of the block only.

### BrightExistence.SimpleTools.SimpleItem.sideTop

The ID of a texture that will be displayed on the top (y+) side of the block as a (NOT rotation-compatible) texture group.

### BrightExistence.SimpleTools.SimpleItem.thisItemRaw

Generates an ItemTypesServer.ItemTypeRaw object using this object's properties.

### BrightExistence.SimpleTools.SimpleItem.topTexture

Internal variable for holding top texture ID.

### BrightExistence.SimpleTools.SimpleItem.XM

This items X- (rotated 180) variant.

### BrightExistence.SimpleTools.SimpleItem.XP

This items X+ (default) variant.

### BrightExistence.SimpleTools.SimpleItem.ZM

This items Z- (rotated 270) variant.

### BrightExistence.SimpleTools.SimpleItem.ZP

This items Z+ (rotated 90) variant.


## SimpleRecipe

A class to make recipe creation simple.

### Constructor(Item, strLimitType)

Constructor

| Name | Description |
| ---- | ----------- |
| Item | *BrightExistence.SimpleTools.SimpleItem*<br>A SimpleItem object holding a type which is the intended result of this recipe. |
| strLimitType | *System.String*<br>The limitType, a.k.a. NPCTypeKey is essentially a group of recipes associated with a block and an NPC. Ex: pipliz.crafter |

### Constructor(strName, strNAMESPACE, strLimitType)

Constructor

| Name | Description |
| ---- | ----------- |
| strName | *System.String*<br>Name of recipe excluding any prefixes. Ex: myRecipe NOT myHandle.myMod.myRecipe |
| strNAMESPACE | *System.String*<br>This mod's namespace. |
| strLimitType | *System.String*<br>The limitType, a.k.a. NPCTypeKey is essentially a group of recipes associated with a block and an NPC. Ex: pipliz.crafter |

### addRecipeToLimitType

Does all the work of adding this recipe to the server's database. Should be called in the AfterItemTypesDefined callback.

### addRequirement(requiredItem, amount)

Adds an item required by this recipe using a valid SimpleItem reference.

| Name | Description |
| ---- | ----------- |
| requiredItem | *BrightExistence.SimpleTools.SimpleItem*<br>Instantiated SimpleItem object. |
| amount | *System.Int32*<br>Number of items required. |

### addRequirement(itemKey, amount)

Adds an item required by this recipe using a string key.

| Name | Description |
| ---- | ----------- |
| itemKey | *System.String*<br>a valid (string) item key |
| amount | *System.Int32*<br>number of specified item that is required |

### addResult(resultItem, amount)

Adds an item which the player will gain when this recipe is crafted.

| Name | Description |
| ---- | ----------- |
| resultItem | *BrightExistence.SimpleTools.SimpleItem*<br>SimpleItem object holding the item to be added as a result. |
| amount | *System.Int32*<br>Number of items required. |

### addResult(itemKey, amount)

Adds an item that results from this recipe by a string key.

| Name | Description |
| ---- | ----------- |
| itemKey | *System.String*<br>a valid (string) item key |
| amount | *System.Int32*<br>number of specified item that results |

### defaultLimit

The default limit at which an NPC will stop crafting this recipe.

### defaultPriority

The default priority of this recipe vs other recipes of the same limitType when crafted by an NPC.

### enabled

Set to false if you want this recipe, and SimpleResearchable items that know about and depend upon it, to NOT be registered.

### fullName

Automatically generated recipe key with limit type prefix. Ex: 'recipeLimit.myRecipe'. To get the player crafted recipe key, use "player." + Name

### isOptional

True if this recipe must be researched to be available, otherwise false.

### limitType

The limitType, a.k.a. NPCTypeKey is essentially a group of recipes associated with a block and an NPC. Ex: pipliz.crafter

### Name

Name of Recipe, excluding prefixs. Ex: myRecipe instead of myHandle.myMod.myRecipe

### NAMESPACE

Local copy of mod NAMESPACE.

### realRequirements

An InventoryItem list containing the items necessary to complete this recipe.

### realResults

An InventoryItem list containing the items the user recieves when this recipe is completed. May be ignored if the constructor which takes a SimpleItem object is used.

### Replaces

Names what recipes, if any, this recipe is intended to replace. The named recipes will be deleted from the server's database before this recipe is added. Use when replacing vanilla recipes.

### Requirements

Items references are added in the form of shells so they can be evaluated at the right time into actual InventoryItem objects.

### Results

Items references are added in the form of shells so they can be evaluated at the right time into actual InventoryItem objects.

### userCraftable

Set to true if you want addRecipeToLimitType() to create a copy of this recipe and add it to the list of recipes the players themselves can craft.


## SimpleResearchable

Custom IReasearchable Implimentation which handles custom research as well as replacement of vanilla research.

### Constructor(strName, strNAMESPACE)

Constructor

| Name | Description |
| ---- | ----------- |
| strName | *System.String*<br>Name of research excluding prefixes. Ex: MyResearch NOT MyHandle.MyMod.MyResearch |
| strNAMESPACE | *System.String*<br>Prefix of research. Ex: 'MyHandle.MyMod'. Will use mod namespace if not provided. |

### addRequirement(requiredItem, amount)

Add an item required for each research 'crafting' cycle.

| Name | Description |
| ---- | ----------- |
| requiredItem | *BrightExistence.SimpleTools.SimpleItem*<br>Valid item as SimpleItem. |
| amount | *System.Int32*<br>Number of item required. |

### addRequirement(itemKey, amount)

Add an item required for each research 'crafting' cycle.

| Name | Description |
| ---- | ----------- |
| itemKey | *System.String*<br>Valid item key as string. |
| amount | *System.Int32*<br>Number of item required. |

### Dependencies

String list of other research id's which must be completed first.

### enabled

Set to false in order to disable auto-registration of this Research.

### GetDependencies

Research which must be completed before this one becomes available.

#### Returns

This research's dependencies as string list.

### GetIcon

This research's icon path. Used by ScienceManager.

#### Returns

This research's icon path as string.

### GetKey

This research's identifying key. Used by ScienceManager.

#### Returns

This research's identifying key as string.

### GetResearchIterationCount

Number of times this recipe must be 'crafted' to be completed. Used by ScienceManager.

#### Returns

This research's dependencies as string list.

### GetScienceRequirements

This research's requirements. Used by ScienceManager.

#### Returns

This research's requirements as InventoryItem list. Populated by the Register() method.

### Icon

Path to the icon file.

### IterationCount

How many times must the recipe be 'crafted' to be completed.

### IterationRequirements

List of ItemShell objects which must be turned into InventoryItems by the Register() method.

### Name

Name of researchable omitting prefixes. ex: 'MyItem' NOT 'MyHandle.MyMod.MyItem'

### NAMESPACE

Internal storage of constructor provided mod namespace.

### OnResearchComplete(manager, reason)

Called when this researchable is completed by a player.

| Name | Description |
| ---- | ----------- |
| manager | *Server.Science.ScienceManagerPlayer*<br>Player's individual science manager. |
| reason | *Server.Science.EResearchCompletionReason*<br>Will equal EResearchCompletionReason.ProgressCompleted when this research is completed by a player. |

### Register

Registers this research with the server.

### Replaces

Specifies a string key of a vanilla research which should be removed and replaced with this one if it exists.

### Requirements

Internal list of InventoryItem objects required. Populated in the Register() method.


## Unlock

Utility class for describing what recipes this research unlocks when it is completed.

### Constructor(unlockMe)



| Name | Description |
| ---- | ----------- |
| unlockMe | *BrightExistence.SimpleTools.SimpleRecipe*<br>A SimpleRecipe object from which to build data. |

### Constructor(strRecipeName, strLimitType)

Constructor

| Name | Description |
| ---- | ----------- |
| strRecipeName | *System.String*<br>Name of recipe excluding prefix. Ex: TargetedRecipe NOT Handle.LimitType.TargetedRecipe OR Player.TargetedRecipe |
| strLimitType | *System.String*<br>The limit type to which the recipe was added by SimpleRecipe. My be left null. |

### enabled

Set to false to disable auto registration for any recipes which are generated by a SimpleRecipe object which is passed this object.

### limitType

Limit type to which recipe would have been added by SimpleRecipe.

### NPCCrafted

Generated by constructor. A recipe key as it would have been added to a specified limit type by SimpleRecipe. May be null.

### PlayerCrafted

Generated by constructor. A recipe key as it would have been added to a player's crafting recipes by SimpleItem. May be null.

### recipeName

Recipe name excluding prefix. Ex: SpecifiedRecipe NOT Handle.LimitType.Recipe

### BrightExistence.SimpleTools.SimpleResearchable.Unlocks

List of Unlock objects describing specific recipies which will be enable automatically when this researchable is completed in-game.


## SpecificTexture

A class for making texture creation easy.

### Constructor(strName, strNAMESPACE)



| Name | Description |
| ---- | ----------- |
| strName | *System.String*<br>Texture name (no spaces). |
| strNAMESPACE | *System.String*<br>Mod namespace. |

### AlbedoPath

The texture's albedo image.

### asTextureMapping

Returns this item as a ItemTypeServer.TextureMapping struct. (Note this will strip name, ID, and namespace properties.)

#### Returns

ItemTypeServer.TextureMapping struct

### EmissivePath

The texture's emissive image.

### HeightPath

The texture's height image.

### ID

The string by which this texture group be referenced.

### Name

Name of texture excluding prefix. Ex: MyTextureTop NOT MyHandle.MyMod.MyTextureTop

### NAMESPACE

Name of texture including prefix Ex: MyHandle.MyMod.MyTextureTop NOT MyTextureTop

### NormalPath

The texture's 'normal' image. (Not to be confused with the normally used 'albedo'.)

### registerTexture

Registers this texture in the server database. Should be called during the afterSelectedWorld callback method.


## TextureGroup

Front-end for built-in ItemTypesServer.TextureMapping class to enable auto-registration.

### Constructor(strName, strNAMESPACE)



| Name | Description |
| ---- | ----------- |
| strName | *System.String*<br>Name of texture, excluding any prefixes. Ex: myTexture NOT myHandle.myMod.myTexture |
| strNAMESPACE | *System.String*<br>Prefix used to generate ID. Ex: myHandle.myMod |

### counter180d

The texture files rotated 270 degrees counter-clockwise.

### counter270d

The texture files rotated 180 degrees counter-clockwise.

### counter90d

The texture files rotated 90 degrees counter-clockwise.

### Default

The non-rotated (default) texture files.

### getTexture(facing)

Automates specific texture retrieval, accounting for null entries.

| Name | Description |
| ---- | ----------- |
| facing | *BrightExistence.SimpleTools.Rotation*<br>Orientation of desired texture. |

#### Returns

Returns the specified specific texture, or the default texture if the specified texture is null.

### Name

Name of texture, excluding any prefixes. Ex: myTexture NOT myHandle.myMod.myTexture

### NAMESPACE

Prefix used to generate ID. Ex: myHandle.myMod

### registerGroup

Registers this texture in the server database. Should be called during the afterSelectedWorld callback method.

### setRotatedTexture(whenRotated, part, path)

Automates setting specific textures, preventing accidental reference exceptions.

| Name | Description |
| ---- | ----------- |
| whenRotated | *BrightExistence.SimpleTools.Rotation*<br>Orientation of desired texture. |
| part | *BrightExistence.SimpleTools.TexturePart*<br>Which part of that texture is being set. |
| path | *System.String*<br>Path to physical texture file. |


## TexturePart

Describes the part of a texture desired.

### albedo

The albedo is the most (and only) required type of any texture. It usually consists of an image that is like a camera's snapshot of the texture in average and even lighting conditions.

### emissive

Can be used to make the texture appear to emit light, without actually creating a light source.

### height

Can be used to make the texture appear three-dimensional.

### normal

[The author does not know what this does.]


## UtilityFunctions

A set of utility functions for getting file paths.

### AddRecursive(gameJson, modNode)

Given the game's loaded localization JSON, and a keyvaluepair containing a JSONNode and its key, recursively adds that JSONNode's contents and its children's contents to the server's loaded localization JSON.

| Name | Description |
| ---- | ----------- |
| gameJson | *Pipliz.JSON.JSONNode*<br>The server's loaded localization JSON. |
| modNode | *System.Collections.Generic.KeyValuePair{System.String,Pipliz.JSON.JSONNode}*<br>A JSONNode object containing data to be added to the server's JSON. |

### albedoPath(textureName, NAMESPACE)

Relative path to an albedo texture file based on the string NAMESPACE.

| Name | Description |
| ---- | ----------- |
| textureName | *System.String*<br>Filename of an albedo texture file. |
| NAMESPACE | *System.String*<br>Namespace of mod, assumed to correspond to the directory the mod is in. |

#### Returns

A completed relative path to the icon file.

### emissivepath(textureName, NAMESPACE)

Relative path to an emissive texture file based on the string NAMESPACE.

| Name | Description |
| ---- | ----------- |
| textureName | *System.String*<br>Filename of an emissive texture file. |
| NAMESPACE | *System.String*<br>Namespace of mod, assumed to correspond to the directory the mod is in. |

#### Returns

A completed relative path to the icon file.

### heightpath(textureName, NAMESPACE)

Relative path to a height texture file based on the string NAMESPACE.

| Name | Description |
| ---- | ----------- |
| textureName | *System.String*<br>Filename of a height texture file. |
| NAMESPACE | *System.String*<br>Namespace of mod, assumed to correspond to the directory the mod is in. |

#### Returns

A completed relative path to the icon file.

### iconPath(iconName, NAMESPACE)

Relative path to icon files based on the string NAMESPACE.

| Name | Description |
| ---- | ----------- |
| iconName | *System.String*<br>Filename of icon file. |
| NAMESPACE | *System.String*<br>Namespace of mod, assumed to correspond to the directory the mod is in. |

#### Returns

A completed relative path to the icon file.

### loadLocalizationFiles

Automatically searches for and loads any localization files in the mod's directory. Pay attention to proper directory structure or localization will not be loaded correctly. For example the en-US localization file should be located in a '[moddirectory]/localization/en-US' folder. Should be called during callback: [ModLoader.ModCallback(ModLoader.EModCallbackType.AfterWorldLoad, NAMESPACE == null ? "" : NAMESPACE + ".AfterWorldLoad")] [ModLoader.ModCallbackDependsOn("pipliz.server.localization.waitforloading")] [ModLoader.ModCallbackProvidesFor("pipliz.server.localization.convert")]

### Localize(locName, locFilename, jsonFromMod)



| Name | Description |
| ---- | ----------- |
| locName | *System.String*<br>The name of the directory in which the localization file is located, ex: 'en-US' |
| locFilename | *System.String*<br>The name of the file itself. |
| jsonFromMod | *Pipliz.JSON.JSONNode*<br>The file's contents as a JSONNode. |

### normalpath(textureName, NAMESPACE)

Relative path to a 'normal' texture file based on the string NAMESPACE.

| Name | Description |
| ---- | ----------- |
| textureName | *System.String*<br>Filename of a 'normal' texture file. |
| NAMESPACE | *System.String*<br>Namespace of mod, assumed to correspond to the directory the mod is in. |

#### Returns

A completed relative path to the icon file.

### OnAssemblyLoaded(path)

OnAssemblyLoaded callback entrypoint. Used for mod configuration / setup.

| Name | Description |
| ---- | ----------- |
| path | *System.String*<br>The starting point of mod file structure. |

### recipesAndInventoryBlocks

Registers all SimpleRecipe objects, as well as registering inventory type items as such. Should be called within: [ModLoader.ModCallback(ModLoader.EModCallbackType.AfterItemTypesDefined, NAMESPACE == null ? "" : NAMESPACE + ".AfterItemTypesDefined")]

### registerItems(items)

Registers all SimpleItem objects. Should be called within the callback: [ModLoader.ModCallback(ModLoader.EModCallbackType.AfterAddingBaseTypes, NAMESPACE == null ? "" : NAMESPACE + ".afterAddingBaseTypes")]

| Name | Description |
| ---- | ----------- |
| items | *System.Collections.Generic.Dictionary{System.String,ItemTypesServer.ItemTypeRaw}*<br>Server's master list of items. |

### registerJobs

NOT YET IMPLIMENTED. DO NOT USE.

### registerResearchables

Registers SimpleResearchable objects. Should be called during callback: [ModLoader.ModCallback(ModLoader.EModCallbackType.OnAddResearchables, NAMESPACE == null ? "" : NAMESPACE + ".OnAddResearchables")]

### registerTextures

Registers all SimpleTexture objects. Should be called within the callback: [ModLoader.ModCallback(ModLoader.EModCallbackType.AfterSelectedWorld, NAMESPACE + ".afterSelectedWorld"), ModLoader.ModCallbackProvidesFor("pipliz.server.registertexturemappingtextures")]

### tryRemoveItem(itemName, NAMESPACE)

Attempts to remove an item from the server's database.

| Name | Description |
| ---- | ----------- |
| itemName | *System.String*<br>string: Item's Key. |
| NAMESPACE | *System.String*<br>The mod's namespace. |

#### Returns

True if item was removed. False if it was not for any reason.

### tryRemoveRecipe(recName, NAMESPACE)

Attempts to remove an existing recipe from the server's database.

| Name | Description |
| ---- | ----------- |
| recName | *System.String*<br>Name of recipe. |
| NAMESPACE | *System.String*<br>This mod's namespace. |

#### Returns

True if recipe was removed, False if recipe was not found or removal was not successful.


## Variables

Stores internal variables of SimpleTools

### Items

The list of SimpleItem objects which will automatically be registered by the routines in class 'main.' SimpleItem objects are automatically added to this list in their constructors.

### itemsMaster

Stores a reference to the server's dictionary of raw item types.

### modDirectory

Stores a reference to the mod's directory.

### Recipes

The list of SimpleRecipe objects which will automatically be registered by the routines in class 'main.' SimpleRecipe objects are automatically added to this list in their constructors.

### Researchables

The list of SimpleResearchable objects which will automatically be registered by the routines in class 'main.' SimpleResearchable objects are automatically added to this list in their constructors.

### SpecificTextures

The list of SpecificTexture objects which will automatically be registered by the routines in class 'main.' SpecificTexture objects are automatically added to this list in their constructors.

### toolkitVersion

The version of the toolkit being used.

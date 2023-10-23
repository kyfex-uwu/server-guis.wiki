There are 2 steps to using a custom GUI: creating them and opening them.

## Creating

To create a GUI, you need to first create a template as follows:

`new InvGUI.Template<T>(ScreenHandlerType<?> guiType, Text screenTitle, InvGUIItem[] items)`

where `guiType` is the type of your screen (`GENERIC_9X3`, `HOPPER`, etc) and `T` is the type of the argument the InvGUI can take.

Additionally, there are a bunch of events you can define: for example, if you wanted to do something when the player types on the anvil text box, you can call `.onAnvilType(AnvilTypeConsumer<T> consumer)` on this template, where `consumer` is a lambda that runs when the player types in an anvil. Each event follows this format: it takes a lambda to be run, and returns `this` (for chaining.) There is a special event `.toBuild(Builder<T> builder)`, which is called whenever this template is built. The `builder` lambda takes in this template (among other things) and should return a new InvGUI, depending on the template.

<br>

The `InvGUI.Template<T>` constructor makes a template for any time the GUI is opened later. When calling `template.build(ServerPlayerEntity player, T argument)`, it will be opened with the type, title, and items of the template (processed first by the builder function). For example, there could be a template with type `ScreenHandlerType.CRAFTING`, title "Ender Crafting", and items {`ENDER_PEARL`, `AIR`, `CHORUS_FRUIT`, `END_STONE`} (they would really be InvGUIItems, but pretend) and when you open it, it would open a crafting table screen with title "Ender Crafting" and end-related items in the first, third, and fourth slots.

A nice helper function for generating the array is the `InvGUIItem.decode(String map, InvGUIItem.InvGUIEntry... itemKeys)` function: it takes in a string that is a "map" of the resulting inventory, and returns an array of InvGUIItems made form that map. Any character in the map that doesn't have an entry will just be an empty InvGUIItem (air), and if the string is too short any remaining slots will also be an empty InvGUIItem. You can declare a new entry with `new InvGUIItem.InvGUIEntry(char key, InvGUIItem item)`, or any of the other constructors [detailed here.](coming soon)

## Opening

Opening a GUI is incredibly simple. There's just 2 steps:

1. Build the GUI.

`GUI_TEMPLATE.build(player, argument)` (where player is the ServerPlayerEntity that will view the GUI, and argument is the argument.)

2. Open the GUI.

`GUI_TEMPLATE.build(player, argument).open(player)` (again, player is the ServerPlayerEntity that will view the GUI)

And you're done! If that's too many steps, you can shrink it down to 1: `GUI_TEMPLATE.buildAndOpen(player, argument)` will merge both steps.

## Refreshing the GUI

If any of your InvGUIItems change their display while a GUI is open, you need to use `thisInv.getHandler().refresh()` where `thisInv` is the current InvGUI. Using this function goes through all the items, and if their display has changed, the server updates that change to the client.

## Utilities

Some nice utility InvGUIItems/related functions:
- `ServerGUIs.IMMOVABLE`: a black stained glass pane that does nothing
- `ServerGUIs.EMPTY`: air that does nothing
- `ServerGUIs.nothingClick()`: returns a ClickFunction that does nothing, if you don't need your click function to do anything
- `ServerGUIs.getPlayerHead(int i1, int i2, int i3, int i4, String textureString)`: returns an itemstack that is a player head. If you have a `/give` command that gives you the head you want, you can take the necessary info from it like this:
  - Take your give command (`/give @p minecraft:player_head{SkullOwner:{Id:[I;361859053,-236631269,-2091906111,939133844],Properties:{textures:[{Value:"eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYThiNTBmY2U0MzhlNDJjMGIyODc4OGRmMjc3NzdlNTdjOTM5NmQzZmExOTVhMTIwZWM2MjM3Y2ZjNTA5MTk3NiJ9fX0="}]}}}`) and find the `Id` component. (`Id:[I;361859053,-236631269,-2091906111,939133844]`) Take the 4 numbers from inside here, and use them as `i1`, i2`, i3`, and `i4`. Finally, take the `Value` component (`Value:"eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYThiNTBmY2U0MzhlNDJjMGIyODc4OGRmMjc3NzdlNTdjOTM5NmQzZmExOTVhMTIwZWM2MjM3Y2ZjNTA5MTk3NiJ9fX0="`) and use the string as `textureString`.
- `ServerGUIs.getPlayerHead(String playerName)`: returns the player head of the specified player as an item.

## FAQs

- no one has asked any questions yet uwu

If you have any other questions on how to use an InvGUI, don't hesitate to [open a discussion!](https://github.com/kyfex-uwu/server-guis/discussions/new?category=q-a)
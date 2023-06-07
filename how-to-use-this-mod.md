There are 2 steps to using a custom GUI: creating them and opening them.

## Creating

To create a GUI, you need to first create a template as follows:

`new InvGUI.Template<T>(ScreenHandlerType<?> guiType, Text screenTitle, InvGUIItem[] items, CloseConsumer<T> onClose, InvGUI.Builder<T> builderFunc)`

where `guiType` is any ScreenHandlerType (`GENERIC_9X3`, `HOPPER`, etc), `onClose` is a lambda that runs when the GUI closes: `(ServerPlayerEntity player, InvGUI<?> thisInv, T argument) -> void`, the `builderFunc` is a lambda that runs to "build" the GUI: `(ServerPlayerEntity player, InvGUI.Template template, T optionalArgument) -> InvGUI guiToDisplay`, and `T` is the type of the argument the InvGUI can take.

<br>

...okay that was a lot. What does it mean?

First, the `InvGUI.Template<T>` constructor is, well, a template for any time the GUI is opened later. When calling `template.build(ServerPlayerEntity player, T argument)`, it will be opened with the type, title, and items of the template (processed first by the builder function). For example, there could be a template with type `ScreenHandlerType.CRAFTING`, title "Ender Crafting", and items {`ENDER_PEARL`, `AIR`, `CHORUS_FRUIT`, `END_STONE`} (they would really be InvGUIItems, but pretend) and when you open it, it would open a crafting table screen with title "Ender Crafting" and end-related items in the first, third, and fourth slots.

Quick note: due to Java stuff that I don't understand, declaring an InvGUI that opens other GUIs is a little tricky. A way that works for me is to first declare all public InvGUI.Template<T> objects that will be used, but not initialize them. (ex: `public static InvGUI.Template<Block> buildingGui;`) Then separately, initialize the InvGUIs in a static block (or not static, if you didn't define them as static) and you should be able to reference any InvGUI from inside the definition. (if any of this doesnt make sense pls tell me and i will fix it)

The `builderFunc` is for when most of a GUI is dynamically generated: think a shop or a map. The builder takes in the template, and returns an appropriate InvGUI. The builder function also takes a parameter, which is passed in whenever this GUI is built as well. If you don't need the parameter. you can use InvGUI.defaultBuilder() instead, which ignores the parameter.

The `onClose` function runs whenever the GUI closes. (imma be honest i have tested this like 0 but i will test it more before the next release)

A nice helper function for generating the array is the `InvGUIItem.decode(String map, InvGUIItem.InvGUIEntry... itemKeys)` function: it takes in a string that is a "map" of the resulting inventory, and returns an array of InvGUIItems made form that map. Any character in the map that doesn't have an entry will just be InvGUIItem.EMPTY (air). You can declare a new entry with `new InvGUIItem.InvGUIEntry(char key, InvGUIItem item)` or `new InvGUIItem.InvGUIEntry(char key, Supplier<InvGUIItem> item)`. For items that will never change, use the first constructor (for buttons or the IMMOVABLE item), and for items that could change while the GUI is open (like the RemovableInvGUIItem or a counter) use the second.

An example for all of this:

<details>
  <summary>Code example</summary>

```java
public static InvGUI.Template<Void> FRIENDS_LIST = new InvGUI.Template<Void>(
	ScreenHandlerType.GENERIC_9X5,
	Text.of("Friends List"),
	InvGUIItem.decode(
		"#########"+
		"#   #   #"+
		"#   #   #"+
		"####p####"+
		"#<#(#)#>#",
		new InvGUIItem.InvGUIEntry('#', InvGUIItem.IMMOVABLE),
		new InvGUIItem.InvGUIEntry('<',
		new InvGUIItem(Blocks.RED_STAINED_GLASS, Text.of("First"),
		(slotIndex, button, actionType, player, thisInv, voidArgument)->{
			pageNumber=1;
			FRIENDS_LIST.buildAndOpen(player, null);
		})),
		new InvGUIItem.InvGUIEntry('(',
			new InvGUIItem(...)),
		new InvGUIItem.InvGUIEntry('>',
			new InvGUIItem(...)),
		new InvGUIItem.InvGUIEntry(')',
			new InvGUIItem(...)),
		new InvGUIItem.InvGUIEntry('p',
			new RenderedInvGUIItem<Void>((player, voidArg)->{
				var toReturn = new ItemStack(Blocks.DIAMOND_BLOCK);
				toReturn.setCount(pageNumber);
				toReturn.setCustomName(Text.of("Page "+pageNumber));
				return toReturn;
			}, ServerGUIs.nothingClick()))
	),
	ServerGUIs.nothingClose(),
	(PlayerEntity player, InvGUI.Template<Void> template, Void argument)->{
		InvGUIItem[] items = template.items.clone();
		int[] map = {10,11,12,19,20,21,14,15,16,23,24,25};

		String[] friends = getPlayerFriends(player);
		for(int i=0;i<Math.min(12,friends.length);i++){
			items[map[i]] = new InvGUIItem(Items.REDSTONE_BLOCK, Text.of(friends[i]));
		}
					
		return new InvGUI<Void>(template.type, Text.of("Friends"), items);
	});
```
</details>

We'll get back to InvGUIItems a little later, but now it's time for

## Opening

Opening a GUI is incredibly simple. There's just 2 steps:

1. Build the GUI (this is needed if you have a RenderableGUIItem, or a build function for your GUI. But even if you don't have either of these things, you still need to use this function)

`GUI_TEMPLATE.build(player, argument)` (where player is the ServerPlayerEntity that will view the GUI, and argument is the argument.)

2. Open the GUI

`GUI_TEMPLATE.build(player, argument).open(player)` (again, player is the ServerPlayerEntity that will view the GUI)

And you're done! If that's too many steps, you can shrink it down to 1: `GUI_TEMPLATE.buildAndOpen(player, argument)` will merge both steps. Note: 

## InvGUIItems

### StaticInvGUIItem

There are 2 types of InvGUIItems: a StaticInvGUIItem or a RenderedInvGUIItem. (also there's a RemovableInvGUIItem, but that's more of a helper class that can just be used out of the box, so i won't go into it here.) A static item doesn't change it's appearance when a GUI is rendered (like a "next" button). It can still have a custom click event, the thing that makes it "static" is that the item is always the same. You can create a StaticInvGUIItem as follows: `new StaticInvGUIItem(ItemConvertible itemToDisplay, Text itemTitle, int itemCount, ClickConsumer<Object> onClick)` where onClick is a ClickConsumer that takes in an Object. Note that when you use this in an InvGUI, the argument that you can use in the ClickConsumer will be of the type of the InvGui. What this means is that if this InvGUIItem is used in only one specific InvGUI, you can be assured that the argument will always be of the same type as the InvGUI's argument.

An example of a StaticInvGUIItem:

<details>
	<summary>Code example</summary>

```java
new StaticInvGUIItem(Items.GRASS, Text.of("Change Biome"), 1,
        (slotIndex, button, actionType, player, thisInv, objectArgument)->{
            doStuff();
        })
```
</details>

### RenderedInvGUIItem

A RenderedInvGUIItem is for when the item you want to display could be different every time the GUI is opened. Think something like a profile button, where it's the head of a player.  It also has a custom click event, just like the StaticInvGUIItem. However, the RenderedInvGUIItem also has a type, which is the type of the parameter is takes in. You can create a RenderedInvGUIItem as follows: `new RenderedInvGUIItem<T>(BiFunction<PlayerEntity, T, ItemStack> displayFunction, ClickConsumer<T> onClick)`.

### Misc

#### RemovableInvGUIItem

The RemovableInvGUIItem is just a helper class that can be used if you want a slot the player can put items into. If you're creating an entry for it, it would look like this: `new InvGUIItem.InvGUIEntry(char, RemovableInvGUIItem::new)`. This also comes with a function to give back all RemovableInvGUIItems to a player: `RemovableInvGUIItem.giveBackRemovableItems(ServerPlayerEntity player, InvGUI<?> invGUI)`. This would be used when a GUI is closed, if you don't want a player to lose their items. They're pretty simple to use, but also very limited. I'm gonna try and make them work more like regular GUI items but yea

#### Refreshing the GUI

If any of your InvGUIItems change their display while a GUI is open, you need to use `thisInv.getHandler().refresh()` where `thisInv` is the current InvGUI. Using this function goes through all the items, and if their display has changed, the server updates that change to the client.

### Utilities

Some nice utility InvGUIItems/related functions:
- `InvGUIItem.IMMOVABLE`: a black stained glass pane that does nothing
- `InvGUIItem.EMPTY`: air that does nothing
- `ServerGUIs.nothingClick()`: returns a ClickFunction that does nothing, if you don't need your click function to do anything
- `ServerGUIs.nothingClose()`: returns a CloseFunction that does nothing, if you don't need your close function to do anything
- `InvGUI.defaultBuilder()`: returns a Builder function that returns an new InvGUI with no extra processing
- `ServerGUIs.getPlayerHead(int i1, int i2, int i3, int i4, String textureString)`: returns an itemstack that is a player head. If you have a `/give` command that gives you the head you want, you can take the necessary info from it like this:
  - Take your give command (`/give @p minecraft:player_head{SkullOwner:{Id:[I;361859053,-236631269,-2091906111,939133844],Properties:{textures:[{Value:"eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYThiNTBmY2U0MzhlNDJjMGIyODc4OGRmMjc3NzdlNTdjOTM5NmQzZmExOTVhMTIwZWM2MjM3Y2ZjNTA5MTk3NiJ9fX0="}]}}}`) and find the `Id` component. (`Id:[I;361859053,-236631269,-2091906111,939133844]`) Take the 4 numbers from inside here, and use them as `i1`, i2`, i3`, and `i4`. Finally, take the `Value` component (`Value:"eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYThiNTBmY2U0MzhlNDJjMGIyODc4OGRmMjc3NzdlNTdjOTM5NmQzZmExOTVhMTIwZWM2MjM3Y2ZjNTA5MTk3NiJ9fX0="`) and use the string as `textureString`.
- `ServerGUIs.getPlayerHead(String playerName)`: returns the player head of the specified player as an item.

## FAQs

- none lol

If you have any other questions on how to use an InvGUI, don't hesitate to [open a discussion!](https://github.com/kyfex-uwu/server-guis/discussions/new?category=q-a)
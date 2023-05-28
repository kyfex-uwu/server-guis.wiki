There are 2 steps to using a custom GUI: creating them and opening them.

## Creating

To create a GUI, you need to first create a template as follows:

`new InvGUI.Template(ScreenHandlerType<?> guiType, Text screenTitle, InvGUIItem[] items[, InvGUI.Builder<T> builderFunc])`

where the builderFunc is optional, and can just be a lambda: `(PlayerEntity player, InvGUI.Template template, T optionalArgument) -> InvGUI guiToDisplay`

<br>

...okay that was a lot. What does it mean?

First, the `InvGUI.Template` constructor is, well, a template for any time the GUI is opened later. When calling `template.build(PlayerEntity player, T optionalArg)`, it will be opened with the type, title, and items of the template (optionally processed first by the builder function). For example, there could be a template with type `ScreenHandlerType.CRAFTING`, title "Ender Crafting", and items {`ENDER_PEARL`, `AIR`, `CHORUS_FRUIT`, `END_STONE`} (they would really be InvGUIItems, but pretend) and when you open it, it would open a crafting table screen with title "Ender Crafting" and end-related items in the first, third, and fourth slots.

The optional builder function is for when most of a GUI is dynamically generated: think a shop or a map. The builder takes on the template, and returns an appropriate InvGUI. The builder function can also take a parameter, which needs to be passed in whenever this GUI is built as well. If you don't need the parameter. you can use InvGUI.Template.defaultBuilder instead, which has no parameter.

A nice helper function for generating the array is the `InvGUIItem.decode(String map, InvGUIItem.InvGUIEntry... itemKeys)` function: it takes in a string that is a "map" of the resulting inventory, and returns an array of InvGUIItems made form that map. Any character in the map that doesn't have an entry will just be InvGUIItem.EMPTY (air).

An example for all of this:

<details>
  <summary>Code example</summary>

```java
public static InvGUI.Template<Void> FRIENDS_LIST = new InvGUI.Template<>(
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
		(slotIndex, button, actionType, player, thisInv)->{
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
			new RenderedInvGUIItem((player)->{
				var toReturn = new ItemStack(Blocks.DIAMOND_BLOCK);
				toReturn.setCount(pageNumber);
				toReturn.setCustomName(Text.of("Page "+pageNumber));
				return toReturn;
			}))
	),
	(PlayerEntity player, InvGUI.Template<Void> template, Void unused)->{
		InvGUIItem[] items = template.items.clone();
		int[] map = {10,11,12,19,20,21,14,15,16,23,24,25};

		String[] friends = getPlayerFriends(player);
		for(int i=0;i<Math.min(12,friends.length);i++){
			items[map[i]] = new InvGUIItem(Items.REDSTONE_BLOCK, Text.of(friends[i]));
		}
					
		return new InvGUI(template.type, Text.of("Friends"), items);
	});
```
</details>

We'll get back to InvGUIItems a little later, but now it's time for

## Opening

Opening a GUI is incredibly simple. There's just 2 steps:

1. Build the GUI (this is needed if you have a RenderableGUIItem, or a build function for your GUI. But even if you don't have either of these things, you still need to use this function)

`GUI_TEMPLATE.build(player, argument)` (where player is the PlayerEntity that will view the GUI, and argument is the optional argument. if your gui does not need an argument, you can pass in null)

2. Open the GUI

`GUI_TEMPLATE.build(player, argument).open(player)` (again, player is the PlayerEntity that will view the GUI)

And you're done! If that's too many steps, you can shrink it down to 1: `GUI_TEMPLATE.buildAndOpen(player, argument)` will merge both steps.

## InvGUIItems

An InvGUIItem is an element of the GUI. It's made up of an item and an optional click function, as follows:

`new InvGUIItem(ItemConvertible itemToDisplay, Text itemName[, int itemCount][, ClickConsumer runOnClick])`

Some things to note:
- ItemConvertible can be any item or block referenced through `Items.ITEM` or `Blocks.BLOCK`
- itemCount is optional, and will default to 1
- A ClickConsumer can just be a lambda: `(int slotIndex, int mouseButton, SlotActionType actionType, PlayerEntity player, InvGUI thisInv) -> void`. This will run every time the item is clicked. If you don't need anything to happen, you can pass in `ClickConsumer.NOTHING` instead. It is optional, and will default to `ClickConsumer.NOTHING`.

An example:

<details>
  <summary>Code example</summary>

```java
new InvGUIItem(Items.AMETHYST_SHARD, Text.of("Teleport to Arena"), 7,
	(slotIndex, button, actionType, player, thisInv)->{
		player.teleport(440,80,1620);
	});
```
</details>

If you need an item that won't be the exact same every time (like a stats counter or a profile viewer), you want to use a RenderedInvGUIItem instead. You can create one as follows:

`new RenderedInvGUIItem(Function<PlayerEntity, ItemStack> display, ClickConsumer runOnClick)`

where `display` can be a lambda: `(PlayerEntity player) -> ItemStack display`. This runs when the GUI is built, and returns the item to display.


An example:

<details>
  <summary>Code example</summary>

```java
new RenderedInvGUIItem(
	(player)->{
		return new ItemStack(Items.FEATHER).setCustomName(player.getDisplayName());
	},
	(slotIndex, button, actionType, player, thisInv)->{
		InvGUI.getBuildAndOpen("selfProfile", player);
	});
```
</details>

Some nice utility InvGUIItems:
- `InvGUIItem.IMMOVABLE`: a black stained glass pane that does nothing
- `InvGUIItem.EMPTY`: air that does nothing

## FAQs

- none lol

If you have any other questions on how to use an InvGUI, don't hesitate to [open a discussion!](https://github.com/kyfex-uwu/server-guis/discussions/new?category=q-a)
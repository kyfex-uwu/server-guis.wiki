There are 2 steps to using a custom GUI: creating them and opening them.

## Creating

To create a GUI, you need to first create a template as follows:

`new InvGUI.Template<T>(ScreenHandlerType<?> guiType, Text screenTitle, InvGUIItem[] items[, InvGUI.Builder<T> builderFunc])`

where ScreenHandlerType<?> is any ScreenHandlerType (`GENERIC_9X3`, `HOPPER`, etc), the builderFunc is optional and can just be a lambda: `(PlayerEntity player, InvGUI.Template template, T optionalArgument) -> InvGUI guiToDisplay`, and `T` is the type of the argument the InvGUI can take.

<br>

...okay that was a lot. What does it mean?

First, the `InvGUI.Template<T>` constructor is, well, a template for any time the GUI is opened later. When calling `template.build(PlayerEntity player, T argument)`, it will be opened with the type, title, and items of the template (optionally processed first by the builder function). For example, there could be a template with type `ScreenHandlerType.CRAFTING`, title "Ender Crafting", and items {`ENDER_PEARL`, `AIR`, `CHORUS_FRUIT`, `END_STONE`} (they would really be InvGUIItems, but pretend) and when you open it, it would open a crafting table screen with title "Ender Crafting" and end-related items in the first, third, and fourth slots.

Quick note: due to Java stuff that I don't understand, declaring an InvGUI that opens other GUIs is a little tricky. A way that works for me is to first declare all public InvGUI.Template<T> objects that will be used, but not initialize them. (ex: `public static InvGUI.Template<Block> buildingGui;`) Then separately, initialize the InvGUIs in a static block (or not static, if you didn't define them as static) and you should be able to reference any InvGUI from inside the definition. (if any of this doesnt make sense pls tell me and i will fix it)

The optional builder function is for when most of a GUI is dynamically generated: think a shop or a map. The builder takes on the template, and returns an appropriate InvGUI. The builder function also takes a parameter, which is passed in whenever this GUI is built as well. ~~If you don't need the parameter. you can use InvGUI.Template.defaultBuilder instead, which has no parameter.~~ (grrr i will make a helper function Soon)

A nice helper function for generating the array is the `InvGUIItem.decode(String map, InvGUIItem.InvGUIEntry... itemKeys)` function: it takes in a string that is a "map" of the resulting inventory, and returns an array of InvGUIItems made form that map. Any character in the map that doesn't have an entry will just be InvGUIItem.EMPTY (air).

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
			}, (_1,_2,_3,_4,_5,_6)->{ /* this does nothing */ }))
	),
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

`GUI_TEMPLATE.build(player, argument)` (where player is the PlayerEntity that will view the GUI, and argument is the argument.)

2. Open the GUI

`GUI_TEMPLATE.build(player, argument).open(player)` (again, player is the PlayerEntity that will view the GUI)

And you're done! If that's too many steps, you can shrink it down to 1: `GUI_TEMPLATE.buildAndOpen(player, argument)` will merge both steps. Note: 

## InvGUIItems

### StaticInvGUIItem

There are 2 types of InvGUIItems: a StaticInvGUIItem or a RenderedInvGUIItem. A static item doesn't change it's appearance when a GUI is rendered (like a "next" button). It can still have a custom click event, the thing that makes it "static" is that the item is always the same. You can create a StaticInvGUIItem as follows: `new StaticInvGUIItem(ItemConvertible itemToDisplay, Text itemTitle, int itemCount, ClickConsumer<Object> onClick)` where onClick is a ClickConsumer that takes in an Object. Note that when you use this in an InvGUI, the argument that you can use in the ClickConsumer will be of the type of the InvGui. What this means is that if this InvGUIItem is used in only one specific InvGUI, you can be assured that the argument will always be of the same type as the InvGUI's argument.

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

A RenderedInvGUIItem is for when the item you want to display can change. Think something like a profile button, where it's the head of a player.  It also has a custom click event, just like the StaticInvGUIItem. However, the RenderedInvGUIItem also has a type, which is the type of the parameter is takes in. You can create a RenderedInvGUIItem as follows: `new RenderedInvGUIItem<T>(BiFunction<PlayerEntity, T, ItemStack> displayFunction, ClickConsumer<T> onClick)`. I am so tired i am fr about to go to sleep so its like the staticinvguiitem in every other way.

Some nice utility InvGUIItems:
- `InvGUIItem.IMMOVABLE`: a black stained glass pane that does nothing
- `InvGUIItem.EMPTY`: air that does nothing

## FAQs

- none lol

If you have any other questions on how to use an InvGUI, don't hesitate to [open a discussion!](https://github.com/kyfex-uwu/server-guis/discussions/new?category=q-a)
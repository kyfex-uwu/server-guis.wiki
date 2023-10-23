## StaticInvGUIItem

A static item doesn't change it's appearance when a GUI is rendered (like a "next" button). It can still have a custom click event, but the thing that makes it "static" is that the item is always the same. You can create a StaticInvGUIItem as follows: `new StaticInvGUIItem(ItemConvertible itemToDisplay, Text itemTitle, int itemCount, ClickConsumer<Object> onClick)` where onClick is a ClickConsumer that takes in an Object. You can also use `new StaticInvGUIItem(ItemStack display, ClickConsumer<Object> onClick)`, and this will do the same thing. Note that when you use this in an InvGUI, the argument that you can use in the ClickConsumer will be of the type of the InvGui. What this means is that if this InvGUIItem is used in only one specific InvGUI, you can be assured that the argument will always be of the same type as the InvGUI's argument.

## RenderedInvGUIItem

A RenderedInvGUIItem is for when the item you want to display could be different every time the GUI is opened. Think something like a profile button, where it's the head of a player.  It also has a custom click event, just like the StaticInvGUIItem. However, the RenderedInvGUIItem also has a type, which is the type of the parameter is takes in. You can create a RenderedInvGUIItem as follows: `new RenderedInvGUIItem<T>(BiFunction<ServerPlayerEntity, T, ItemStack> displayFunction, ClickConsumer<T> onClick)`. where `displayFunction` is a lambda that takes in a player and the InvGUI's argument and returns an itemstack.

## Misc

#### RemovableInvGUIItem

The RemovableInvGUIItem is just a helper class that can be used if you want a slot the player can put items into. If you're creating an entry for it, it would look like this: `new InvGUIItem.InvGUIEntry(char, RemovableInvGUIItem::new)`. This also comes with a function to give back all RemovableInvGUIItems to a player: `RemovableInvGUIItem.giveBackRemovableItems(ServerPlayerEntity player, InvGUI<?> invGUI)`. This would be used at the end of an `.onClosed` lambda, and would be called when a GUI is closed so the player gets the items in the RemovableInvGUIItem slots back. They're pretty simple to use, but also very limited. I'm gonna try and make them work more like regular inventory items but yea
## Event Structure

There are plenty of different events that can happen inside of a GUI aside from clicking on an item, like closing the GUI or typing in an anvil. These events can be listened to and acted upon. To listen to one of these events, you can chain it after a template. For example: `new InvGUI.Template<T>(...).onAnvilType(AnvilTypeConsumer<T> onAnvilType)` would define a new listener for the player typing in an anvil. This method returns the template as well, so you can chain multiple listeners together.

## Events

Here is a list of all the events:

- `toBuild(buildFunc)` where `buildFunc` is a lambda: `(ServerPlayerEntity player, Template<T> template, T argument) -> InvGUI<T> gui`  
This is a special case: this will be run when the InvGUI is built, and returns the new InvGUI to use.

- `onClose(closeFunc)` where `closeFunc` is a lambda: `(ServerPlayerEntity player, InvGUI<?> thisInv, T argument) -> void`  
This runs as the player closes the GUI: you can still access the GUI, but after this method it will be closed and gone.

- `onShiftClick(shiftClickFunc)` where `shiftClickFunc` is a lambda: `(ServerPlayerEntity player, InvGUI<?> thisInv, T argument, int slotNum) -> ItemStack stackAfter`  

Constructors:
```
ItemBuilder(Material) - Create a new ItemBuilder with the specified material
ItemBuilder(ItemStack) - Create a new ItemBuilder with the specified ItemStack
NbtItemBuilder(Material) - Create a new ItemBuilder with the specified material
NbtItemBuilder(ItemStack) - Create a new ItemBuilder with the specified ItemStack
```
NbtItemBuilder has more options, however it requires NBT API.

Example:
```
new ItemBuilder("MHF_Question").name("Help").coloredLore("&aHelp for commands and more", "&bLine 2").amount(2).create();
```


Constructors:
```
ItemBuilder(Material) - Create a new ItemBuilder with the specified material
ItemBuilder(ItemStack) - Create a new ItemBuilder with the specified ItemStack
ItemBuilder(String) - Create a player skull with the specified name.
```
Methods available in ItemBuilder:
```
amount(int) - Sets item amount
data(int) or data(short) - Sets item data/damage
name(String) - Change item name
coloredName(String) - Change item name and parse color codes
lore(String...) - Change item lore
coloredLore(String... lore) - Change item lore and parse color codes
lore(List<String>) - Change item lore
coloredLore(List<String>) - Change item lore and parse color codes
skullOwner(String) - Change skull owner. This will only work if the item is of type skull with a data value of 3
leatherArmorColor(Color) - Change color for leather armor. This will only work if the item is leather armor (obviously)
enchant(Enchantment, int) - Enchant item with specified level
unsafeEnchant(Enchantment, int) - Enchant the item with a custom enchantment or anything else that will not work with the above method.
material(Material) or type(Material) - Change item type
and many more!
```
Finally:
```
create() - Convert to ItemStack
```

Example:
```
new ItemBuilder("MHF_Question").name("Help").coloredLore("&aHelp for commands and more", "&bLine 2").amount(2).create();
```


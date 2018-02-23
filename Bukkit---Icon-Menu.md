```
public class ExampleMenu extends IconMenu {

	public MainMenu(JavaPlugin plugin, Player player) {
		super(plugin, "Example menu", 9, player);

		this.setSize(18); //Modify size afterwards if you want to.
		
		items.put(0, new ItemBuilder(Material.STONE).coloredName("&cA stone block").create());
		items.put(3, new ItemBuilder("MHF_Question").name("Help").lore("Help for commands and more").create());
	}

	@Override
	public boolean onOptionClick(OptionClickEvent event) {
		String name = event.getName().toLowerCase();
		Player player = event.getPlayer());
		int position = event.getPosition();

		return false; // Leave the menu open when item is clicked
		return true; // Close the menu
	}

}
```

Then open this menu using `new ExampleMenu(Player).open();`

Check out the wiki for ItemBuilder as well!
```java
public class ExampleMenu extends IconMenu {

	public ExampleMenu (JavaPlugin plugin, Player player) {
		super(plugin, "Example menu", 3, player);
		
		this.addItem(0, new ItemBuilder(Material.STONE).coloredName("&cA stone block").create());
		this.addItem(3, new ItemBuilder("MHF_Question").name("Help").lore("Help for commands and more").create());
	}

	@Override
	public boolean onOptionClick(OptionClickEvent event) {
		String name = event.getName();
		Player player = event.getPlayer());
		int position = event.getPosition();

		return false; // Leave the menu open when item is clicked
		return true; // Close the menu
	}

	@Override
	public void onClose(MenuCloseEvent event) {
		event.getReason();
		event.getOfflinePlayer();
		event.getPlayer(); // warning: fails when close event is called because the player quit!
	}

}
```

Then open this menu using `new ExampleMenu(Player).open();`

Check out the wiki for ItemBuilder as well!
### Make simple onepage menu

```
	public class MainMenu extends MenuHolder {

		private final MenuButton examplebutton;
		private final MenuButton examplebutton1;
		private final MenuButton examplebutton2;

		public MainMenu() {
			super();
			
                        setMenuSize(45);
			setTitle("menu titel");

			examplebutton = new MenuButton() {
				@Override
				public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
					//stuff you want to execute here, when clicking on item.
				}

				@Override
				public ItemStack getItem() {

					//Item you want this button return. 
					return null;
				}
			};

			examplebutton1 = new MenuButton() {
				@Override
				public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
					//stuff you want to execute here when clicking on item.
				}

				@Override
				public ItemStack getItem() {
					//Item you want this button return. 
					return null;
				}
			};

			examplebutton2 = new MenuButton() {
				@Override
				public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
					//stuff you want to execute here, when clicking on item.
				}

				@Override
				public ItemStack getItem() {
					//Item you want this button return. 
					return null;
				}
			};
		}

		@Override
		public ItemStack getItemAt(int slot) {

			if (slot == 1)
				return examplebutton.getItem();
			if (slot == 5)
				return examplebutton1.getItem();
			if (slot == 7)
				return examplebutton2.getItem();

			return null;
		}
```
### Make severalpage menu

public class PagedMenu extends MenuHolder {

	private final MenuButton removeAllPlayers;
	private final MenuButton addPlayers;
	private final MenuButton backButton;
	private final MenuButton forward;
	private final MenuButton previous;
	private final MenuButton listOfObjects;

	private final PreferenceSettingsRegisteryApi preferenceRegistery = PreferenceSettingsRegisteryApi.getInstance();

	public PagedMenu(Player player) {
		super(PreferenceSettingsRegisteryApi.getInstance().getPlayers(player));
                setMenuSize(45);
		setTitle("players in party");
                  // Witch slot you want to fill with items in.
		setFillSpace(IntStream.rangeClosed(0, 35).boxed().collect(Collectors.toList()));
	        // add this if you want players add or remove items from slots you set with setFillSpace().	
	        //setSlotsYouCanAddItems();

		removeAllPlayers = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
				player.closeInventory();
				AOtherMenuClass.onMenuOpen(player);
			}

			@Override
			public ItemStack getItem() {
				return null;
			}
		};

		addPlayers = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
				player.closeInventory();
				updateButtons();
			}

			@Override
			public ItemStack getItem() {
				return null;
			}
		};
           // Open menu befor this.
		backButton = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
				//example code to run.
				new MainGuiMenu().menuOpen(player);
			}

			@Override
			public ItemStack getItem() {
				return null;
			}
		};
		previous = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {

				if (click.isLeftClick()) {
					previousPage();
				}

			}

			@Override
			public ItemStack getItem() {
				return null;
			}
		};
		forward = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
				if (click.isLeftClick()) {
					nextPage();
				}
			}

			@Override
			public ItemStack getItem() {
				return null;
			}
		};

		listOfObjects = new MenuButton() {

			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {

				if (object instanceof UUID) {
				
     // your code here
			}
	

			}

			@Override
			public ItemStack getItem() {
				return null;
			}

			@Override
			public ItemStack getItem(Object object) {

				if (object instanceof UUID) {
					return ItemUtily.createItemStack(GuiTempletsYaml.getIcon("PartylistMenu", "Players_List", (UUID) object),
							GuiTempletsYaml.getDisplayName("PartylistMenu", "Players_List", Bukkit.getOfflinePlayer((UUID) object).getName()),
							GuiTempletsYaml.getLore("PartylistMenu", "Players_List"));
				}
				return null;
			}

		};

	}

	@Override
	public ItemStack getFillItemsAt(Object o) {
		return listOfObjects.getItem(o);
	}

	@Override
	public ItemStack getItemAt(int slot) {

                if (slot == 36)
	                return removeAllPlayers.getItem();
                if (slot == 37)
	                return addPlayers.getItem();
		if (slot == 38)
			return forward.getItem();
		if (slot == 35)
			return previous.getItem();
		if (slot == 44)
			return backButton.getItem();

		return null;
	}
### Make menu with buttons some update when have it open.
Option to update buttons while the menu is open, works on both paged menu and normal menu.
```

public class MenuUpdateTime extends MenuHolder {

	private final MenuButton examplebutton;
	private final MenuButton examplebutton1;
	private final MenuButton examplebutton2;
	private final MenuButton exampleFillSlots;
	private final MenuButton forward;
	private final MenuButton previous;

	public MenuUpdateTime() {
		super(inventoryMain.getInstance().getMobList().getEntityTypeList(""));
		setFillSpace(IntStream.rangeClosed(9, 27).boxed().collect(Collectors.toList()));
		setMenuSize(45);
		setTitle("menu titel");
		setUpdateTime(5);

		examplebutton = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
				//stuff you want to execute here, when clicking on item.
			}

			@Override
			public ItemStack getItem() {

				//Item you want this button return.
				return new ItemStack(Material.BLAZE_POWDER);
			}
		};

		examplebutton1 = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
				//stuff you want to execute here when clicking on item.
			}

			@Override
			public ItemStack getItem() {
				//Item you want this button return.
				return new ItemStack(Material.CHORUS_FRUIT);
			}
		};

		examplebutton2 = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
				//stuff you want to execute here, when clicking on item.
			}

			@Override
			public long updateTime() {
				return 1;
			}

			@Override
			public boolean updateButton() {
				return true;
			}

			@Override
			public ItemStack getItem() {
				LocalDateTime myObj = LocalDateTime.now();

				DateTimeFormatter myFormatObj = DateTimeFormatter.ofPattern("HH:mm:ss:SSSS");
				String formattedDate = myObj.format(myFormatObj);
				//Item you want this button return.
				ItemStack itemStack = new ItemStack(Material.CHORUS_FRUIT);
				ItemMeta meta = itemStack.getItemMeta();
				meta.setDisplayName("time " + formattedDate);
				itemStack.setItemMeta(meta);
				return itemStack;
			}
		};
		exampleFillSlots = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {

			}

			@Override
			public long updateTime() {
				return 4;
			}

			@Override
			public boolean updateButton() {
				return true;
			}

			@Override
			public ItemStack getItem(Object object) {
				if (object instanceof EntityType) {
					LocalDateTime myObj = LocalDateTime.now();
					DateTimeFormatter myFormatObj = DateTimeFormatter.ofPattern("HH:mm:ss:SSSS");
					String formattedDate = myObj.format(myFormatObj);
					ItemStack itemStack = new ItemStack(inventoryMain.getInstance().getMobList().makeSpawnEggs((EntityType) object));
					ItemMeta meta = itemStack.getItemMeta();
					meta.setDisplayName(itemStack.getType().name().toLowerCase() + "  " + formattedDate);
					itemStack.setItemMeta(meta);
					return itemStack;
				}
				return null;
			}

			@Override
			public ItemStack getItem() {
				return null;
			}
		};
		previous = new MenuButton() {
			@Override
			public void onClickInsideMenu(final Player player, final Inventory menu, final ClickType click, final ItemStack clickedItem, final Object object) {

				if (click.isLeftClick()) {
					previousPage();
				}

			}

			@Override
			public ItemStack getItem() {
				return new ItemStack(Material.ARROW);
			}
		};
		forward = new MenuButton() {
			@Override
			public void onClickInsideMenu(final Player player, final Inventory menu, final ClickType click, final ItemStack clickedItem, final Object object) {
				if (click.isLeftClick()) {
					nextPage();
				}
			}

			@Override
			public ItemStack getItem() {
				return new ItemStack(Material.ARROW);
			}
		};
	}

	@Override
	public ItemStack getFillItemsAt(Object o) {
		return exampleFillSlots.getItem(o);
	}

	@Override
	public ItemStack getItemAt(int slot) {

		if (slot == 1)
			return examplebutton.getItem();
		if (slot == 5)
			return examplebutton1.getItem();
		if (slot == 7)
			return examplebutton2.getItem();
		if (slot == 42)
			return forward.getItem();
		if (slot == 38)
			return previous.getItem();
		return null;
	}
}

```
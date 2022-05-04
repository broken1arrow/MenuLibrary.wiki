### You add this to your pom file and have to shade this library inside your plugin. 

```
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
	
	
    <dependencies>
        <dependency>
            <groupId>com.github.broken1arrow</groupId>
            <artifactId>MenuLibrary</artifactId>
            <version>typeRightVersion</version>
            <scope>compile</scope>
        </dependency>
    </dependencies>
```
### Add this in your onEnable() method
```
	public class MenuMain extends JavaPlugin {


		@Override
		public void onEnable() {
			// this = your main class.
			//this will not work any more in 0.28
			RegisterClass(this); 
			//use this.
			new RegisterMenuAPI(this);
			
			// own code here
		}

		@Override
		public void onDisable() {
			// own code here
		}
		public static MenuMain getInstance() {
			return MenuMain.getPlugin(MenuMain.class);
		}

	}
```
### If you want to use the check for items.
From the CheckItemsInsideInventory class. Override the messages with this 
methods (you can add this where it fits in your code).
```
SendMsgDuplicatedItems.setBlacklistMessage("This item is blacklisted");
SendMsgDuplicatedItems.setDublicatedMessage("This item already exist inside the inventory");
```
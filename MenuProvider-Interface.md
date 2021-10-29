The `com.gs.nta.api.MenuProvider` interface allows modules to provide top-level menus to the NTA Platform application. Times that this would be necessary are such as an accounting module needing a top-level menu called "Accounting". Then that module can place all of its action commands under the Accounting menu, so that it is intuitive for the user where to go for accounting features.

However, providing a top-level menu is not something that every module needs to do. For the most part, the application will already have all of the required top-level menus in place, so a module developer would simply need to provide a menu item to be placed into one of the existing menus. The challenge comes in knowing how to locate an existing menu into which the modules action command(s) should be placed. So, let's take a look at that right now, by first examining the rest of the `MenuProvider` interface documentation...

### `MenuProvider` Interface Documentation

The `MenuProvider` interface allows modules to provide a top-level menu to the Foundation module's menu bar.

***Best Practice***: The NTA Platform has a `ResourceManager` and `ResourceMap` class that processes resource files (standard Java Properties, `*.properties`, files) to inject property values into the various GUI
components. Therefore, the best practice is to always use a resource file to supply property values for the various components that make up a module.

Resource files should be named the same as the class for which the resource file contains resources. For example, `<ClassName>.properties`, would be the resource file for the class `<ClassName>.java`.
Furthermore, the location of the resource files is key, they should always be located in a sub-package of the class for which they provide property values. For example, `com.my.example.MyClass.java`
is in the package `com.my.example`, so its resource file would need to be in a sub-package, *named **resources***, below the class' package, such as `com.my.example.resources.MyClass.properties`.

So, for a `MenuProvider` named "MyMenu" located in the package `com.example.MyMenu.java`, the resources file for it would need to be `com.example.resources.MyMenu.properties`.

As already mentioned, the resources files allow the application to inject the component properties into the components at run-time, thereby allowing for easy I18N processing. When it is said that
"the application injects component properties into the components", this does not just include text/string properties. If the menu would need an icon, it could be set via the resource file as well.
The contents of a resource file for a menu named "MyMenu", with text and an icon, would look like this:

```
# Properties located in a file called MyMenu.properties in a sub package 
# of the class file's package, called resources.
text=MenuText
icon=/fully/qualified/path/to/icon.png

# OR, for a relative path to a sub-package of the resources sub-package:
icon=path/to/icon.png
```

By using the resource injection feature of the NTA Platform, the classes (as well as the generated `javax.swing.JMenu`) will be all set to be internationalized from the start.

See: [`getMnemonic()`](#getMnemonic)

See: [`getMnemonicIndex()`](#getMnemonicIndex)

See: [`getName()`](#getName)

See: [`getPosition()`](#getPosition)

##### `getMnemonic()
Retrieves the character to use for the mnemonic on the menu text.

###### Returns
the mnemonic character
###### Example implementation
```java
public class MyMenu implements MenuProvider {
  
    @Override
    public char getMnemonic() {
        return Application
                .getInstance()
                .getContext()
                // By using the getClass() method to pass the class to the
                //+ getResourceMap() method, copy and paste will be a breeze.
                .getResourceMap(getClass())
                .getChar("text");


##### `getName()`
Retrieves the name for the generated `javax.swing.JMenu`. Typically, the name of the menu is the menu text (in lowercase) with the word "Menu" appended to the end of it. This is the standard that Northwind Traders and the NTA Platform follows.
###### Returns
the name for the generated menu
###### Example usage
```java
public class MyMenu implements MenuProvider {

    @Override
    public String getName() {
        return getText().toLowerCase() + "Menu";
    }

    // ... the rest of the methods to follow ...

}
```
##### getPosition()
The position on the menu bar that the generated menu should occupy. It is important to note that the NTA Platform provides the File, Edit, View, Tools, and Help menus and sets their `position` values such that they will always be displayed in a specific order on the toolbar, in compliance with well-established GUI standards. In other words, no matter the position that this `MenuProvider` sets for itself, it will never be placed:

- Left of the File menu
- Between the File and Edit menus
- Right of the Help menu

Those standard menus will always be where they should be according to GUI standards.

NTA Platform standards dictate that menu positions, as well as positions for menu items, sub-menus, and toolbar buttons, should be in increments of `200`. This allows the NTA Platform to "fudge" the position value as necessary to make sure that all provided items are placed as closely to their desired position as possible.
###### Returns
the menu's requested position on the menu bar
###### Example usage
```java
public class MyMenu implements MenuProvider {

    @Override
    public int getPosition() {
        return 5000;
    }

    // ... the rest of the methods to follow ...

}
```
##### getText()
The text to display on the generated menu. *Best Practice* is to use the resources file for the class to store the text for easy I18N of the UI.
###### Returns
the menu's text
###### Example implementation
```java
public class MyMenu implements MenuProvider {

    @Override
    public String getText() {
        return Application
                .getInstance()
                .getContext()
                // By using the getClass() method to pass the class to the
                //+ getResourceMap() method, copy and paste will be a breeze.
                .getResourceMap(getClass())
                .getString("text");
    }

    // ...the rest of the methods to follow ...

}
```
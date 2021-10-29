The `com.gs.nta.api.MenuProvider` interface allows modules to provide top-level menus to the NTA Platform application. Times that this would be necessary are such as an accounting module needing a top-level menu called "Accounting". Then that module can place all of its action commands under the Accounting menu, so that it is intuitive for the user where to go for accounting features.

However, providing a top-level menu is not something that every module needs to do. For the most part, the application will already have all of the required top-level menus in place, so a module developer would simply need to provide a menu item to be placed into one of the existing menus. The challenge comes in knowing how to locate an existing menu into which the modules action command(s) should be placed. So, let's take a look at that right now, by first examining the `MenuProvider` interface...

### `MenuProvider` Interface Documentation

The `MenuProvider` interface allows modules to provide a top-level menu to the Foundation module's menu bar.

See: [`getName()`](#getName)

See: [`getPosition()`](#getPosition)

See: [`getText()`](#getText)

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
The text that is displayed on the menu. Typically, the menu text is a short, one-word value that encompasses the action commands that may be found within it. For example, the standard Edit menu encloses common commands for editing values, such as Cut, Copy, Paste, Delete, etc. When selecting a name for the menu, its over-arching category should be seriously considered.
###### Returns
the menu text
###### Example usage
```java
public class MyMenu implements MenuProvider {

    @Override
    public String getText() {
        /* Best Practice: Use a resource file with the same name as the class, "MyMenu", which is located
         * in a sub-package of the package in which "MyClass" is located, named "resources". This will
         * allow the NTA Platform to inject the properties, thereby allowing for I18N of the application.
         */
        return Application.getContext().getResourceMap().getString("MyMenu.text");
    }

    // ... the rest of the methods to follow ...

}
```
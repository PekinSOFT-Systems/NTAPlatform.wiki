The `com.gs.nta.api.ActionCommandProvider` interface allows modules to provide menu items and toolbar buttons to the NTA Platform application. The difference between a "menu item" and a "top-level menu" (as discussed in [MenuProvider Interface](https://github.com/GSUnitedLabs/NTAPlatform/wiki/MenuProvider-Interface)) is significant. Whereas a top-level menu simply contains menu items, menu items execute some action, just like toolbar buttons. Also, the manner in which a menu item is displayed is vastly different that displaying a top-level menu. For example, a menu bar does not typically have separators between the menus, and menu items can have a separator above or below them.

However, providing a top-level menu is not something that every module needs to do. For the most part, the application will already have all of the required top-level menus in place, so a module developer would simply need to provide a menu item to be placed into one of the existing menus. The challenge comes in knowing how to locate an existing menu into which the modules action command(s) should be placed. So, let's take a look at that right now, by first examining the rest of the MenuProvider interface documentation...

### `ActionCommandProvider` Interface Documentation
The `ActionCommandProvider` interface allows modules to provide menu items and toolbar buttons to the Foundation module's menus.

Best Practice: The NTA Platform has a `ResourceManager` and `ResourceMap` class that processes resource files (standard Java Properties, `*.properties`, files) to inject property values into the various GUI components. Therefore, the best practice is to always use a resource file to supply property values for the various components that make up a module.

Resource files should be named the same as the class for which the resource file contains resources. For example, `<ClassName>.properties`, would be the resource file for the class `<ClassName>.java`. Furthermore, the location of the resource files is key, they should always be located in a sub-package of the class for which they provide property values. For example, `com.my.example.MyClass.java` is in the package `com.my.example`, so its resource file would need to be in a sub-package, named resources, below the class' package, such as `com.my.example.resources.MyClass.properties`.

So, for a `ActionCommandProvider1 named "MyMenuItem" located in the package `com.example.MyMenuItem.java`, the resources file for it would need to `be com.example.resources.MyMenuItem.properties`.

As already mentioned, the resources files allow the application to inject the component properties into the components at run-time, thereby allowing for easy I18N processing. When it is said that "the application injects component properties into the components", this does not just include text/string properties. If the menu would need an icon, it could be set via the resource file as well. The contents of a resource file for a menu named "MyMenu", with text and an icon, would look like this:

```
# Properties located in a file called MyMenuItem.properties in a sub package 
# of the class file's package, called resources.
text=MenuItemText
icon=/fully/qualified/path/to/icon.png

# OR, for a relative path to a sub-package of the resources sub-package:
icon=path/to/icon.png
```

By using the resource injection feature of the NTA Platform, the classes (as well as the generated `javax.swing.JMenuItem`) will be all set to be internationalized from the start.

See: [`getName()`](#getName)

See: [`getPosition()`](#getPosition)

See: [`getButtonPosition()`](#getButtonPosition)

See: [`getTextOverride()`](#getTextOverride)

See: [`getOwner()`](#getOwner)

See: [`getMethodName()`](#getMethodName)

See: [`separatorBefore()`[(#separatorBefore)

See: [`separatorAfter()`](#separatorAfter)

##### `getName`
Retrieves the name for the generated `javax.swing.JMenuItem` and `javax.swing.JButton`. Typically, the name of the menu item is the menu item text (in lowercase) with the words "MenuItem" appended to the end of it. Likewise, for a `JButton`, the name would be either the text that is displayed on the button or the method that it invokes, with the word "Button" appended to it. This is the standard that Northwind Traders and the NTA Platform follows.

Since a method may only return one name, all that needs to be returned by `setName` is the base name of the menu item or button. For example, if the menu item and button is to exit the application (provided by the NTA Platform, and implemented as in this example), then all that needs to be returned from `getName` is "exit":
```java
public class ExitActionCommand implements ActionCommandProvider {

    public String getName() {
        return "exit";
    }

    // ... the rest of the class ...
}
```
###### Returns
the name for the generated menu item
###### Example usage
```java
public class MyMenuItem implements ActionCommandProvider {

    @Override
    public String getName() {
        return getText().toLowerCase() + "MenuItem";
    }

    // ... the rest of the methods to follow ...

}
```

When the NTA Platform loads these providers, it creates the `JMenuItem`s and `JButton`s dynamically. When creating each of them, it appends the appropriate "extension" onto the value of `getName`. Here is a part of the implementation:
```java
public class NTApp extends SingleFrameApplication {

    // ... creation and initialization ...

    private void addItemsListToMenu() {
        // ... a whole bunch of reflection going on ...
        JMenuItem item = new JMenuItem();
        item.setName(p.getName() + "MenuItem");

        // ... a lot more stuff happening here ...

        if (p.providesToolbarButton()) {
            JButton button = new JButton();
            button.setName(p.getName() + "Button");
        }

        // ... even more setup and configuration takes place ...
    }

}
```

As you can see, the NTA Platform appends either "MenuItem" or "Button" to the end of the return value from `getName()`. Therefore, a proper implementation only needs `getName` to return the base name of for the menu item and button.

##### `getTextOverride`
This value allows for the text set by the assigned `javax.swing.Action` to be overridden. The NTA Platform checks the returned value to see if it is `null` or `-1`. If the value is either of these values, then no action is taken and the `Action`'s text will be used. However, if the text should be something other than what the `Action`'s properties are, then that value should be returned from this method. For example, to clear the text property from what the `Action` had set, this method should return an empty string.
###### Returns
the text to use to override that set by the assigned `javax.swing.Action`, `-1` or `null` to allow the `Action` text to remain, or an empty string to clear the text
###### Example implementation
*To let the `javax.swing.Action` text remain*:
```java
public class MyMenuItem implements ActionCommandProvider {

    @Override
    public String getTextOverride() {
        return null;  
        //    ~OR~ 
        // return "-1";
    }

    // ... the rest of the methods to follow ...

}
```
*To clear the text set by `javax.swing.Action`* (primarily for toolbar buttons):
```java
public class MyMenuItem implements ActionCommandProvider {

    @Override
    public String getTextOverride() {
        return "";
    }

    // ... the rest of the methods to follow ...

}
```
*To provide alternative text, instead of that set by `javax.swing.Action`*:
```java
public class MyMenuItem implements ActionCommandProvider {

    @Override
    public String getTextOverride() {
        return "Alternative Text";
    }

    // ... the rest of the methods to follow ...

}
```
##### getPosition()
The position on the menu that the generated menu item should occupy. It is important to note that the NTA Platform provides the File: Exit; Edit: Cut, Copy, Paste, Delete; Tools: Options; and Help: Contents, Index, and About menus and sets their `position` values such that they will always be displayed in a specific order on the menu, in compliance with well-established GUI standards. In other words, no matter the position that this `ActionCommandProvider` sets for itself, it will never be placed:

- Exit will always be the bottom-most menu item in the File menu, and the left-most button on the toolbar
- Cut, Copy, Paste, and Delete will always be the first four items on the Edit menu and only allow two buttons (New and Open) between Cut and the Exit toolbar button
- Options will always be the bottom-most menu item in the Tools menu
- Contents and Index will always be the first to menu items on the Help menu, and About will always be the last

Those standard menus will always be where they should be according to GUI standards.

NTA Platform standards dictate that menu positions, as well as positions for menu items, sub-menus, and toolbar buttons, should be in increments of `200`. This allows the NTA Platform to "fudge" the position value as necessary to make sure that all provided items are placed as closely to their desired position as possible.
###### Returns
the menu item's requested position on the menu
###### Example usage
```java
public class MyMenu implements ActionCommandProvider {

    @Override
    public int getPosition() {
        return 5000;
    }

    // ... the rest of the methods to follow ...

}
```
##### `getButtonPosition()`
The position on the toolbar that the generated button should occupy. It is important to note that the NTA Platform provides the File: Exit; Edit: Cut, Copy, Paste, Delete; and Help: Contents toolbar buttons and sets their `position` values such that they will always be displayed in a specific order on the toolbar, in compliance with well-established GUI standards. In other words, no matter the position that this `ActionCommandProvider` sets for itself, it will never be placed:

- Exit will always be the left-most button on the toolbar
- Cut, Copy, Paste, and Delete will only allow two buttons (New and Open) between Cut and the Exit toolbar button
- Contents will always be the last (right-most) button on the toolbar

Those standard toolbar buttons will always be where they should be according to GUI standards.

NTA Platform standards dictate that menu positions, as well as positions for menu items, sub-menus, and toolbar buttons, should be in increments of `200`. This allows the NTA Platform to "fudge" the position value as necessary to make sure that all provided items are placed as closely to their desired position as possible.
###### Returns
the menu item's requested position on the menu
###### Example usage
```java
public class MyMenu implements ActionCommandProvider {

    @Override
    public int getButtonPosition() {
        return 1600;
    }

    // ... the rest of the methods to follow ...

}
```

## Class `ResponsiveLayout`
_This is at the core of the layout, its only purpose is to hold the ResponsiveRow objects_
**@Viewport("width=device-width, initial-scale=1") this is required and should be above you UI.class**

### Methods

- `setScrollable(boolean scrollable)`
    - _If you just call `.setsizeFull()` then not only will it make the ResponsiveLayout fill its parent but it will also set the overflow to hidden which inhibits scrolling._

    - _This is particularly important when the ResponsiveLayout is the core layout of the whole app. This methods allows for scrolling_

- `addRow(Responsive row)`
    - _Adds a row to the layout similar to `.addComponent(Component component)`._

- `setContainerType(ContainerType containerType)`
    - _Gives the Layout a `FIXED` or `FLUID` style_


### Convenience Methods

- `addRow()` -> `ResponsiveRow`
    - _Convenience Method that add a row to itself then returns the Row._
    - _Basically this method does this for you_ 
    ````java  
        ResponsiveRow row = new ResponsiveRow();
        self.addRow(row);
        return row;
    ````
    - _Very handy when used with `ResponsiveRow` convenience methods._ 
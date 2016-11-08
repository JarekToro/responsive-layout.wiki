## Class `ResponsiveRow`
_Crucial Component works similar to a `HorizontalLayout`. Its job is to hold all of the `ResponsiveColumn` objects_


### Methods

- `setMargin(boolean margin)`
    - _Adds a margin around the `ResponsiveColumns` On **All** `DisplaySizes`._
- `setMarginSmall(boolean margin)`
    - _Adds a smaller margin around the `ResponsiveColumns` On **All** `DisplaySizes`._
    - _Very useful when nesting Rows inside `ResponsiveColumns`._
    - **`.setMargin(true)` is required for this method to work**
- `setMargin(MarginSize marginSize, ResponsiveColumn.DisplaySize displaySize, boolean margin)`
    - _Adds a margin *based on size* around the `ResponsiveColumns` On the given `DisplaySize`._
    - _The `boolean margin` can be set to false, which hides the margin on that `displaySize`._


- `setSpacing(boolean margin)`
    - _Adds a smaller margin **in between (both Vertical and Horizontal)** the `ResponsiveColumns`._
- `setVerticalSpacing(boolean margin)`
    - _Adds a smaller margin **in between (Vertical Only)** the `ResponsiveColumns` ._
- `setHorizontalSpacing(boolean margin)`
    - _Adds a smaller margin **in between (Horizontal Only)** the `ResponsiveColumns` ._
- `setDefaultComponentAlignment(Alignment alignment)`
    - _Sets the alignment of the `ResponsiveColumns` it holds._
    - **Currently only applies to all `ResponsiveColumns`, You can't separate alignment for individual `ResponsiveColumns`**
- `addColumn(ResponsiveColumn column)`
    - _Adds a column to the layout similar to `.addComponent(Component component)`._

- `addComponent(Component component)`
    - _Adds a component directly to the `row`._
    - _Useful when you add many components of various sizes because they will automagically wrap around depending on the screen size._
    - _Components added this way will be treated as first class citizens and get spacing and margin as if it was a `ResponsiveColumn`._


### Convenience Methods

- `withAlignment(Alignment alignment)` -> `ResponsiveRow`
    - _When called it applies the Alignment to itself then returns itself back._
- `withMargin(boolean margin)` -> `ResponsiveRow`
    - _When called it applies the Margin to itself then returns itself back._
- `withSmallMargin(boolean margin)` -> `ResponsiveRow`
    - _When called it applies the Small Margin to itself then returns itself back._
    - **Unlike calling `.setMarginSmall()` you do not need to call `setMargin(true)` first.**
- `withSpacing(boolean spacing)` -> `ResponsiveRow`
    - _When called it applies the Spacing to itself then returns itself back._
- `withVerticalSpacing(boolean spacing)` -> `ResponsiveRow`
    - _When called it applies the Vertical Spacing to itself then returns itself back._
- `withHorizontalSpacing(boolean spacing)` -> `ResponsiveRow`
    - _When called it applies the Horizontal Spacing to itself then returns itself back._
- `addColumn()` -> `ResponsiveColumn`
    - _Convenience Method that add a `ResponsiveColumn` to itself then returns the `ResponsiveColumn`._
    - _In effect it does this for you_ 
    ````java  
        ResponsiveColumn column = new ResponsiveColumn();
        self.addColumn(ResponsiveColumn);
        return column;
    ````
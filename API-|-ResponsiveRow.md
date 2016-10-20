## Class `ResponsiveRow`
_Crucial Component works similar to a `HorizontalLayout`. Its job is to hold all of the `ResponsiveColumn` objects_


### Methods

- `setMargin(boolean margin)`
    - _Adds a margin around the `ResponsiveColumns`._
- `setMarginSmall(boolean margin)`
    - _Adds a smaller margin around the `ResponsiveColumns`._
    - _Very useful when nesting Rows inside `ResponsiveColumns`._
    - **`.setMargin(true)` is required for this method to work**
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
    - _Basically this method does this for you_ 
    ````java  
        ResponsiveColumn column = new ResponsiveColumn();
        self.addColumn(ResponsiveColumn);
        return column;
    ````
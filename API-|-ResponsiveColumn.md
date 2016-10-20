## Class `ResponsiveColumn`
_Crucial Component this object holds all the magic to the responsiveness_

### Constructors

- `ResponsiveColumn(int xs, int sm, int md, int lg)`
    - _Creates the responsive rules giving it the sizes for Mobile(xs) Tablet(sm) Computer(md) WideScreen(lg)_
- `ResponsiveColumn(int xs, int sm, int md)`
    - _Creates the responsive rules giving it the sizes for Mobile(xs) Tablet(sm) Computer(md) WideScreen(md)_
- `ResponsiveColumn(int xs, int sm)`
    - _Creates the responsive rules giving it the sizes for Mobile(xs) Tablet(sm) Computer(sm) WideScreen(sm)_
- `ResponsiveColumn(int xs)`
    - _Creates the responsive rules giving it the sizes for Mobile(xs) Tablet(xs) Computer(xs) WideScreen(xs)_

### Methods

- `addRule(DisplaySize displaySize, int width)`
    - _Adds a responsiveRule to the Column -i.e 1-12- for a given DisplaySize ._
- `setVisibilityRules(boolean xs, boolean sm, boolean md, boolean lg)`
    -_Sets the visibility rules for each DisplaySize  `true` = visible_ `false` = hidden_
- `setVisibility(DisplaySize displaySize, boolean isVisible)`
    -_Sets the visibility rules for the DisplaySize  `true` = visible_ `false` = hidden_
- `isVisibleForDisplaySize(DisplaySize displaySize)` -> `boolean`
    -_Returns true if the current visibility rules will make the `ResponsiveColumn` hidden on that DisplaySize_
- `setOffset(DisplaySize displaySize, int offset)`
    -_Adds an offset to the column pushing it to the left by the offset for the specific DisplaySize_
- `centerContent(boolean shouldCenter)`
    -_Centers the `Component` it holds_
- `setComponent(Component component)`
    -_Does what the method says, Same as `Panel.setContent()`_
    -_This is under consideration if the method should be `setContent` instead. Feel free to comment on this_
- `getComponent()` -> Component
   -returns its Component

### Convenience Methods

- `withDisplayRules(int xs, int sm, int md, int lg)` -> `ResponsiveColumn`
    - _When called it applies the DisplayRules then returns self._
- `withVisibilityRules(boolean xs, boolean sm, boolean md, boolean lg)` -> `ResponsiveColumn`
    - _When called it applies the VisibilityRules then returns self._
- `withComponent(Component component)` -> `ResponsiveColumn`
    - _When called it sets the `Component` then returns self._
- `withCenteredComponent(Component component)` -> `ResponsiveColumn`
    - _When called it sets the `Component` then centers it then returns self._
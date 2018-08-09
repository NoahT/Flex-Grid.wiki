The following trail contains the necessary information for each component of Flex-Grid:
- [BEM Syntax](#bem-syntax)
- [Creating a Grid](#creating-a-grid)
- [Creating Grid Elements](#creating-grid-elements)
    - [Row Behavior](#row-behavior)
    - [Reverse-row Behavior](#reverse-row-behavior)
    - [Column Behavior](#column-behavior)
    - [Reverse-column Behavior](#reverse-column-behavior)
- [Creating Grid Items](#creating-grid-items)
    - [Distributing Space](#distributing-space)
        - [No Extra Space](#no-extra-space)
        - [Ratio One](#ratio-one)
        - [Ratio Two](#ratio-two)
        - [Ratio Three](#ratio-three)
        - [Ratio Four](#ratio-four)
    - [Item Alignment](#item-alignment)
        - [Center Horizontal Alignment](#center-horizontal-alignment)
        - [Center Vertical Alignment](#center-vertical-alignment)
- [Updating at Breakpoints](#updating-at-breakpoints)
    - [Toggling Rows](#toggling-rows)
        - [Rows at Phone Breakpoint](#rows-at-phone-breakpoint)
        - [Rows at Tablet Breakpoint](#rows-at-tablet-breakpoint)
        - [Rows at Desktop Breakpoint](#rows-at-desktop-breakpoint)
    - [Toggling Columns](#toggling-columns)
        - [Columns at Phone Breakpoint](#columns-at-phone-breakpoint)
        - [Columns at Tablet Breakpoint](#columns-at-tablet-breakpoint)
        - [Columns at Desktop Breakpoint](#columns-at-desktop-breakpoint)
    - [Hiding Grid Elements](#hiding-grid-elements)
        - [Hiding Grid Elements at Phone Breakpoint](#hiding-grid-elements-at-phone-breakpoint)
        - [Hiding Grid Elements at Tablet Breakpoint](#hiding-grid-elements-at-tablet-breakpoint)
        - [Hiding Grid Elements at Desktop Breakpoint](#hiding-grid-elements-at-desktop-breakpoint)

## BEM Syntax

Flex-Grid is built around BEM methodology. As a result, no extra stylesheets are needed in order to run it. All behavior is used through classes in the following format:
- `.block`, which is used to declare a block component
- `.block__element`, which is used to declare an element. An element is usually a child of its corresponding block component. However, the element does not have to be a direct descendant of the corresponding block.
- `.block__element--modifier`, which is used to add a modification to a given element. Usually, modifier classes are added alongside elements in order to display a specific status or characteristic.
- `.block--modifier`, which is used to add a modification to a block component. It is not unorthodox to see modifiers added to block components for this framework.

It is important to note that modifier classes can be used alongside element and block classes. However, unlike block and element classes, modifier classes do not add to the base behavior of a component.

## Creating a Grid
In order to have flex behavior, a grid must first be created. Ideally, this is done with the `.grid` class. This class ensures that the given content respects the maximum width for the layout. A basic grid is made as follows:

````
<div class="grid">
    <!--Markup inside of this div is now a part of the grid container-->
</div>
````

For semantic purposes, grids can be labeled underneath other elements as well. For instance, the following snippet will use the _\<article\>_ tag as a grid container:


````
<article class="grid">
    <!--Markup inside of this article tag is now a part of the grid container-->
</article>
````

## Creating Grid Elements

Inside of a grid container, different flex-behavior is allowed through the use of different grid elements.

### Row Behavior

In order to have row behavior, the `.grid__row` class should be added as a child of a grid container. This class initializes an actual flex-display in the row direction. A row element can be created like so:

````
<div class="grid">
    <div class="grid__row">
        <!--Markup inside of row for concrete elements-->
    </div>
</div>
````

### Reverse-row Behavior

In order to have row behavior in the opposite direction, the `.grid__row-reverse` class should be added as a child of a grid container. This class initializes an actual flex-display in the row-reverse direction. A row-reverse element can be created like so:

````
<div class="grid">
    <div class="grid__row-reverse">
        <!--Markup inside of row for concrete elements-->
    </div>
</div>
````

### Column Behavior

In order to have column behavior, the `.grid__column` class should be added as a child of a grid container. This class initializes an actual flex-display in the column direction. A column element can be created like so:

````
<div class="grid">
    <div class="grid__column">
        <!--Markup inside of column for concrete elements-->
    </div>
</div>
````

### Reverse-column Behavior

In order to have column behavior in the opposite direction, the `.grid__column-reverse` class should be added as a child of a grid container. This class initializes an actual flex-display in the column-reverse direction. A column-reverse element can be created like so:

````
<div class="grid">
    <div class="grid__column-reverse">
        <!--Markup inside of column for concrete elements-->
    </div>
</div>
````

## Creating Grid Items
After creating grid elements for initializing the flex-direction, new elements can be declared as children in order to undertake the desired flex-behavior. This is done with the `.flex__item` class. The following block of markup is designed to align a group of words evenly across one row:

````
<div class="grid">
    <div class="grid__row">
        <div class="grid__item">
            The
        </div>
        <div class="grid__item">
            quick
        </div>
        <div class="grid__item">
            brown
        </div>
        <div class="grid__item">
            fox.
        </div>
    </div>
</div>
````

### Distributing Space

With the `.flex__item` element, each child is rendered with the same amount of space. However, this can be changed to have more or less space depending on different modifiers.

#### No Extra Space

If an element should only take up enough space for its content, the `.grid__item--0` class should be used. The following markup gives the word _quick_ no extra space, while distributing the rest to the first and last word:

````
<div class="grid">
    <div class="grid__row">
        <div class="grid__item">
            The
        </div>
        <div class="grid__item grid__item--0">
            quick
        </div>
        <div class="grid__item">
            fox.
        </div>
    </div>
</div>
````

#### Ratio One

If an element should have a proportion of one to the rest of the children, the `.grid__item--1` class should be used. The following markup gives the word _quick_ all of the extra space, since the proportion of the first and last word are not declared:

````
<div class="grid">
    <div class="grid__row">
        <div class="grid__item">
            The
        </div>
        <div class="grid__item grid__item--1">
            quick
        </div>
        <div class="grid__item">
            fox.
        </div>
    </div>
</div>
````

#### Ratio Two

If an element should have a proportion of two to the rest of the children, the `.grid__item--2` class should be used. The following markup gives the word _quick_ most of the extra space, since the proportion of the first and last word are set at one:

````
<div class="grid">
    <div class="grid__row">
        <div class="grid__item grid__item--1">
            The
        </div>
        <div class="grid__item grid__item--2">
            quick
        </div>
        <div class="grid__item grid__item--1">
            fox.
        </div>
    </div>
</div>
````

#### Ratio Three

If an element should have a proportion of three to the rest of the children, the `.grid__item--3` class should be used. The following markup gives the word _quick_ most of the extra space, since the proportion of the first and last word are set at two:

````
<div class="grid">
    <div class="grid__row">
        <div class="grid__item grid__item--2">
            The
        </div>
        <div class="grid__item grid__item--3">
            quick
        </div>
        <div class="grid__item grid__item--2">
            fox.
        </div>
    </div>
</div>
````

#### Ratio Four

If an element should have a proportion of four to the rest of the children, the `.grid__item--4` class should be used. The following markup gives the word _quick_ most of the extra space, since the proportion of the first and last word are set at three:

````
<div class="grid">
    <div class="grid__row">
        <div class="grid__item grid__item--3">
            The
        </div>
        <div class="grid__item grid__item--4">
            quick
        </div>
        <div class="grid__item grid__item--3">
            fox.
        </div>
    </div>
</div>
````

### Item Alignment

There are cases where an item does not align inside of a container as preferred. Because of this, different classes can be used in order to change the positioning of a grid item.

#### Center Horizontal Alignment

In order to align a component declared with the `.grid__item` class horizontally, the center-horizontal modifier can be used. Its corresponding class is labeled as `.grid__item--center-horizontal`. For instance, the following markup will center the column element with the word _quick_ horizontally:

````
<div class="grid">
    <div class="grid__column">
        <div class="grid__item">
            The
        </div>
        <div class="grid__item grid__item--center-horizontal">
            quick
        </div>
        <div class="grid__item">
            fox.
        </div>
    </div>
</div>
````

#### Center Vertical Alignment

In order to align a component declared with the `.grid__item` class vertically, the center-vertical modifier can be used. Its corresponding class is labeled as `.grid__item--center-vertical`. For instance, the following markup will center the column element with the word _quick_ vertically:

````
<div class="grid">
    <div class="grid__column">
        <div class="grid__item">
            The
        </div>
        <div class="grid__item grid__item--center-vertical">
            quick
        </div>
        <div class="grid__item">
            fox.
        </div>
    </div>
</div>
````

## Updating at Breakpoints

One of the best parts of Flex-Grid is the use of media queries to toggle layout changes at different breakpoints. Currently, three breakpoints are set:

- `$breakpoint-phone`, occurs at 0 pixels
- `$breakpoint-tablet`, occurs at 480 pixels
- `$breakpoint-desktop`, occurs at 720 pixels

In order to alter any content inside of a grid container, different modifier classes can be used:

### Toggling Rows

#### Rows at Phone Breakpoint

In order to change the number of rows at the phone breakpoint, the `.grid__row--phone-[1-6]` class should be placed on a grid element, where the number in brackets is the number of items per row. For instance, the following markup will allow for a three-item row layout past the phone breakpoint:

````
<div class="grid">
    <div class="grid__row grid__row--phone-3">
        <div class="grid__item">
            The
        </div>
        <div class="grid__item">
            quick
        </div>
        <div class="grid__item">
            brown
        </div>
        <div class="grid__item">
            fox
        </div>
        <div class="grid__item">
            jumps
        </div>
        <div class="grid__item">
            over
        </div>
        <div class="grid__item">
            the
        </div>
        <div class="grid__item">
            lazy
        </div>
        <div class="grid__item">
            brown
        </div>
        <div class="grid__item">
            dog.
        </div>
    </div>
</div>
````

#### Rows at Tablet Breakpoint

In order to change the number of rows at the tablet breakpoint, the `.grid__row--tablet-[1-6]` class should be placed on a grid element, where the number in brackets is the number of items per row. For instance, the following markup will allow for a two-item row layout past the phone breakpoint, and a three-item row layout past the tablet breakpoint:

````
<div class="grid">
    <div class="grid__row grid__row--phone-2 grid__row--tablet-3">
        <div class="grid__item">
            The
        </div>
        <div class="grid__item">
            quick
        </div>
        <div class="grid__item">
            brown
        </div>
        <div class="grid__item">
            fox
        </div>
        <div class="grid__item">
            jumps
        </div>
        <div class="grid__item">
            over
        </div>
        <div class="grid__item">
            the
        </div>
        <div class="grid__item">
            lazy
        </div>
        <div class="grid__item">
            brown
        </div>
        <div class="grid__item">
            dog.
        </div>
    </div>
</div>
````

#### Rows at Desktop Breakpoint

In order to change the number of rows at the desktop breakpoint, the `.grid__row--desktop-[1-6]` class should be placed on a grid element, where the number in brackets is the number of items per row. For instance, the following markup will allow for a two-item row layout past the tablet breakpoint, and a three-item row layout past the desktop breakpoint:

````
<div class="grid">
    <div class="grid__row grid__row--tablet-2 grid__row--desktop-3">
        <div class="grid__item">
            The
        </div>
        <div class="grid__item">
            quick
        </div>
        <div class="grid__item">
            brown
        </div>
        <div class="grid__item">
            fox
        </div>
        <div class="grid__item">
            jumps
        </div>
        <div class="grid__item">
            over
        </div>
        <div class="grid__item">
            the
        </div>
        <div class="grid__item">
            lazy
        </div>
        <div class="grid__item">
            brown
        </div>
        <div class="grid__item">
            dog.
        </div>
    </div>
</div>
````

### Toggling Columns

#### Columns at Phone Breakpoint

In order to change the number of columns at the phone breakpoint, the `.grid__column--phone-[1-6]` class should be placed on a grid element, where the number in brackets is the number of items per column. For instance, the following markup will allow for a three-item column layout past the phone breakpoint:

````
<div class="grid">
    <div class="grid__column grid__column--phone-3">
        <div class="grid__item">
            The
        </div>
        <div class="grid__item">
            quick
        </div>
        <div class="grid__item">
            brown
        </div>
        <div class="grid__item">
            fox
        </div>
        <div class="grid__item">
            jumps
        </div>
        <div class="grid__item">
            over
        </div>
        <div class="grid__item">
            the
        </div>
        <div class="grid__item">
            lazy
        </div>
        <div class="grid__item">
            brown
        </div>
        <div class="grid__item">
            dog.
        </div>
    </div>
</div>
````

#### Columns at Tablet Breakpoint

In order to change the number of columns at the tablet breakpoint, the `.grid__column--tablet-[1-6]` class should be placed on a grid element, where the number in brackets is the number of items per column. For instance, the following markup will allow for a two-item column layout past the phone breakpoint, and a three-item column layout past the tablet breakpoint:

````
<div class="grid">
    <div class="grid__column grid__column--phone-2 grid__column--tablet-3">
        <div class="grid__item">
            The
        </div>
        <div class="grid__item">
            quick
        </div>
        <div class="grid__item">
            brown
        </div>
        <div class="grid__item">
            fox
        </div>
        <div class="grid__item">
            jumps
        </div>
        <div class="grid__item">
            over
        </div>
        <div class="grid__item">
            the
        </div>
        <div class="grid__item">
            lazy
        </div>
        <div class="grid__item">
            brown
        </div>
        <div class="grid__item">
            dog.
        </div>
    </div>
</div>
````

#### Columns at Desktop Breakpoint

In order to change the number of columns at the desktop breakpoint, the `.grid__column--desktop-[1-6]` class should be placed on a grid element, where the number in brackets is the number of items per column. For instance, the following markup will allow for a two-item column layout past the tablet breakpoint, and a three-item column layout past the desktop breakpoint:

````
<div class="grid">
    <div class="grid__column grid__column--tablet-2 grid__column--desktop-3">
        <div class="grid__item">
            The
        </div>
        <div class="grid__item">
            quick
        </div>
        <div class="grid__item">
            brown
        </div>
        <div class="grid__item">
            fox
        </div>
        <div class="grid__item">
            jumps
        </div>
        <div class="grid__item">
            over
        </div>
        <div class="grid__item">
            the
        </div>
        <div class="grid__item">
            lazy
        </div>
        <div class="grid__item">
            brown
        </div>
        <div class="grid__item">
            dog.
        </div>
    </div>
</div>
````

### Hiding Grid Elements

There are cases where some parts of a display should be hidden at different breakpoints. The following classes allow for this to happen:

#### Hiding Grid Elements at Phone Breakpoint

In order to hide a grid element at the phone breakpoint, the class `.grid--hidden-phone` should be added. The following markup hides the display at the phone breakpoint:

````
<div class="grid">
    <div class="grid__row grid--hidden-phone">
        <div class="grid__item grid__item--1">
            The
        </div>
        <div class="grid__item grid__item--1">
            quick
        </div>
        <div class="grid__item grid__item--1">
            brown
        </div>
        <div class="grid__item grid__item--1">
            fox
        </div>
    </div>
</div>
````

#### Hiding Grid Elements at Tablet Breakpoint

In order to hide a grid element at the tablet breakpoint, the class `.grid--tablet-phone` should be added. The following markup hides the display at the tablet breakpoint:

````
<div class="grid">
    <div class="grid__row grid--hidden-tablet">
        <div class="grid__item grid__item--1">
            The
        </div>
        <div class="grid__item grid__item--1">
            quick
        </div>
        <div class="grid__item grid__item--1">
            brown
        </div>
        <div class="grid__item grid__item--1">
            fox
        </div>
    </div>
</div>
````

#### Hiding Grid Elements at Desktop Breakpoint

In order to hide a grid element at the desktop breakpoint, the class `.grid--hidden-desktop` should be added. The following markup hides the display at the desktop breakpoint:

````
<div class="grid">
    <div class="grid__row grid--hidden-desktop">
        <div class="grid__item grid__item--1">
            The
        </div>
        <div class="grid__item grid__item--1">
            quick
        </div>
        <div class="grid__item grid__item--1">
            brown
        </div>
        <div class="grid__item grid__item--1">
            fox
        </div>
    </div>
</div>
````
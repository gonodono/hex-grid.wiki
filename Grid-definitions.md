Though it's intuitive to define rows and columns as contiguous cells, that would
mean that, depending on the hexagon's orientation, one type would end up a
little wonky:

<p align="center">
<img src="https://github.com/gonodono/hex-grid/blob/main/images/wonky.png"
alt="Two hex grids showing examples of uneven contiguous lines."
width="40%" />
</p>

This would make it almost impossible to create certain shapes, including some
basic ones like:

<p align="center">
<img src="https://github.com/gonodono/hex-grid/blob/main/images/simple.png"
alt="One grid showing a trefoil setup, and another displaying a shield arrangement."
width="40%" />
</p>

To ensure that it is possible to make any particular setup with sensible
options, this library defines rows and columns as collinear cells. That is, each
row and column comprises only the cells that are centered directly on its line,
which gives rise to an unusual grid coordinate system.

<p align="center">
<img src="https://github.com/gonodono/hex-grid/blob/main/images/lines_default.png"
alt="One grid with row and column lines overlaid, and a second showing the resulting grid coordinates."
width="40%" />
</p>

Because of this design, the valid coordinate pairs depend on whether the even or
the odd lines are inset. When it's the evens, the grid above changes to:

<p align="center">
<img src="https://github.com/gonodono/hex-grid/blob/main/images/lines_inset_even.png"
alt="A two-grid setup similar to the one above, but with even lines inset."
width="40%" />
</p>

This might seem like a huge pain to keep track of, but one of the library's main
features is the option to display the row and column in each cell during design
and debugging, so it's trivial to get everything in the right spot when using it
as a layout:

<p align="center">
<img src="https://github.com/gonodono/hex-grid/blob/149d08ff06869f80168631112e7ac91d565407e0/images/editor_previews.png"
alt="Two Android Studio screenshots: one in the View layout editor, the second in a Composable Preview screen."
width="60%" />
</p>

If you're using it as some sort of game grid, then you're already doing math
anyway, and one more index offset or parity check here and there isn't a big
deal.

The row count, the column count, and which lines to inset are three of the four
configuration options that define a `Grid`, which is the specialized collection
for these objects.

```kotlin
interface Grid {
    val rowCount: Int
    val columnCount: Int
    val insetEvenLines: Boolean
    val enableEdgeLines: Boolean
    …
}
```

The fourth option, `enableEdgeLines`, is discussed after the layout options,
since a few items covered there are relevant to the edge lines' use and
behavior.

The library defines the `Grid.Address` class to keep a pair of row and column
indices together.

```kotlin
data class Address(val row: Int, val column: Int)
```

`Grid` itself is indexed by `Grid.Address` to access its `Grid.State` objects.

```kotlin
data class State(val isVisible: Boolean, val isSelected: Boolean)
```

If you need to read the `Grid` at runtime, it acts somewhat like
a `Map<Grid.Address, Grid.State>`: it has a `forEach()` function for iteration
and a `get` indexed accessor.

```kotlin
var firstSelected: Grid.Address? = null
grid.forEach { address, state ->
    if (state.isSelected) {
        firstSelected = address
        return@forEach
    }
}
…
val currentState = grid[firstSelected!!]
```
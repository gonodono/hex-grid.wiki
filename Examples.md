All of these examples use the pertinent framework's `ConstraintLayout`
component, and its [circular positioning functionality][circular].

The View versions use [the `HexagonDrawable` class][drawable] as the children's
backgrounds to actually draw the shape. A `<drawable>` is created in resources
for it so we can use it with the `android:background` attribute. It's been
designed to take a simple tint using `android:backgroundTint` so we can set
different colors in the layout, as well.

The Compose version's analog to the Drawable is
[the `Hexagon` Composable][composable]. It uses the same proportional spacing
for vertex calculations as `HexagonDrawable`, and integrates with Compose's
`Shape` mechanism, so it actually has several more visual options available than
the Drawable does at the moment.

The complete code is contained within [the demo's `examples` subpackage][examples],
grouped by two different formats: Shield and Grid.

<p align="center">
<img src="https://github.com/gonodono/hex-grid/blob/main/images/editors_examples.png"
alt="Screenshots of the two example formats previewed in Android Studio."
width="60%" />
</p>

<br />


## Shield

The Shields are simply one hexagon centered in the parent `ConstraintLayout`
with six others distributed around it in a circle at 60° intervals. The radius
is determined by the shorter dimension – width or height – of the cell's
bounding rectangle, plus the desired margin between the hexagons.


### Views

<sup>[<code>fragment_shield.xml</code>][view-shield-layout], [<code>ViewShield.kt</code>][view-shield]</sup>


The View version is initialized from layout XML with pre-computed measures to
let us see an accurate preview.

```xml
<androidx.constraintlayout.widget.ConstraintLayout …>

    <View
        android:id="@+id/center"
        android:layout_width="58dp"
        android:layout_height="50dp"
        android:background="@drawable/hexagon"
        android:backgroundTint="#CCCCCC"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <View
        android:id="@+id/hex_0"
        android:layout_width="58dp"
        android:layout_height="50dp"
        android:background="@drawable/hexagon"
        android:backgroundTint="#FF0000"
        app:layout_constraintCircle="@+id/center"
        app:layout_constraintCircleAngle="0"
        app:layout_constraintCircleRadius="55dp"
        tools:ignore="MissingConstraints" />

    …

</androidx.constraintlayout.widget.ConstraintLayout>
```

The hexagons' longer dimension – here, the width – is calculated as `2/√3` times
the shorter height, and the radius is the height plus a margin of `5dp`.

At runtime, the children are automatically resized to match the grid's width to
the parent's. The calculations for this are in a helper function,
`hexSizeForLineCount()`, which determines the specific cell size for a grid of
regular hexagons given the constraining dimension's length, the grid's relevant
line count, and the hexagons' orientation. This function and other tedious maths
are grouped together in [the `HexGridCalculator` object][calculator].

This function defines lines as collinear cells, not necessarily contiguous
ones. In this diagram from [the README's Grid definitions section][definitions],
you can see how the blue row lines' hexagons do not touch each other.

<p align="center">
<img src="https://github.com/gonodono/hex-grid/blob/main/images/lines_inset_even.png"
alt="The README's line diagram for an inset grid, showing row and column axes overlaid."
width="40%" />
</p>

All of the library's features deal only in these collinear lines, but the
`ConstraintLayout` Grid examples here use "natural" rows and columns, because
they build the grids by linking neighbor cells in each row start to end, top to
bottom.

The one user option in the app for the Shields is a switch that flips the
hexagons' orientation; i.e., whether a major axis is aligned horizontally or
vertically.

<p align="center">
<img src="https://github.com/gonodono/hex-grid/blob/main/images/hex_orientation.png"
alt="Two single hexagons, one with its major axis horizontal, and the other with it vertical."
width="30%" />
</p>

The only difference this makes to the layout is that the angles are all shifted
by 30°.


### Compose

<sup>[<code>ComposeShield.kt</code>][compose-shield]</sup>


The Compose version has the same setup, but obviously everything is done in code
and linked up manually.

```kotlin
val center = createRef()
Hexagon(
    ref = center,
    size = dpSize,
    modifier = { shape -> background(Color.LightGray, shape) },
    isHorizontal = isHorizontal
) {
    start.linkTo(parent.start)
    top.linkTo(parent.top)
    end.linkTo(parent.end)
    bottom.linkTo(parent.bottom)
}
repeat(6) { index ->
    Hexagon(
        ref = createRef(),
        size = dpSize,
        modifier = { shape -> background(Colors[index], shape) },
        isHorizontal = isHorizontal
    ) {
        val angle = (60F * index) + if (isHorizontal) 0F else 30F
        circular(other = center, angle = angle, distance = radius)
    }
}
```

The `hexSizeForLineCount()` is used also here to figure out the correct cell
size for the space and specs, but we have to convert most everything to `Dp`s in
order to be able to pass it to Composables and Modifiers.

<br />


## Grid

The Grid examples assemble their setups with a very simple method: constrain the
first hexagon to the top-start corner of the parent, then form a row by linking
another hexagon to the first, then another to that second one, and so on until
the end. A new row is started by linking to the first hexagon in the previous
row, thus making it just like reading for the given layout direction: row by
row, start to end, top to bottom.

Both versions also have the `ConstraintLayout` wrap its contents, and then
center it inside a plain container, like `FrameLayout` and `Box`, 'cause I don't
think it's possible to have `ConstraintLayout` center these children as a group,
since technically they're not chained together.


### Views

<sup>[<code>ViewGrid.kt</code>][view-grid]</sup>


Both versions use the same algorithm to initialize and add their children, so
we'll just take a look at View's here, and note the differences for Compose
down below.

The Grids also demonstrate two more options when fitting the content to the
container, in addition to the columns-to-width fit that the Shields do.

+ The vertical analog of that: fitting a certain number of rows to the available
  height.

+ Or, fitting the maximum number of rows and columns in the available space for
  a given hexagon size.

Again, these fittings are accomplished with helper functions from
[`HexGridCalculator`][calculator], with the example grid values being handled
and applied in [`GridData.kt`][grid-data].

In building the grid, the children's View IDs are calculated from their grid
positions, giving us an easy way to figure out which one links to which.

```kotlin
for (row in 0..<rowCount) {
    for (column in 0..<columnCount) {
        val viewId = row * columnCount + column + 1 // View.id should be > 0
        val params = ConstraintLayout.LayoutParams(
            hexWidth.roundToInt(),
            hexHeight.roundToInt()
        )
        when {
            row == 0 && column == 0 -> {
                params.startToStart = PARENT_ID
                params.topToTop = PARENT_ID
            }

            column == 0 -> {
                params.circleConstraint = viewId - columnCount
                params.circleRadius = radius
                params.circleAngle =
                    naturalRowStartAngle(isHorizontal, isLtr, row)
            }

            else -> {
                params.circleConstraint = viewId - 1
                params.circleRadius = radius
                params.circleAngle =
                    naturalRowTailAngle(isHorizontal, isLtr, column)
            }
        }
        val view = TextView(context).apply {
            id = viewId
            …
        }
        addView(view, params)
    }
}
```

Apart from which neighbor to link to, each hexagon also needs to know its
relative angle, and that comes from two more `HexGridCalculator` functions:
`naturalRowStartAngle` and `naturalRowTailAngle()`, which are really just tiny
lookup tables in the form of nested `when`s.


### Compose

<sup>[<code>ComposeGrid.kt</code>][compose-grid]</sup>


Again, the Compose version is very similar to the View one, with adjustments for
the framework. Really, other than the basic differences you've seen already, the
only difference is that we track `ConstrainedLayoutReference`s instead of IDs,
so the position calculation is used to index into a list of those references,
rather than being directly associated with the `Hexagon`s.

```kotlin
ConstraintLayout {
    val refs = mutableListOf<ConstrainedLayoutReference>()
    for (row in 0..<data.rowCount) {
        for (column in 0..<data.columnCount) {
            val index = row * data.columnCount + column
            val ref = createRef().also { refs += it }
            …
            Hexagon(
                ref = ref,
                size = dpSize,
                modifier = { shape -> border(2.dp, color, shape) },
                isHorizontal = isHorizontal,
                text = (index + 1).toString()
            ) {
                when {
                    row == 0 && column == 0 -> {
                        start.linkTo(parent.start)
                        top.linkTo(parent.top)
                    }

                    column == 0 -> {
                        val angle = naturalRowStartAngle(
                            isHorizontal = isHorizontal,
                            isLtr = isLtr,
                            row = row
                        )
                        circular(
                            other = refs[index - data.columnCount],
                            angle = angle,
                            distance = radius
                        )
                    }

                    else -> {
                        val angle = naturalRowTailAngle(
                            isHorizontal = isHorizontal,
                            isLtr = isLtr,
                            column = column
                        )
                        circular(
                            other = refs[index - 1],
                            angle = angle,
                            distance = radius
                        )
                    }
                }
            }
        }
    }
}
```


  [circular]: https://developer.android.com/reference/androidx/constraintlayout/widget/ConstraintLayout#circular-positioning-added-in-1.1

  [examples]: https://github.com/gonodono/hex-grid/tree/main/demo/src/main/kotlin/com/gonodono/hexgrid/demo/examples

  [drawable]: https://github.com/gonodono/hex-grid/blob/main/demo/src/main/kotlin/com/gonodono/hexgrid/demo/examples/internal/HexagonDrawable.kt

  [composable]: https://github.com/gonodono/hex-grid/blob/main/demo/src/main/kotlin/com/gonodono/hexgrid/demo/examples/internal/Hexagon.kt

  [calculator]: https://github.com/gonodono/hex-grid/tree/main/demo/src/main/kotlin/com/gonodono/hexgrid/demo/examples/internal/HexGridCalculator.kt

  [definitions]: https://github.com/gonodono/hex-grid?tab=readme-ov-file#grid-definitions

  [view-shield]: https://github.com/gonodono/hex-grid/blob/main/demo/src/main/kotlin/com/gonodono/hexgrid/demo/examples/shield/ViewShield.kt

  [view-shield-layout]: https://github.com/gonodono/hex-grid/blob/main/demo/src/main/res/layout/fragment_shield.xml

  [compose-shield]: https://github.com/gonodono/hex-grid/blob/main/demo/src/main/kotlin/com/gonodono/hexgrid/demo/examples/shield/ComposeShield.kt

  [view-grid]: https://github.com/gonodono/hex-grid/blob/main/demo/src/main/kotlin/com/gonodono/hexgrid/demo/examples/grid/ViewGrid.kt

  [compose-grid]: https://github.com/gonodono/hex-grid/blob/main/demo/src/main/kotlin/com/gonodono/hexgrid/demo/examples/grid/ComposeGrid.kt

  [grid-data]: https://github.com/gonodono/hex-grid/blob/main/demo/src/main/kotlin/com/gonodono/hexgrid/demo/examples/grid/GridData.kt
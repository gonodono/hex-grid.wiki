The Shields are simply one hexagon centered in the parent `ConstraintLayout`
with six others distributed around it in a circle at 60° intervals. The radius
is determined by the shorter dimension – width or height – of the cell's
bounding rectangle, plus the desired margin between the hexagons.


## Views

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

The hexagon's longer dimension – here, the width – is calculated as `2/√3` times
the shorter height, and the radius is the shorter side plus the margin, which is
`5dp` here, for the total `55dp`.

At runtime, the children are automatically resized to match the grid's width to
the parent's. The calculations for this are in a helper function,
`hexSizeForLineCount()`, which determines the specific cell size for a grid of
regular hexagons given the constraining dimension's length, the grid's relevant
line count, and the hexagons' orientation. This function and other tedious maths
are grouped together in [the `HexGridCalculator` object][calculator].

This function defines lines as collinear cells, not necessarily contiguous
ones. In this diagram from [the Grid definitions section][definitions], you can
see how the blue row lines' hexagons do not touch each other.

<p align="center">
<img src="https://github.com/gonodono/hex-grid/blob/main/images/lines_inset_even.png"
alt="Grid definition's diagram for an inset grid, showing row and column axes overlaid."
width="50%" />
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
alt="Two single hexagons, one with a major axis horizontal, and the other with it vertical."
width="30%" />
</p>

The only difference this makes to the layout is that the angles are all shifted
by 30°.


## Compose

<sup>[<code>ComposeShield.kt</code>][compose-shield]</sup>

The Compose version has the same setup, but obviously everything is done in code.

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

---

[Next: **Grid** →](Grid)


  [calculator]: https://github.com/gonodono/hex-grid/tree/main/demo/src/main/kotlin/com/gonodono/hexgrid/demo/examples/internal/HexGridCalculator.kt

  [definitions]: https://github.com/gonodono/hex-grid/wiki/Grid-definitions

  [view-shield]: https://github.com/gonodono/hex-grid/blob/main/demo/src/main/kotlin/com/gonodono/hexgrid/demo/examples/shield/ViewShield.kt

  [view-shield-layout]: https://github.com/gonodono/hex-grid/blob/main/demo/src/main/res/layout/fragment_shield.xml

  [compose-shield]: https://github.com/gonodono/hex-grid/blob/main/demo/src/main/kotlin/com/gonodono/hexgrid/demo/examples/shield/ComposeShield.kt
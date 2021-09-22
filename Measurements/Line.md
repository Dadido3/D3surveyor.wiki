A line defined by two points.

A `Fit to vector direction` constraint can be defined to align the two points to a direction vector.
The line direction vector that is compared to the given direction vector has its origin at point 1 and points in the direction of point 2.

Line objects will be present in exported OBJ files.

## Parameters

- `Point 1`: The first point (starting point) of the line.
- `Point 2`: The second point (end point) of the line.
- `Fit to direction vector`: Constraint that forces the line into the direction of the given vector.
  The accuracy defines how much the constraint is weighted in the optimization.

![Page with line parameters](../Measurements/Line-Example.png)

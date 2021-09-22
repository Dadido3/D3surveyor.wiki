A tripod defines a series of distance measurements to points from a single central point.
Imagine a rangefinder mounted to a tripod's ball head (or gimbal).

Every tripod measurement series has to be done from a fixed point (Don't move the tripod between measurements).
After you have finished a series, you can move the tripod and create a new tripod object.
Once every point has been measured from 3 different tripod positions that don't fall in a line, the measured geometry will have two solutions.
With one more tripod, the geometry will be fully defined.

## Parameters

- `Name`: The name of the tripod measurement series.
- `Accuracy`: Accuracy in meters.
  This defines how much the optimizer weights the measurements done by this device.
- `Position`: The position of the pivot point of the tripod.
  The exact position is most likely unknown, it's best to let the optimizer estimate the position.
- `Offset`: The offset of the measurement device on the ball head along the direction of measurement.
  See below for details about the geometry.
  If there are enough measurements, this parameter can easily be determined by the optimizer.
- `Side offset`: The "sideways" offset of the measurement device on the ball head orthogonal to the measurement direction.
  See below for details about the geometry.
  Must not be negative.
  If there are enough measurements, this parameter can easily be determined by the optimizer.

![Page with tripod parameters and measurements](../Measurements/Tripod-Example.png)

## Tips

- Don't move the tripod when doing a series of measurements.
- The reference point of your device doesn't matter (back, front, ...), as long as it stays the same throughout a measurement series.
- When measuring a corner of a room from the inside use the "maximum" function of your rangefinder and search for the largest distance to that corner.
- When measuring an outside corner of some object use the "minimum" function of your rangefinder to find the closest distance.

## Offset geometry

- $m$ is the distance as shown by the rangefinder.
- $o$ is the offset along the direction of measurement.
  This value may be negative if the reference of your measurement device is behind the ball head.
- $o_s$ describes the shortest distance from the tripod's pivot point (ball head center) to the laser line.
- $d$ is the actual distance between the point that is being measured, and the pivot point.

![Drawing of the tripod measurement geometry](../Measurements/Tripod-Geometry.svg)

## Alternative measurement method

Instead of mounting a rangefinder on a tripod, it's possible to use a ball as a central point of all measurements (e.g. table tennis ball).
This ball has to be mounted on a tripod, or be fixed to any other object.

Distance measurements are then taken from every point to the ball surface.
It may help to use the "minimum" function of your rangefinder to search for the closest distance on the ball.

When following this method, the offset $o$ has to be equal the radius of the ball, while the side offset $o_s$ should be 0.

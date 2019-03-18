## Coordinate system

The x and y coordinates in positrack are different than in most software. The 0,0 coordinate is located at the top-left of the video. This means that as the animal travels south, the values on the y-axis increase.

#### Two white spots

These LED arrays have a large spot in front of the head and a small spot at the back.

The head direction is calculated with the heading function.

<code>
heading(tr->spot_mean_x[1]-tr->spot_mean_x[0],tr->spot_mean_y[1]-tr->spot_mean_y[0]), // heading
</code>

Which is 

<code>
heading(small_spot_x - large_spot_x, small_spot_y - large_spot_y)
</code>

The heading function returns the angle of the vector relative to the vector (1,0), but given the order of the spots in the function call, the resulting coordinate system is as follows:

* East = 180
* North = 90
* West = 0
* South = 270

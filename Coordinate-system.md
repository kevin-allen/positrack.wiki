## Coordinate system

The x and y coordinates in positrack are different than in most software. The 0,0 coordinate is located at the top-left of the video. This means that as the animal travels south, the values on the y-axis increase.

#### Two white spots
The head direction is calculated with the heading function.

<code>
heading(tr->spot_mean_x[1]-tr->spot_mean_x[0],tr->spot_mean_y[1]-tr->spot_mean_y[0]), // heading
</code>

Which is 

<code>
heading(small_spot_x - large_spot_x, small_spot_y - large_spot_y)
</code>

This results in this coordinate system:

* East = 180
* North = 90
* West = 0
* South = 270

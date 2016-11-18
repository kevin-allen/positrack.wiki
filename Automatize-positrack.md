# positrackStartStop

You can start and stop positrack from the terminal using an other c program called positrackStartStop

In terminal 1
    
    positrack

In terminal 2

    positrackStartStop start_tracking
    positrackStartStop stop_tracking 

# Set the default file base

You can set the default file base by putting the name in a file called `positrack.file.base` located in your home directory.

    echo "dino2" > ~/positrack.file.base
# Set center of environment for ONE_WHITE_SPOT_CIRCULAR tracking mode

This tracking mode looks for a LED that rotates around a point. The head direction is the angle of the LED relative to the point. You can give the coordinates of the point in the file `positrack.center.xy` located in your home directory. The file should have 2 lines with x and y coordinates on different lines.
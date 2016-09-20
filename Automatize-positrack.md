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
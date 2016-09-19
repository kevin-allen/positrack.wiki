# positrack

This is our position tracking system that works with a firewire camera. It calculates the position and head direction of an animal online and saves these data into a text file. It is commonly used in combination with [ktan](https://github.com/kevin-allen/ktan), our recording software.





## Resources used by positrack

Start a tracking process with positrack. In a second terminal, run `top`. If positrack is using close to 100% of a thread, it might be that your computer is too slow. Make sure that the synchronization is working fine.


## positrackStartStop

You can start and stop positrack from the terminal using an other c program called positrackStartStop

In terminal 1
    
    positrack

In terminal 2

    positrackStartStop start_tracking
    positrackStartStop stop_tracking 


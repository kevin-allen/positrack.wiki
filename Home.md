# positrack

This is our position tracking system that works with a firewire camera. It calculates the position and head direction of an animal online and saves these data into a text file. It is commonly used in combination with [ktan](https://github.com/kevin-allen/ktan), our recording software.



## Output file

When you track, a positrack file is generated in your home directory. This is a simple text file. The first line is a header. Each subsequent line corresponds to a video frame. The file name is build of the subject name, the date and a trial number. The trial number is incremented automatically each time you stop a tracking process. The extension of the file is `positrack`. The variable saved depends on the type of tracking you are using. 

Here is the definition of the names in the header of the files.

* no: frame number 
* capTime: timestamp of the frame from the video camera
* startProcTime: time at which the frame arrived in RAM and processing started
* procDuration: duration of the processing for a frame
* x: x-axis position
* y: y-axis position
* hd: head direction
* nSpots: number of bright spots that were detected
* nPixSpot: number of pixels in a spot
* xSpot: x-axis position of a spot
* ySpot: y-axis position of a spot

## Resources used by positrack

Start a tracking process with positrack. In a second terminal, run `top`. If positrack is using close to 100% of a thread, it might be that your computer is too slow. Make sure that the synchronization is working fine.

## Positrack shared memory

If you would like to use the position data to run close loop experiments, one way to do this is to write a separate program that access positrack shared memory. The shared memory contains the last 100 position data. We use this approach to avoid making the positrack software too complex. The source code of a simple example is in `~/repo/positrack/src/read_shared_memory_example.cpp`

## positrackStartStop

You can start and stop positrack from the terminal using an other c program called positrackStartStop

In terminal 1
    
    positrack

In terminal 2

    positrackStartStop start_tracking
    positrackStartStop stop_tracking 

## Common problems
  * If the video is not working, make sure that you have the correct permission for the file /dev/fw0.

`chown username /dev/fw0`
    
  * If the using the parallel port for synchronization, make sure that you have the correct permission for the file /dev/parport0. You can try this. 

`chown username /dev/parport0`

 
  * If the positrack files contain commas instead of dots, change your locale variables on your computer. On recent Fedora, go to language and region in the system settings and set format to english UK.

  * Computer freezing: 
    * Check for ground loops if you have several devices connected to the computer.
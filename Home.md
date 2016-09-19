# positrack

This is our position tracking system that works with a firewire camera. It calculates the position and head direction of an animal online and saves these data into a text file. It is commonly used in combination with [ktan](https://github.com/kevin-allen/ktan), our recording software.



## Test the camera with coriander
[coriander](http://damien.douxchamps.net/ieee1394/coriander/) is a freely available program that uses the same library as positrack to access the camera. It is a much better tool to test if the camera is set properly.
  - Install coriander
    `yum install coriander`
or 
    `sudo apt-get install coriander`
  - Start coriander from a terminal by typing `coriander`
  - Try to start the video from the camera. This normally works. If you can't get the camera to play a video at this point, things are very unlikely to work if you don't solve this problem first.
Here is a link: http://damien.douxchamps.net/ieee1394/coriander/


## Download some libraries for positrack

If you are using Fedora

    yum install gtk2-devel
    yum install gstreamer1-devel
    yum install gstreamer1-plugins-base-devel
    yum install libdc1394-devel

If you are using Ubuntu

    sudo apt-get install libgtk2.0-dev
    sudo apt-get install libgstreamer1.0-dev
    sudo apt-get install libgstreamermm-1.0-dev
    sudo apt-get libgstreamer-plugins-base1.0-dev
    sudo apt-get install libdc1394-22-dev

## Download positrack
    cd ~
    mkdir repo
    cd repo
    git clone https://github.com/kevin-allen/positrack.git
    cd positrack
    autoreconf
    ./configure
    make
    su
    make install

If autoreconf fails, just look at the error message and do what it says. If it says that it is missing some files, just type:

    automake --add-missing

## Create a positrack.config file
The normal setting of positrack are stored in a file called positrack.config in the home directory of the user. This file is needed to start positrack. Each line of the file control one feature of positrack. Here is the list of features followed by their possible values
  - camera source: FIREWIRE_COLOR FIREWIRE_BACK_WHITE
  - tracking mode: ONE_WHITE_SPOT TWO_WHITE_SPOTS RED_GREEN_BLUE_SPOTS
  - synchronization mode: NONE PARALLEL_PORT
  - playback mode: ON OFF
  - draw spots mode: NO ALL ONLY_USED_SPOTS
  - draw object mode: ONE_BLACK_DOT NO_DOT
  - pulse_valid_position: ON OFF

A default positrack.config file is located in the directory `~/repo/positract/data/`. You can use this one by copying it to your home directory

    cp ~/repo/positrack/data/positrack.config ~/


## Permission to read and write to the parallel port

The parallel port should appear as /dev/parport0 on linux system. The user of positrack needs read and write permission on this file. The best way to do this is to add the group lp to the user of positrack.

    sudo usermod -a -G lp username

Log out and log back in and you should have access to /dev/parport0.

## Start positrack

To start positrack, open a terminal and type `positrack`
If something goes wrong, the error messages are printed in the terminal so look there if the program does not work properly. positrack is controlled via the menu at the top.

## Best conditions for tracking

positrack was developed to track bright LEDs on a very dark background. You might have to dim the room light to do so or change the shutter speed of the camera. You can modify some settings of the camera with `coriander`. The best is to have a black background.

## LED array for tracking

positrack is tracking small led arrays. It can track a single bright LED, an array with a large and small bright LEDs or an array containing a red, blue and green array.

## Synchronization with electrophysiological recordings
When the synchronization is set to PARALLEL_PORT in the ~/positrack.conf file, the tracking system will generate a ttl pulse for each frame processed by positrack. The voltage goes up when the frame arrives in the computer memory and it goes down when the tracking is completed. The signal is sent to D0 (pin 2) of the parallel port. You can use pin 25 as ground.

To test this, simply connect pin 2 and 25 to an oscilloscope and start tracking with positrack. You should see ttl pulses.

When positrack is used with the Intan Evaluation Board, you can sent the ttl pulse to the digital input 0 of the board. Make sure the ttl pulses varies from 0 to 3.3 V.

See the `notes` file in the repository for more information on the synchronization test that we ran.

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
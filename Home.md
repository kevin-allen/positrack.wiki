# positrack

This is our position tracking system that works with a firewire camera. It calculates the position and head direction of an animal online and saves these data into a text file. It is commonly used in combination with [ktan](https://github.com/kevin-allen/ktan), our recording software.

## Material
  - Computer with enough PCI and/or PCIe ports to connect a firewire card and a parallel port card. The computer should run a recent version of Linux operating system (Ubuntu and Fedora have been used in the past). The processor of the computer should be relatively fast as the position of the LEDs is calculated online. A good graphic card will not hurt either.
  - Firewire 800 card that connects to PCIe port [Conrad 972130-62](http://www.conrad.de/ce/de/product/972130/3-Port-FireWire-400800-PCI-Express-Karte?ref=searchDetail) 60.99 Euro
  - Camera and lens 
    - For infrared tracking, all ordered from [Imaging source](http://www.theimagingsource.com/en_US/).
      - [DMK 23FM021](http://www.theimagingsource.com/en_US/products/cameras/firewire-cmos-ccd-mono/dmk23fm021) 349,00 Euro
      - [RICOH FL-HC0614-2M, 6mm F/1.4 2MEGA](http://www.ricoh.com/fa_security/lens/2m/) 159 Euro
      - Infrared filter (dark red), Schneider industrial quality, thread M30,5x0,5     91 Euro
    - For color tracking, all ordered from Imaging source
      - [DFK 23FM021](http://www.theimagingsource.com/en_US/products/cameras/firewire-cmos-ccd-color/dfk23fm021/) 349,00 Euro
      - Ricoh 6 mm 1:1.4 C 1/2" M30.5 lens (H614-MQ(KP)), order from Imaging source, 159 Euro
  - Firewire 800 Camera cable 3 meter [Conrad 1082553-62](http://www.conrad.de/ce/de/product/1082553/FireWire-Anschlusskabel-1x-Firewire-800-Stecker-9pol-1x-Firewire-800-Stecker-9pol-3-m-Transparent-Delock?ref=searchDetail) 16.29 Euro
  - Parallel port that connect to PCI or PCIe ports [Conrad 972542 - 62](https://www.conrad.de/de/1-port-serielle-steckkarte-pcie-972542.html?gclid=CJSrwK6m8M4CFUKeGwodIxcPlg&insert_kz=VQ&hk=SEM&WT.srch=1&WT.mc_id=google_pla&s_kwcid=AL!222!3!106560162537!!!g!!&ef_id=V8k87QAABflaPF1L:20160902084845:s) 24.99 Euro
  - Parallel port cable [Conrad 972302 - 62](https://www.conrad.de/de/seriell-parallel-verlaengerungskabel-1x-d-sub-stecker-25pol-1x-d-sub-buchse-25pol-450-m-grau-digitus-972302.html) 17.69 Euro

## Install the hardware
  - Install Ubuntu or Fedora on the computer and perform and update.
  - Shutdown your computer, unplug all the cables including the power cable from the computer.
  - Put a firewire card into a PCIe or PCI slot. 
  - Put the parallel port into a PCI or PCIe slot.
  - Close the computer casing.
  - Connect the camera to the firewire card with the firewire cable.
  - Connect the parallel port cable to the parallel port.
  - Reconnect all the cables to your computer.
  - Boot the computer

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
# Test the camera with coriander
[coriander](http://damien.douxchamps.net/ieee1394/coriander/) is a freely available program that uses the same library as positrack to access the camera. It is a much better tool to test if the camera is set properly.
  - Install coriander
    `yum install coriander`
or 
    `sudo apt-get install coriander`
  - Start coriander from a terminal by typing `coriander`
  - Try to start the video from the camera. This normally works. If you can't get the camera to play a video at this point, things are very unlikely to work if you don't solve this problem first.
Here is a link: http://damien.douxchamps.net/ieee1394/coriander/

If you have a color camera, you need to use a bayer method to get the color. This is done in coriander by going in Services/Receive/Options. Set it to "Nearest".


# Download some libraries for positrack

If you are using Fedora

    yum install gtk2-devel
    yum install gstreamer1-devel
    yum install gstreamer1-plugins-base-devel
    yum install libdc1394-devel

If you are using Ubuntu

    sudo apt-get install libgtk2.0-dev
    sudo apt-get install libgstreamer1.0-dev
    sudo apt-get install libgstreamermm-1.0-dev
    sudo apt-get install libgstreamer-plugins-base1.0-dev
    sudo apt-get install libdc1394-22-dev

# Download positrack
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

# Create a positrack.config file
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


# Permission to read and write to the parallel port

The parallel port should appear as /dev/parport0 on linux system. The user of positrack needs read and write permission on this file. The best way to do this is to add the group lp to the user of positrack.

    sudo usermod -a -G lp username

Log out and log back in and you should have access to /dev/parport0.

# Start positrack

To start positrack, open a terminal and type `positrack`
If something goes wrong, the error messages are printed in the terminal so look there if the program does not work properly. positrack is controlled via the menu at the top.


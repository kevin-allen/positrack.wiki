# positrack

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
  - Shutdown your computer, unplug all the cables including the power cable from the computer.
  - Put a firewire card into a PCIe or PCI slot. 
  - Put the parallel port into a PCI or PCIe slot.
  - Close the computer casing.
  - Connect the camera to the firewire card with the firewire cable.
  - Connect the parallel port cable to the parallel port.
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


## Download some libraries for positrack on Fedora 

    yum install gtk2-devel
    yum install gstreamer1-devel
    yum install gstreamer1-plugins-base-devel
    yum install libdc1394-devel
## Download some libraries for positrack on Ubuntu

    sudo apt-get install libgtk2.0-dev
    sudo apt-get install gstreamer1.0*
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
The normal setting of positrack are stored in a file called positrack.config in your home directory. To be able to run positrack, this file needs to be first created. Each line of the file control different features of positrack. Here is the list of feature followed by their possible values
  - camera source: FIREWIRE_COLOR FIREWIRE_BACK_WHITE
  - tracking mode: ONE_WHITE_SPOT TWO_WHITE_SPOTS RED_GREEN_BLUE_SPOTS
  - synchronization mode: NONE COMEDI
  - playback mode: ON OFF
  - draw spots mode: NO ALL ONLY_USED_SPOTS
  - draw object mode: ONE_BLACK_DOT NO_DOT
  - pulse_valid_position: ON OFF
  - pulse_distance: ON OFF

Here is an example of file to track 3 leds (red, green, blue) that uses comedi to sychronize to the recording system

    FIREWIRE_COLOR
    RED_GREEN_BLUE_SPOTS
    COMEDI
    ON
    ONLY_USED_SPOTS
    ONE_BLACK_DOT
    OFF
    OFF

## Start positrack

To start positrack, open a terminal and type <code> positrack </code>
If something goes wrong, the error are printed in the terminal so look there if the program does not work properly. You should be able to see the video just by clicking on the video/start button from the menu.

## Best conditions for tracking

positrack was develop to track bright LEDs on a very dark background. You might have to dim the light to do so or change the shutter speed of the camera. Tracking LEDs in a bright background will not work at the moment.

### LED array for tracking

positrack is tracking small led arrays. It can track a single bright LED, an array with a large and small bright LEDs or an array containing a red, blue and green array.

### Testing if synchronization work
When the synchronization is set to on in the ~/positrack.conf file, the tracking system will generate a ttl pulse for each frame processed by positrack. The voltage goes up when the frame is obtained from the camera buffer and it goes down when the tracking is completed. The signal comes out of the analog input 0 (AO0) of the BNC-2090A BNC. To see this pulse, simply connect AO0 to an oscilloscope. You should see a pulse. The frequency of this pulse should reflect the sampling rate of the camera.

## Common problems
  * If the video is not working, make sure that you have the correct permission for the file /dev/fw0 and /dev/fw1.

    chown kevin /dev/fw0
    chown kevin /dev/fw1

  * If using a comedi supported card for the synchronization with the recording system, make sure that you have the correct permission for the file /dev/comedi0. You can try this. 

    su 
    chown kevin /dev/comedi0
    chmod u+rw /dev/comedi0


  * If the synchronization signal is not observed, make sure that the calbe connected to the National Instruments card is in the correct port of the card (channels 0-15).

  * If the positrack files contain commas instead of dots, change your locale variables on your computer. On recent Fedora, go to language and region in the system settings and set format to english UK.

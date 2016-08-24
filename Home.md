# positrack

## Material
  - Computer with PCI and PCIe ports. You will need to set up the computer by following these 3 sets of instructions: [[newcomputer| set up new computer]] -- [[build_kernel | build a new kernel]] -- [[comedi_drivers|comedi drivers]]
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
  - [National Instrument card NI PCI-6259](http://sine.ni.com/nips/cds/view/p/lang/de/nid/14128) that connects to the PCI port of the computer. 1,820 Euro
  - [National Instrument SHC68-EPM shielded cable 2 meter](http://sine.ni.com/nips/cds/view/p/lang/de/nid/201628). 159 Euro
  - [National Instrument NI SCB-68A interface](http://sine.ni.com/nips/cds/view/p/lang/de/nid/210777). 370 Euro

## Install the hardware
  - Shutdown your computer, unplug all the cables including the power cable from the computer.
  - Put a firewire card into PCIe slot. 
  - Put the National instrument card into the PCI slot.
  - Close the computer casing and boot it up.
  - Connect the camera to the firewire card.
  - Connect the SHC68-EPM cable to the NI PCI-6259 card. Make sure you select the output for channels 0-16.
  - Fix the BNC-2090A BNC interface to a computer rack where the setup will be located.
  - Connect the SHC68-EPM cable at the back of the BNC-2090A BNC interface.

## Test the camera with coriander
  - Install a software called coriander
    yum install coriander
  - Start coriander from a terminal and look if you can display a video from the camera. If you can't get the camera to play a video at this point, things are very unlikely to work at a further stage as the tracking software is using the same library to interact with camera.
Here is a link: http://damien.douxchamps.net/ieee1394/coriander/


## Download some libraries for positrack 

    yum install gtk2-devel
    yum install gstreamer1-devel
    yum install gstreamer1-plugins-base-devel
    yum install libdc1394-devel
    yum install comedilib-devel

## Download positrack
 - Go to the online positrack repository and clone it into your home directory. 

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

positrack is tracking small led arrays. It can track a single bright LED, an array with a large and small bright LEDs or an array containing a red, blue and green array. See the dedicated [[led_arrays_tracking |LED array page]].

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

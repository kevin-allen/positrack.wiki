## Common problems
  * If the video is not working, make sure that you have the correct permission for the file /dev/fw0.

`chown username /dev/fw0`
    
  * If the synchronization with the parallel port does not work, make sure that /dev/parport0 exists and also that it has the correct permission. You can try this to set the right permission, changing username by your user name.

`chown username /dev/parport0`

  * If there is no /dev/parport0. This suggests that the parallel port card was not automatically detected. Without the /dev/parport0 file, there is no synchronization possible.

  * If there is a /dev/parport0 and a /dev/parport1, it might be that you should use parport1 instead of 0. To do this, change the line  `#define PARALLELPORTFILE "/dev/parport0"` in the file main.h located in the src directory. Then make and make install.


  * If the positrack files contain commas instead of dots, change your locale variables on your computer. On recent Fedora, go to language and region in the system settings and set format to english UK.

  * Computer freezing: 
    * Check for ground loops if you have several devices connected to the computer.


  * The tracking does not stop immediately when you stop it.
    * Check that the definition of INTERVAL_BETWEEN_TRACKING_CALLS_MS is 20 in main.h. You will have to make and make install after changing this.
    #define INTERVAL_BETWEEN_TRACKING_CALLS_MS 20
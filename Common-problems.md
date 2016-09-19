## Common problems
  * If the video is not working, make sure that you have the correct permission for the file /dev/fw0.

`chown username /dev/fw0`
    
  * If the using the parallel port for synchronization, make sure that you have the correct permission for the file /dev/parport0. You can try this. 

`chown username /dev/parport0`

 
  * If the positrack files contain commas instead of dots, change your locale variables on your computer. On recent Fedora, go to language and region in the system settings and set format to english UK.

  * Computer freezing: 
    * Check for ground loops if you have several devices connected to the computer.
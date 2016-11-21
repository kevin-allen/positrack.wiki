# Synchronization with electrophysiological recordings
When the synchronization is set to PARALLEL_PORT in the ~/positrack.conf file, the tracking system will generate a ttl pulse for each frame processed by positrack. The voltage goes up when the frame arrives in the computer memory and it goes down when the tracking is completed. The signal is sent to D0 (pin 2) of the parallel port. You can use pin 25 as ground.

To test this, simply connect pin 2 and 25 to an oscilloscope and start tracking with positrack. You should see ttl pulses.

When positrack is used with the Intan Evaluation Board, you can sent the ttl pulse to the digital input 0 of the board. The maximum voltage of the Intan Evaluation Board is 3.3 V, and the high voltage of the ttl pulse from the parallel port can vary depending on hardware. Make sure you are not sending a high voltage above 3.3 to the Intan Board. If the voltage from parallel port is higher than 3.3 V, just build a small circuit with 2 resistors to reduce the voltage below 3.3 V.

See the `notes` file in the repository for more information on the synchronization test that we ran.


# Interface cable between parallel port (25 pins) of the computer and the Evaluation board.

## Materials

* Multicomp 5501-25PA-02-F1 [Farnell, 1084674](http://de.farnell.com/multicomp/5501-25pa-02-f1/d-sub-stecker-l-tbar-25pol/dp/1084674?ost=1084674&selectedCategoryId=&categoryNameResp=Alle%2BKategorien&searchView=table&iscrfnonsku=false), 1.61 Euro
* Multicomp MC-DPPK25-BLUE-K D-Sub-Endgehaeuse [Farnell, 2346838](http://de.farnell.com/multicomp/mc-dppk25-blue-k/endgeh-use-kst-vertikal-blau-25pol/dp/2346838?ost=2346838&selectedCategoryId=&categoryNameResp=Alle%2BKategorien&searchView=table&iscrfnonsku=false), 1.53 Euro
* Multicomp 13-28 HF/Koaxialsteckverbinder [Farnell, 1169702](http://de.farnell.com/multicomp/13-28/bnc-einbaukupplung-isoliert-50/dp/1169702?ost=1169702&selectedCategoryId=&categoryNameResp=Alle%2BKategorien&searchView=table&iscrfnonsku=false) 4.04 Euro
* Pro Signal BNC BNC Plug 3 m Kabel [Farnell, 4257340](http://de.farnell.com/pro-signal/bnc-plug-plug-rg59/kabel-rg59-bnc-stecker-stecker/dp/4257340?ost=4257340&selectedCategoryId=&categoryNameResp=Alle%2BKategorien&searchView=table&iscrfnonsku=false) 6.99 Euro

## Building the interface
### Parallel port to BNC cable

1) Cut one end of the BNC cable and separate the ground and signal wires.
2) Solder the signal wire to pin 2 of the back of the parallel port plug.
3) Solder the ground wires to pin 25 of the back of the parallel port plug.
4) Put the parallel port plug into its case, put Epoxy glue over the soldering to make sure they never come undone.
5) Close the parallel port plug case.
6) Use a voltmeter to make sure there is no short circuit between pin 2 and pin 25.

### Intan evaluation board end

1) The board should be fixed within a plastic case. 
2) Drill a hole in the case to place the BNC plug into it.
3) Solder the signal pin of the BNC plug to an insulated cable.
4) Solder the ground of the BNC plug to an insulated cable.
5) Attach the BNC plug to the case.
6) Connect the signal to the digital input 0 of the Evaluation board.
7) Connect the ground to the ground of the Evaluation board.
8) Use a voltmeter to make sure there is no short circuit between the signal and ground pin.

Now you can connect your parallel port to BNC cable to the BNC plug attached to the Evaluation board.

# Testing synchronization

This was done with positrack using the parallel port.

### Methods:

  * Delays in detecting a flashing LED
  * Arduino to flash an LED (500ms on / 500ms off) in the field of view of the camera.
  * The 3V pulse powering the LED is splitted and fed into ktan, sampling rate 20 kHz.
  * Tracking at ~50 Hz with firewire camera 800.
  * Tracking software send set output pulse to 3 V if LED detected, to 0 V if no detection.
  * Detect the difference in 0-3 V transition for LED and tracking during a 1 hour recording.

### Results: 

   * Output positrack file is same length as the number of ttl pusles indicating start of frame processing.
   * Difference between frame timestamp and start frame processing is around 20 ms, the exact value is saved in the positrack file.
   * The delay between the led turn on and the led detected is between 34 and 60 ms. This delay is explained by the processing time of each frame (10-23 ms) and the delay between frame timestamp and the reception of frame in RAM (20-21 ms). The remaining ms are most likely due to capture time (4-20 ms). 

### Conclusion:  

  * Real-time analysis is delayed by approximately 34 to 60 ms.
  * When this is an important factor, use high sampling rate to minimize the delay.
  * For off-line analysis, use the time of the raising phase of ttl (frame in RAM) and subtract the difference between time in RAM and frame timestamp: `frame time = time ttl in ram - (timestamp in Ram - timestamp of frame capture)`. You get the `time ttl in ram` from the up phase of ttl pulses in .dat files. The timestamp in Ram and timestamp of frame capture can be found in the .positrack file
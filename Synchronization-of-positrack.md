# Synchronization with electrophysiological recordings
When the synchronization is set to PARALLEL_PORT in the ~/positrack.conf file, the tracking system will generate a ttl pulse for each frame processed by positrack. The voltage goes up when the frame arrives in the computer memory and it goes down when the tracking is completed. The signal is sent to D0 (pin 2) of the parallel port. You can use pin 25 as ground.

To test this, simply connect pin 2 and 25 to an oscilloscope and start tracking with positrack. You should see ttl pulses.

When positrack is used with the Intan Evaluation Board, you can sent the ttl pulse to the digital input 0 of the board. Make sure the ttl pulses varies from 0 to 3.3 V.

See the `notes` file in the repository for more information on the synchronization test that we ran.


# Interface cable between parallel port (25 pins) of the computer and the Evaluation board.

## Materials

* Multicomp 5501-25PA-02-F1 [Farnell, 1084674](http://de.farnell.com/multicomp/5501-25pa-02-f1/d-sub-stecker-l-tbar-25pol/dp/1084674?ost=1084674&selectedCategoryId=&categoryNameResp=Alle%2BKategorien&searchView=table&iscrfnonsku=false), 1.61 Euro
* Multicomp MC-DPPK25-BLUE-K D-Sub-Endgehaeuse [Farnell, 2346838](http://de.farnell.com/multicomp/mc-dppk25-blue-k/endgeh-use-kst-vertikal-blau-25pol/dp/2346838?ost=2346838&selectedCategoryId=&categoryNameResp=Alle%2BKategorien&searchView=table&iscrfnonsku=false), 1.53 Euro
* Multicomp 13-28 HF/Koaxialsteckverbinder [Farnell, 1169702](http://de.farnell.com/multicomp/13-28/bnc-einbaukupplung-isoliert-50/dp/1169702?ost=1169702&selectedCategoryId=&categoryNameResp=Alle%2BKategorien&searchView=table&iscrfnonsku=false) 4.04 Euro
* Pro Signal BNC BNC Plug 3 m Kabel [Farnell, 4257340](http://de.farnell.com/pro-signal/bnc-plug-plug-rg59/kabel-rg59-bnc-stecker-stecker/dp/4257340?ost=4257340&selectedCategoryId=&categoryNameResp=Alle%2BKategorien&searchView=table&iscrfnonsku=false) 6.99 Euro

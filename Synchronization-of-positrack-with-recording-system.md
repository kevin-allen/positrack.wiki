# Synchronization with electrophysiological recordings
When the synchronization is set to PARALLEL_PORT in the ~/positrack.conf file, the tracking system will generate a ttl pulse for each frame processed by positrack. The voltage goes up when the frame arrives in the computer memory and it goes down when the tracking is completed. The signal is sent to D0 (pin 2) of the parallel port. You can use pin 25 as ground.

To test this, simply connect pin 2 and 25 to an oscilloscope and start tracking with positrack. You should see ttl pulses.

When positrack is used with the Intan Evaluation Board, you can sent the ttl pulse to the digital input 0 of the board. Make sure the ttl pulses varies from 0 to 3.3 V.

See the `notes` file in the repository for more information on the synchronization test that we ran.

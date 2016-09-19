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
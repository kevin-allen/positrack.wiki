# Best conditions for tracking

positrack was developed to track bright LEDs on a very dark background. You might have to dim the room light to do so or change the shutter speed of the camera. You can modify some settings of the camera with `coriander`. The best is to have a black background.

If your LEDs are too bright, you might have to deal with some reflection on the walls of the environment.


# LED array for tracking

positrack is tracking small led arrays. It can track a single bright LED, an array with a large and small bright LEDs or an array containing a red, blue and green array.

## red-blue-green array with printed circuit board

We are now using small PCBs to build our LED arrays. We designed them with Eagle.

### Materials
  * Printed circuit board
  * Surface mount resistors. (Multicomp Widerstands-kit SMD 1%, from Farnel, item number: 9333673, 167 Euro)
  * Red LED SMD Kingbright 	Farnel	2099245	50 for 5 Euro
  * Green LED SMD Kingbright 	Farnel 	2099247 50 for 5 Euro
  * Blue LED SMD Kingbright 	Farnel 	2217982 50 for 5 Euro
  * Rework Station	RS Components 	124-4133 1 for 140 Euro
  * Multicore loctite RP15 Loetpaste 25 ml RS Components 226-170 1 for 28 Euro

The printed circuit board we designed is shown below.
[[images/led_array_pcb_raw.jpg]]
We use a rework station and soldering paste to solder the LEDs and resistors to the PCB. 
Use 330 (red and green) and 2200 (blue) ohm resistors.
Below is a picture of the array attached to an Intan Technology board.
[[images/led_array_pcb_attached.jpg]]
This is how it should look like in the camera field (colorful spots on a black background).
[[images/led_array_pcb_black.jpg]]



## red-blue-green array without printed circuit board

### Materials
  * LED 3.0 mm, blau (Kingbright) [Farnel, 2373492](http://de.farnell.com/kingbright/l-10934vbc-ds-d/led-3mm-blau-4000mcd-470nm/dp/2373492?ost=2373492&selectedCategoryId=&categoryNameResp=Alle%2BKategorien&searchView=table&iscrfnonsku=false) 0.35 Euro
  * LED 3.0 mm, rot (Kingbright) [Farnel, 2314281] (http://de.farnell.com/kingbright/l-7104src-j4/led-3mm-extrahell-rot-1-5cd-640nm/dp/2314281?ost=2314281&selectedCategoryId=&categoryNameResp=Alle%2BKategorien&searchView=table&iscrfnonsku=false) 0.25 Euro
  * LED 3.0 mm, gruen (Kingbright) [Farnel, 2080004] (http://de.farnell.com/kingbright/l-7104zgc-g/led-3mm-gr-n-ultra-bright/dp/2080004?ost=2080004&selectedCategoryId=&categoryNameResp=Alle%2BKategorien&searchView=table&iscrfnonsku=false) 0.81 Euro
  * A set of resistors.

### Find the right resistors for your circuit.
You can use the power from the Intan amplifier to power the LED array. It has 3.3 V. I connect the LED in a parallel circuit, so I can use different resistors for each LED to control the light intensity. For testing, build the circuit on a bread board using a power supply.

With the above LEDs, here is a possible combination of resistors:
  * Blue: 12 kOhm
  * Red: 4.7 kOhm
  * Green: 33 kOhm

[[images/led_testing.jpg]]

### Build the frame to hold the LEDs.
The LEDs should be like a triangle. The red LED should be on the right side, the blue LED on the left side and the green LED at the back.

Use the aluminium arms of the LEDs or of the resistor. I solder them in a straight line for about 15 cm. Then I bend them in the desired shape. I add a thin layer of Epoxy glue to the frame.

Use a 6 pin millmax connector (female to male), I cut the 6 male pins, short circuit as two rows of 3 pins (will be the positive and negative pole for power).  

Glue the millmax connector, LEDs and resistor at the right position on the frame.

Connect the circuit for each LED with fine insulated copper wire. Something like: `Plus -> resistor -> led -> Negative` LEDs have positive and negative poles, so you need to make sure they have the correct orientation in the circuit.

Here is how it looks when connected to a 64-channel Intan amplifier.
[[images/led_array.jpg]]


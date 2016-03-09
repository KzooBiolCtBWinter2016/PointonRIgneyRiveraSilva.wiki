#Materials and Methods

##Arduino Layout

A fritzing diagram was created to plan out the organization of the hardware/components for the Arduino system. For creating the fritzing diagram, an online source was used. The Arduino was deemed as the central piece of the experimental layout, and would serve as the command center once coded. Directly beside the Arduino a breadboard would be placed to provide pin ports for the remainder of our components. 
	Establishing ground was our first priority. One jumper was connected from the ground pin port (GND), on the digital side of the Arduino, to the negative (-) column of the breadboard. All three external components, the two relays and sensor required one pin from each to be placed in the (-) column. The relays’ jumpers designated for ground (-in) required to first to be assigned to to their own rows. 
	The input for each of the relays (+in) were then ran to the same column of the breadboard as the ground (-in) and a 10K resistor was ran between the row designated for ground and the row designated for the relay's input. Jumpers were then  ran from that same row to a digital pin port on the Arduino. Formats for each relay were to be identical.
	Next, a jumper was connected from the 5.5V pin port to the (+) column on the breadboard. To that same column the jumper designated for power on the sensor was connected. 
	Finally, the the data input pin of the sensor was connected to its own digital pin port on the Arduino, completing the system. 

##Assembly of Arduino Layout

Arduino system was assembled following the exact layout of our fritzing diagram. Pin ports were established in this part of the process, and also modifications such as the soldering were executed when needed. Both humidifier and heating pad were added to the relays, completing the assembly of our Arduino system.

##Code

Code was constructed modifying the template presented with purchase of sensor. Pins were defined and established in the void setup, and two if statements were constructed to write to the Arduino, define a range for the humidity and temperature, and activate either the heating pad or humidifier when either relative humidity (%) or temp (°C) broke the defined range.

##Testing for Accuracy
 
Arduino system was assembled following the exact layout of our fritzing diagram. Pin ports were established in this part of the process, and also modifications such as the soldering were executed when needed. Both humidifier and heating pad were added to the relays, completing the assembly of our Arduino system.

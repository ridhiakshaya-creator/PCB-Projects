# 12V-3A LM2596 Buck Converter PCB Module | Altium Designer

Designed an adjustable DC-DC Buck Converter using LM2596 switching regulator circuit with an DC input up to 40V and a regulated 12V, 3A output at an operating frequency of 150 kHz. 

# Delayed Startup:
Input voltage up to 40V DC is supplied via two 2.5mm plated mounting holes, for which an electrolytic bypass capacitor CIN of 470uF is used to minimise voltage transients and to supply the switching currents required by the regulator.
The switching circuit uses an ON/OFF pin to provide a time delay between the input voltage and output voltage.
As input voltage rises, the charging of capacitor CFF pulls the ON/OFF pin high, keeping the regulator OFF.
Once it reaches its final value and CFF stops charging, a 3296W 10KΩ trimpot pulls the ON/OFF pin low, allowing the circuit to start switching.
Resistor R1 of 1K is included to limit the maximum voltage applied to the ON/OFF pin, reduce power supply noise sensitivity and limit CFF discharge current. 
# Undervoltage Lockout (UVLO):
The external UVLO is not implemented as the ON/OFF is connected directly to ground, keeping the regulator permanently active. 
# Power Conversion:
A 100uF inductor L1 is used to store energy during the regulator’s ON cycle and deliver current to the load during the OFF cycle, smoothing out the switching ripple. 
A 3A, 40V Schottky diode D1 serves as the catch diode due to its speed and low forward voltage drop to maximise power conversion efficiency and provide a safe path for inductive freewheeling current when the internal switch turns off.
Output voltage smoothing is handled by a 330uF electrolytic capacitor COUT, which minimises output voltage ripple and provides stable transient response for 3A load.
# Voltage Regulation & Feedback:
To achieve the regulated 12V output from the adjustable LM2596, a precision network of 4.7kΩ fixed resistor alongside the 10kΩ trimpot is used to set voltage divider ratio required by its internal 1.23V reference pin, allowing the circuit to maintain 12V-3A output across varying line and load conditions.

simulatioin-of-Integrator-and-Differentiator
**AIM:**
To design , implement and simulate  an integrator and differentiator circuits

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Signal Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-Amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,10K,100K,	2
7.	Capacitors	0.1µF,0.01µF	1
8.	Connecting wires and probes	As required	
9.  LT SPICE software

**THEORY:**

**INTEGRATOR**
A circuit in which the output voltage waveform is the integral of the input voltage waveform is the integrator. Such a circuit is obtained by using a basic inverting amplifier configuration if the feedback resistor Rf is replaced by a capacitor Cf . The expression for the output voltage is given as,
Vo = - (1/Rf C1 ) ∫ Vi dt

Here the negative sign indicates that the output voltage is 180 0 out of phase with the input signal. Normally between fa and fb the circuit acts as an integrator. Generally, the value of fa < fb . The input signal will be integrated properly if the Time period T of the signal is larger than or equal to Rf Cf . That is,
T ≥ Rf Cf

The integrator is most commonly used in analog computers and ADC and signal-wave shaping circuits.

**DESIGN:**
 
To obtain the output of an Integrator circuit with component values R1Cf = 0.1ms , Rf = 10 R1 and Cf = 0.01 µF and also if 1 V peak square wave at 1000Hz is applied as input.
We know the frequency at which the gain is 0 dB, fb = 1 / (2π R1 Cf) Therefore fb = 	 Since fb = 10 fa , and also the gain limiting frequency fa = 1 / (2π Rf Cf)
We get , R1 =	and hence Rf = 	

**DIFFEERENTIATOR:**

The differentiator circuit performs the mathematical operation of differentiation; that is, the output waveform is the derivative of the input waveform. The differentiator may be constructed from a basic inverting amplifier if an input resistor R1 is replaced by a capacitor C1 . The expression for the output voltage is given as,
Vo = - Rf C1 ( dVi /dt )

Here the negative sign indicates that the output voltage is 180 0 out of phase with the input signal. A resistor Rcomp = Rf is normally connected to the non-inverting input terminal of the op-amp to compensate for the input bias current. A workable differentiator can be designed by implementing the following steps:
1.	Select fa equal to the highest frequency of the input signal to be differentiated. Then, assuming a value of C1 < 1 µF, calculate the value of Rf.
2.	Choose fb = 20 fa and calculate the values of R1 and Cf so that R1C1 = Rf Cf.

The differentiator is most commonly used in wave shaping circuits to detect high frequency components in an input signal and also as a rate–of–change detector in FM modulators.
 
**DESIGN (DIFFERENTIATOR):**

Design an op-amp differentiator that will differentiate an input signal with fmax = 100HZ Select fa = fmax = 100 HZ = 1 / 2πRFC1
Let C1 = 0.1μF
Then RF = 1 / 2π(102)(10-7)
= 15.9KΩ
Now choose fb = 10fa = 1 / 2πR1C1 Therefore, R1 = 1 / 2π(103)(10-7)
= 1.59KΩ Since RFCF = R1C1
We get, CF = (1.59*103*10-7) / 15.9*103
= 0.01μF


**PROCEDURE:**
1.	Connections are given as per the circuit diagram
2. + Vcc and - Vcc supply is given to the power supply terminal of the Op-Amp IC.
3.	By adjusting the amplitude and frequency knobs of the function generator, appropriate input voltage is applied to the inverting input terminal of the Op- Amp.
4.	The output voltage is obtained in the CRO and the input and output voltage waveforms are plotted in a graph sheet.

 
**INTEGRATOR,DIFFERENTIATOR:**
  **CIRCUIT DIAGRAM**
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/9fcbaad7-4d37-48ff-8689-c25a76c451cd" />
  **MODEL GRAPH:**
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/8cb401f7-bba1-4934-91c5-3fc56a4105f7" />
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/7fa13bd1-ad21-4426-bf07-25f086a531c3" />

  **TABULATION:**
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/36391e87-999e-4cf7-b772-b5435df7903a" />

**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
  **CIRCUIT and Waveform**
  **INTEGRATOR:**
  
  <img width="440" height="412" alt="image" src="https://github.com/user-attachments/assets/d072e285-7cd5-46f6-8a8d-d34b2b06e269" />
  <img width="347" height="332" alt="image" src="https://github.com/user-attachments/assets/2312d5a2-cd7e-4d07-93ad-9af8554c1646" />
  <img width="350" height="491" alt="image" src="https://github.com/user-attachments/assets/7c2875de-8935-45c1-87b5-d82eb09f7348" />
  <img width="365" height="472" alt="image" src="https://github.com/user-attachments/assets/ae35ca7c-489d-4fab-966b-f5652fe5a0cc" />


  **DIFFERENTIATOR:**
  
  <img width="335" height="355" alt="image" src="https://github.com/user-attachments/assets/ee1fee1f-58b6-407c-a1fb-a5036697760b" />
  <img width="453" height="357" alt="Screenshot 2026-12-07 135105" src="https://github.com/user-attachments/assets/e0a04162-b08e-4b4d-9b72-a37c741346f1" />
  <img width="350" height="507" alt="image" src="https://github.com/user-attachments/assets/c883b0b7-1a82-45db-9d0e-51bfead105ae" />
  <img width="362" height="502" alt="image" src="https://github.com/user-attachments/assets/d8f2af41-f0f0-40b5-a255-69cb22ed3064" />

**RESULT:**
Thus the Integrator and Differentiator are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.

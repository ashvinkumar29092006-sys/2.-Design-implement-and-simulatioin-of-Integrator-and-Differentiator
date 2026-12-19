# 2.-Design-implement-and-simulatioin-of-Integrator-and-Differentiator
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

 
**INTEGRATOR:**
  **CIRCUIT DIAGRAM**

  
<img width="435" height="261" alt="image" src="https://github.com/user-attachments/assets/fd13d39a-e437-4510-8975-f93918d7c58a" />


  **MODEL GRAPH:**


  <img width="405" height="357" alt="image" src="https://github.com/user-attachments/assets/bd52c1c1-1baf-4285-ab56-1ac233fbeaa4" />



<img width="450" height="355" alt="image" src="https://github.com/user-attachments/assets/77959e06-5993-4685-bc40-35cc06407da4" />


  **TABULATION:**

  <img width="450" height="187" alt="image" src="https://github.com/user-attachments/assets/4f253947-5c84-4d2e-84d5-76365fa0dd7a" />

 

**graph**


<img width="481" height="650" alt="image" src="https://github.com/user-attachments/assets/c6552aef-e523-494c-b0bc-7da575ab4063" />


**DIFFERENTIATOR:**
  **CIRCUIT DIAGRAM**

  <img width="370" height="261" alt="image" src="https://github.com/user-attachments/assets/6a991329-f720-4807-a2d2-cfe399d43bac" />



  **MODEL GRAPH:**

  <img width="426" height="381" alt="image" src="https://github.com/user-attachments/assets/f3514fb6-73a7-43a6-abc6-c1e9ce4ff12d" />


<img width="457" height="362" alt="image" src="https://github.com/user-attachments/assets/e22e7959-0ef9-426f-81bf-4d43f87435e6" />



  **TABULATION:**
  

  <img width="477" height="237" alt="image" src="https://github.com/user-attachments/assets/7b92cc02-95f7-4170-a950-216f690fa47c" />

**graph**

<img width="478" height="642" alt="image" src="https://github.com/user-attachments/assets/6bc3d674-07c8-40d5-bfc6-47b39efb5724" />

 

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



<img width="1600" height="848" alt="image" src="https://github.com/user-attachments/assets/19bb4ed1-bdae-4819-8080-915989fe0a55" />


<img width="1600" height="797" alt="image" src="https://github.com/user-attachments/assets/79460010-e97b-435c-9e9e-24242938626a" />



  <img width="1600" height="837" alt="image" src="https://github.com/user-attachments/assets/cad17121-35f9-49af-99df-cef4d835b939" />

  

<img width="1600" height="820" alt="image" src="https://github.com/user-attachments/assets/651e7b30-d088-4e94-b4cc-c0fcde229b2e" />



**RESULT:**
Thus the Integrator and Differentiator are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.

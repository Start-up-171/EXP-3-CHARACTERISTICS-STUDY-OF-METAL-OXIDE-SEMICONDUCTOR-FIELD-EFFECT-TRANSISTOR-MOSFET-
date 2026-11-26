# EXP-3-CHARACTERISTICS-STUDY-OF-METAL-OXIDE-SEMICONDUCTOR-FIELD-EFFECT-TRANSISTOR-MOSFET-
1. AIM
To simulate the drain and transfer characteristics of a MOSFET using LTspice software and to determine its drain resistance and transconductance.
2. APPARATUS / SOFTWARE REQUIRED
•	PC/Laptop
•	LTspice simulation software
•	MOSFET device/model
•	DC voltage sources
•	Voltage/current probes
3. THEORY
3.1 Transfer Characteristics
In MOSFET applications, the input signal is the gate-to-source voltage VGS and the output is the drain current ID. The ability of a MOSFET to amplify the signal is given by the output/input ratio called transconductance.
Transconductance:
gm = dID / dVGS    (with VDS kept constant)
The transfer characteristic represents the relationship between ID and VGS for a constant VDS.
3.2 Drain Characteristics
A MOSFET operates in three regions:
1.	Cut-off region
2.	Linear/Ohmic region
3.	Saturation region
Cut-off Region: The MOSFET is in cut-off when VGS < VT. The drain current is approximately zero.
Linear Region: The MOSFET operates in the linear region when VGS > VT and VDS < (VGS − VT).
Saturation Region: The MOSFET operates in saturation when VGS > VT and VDS ≥ (VGS − VT).
Drain resistance is obtained from the slope of the drain characteristic:
rd = dVDS / dID    (with VGS kept constant)
4. CIRCUIT DIAGRAM
A. Transfer Characteristics – Connect the MOSFET circuit in LTspice. VGS is varied while maintaining a constant VDS, and the corresponding ID is observed.
[Insert LTspice Transfer Characteristics Circuit Diagram Here]
B. Drain Characteristics – Connect the MOSFET circuit in LTspice. VDS is varied for different constant values of VGS, and the corresponding ID is observed.
[Insert LTspice Drain Characteristics Circuit Diagram Here]
5. PROCEDURE
A. Transfer Characteristics
4.	Connect the MOSFET circuit as per the circuit diagram in LTspice.
5.	Set the required VGS and VDS values.
6.	Set the required DC sweep parameters and secondary values.
7.	Place the voltage/current probe at the required terminal of the MOSFET.
8.	Run the simulation.
9.	Observe and plot the relationship between ID and VGS.
10.	Determine the transconductance gm from the slope of the transfer characteristic.
B. Drain Characteristics
11.	Connect the MOSFET circuit as per the circuit diagram in LTspice.
12.	Set the required VGS and VDS values.
13.	Set the required DC sweep parameters and secondary sweep values.
14.	Place the voltage/current probe at the required terminal of the MOSFET.
15.	Run the simulation.
16.	Observe and plot the relationship between ID and VDS for different values of VGS.
17.	Identify the cut-off, linear and saturation regions.
18.	Determine the drain resistance rd from the slope of the drain characteristic.
6. OBSERVATION
A. Transfer Characteristics
S. No.	VGS (V)	VDS (V)	ID (mA)
<img width="1847" height="1035" alt="exp 3 circuit" src="https://github.com/user-attachments/assets/a8fafc3f-ce76-4e3e-902e-d9d0686b02fd" />

Graph: Plot ID vs. VGS for constant VDS.
B. Drain Characteristics
S. No.	VDS (V)	VGS (V)	ID (mA)
<img width="1846" height="1011" alt="exp 3 graph " src="https://github.com/user-attachments/assets/2a0b93f4-ae87-4e83-8c55-c3a1024bdceb" />

Repeat the observation for different constant values of VGS.
Simulation Results

 ID vs. VDS for different values of VGS.




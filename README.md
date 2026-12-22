## Experiment No: 2

## NON-INVERTING AMPLIFIER USING OP-AMP (μA741)

## Aim
To design and simulate a Non-Inverting Amplifier using μA741 in Proteus Design Suite and verify its voltage gain.

## Apparatus Required
•	μA741 Op-Amp  
•	Resistor R1 = 10 kΩ  
•	Resistor Rf = 100 kΩ  
•	Signal Generator (1 kHz sine wave)  
•	Dual Power Supply (±15V)  
•	CRO / Oscilloscope  
•	Connecting wires  

## Circuit Diagram
Pin Configuration:  
•	Pin 3 → Input (Non-inverting)  
•	Pin 2 → Feedback network  
•	Pin 6 → Output  
•	Pin 7 → +15V  
•	Pin 4 → −15V  

<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/d9982392-52b5-4748-b365-36926988101f" />

## Theory
A Non-Inverting Amplifier is a closed-loop amplifier configuration in which the input is applied to the non-inverting terminal (+) of the op-amp. The output signal is amplified and remains in phase with the input signal.

## Procedure  
1.	Open Proteus software.  
2.	Select μA741, resistors, signal generator, and CRO.  
3.	Connect circuit in non-inverting configuration.  
4.	Set R1 = 10kΩ and Rf = 100kΩ.  
5.	Apply ±15V supply.  
6.	Give input sine wave of 1V, 1kHz.  
7.	Run simulation.  
8.	Observe input and output waveforms.
   
## Waveform

<img width="1375" height="874" alt="image" src="https://github.com/user-attachments/assets/ead4d92d-42cf-4ffd-a8d7-23019d85a365" />

## Tabulation

| S.No | Input Voltage ($V_{in}$) | Theoretical Gain ($A_v$) | Theoretical $V_{out}$ | Practical $V_{out}$ (Proteus) | 
| :---: | :---: | :---: | :---: | :---: | 
| 1 | 0.5 V | 11 | 5.5 V | 5.48 V | 
| 2 | 1.0 V | 11 | 11.0 V | 10.95 V | 
| 3 | 1.2 V | 11 | 13.2 V | 13.12 V | 
| 4 | 1.5 V | 11 | 16.5 V | ~14.2 V (Saturated) | 


## Result
The Non-Inverting Amplifier using μA741 Op-Amp was designed and simulated successfully.  
The voltage gain obtained is approximately 11.  
The output waveform is in phase with the input waveform.  

## Conclusion
•	Gain depends on resistor ratio (Rf/R1).  
•	Output is amplified without phase reversal.  
•	Practical values are close to theoretical values.  

## Viva Questions

### 1) What is a Non-Inverting Amplifier?

A **Non-Inverting Amplifier** is an op-amp configuration in which the **input signal is applied to the non-inverting (+) terminal**, and the output is fed back to the inverting (–) terminal through a feedback resistor network. It amplifies the input signal **without changing its phase**.

### 2) What is the gain formula?

The voltage gain (A_v ) of a non-inverting amplifier is given by: $A_v = 1 + \frac{R_f}{R_1}$.

Where:

• $R_f$ = Feedback resistor  
• $R_1$ = Resistor connected to ground  

The gain is **always greater than or equal to 1**.

### 3) Why is the output in phase?

The output is in phase because:

• The input is applied to the **non-inverting (+) terminal**.   
• The op-amp amplifies the voltage difference without inversion.   
• Negative feedback stabilizes the gain but does not invert the signal.   

So, the output waveform has the **same phase (0° phase shift)** as the input.

### 4) What happens if $R_f$ increases?

From the gain formula: $A_v = 1 + \frac{R_f}{R_1}$.  

If $R_f$ increases:

• The gain increases.  
• The output voltage increases (for the same input).  
• If too large, the output may saturate.  

### 5) What is the input impedance of a non-inverting amplifier?

The input impedance is **very high**.

Ideally:
$Z_{in} = \infty$

Practically:

• It is approximately equal to the **input impedance of the op-amp**.  
• Typically in **megaohms (MΩ) to gigaohms (GΩ)**.  

This high input impedance prevents loading of the signal source.

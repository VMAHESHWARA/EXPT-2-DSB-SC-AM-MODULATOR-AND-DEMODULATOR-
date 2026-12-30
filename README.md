# EXPT-2-DSB-SC-AM-MODULATOR-AND-DEMODULATOR-
Simulation of DSB-SC AM modulator and demodulator using SCILAB. This experiment demonstrates the generation of a Double Sideband Suppressed Carrier signal and recovery of the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
# AIM: 
DSB-SC-AM MODULATOR AND DEMODULATOR 
To write a program to perform DSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm: 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: A sinusoidal signal that will be modulated. 
 Carrier Signal: A high-frequency sinusoidal signal used for modulation. 
3. DSBSC Modulation: 
 Modulated Signal: Multiply the message signal by the carrier signal to 
produce the DSBSC signal. 
4. DSBSC Demodulation: 
 Multiplication: Multiply the modulated signal by the carrier signal to get the 
product of the message signal with itself (i.e., the original message signal plus 
high-frequency components). 
 Low-pass Filtering: Apply a Butterworth low-pass filter to remove the high
frequency components and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, DSBSC modulated signal, and the recovered signal 
after demodulation. 
# Procedure 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 
# TABULATION
<img width="1600" height="659" alt="WhatsApp Image 2026-12-30 at 6 46 45 PM" src="https://github.com/user-attachments/assets/2f729a13-cea5-4e81-affe-cb8dc651d1d7" />


# CALCULATION
<img width="912" height="1563" alt="image" src="https://github.com/user-attachments/assets/89563af4-d793-4f93-96a7-915b010af14d" />
<img width="1295" height="1600" alt="image" src="https://github.com/user-attachments/assets/d5a906fb-9f8c-4da0-aa03-e370951c8818" />


# MODEL GRAPH
<img width="1332" height="878" alt="WhatsApp Image 2026-12-30 at 6 48 18 PM" src="https://github.com/user-attachments/assets/78067102-bebf-4920-ba7f-fe361b6aee16" />

# RESULT
<img width="1490" height="640" alt="image" src="https://github.com/user-attachments/assets/b7da0cb2-9699-4710-8a16-f9205e370677" />


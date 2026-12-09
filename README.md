# IIR-FILTER-DESIGN
# EXP 3 A: DESIGN OF LOW PASS BUTTERWORTH FILTER USING BILINEAR TRANSFORMATION TECHNIQUE

# AIM: 

# To perform design of Butterworth Filter Using Impulse Invariant and Bilinear Transformation Techniques using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
clc;
clear;
clf;

wp = input("Enter the pass band frequency (Radians )= ");
ws = input("Enter the stop band frequency (Radians )= ");
ap = input("Enter the pass band attenuation (dB)= ");
as = input("Enter the stop band attenuation (dB)= ");
T  = input("Enter the Value of sampling Time= ");

omegap = (2 / T) * tan(wp / 2);
omegas = (2 / T) * tan(ws / 2);
disp(omegap, "omegap=");
disp(omegas, "omegas=");

num_N = log10((10^(0.1 * as) - 1) / (10^(0.1 * ap) - 1));
den_N = 2 * log10(omegas / omegap);
N = ceil(num_N / den_N);
disp(N, "N=", "Round off value of N=");

omegac = omegap / ((10^(0.1 * ap) - 1)^(1 / (2 * N)));
disp(omegac, "omegac=");

[pols, gn] = zpbutt(N, 1);
s = poly(0, 's');
Hs_norm = gn / real(poly(pols, 's'));
disp(Hs_norm, "Normalised Analog LPF Transfer function H(S)=");

Hs = horner(Hs_norm, s / omegac);
disp(Hs, "Analog LPF Transfer function H(S)=");

z = poly(0, 'z');
Hz = horner(Hs, (2 / T) * ((z - 1) / (z + 1)));
disp(Hz, "Digital LPF Transfer function H(Z)=");

[Hw, w] = frmag(Hz, 512);
plot(2 * w, abs(Hw));
xgrid();
xtitle("Frequency Response of Butterworth IIR LPF", "Normalized Digital Frequency w", "Magnitude");

# CALCULATIONS:
<img width="712" height="1280" alt="BT1" src="https://github.com/user-attachments/assets/375e0d68-7d38-4aae-a682-171a945a588d" />
<img width="795" height="1280" alt="BT2" src="https://github.com/user-attachments/assets/9d93e9b3-8e37-433c-bac1-a5509326f6c5" />
<img width="704" height="1280" alt="BT3" src="https://github.com/user-attachments/assets/4dd6d78d-a36e-44ca-89e7-a1910d9b9eb1" />
<img width="1280" height="1222" alt="BT4" src="https://github.com/user-attachments/assets/bf1be8ee-65f5-40c7-865d-2bc6710aeaa4" />




# OUTPUT: 
<img width="623" height="1279" alt="BT5" src="https://github.com/user-attachments/assets/cdd4d3a5-584e-416e-a856-0e34800ac2f0" />


# RESULT: 

Thus, design of Butterworth Low pass IIR filter waveforms were plotted and output was verified.


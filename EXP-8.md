# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="1084" height="1600" alt="image" src="https://github.com/user-attachments/assets/72d9c5e6-778c-43d0-832a-2f0aa0784aec" />

# OUTPUT GRAPH :
<img width="1125" height="1445" alt="image" src="https://github.com/user-attachments/assets/9e0ede74-4e1d-4566-9309-4b2620ac87bb" />

# RESULT :
The FIR filter was designed using Hamming window .


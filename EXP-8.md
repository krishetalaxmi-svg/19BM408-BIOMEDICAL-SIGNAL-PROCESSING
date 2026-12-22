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
<img width="1125" height="1314" alt="image" src="https://github.com/user-attachments/assets/8d324f62-f7ea-460f-936f-a714dece8e64" />
<img width="1125" height="1597" alt="image" src="https://github.com/user-attachments/assets/a4e7f142-ae80-48d4-b552-c04fdab2e304" />
<img width="1125" height="1597" alt="image" src="https://github.com/user-attachments/assets/38897ebc-efde-4f1f-bf46-201aa73361b3" />

# OUTPUT GRAPH :
<img width="1125" height="1502" alt="image" src="https://github.com/user-attachments/assets/8d70013a-d82d-49c2-a66d-d32b6bed4988" />

# RESULT :
The FIR filter was designed using Hamming window .


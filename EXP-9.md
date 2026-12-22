# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="1125" height="1314" alt="image" src="https://github.com/user-attachments/assets/8d324f62-f7ea-460f-936f-a714dece8e64" />
<img width="1125" height="1597" alt="image" src="https://github.com/user-attachments/assets/a4e7f142-ae80-48d4-b552-c04fdab2e304" />
<img width="1125" height="1597" alt="image" src="https://github.com/user-attachments/assets/38897ebc-efde-4f1f-bf46-201aa73361b3" />

# OUTPUT GRAPH :
<img width="1125" height="1502" alt="image" src="https://github.com/user-attachments/assets/8d70013a-d82d-49c2-a66d-d32b6bed4988" />

# RESULT :
The FIR filter was designed using Hanning window.

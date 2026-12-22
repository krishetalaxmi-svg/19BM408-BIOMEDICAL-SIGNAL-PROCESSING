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
<img width="1125" height="1488" alt="image" src="https://github.com/user-attachments/assets/5f15bb1a-1721-49dd-a5a8-7ece02886deb" />
<img width="1125" height="1497" alt="image" src="https://github.com/user-attachments/assets/141b8803-9dfe-4604-9783-8d36376ee738" />
<img width="1076" height="1600" alt="image" src="https://github.com/user-attachments/assets/19e5d095-fcf3-419a-91ff-314e3565b887" />

# OUTPUT GRAPH :
<img width="1440" height="1600" alt="image" src="https://github.com/user-attachments/assets/85b80560-7d31-45e0-b986-b79ce7f4dd76" />

# RESULT :
The FIR filter was designed using Hanning window.

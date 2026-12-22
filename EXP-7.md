# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="1125" height="1585" alt="image" src="https://github.com/user-attachments/assets/9574629d-e6f3-4f84-a748-1a16ebc97d56" />
<img width="1112" height="1600" alt="image" src="https://github.com/user-attachments/assets/2fbc6f5f-8fdd-4aa8-b875-19b2a8e84cdb" />

# OUTPUT GRAPH :
<img width="1125" height="1304" alt="image" src="https://github.com/user-attachments/assets/af1ba697-59a0-4ba2-a4c3-53cd99c3149a" />

# RESULT :
The FIR filter was designed using Rectangular window.

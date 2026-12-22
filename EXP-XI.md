# Power Spectral Analysis of EEG Signal
# AIM :

To perform spectral analysis of an EEG signal using FFT in MATLAB.

# THEORY :

EEG signals contain multiple frequency components that correspond to different brain activities. Spectral analysis is a technique used to identify the distribution of signal power across different frequency components.
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT). It converts the signal from the time domain into the frequency domain, allowing us to observe the dominant frequencies present in the EEG signal.
The mathematical expression for the Discrete Fourier Transform is:

X(k)=∑_(n=0)^(N-1)▒〖x(n)〗 e^(-j2πkn/N)

where:
x(n)= input signal
X(k)= frequency spectrum
N= number of samples
Using FFT, the computational complexity is reduced from N² operations to N log₂ N operations, making it suitable for real-time biomedical signal analysis.
Spectral analysis helps in identifying EEG rhythms such as alpha and beta waves, which are important in neurological studies, sleep analysis, and brain-computer interface systems.

# ALGORITHM :
1)Load EEG signal data.
2)Define the sampling frequency.
3)Apply FFT to convert the signal to the frequency domain.    
4)Compute magnitude spectrum.
5) Plot the power spectrum.
6) Identify dominant frequency components.

# MATLAB CODE :
<img width="1561" height="1600" alt="image" src="https://github.com/user-attachments/assets/03947718-16fe-4904-9d35-b8f978dcbe7c" />
<img width="1076" height="1600" alt="image" src="https://github.com/user-attachments/assets/3f345379-5c0a-4215-ba6f-3b4b3f02ca45" />

# OUTPUT GRAPH :
<img width="1125" height="1443" alt="image" src="https://github.com/user-attachments/assets/677dada4-5c84-462a-9ce5-c84a2cc98eeb" />

# RESULT :
The EEG signal spectrum was successfully obtained using FFT and frequency components were analyzed.


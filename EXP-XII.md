# ECG Signal Analysis and QRS Detection using MATLAB
# AIM:

To analyze an ECG signal and detect QRS complexes using MATLAB.

# THEORY:

Electrocardiography (ECG) is a diagnostic technique used to measure the electrical activity of the heart. The ECG signal is generated due to the depolarization and repolarization of cardiac muscle cells during each heartbeat.
A typical ECG waveform consists of several components:

•	P wave – atrial depolarization

•	QRS complex – ventricular depolarization

•	T wave – ventricular repolarization

Among these components, the QRS complex has the highest amplitude and is the most significant feature used for detecting heart rate and cardiac abnormalities.
ECG signals are often affected by noise such as:

•	baseline wander

•	muscle noise

•	power-line interference (50 Hz)

Signal processing techniques are used to filter noise and extract useful features from ECG signals. One important technique is QRS detection, which identifies the location of ventricular depolarization peaks.
MATLAB provides functions such as findpeaks() that help detect QRS complexes automatically. Detecting QRS peaks allows biomedical engineers and doctors to calculate heart rate and identify arrhythmias.

# ALGORITHM :
1.	Load ECG signal data.
2.	Define the sampling frequency.
3.	Plot the ECG signal waveform.
4.	Apply a threshold-based method to detect QRS peaks.
5.	Mark the detected peaks on the ECG signal.
6.	Display the result.

# MATLAB CODE :
<img width="1125" height="1587" alt="image" src="https://github.com/user-attachments/assets/c38cbd2e-cbfe-418b-b200-89d9da21a379" />
<img width="1061" height="1599" alt="image" src="https://github.com/user-attachments/assets/fbde8f89-37f9-4835-a050-afb6bbf92d43" />

# OUTPUT GRAPH :
<img width="1125" height="1507" alt="image" src="https://github.com/user-attachments/assets/ad9c8c67-1ee7-4596-9bdc-476c2c619c9b" />

# RESULT :
The ECG signal was analyzed and QRS complexes were successfully detected using MATLAB.


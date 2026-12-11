# EXP 1 B :  ANALYSIS OF DFT WITH AUDIO SIGNAL

# AIM: 

  To analyze audio signal by removing unwanted frequency. 

# APPARATUS REQUIRED: 
   
   PC installed with SCILAB/Python. 

# PROGRAM: 
~~~scilab
clc;
clear;
clf;

// 1. Load the audio file
[y, Fs] = wavread('input.wav');

// Convert stereo to mono if needed
if size(y, 1) > 1 then
    y = y(1, :);
end

N = length(y);
t = (0:N-1) / Fs;
f = (0:N-1) * (Fs / N);

// 2. Compute the DFT (using FFT)
Y = fft(y);

// 3. Remove unwanted frequencies (e.g., attenuate above cutoff fc = 2000 Hz)
fc = 2000;
Y_filt = Y;
mask = (f > fc) & (f < (Fs - fc)); // Preserve Hermitian symmetry for real signal
Y_filt(mask) = 0;

// 4. Reconstruct the filtered audio signal using IDFT
y_filt = real(ifft(Y_filt));

// Save the cleaned audio output
wavwrite(y_filt, Fs, 'filtered_output.wav');

// 5. Plot Time-Domain Signals and Magnitude Spectra
half_N = floor(N / 2);

subplot(2, 2, 1);
plot(t, y, 'b');
title('Original Audio Signal (Time Domain)');
xlabel('Time (s)');
ylabel('Amplitude');
xgrid();

subplot(2, 2, 2);
plot(f(1:half_N), abs(Y(1:half_N)), 'b');
title('Original Magnitude Spectrum |Y(f)|');
xlabel('Frequency (Hz)');
ylabel('Magnitude');
xgrid();

subplot(2, 2, 3);
plot(t, y_filt, 'g');
title('Filtered Audio Signal (Time Domain)');
xlabel('Time (s)');
ylabel('Amplitude');
xgrid();

subplot(2, 2, 4);
plot(f(1:half_N), abs(Y_filt(1:half_N)), 'r');
title('Filtered Magnitude Spectrum |Y_{filt}(f)|');
xlabel('Frequency (Hz)');
ylabel('Magnitude');
xgrid();
~~~

# OUTPUT: 

<img width="2336" height="1752" alt="image" src="https://github.com/user-attachments/assets/e0f2d803-7c99-4b3f-9d8a-c9beef4c6513" />


# RESULT:

Thus, the given audio signal was analyzed in the frequency domain using the DFT, unwanted frequency components were removed, and the filtered signal was reconstructed and verified using Scilab.

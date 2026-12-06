# EXP 1(C) : Analysis of audio signal for noise removal

# AIM: 

To analyse an audio signal and remove noise

# APPARATUS REQUIRED:  
PC installed with SCILAB. 

# PROGRAM: 
~~~

clc;
clear;
close;

// ANALYSIS OF AUDIO SIGNAL FOR NOISE REMOVAL

// Read noisy audio
[x, Fs] = wavread("noisy_audio.wav");

// Convert stereo audio to mono
if size(x,2) == 2 then
    x = (x(:,1) + x(:,2))/2;
end

N = length(x);
t = (0:N-1)/Fs;

// Original audio analysis using FFT
X = fft(x);
f = (0:N-1)*Fs/N;

half = floor(N/2);
f1 = f(1:half);
mag1 = abs(X(1:half));

// Design low-pass filter
fc = 3000;
H = zeros(N,1);

for k = 1:N
    if f(k) <= fc | f(k) >= Fs-fc then
        H(k) = 1;
    else
        H(k) = 0;
    end
end

// Apply filter in frequency domain
Y = X .* H;

// Reconstruct filtered audio
y = real(ifft(Y));

// Normalize filtered audio
y = y / max(abs(y));

// FFT of filtered audio
Y1 = fft(y);
mag2 = abs(Y1(1:half));

// Display graphs
scf(1);
clf();

subplot(3,1,1);
plot(t,x);
xtitle("Original Noisy Audio","Time (seconds)","Amplitude");
xgrid();

subplot(3,1,2);
plot(f1,mag1);
xtitle("Frequency Spectrum Before Noise Removal","Frequency (Hz)","Magnitude");
xgrid();

subplot(3,1,3);
plot(f1,mag2);
xtitle("Frequency Spectrum After Noise Removal","Frequency (Hz)","Magnitude");
xgrid();

// Save filtered audio
wavwrite(y, Fs, "filtered_audio.wav");

disp("Noise Removal Completed Successfully");
disp("Filtered audio saved as filtered_audio.wav");

 
~~~

# OUTPUT

<img width="560" height="420" alt="image" src="https://github.com/user-attachments/assets/93669ef8-df96-4bb4-94d8-37c43a85f82b" />

# RESULT: 

Thus, the analysis of the audio signal for noise removal was successfully performed using Scilab. The noisy audio signal was analysed using FFT, unwanted high-frequency components were reduced using a low-pass filter, and the filtered audio signal was reconstructed and saved successfully.

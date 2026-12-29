# Noise filtering in MATLAB

**How much of a useful signal disappears when we smooth away noise?** This experiment compares a five-sample moving average with a 51-tap FIR low-pass filter. Both filters process the same pair of noisy tones.

[MATLAB script](main.m) · [Waveforms](results/time_domain.png) · [FFT spectra](results/frequency_domain.png)

## What to look for

The moving average removes almost half the amplitude of the 120 Hz tone. The FIR filter preserves about 99% of it. The peaks in the frequency spectra help explain why the smoothest waveform may not be the closest match to the input.

| Filter | Amplitude retained at 50 Hz | Amplitude retained at 120 Hz |
|---|---:|---:|
| Five-sample moving average | 90.4% | 51.7% |
| Hamming-windowed FIR | 100.1% | 99.1% |

These are steady-state gains calculated from the filter coefficients. The small gain above 100% comes from passband ripple. Noise and the finite record affect the measured FFT peaks.

![Compare the peaks at 50 and 120 Hz in the clean, noisy and filtered spectra.](results/frequency_domain.png)

## Run the experiment

Open the project folder in a fresh MATLAB session. The script uses the numeric [sinc function](https://www.mathworks.com/help/signal/ref/sinc.html) from Signal Processing Toolbox. It clears the workspace, closes open figures and writes both plots to `results/`.

```matlab
which sinc
rng(42)
main
```

The script samples one second at 1 kHz. It combines a 50 Hz tone of amplitude 1 with a 120 Hz tone of amplitude 0.5, adds Gaussian noise with a standard deviation of 0.8 and applies both filters. The FIR cutoff is 150 Hz.

The Command Window reports signal-to-noise ratios in dB. Each result compares the output with the clean reference, so distortion of the tones also counts as error. Centered filtering is used here. A real-time implementation would have to account for filter delay.

![First 200 ms of the clean signal, noisy input and both filter outputs.](results/time_domain.png)

## Check the gain calculation

After running `main`, evaluate each filter at the two tone frequencies. The first row gives the moving average response and the second gives the FIR response.

```matlab
tones = [f1 f2];
gain = @(b) abs(b(:).' * exp(-2i*pi*(0:numel(b)-1).' * tones/fs));
percent = 100 * [gain(ones(1,win)/win); gain(h)];
disp(percent)
```

# Audio Signal Processing and Noise Cancellation

This project was developed for the **COMM401 – Signal and System Theory** course. It demonstrates fundamental Digital Signal Processing (DSP) concepts by generating piano melodies, introducing artificial noise, and removing it using frequency-domain analysis with the Fast Fourier Transform (FFT).

---

## Project Overview

The project consists of four main parts:

1. **Signal Generation**
   - Generate piano notes from the 3rd and 4th octaves.
   - Represent each note as a sine wave.
   - Combine pairs of notes to simulate playing with both hands.

2. **Song Generation**
   - Merge all generated note pairs into a complete musical composition.
   - Play the generated audio signal.

3. **Noise Addition**
   - Introduce two random sinusoidal noise frequencies.
   - Create a noisy version of the original song.

4. **Noise Cancellation**
   - Transform the noisy signal into the frequency domain using FFT.
   - Detect the noise frequencies.
   - Remove the unwanted frequency components.
   - Convert the filtered signal back to the time domain.

---

## Features

- Piano note generation using sine waves
- Song synthesis from multiple notes
- Random noise simulation
- FFT-based frequency spectrum analysis
- Frequency-domain noise filtering
- Time-domain and frequency-domain visualization
- Audio playback of both noisy and filtered signals

---

## Technologies Used

- Python
- NumPy
- Matplotlib
- SciPy (FFT)
- SoundDevice

## Output

The project generates:

- Original signal (time domain)
- Noisy signal (time domain)
- Filtered signal (time domain)
- Original spectrum (frequency domain)
- Noisy spectrum (frequency domain)
- Filtered spectrum (frequency domain)

It also allows listening to both the noisy and the cleaned audio.

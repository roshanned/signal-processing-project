# Signal Processing Project

Course project for Signal Processing (Monsoon 2024, Sem 3 @ IIIT Hyderabad).
Team **Eliminators**: Snehil, Roshan, Gautam.

The problem statement is in [`Lab project.pdf`](Lab%20project.pdf) and our final presentation is [`ECG_bird_noise.pdf`](ECG_bird_noise.pdf). The project had three parts: bird recognition, heart rate estimation from ECG, and loudness segmentation in speech. We presented the first two.

---

## Part 1: Bird recognition

We had 3 reference bird calls (`bird1-3.wav`) and 8 unknown recordings (`F1-F8.wav`) and had to work out which bird each one was.

Our first idea was to compare waveforms in the time domain. Recordings of the same bird do look alike, but they start at different times and have different lengths, so comparing them directly would have needed something much more complicated. Their FFT magnitude spectra, on the other hand, were almost identical for the same species, so we used those.

How it works:
1. Compute the FFT magnitude of each reference bird once and store it.
2. For a test file, compute its FFT magnitude.
3. For each reference, add up the absolute difference between the two spectra, but only over a few frequency bands we picked by looking at the reference plots (where each bird's energy actually sits).
4. The reference with the smallest difference wins.

Results:

| Task file | Bird |
|-----------|------|
| F1 | 3 |
| F2 | 1 |
| F3 | 2 |
| F4 | 3 |
| F5 | 1 |
| F6 | 3 |
| F7 | 1 |
| F8 | 2 |

It's simple and it worked on all the given files. It would probably struggle with noisy recordings or two birds calling over each other.

> The MATLAB script for this part isn't in this repo. The method and plots are in the slides.

---

## Part 2: Heart rate estimation from ECG

Three ECG recordings sampled at 128 Hz, each about 13 minutes long:
- **E1**: clean
- **E2**: broadband noise
- **E3**: broadband noise plus strong tones at about 21.5 Hz and 50 Hz (the 50 Hz one is probably mains hum)

Heart rate comes from the time between consecutive R-peaks: `HR = 60 / RR interval (s)`. We then average it over each minute.

### E1 (clean): `task1.m`
Normalise the signal to [-1, 1], run `findpeaks` (min height 0.4, min gap 0.3 s) to get the R-peaks, convert the RR intervals to BPM and average per minute. Nothing fancy was needed because the signal is already clean.

### E2: `task2_e2.m`
- Low-pass at 30 Hz (IIR) to bring the spectrum in line with E1.
- Even after filtering, `findpeaks` on the raw signal kept picking up noise bumps. So we take the **second derivative** and find peaks in that instead. The R-wave is the sharpest rise-then-fall in the whole beat, so it shows up as a big spike in the second derivative, while slower noise gets suppressed.
- Same RR to BPM to per-minute averaging as E1. We got roughly 102-115 BPM.

### E3: `task2_e3.m`
- 4th-order Butterworth band-stop at 20.5-22.5 Hz (with `filtfilt`, so there's no phase shift) to kill the 21.5 Hz tone.
- Then the same 30 Hz low-pass, which also takes care of the 50 Hz hum.
- Second-derivative peak detection again. We got roughly 105-119 BPM per minute.

`fft.m` plots all three raw signals with their spectra. That's how we spotted the noise in the first place.

---

## Part 3: Loudness segmentation
The audio and transcripts are in `Signals/Signals/Project_LouderWordsDetection/`, but we didn't get to this part.

---

## Repo layout

```
.
├── Lab project.pdf         # problem statement
├── ECG_bird_noise.pdf      # our presentation
├── code/                   # MATLAB scripts for the ECG part
│   ├── fft.m               # raw signals + spectra
│   ├── task1.m             # E1 heart rate
│   ├── task2_e2.m          # E2 denoise + heart rate
│   └── task2_e3.m          # E3 denoise + heart rate
├── master folder/          # same scripts with the .mat files next to them (easiest to run from here)
├── plots/                  # figures we exported for the slides
└── Signals/Signals/        # the datasets we were given
    ├── Project_BirdRecognition/
    ├── Project_HeartRateEstimation/
    └── Project_LouderWordsDetection/
```

## Running it

You need MATLAB with the Signal Processing Toolbox (for `findpeaks`, `lowpass`, `butter`, `filtfilt`).

```matlab
cd 'master folder'
task1        % E1
task2_e2     % E2
task2_e3     % E3
fft          % spectra of all three
```

The scripts load `E1.mat`/`E2.mat`/`E3.mat` from the current folder. If you run them from `code/`, copy the `.mat` files over first.

One heads-up: our `fft.m` has the same name as MATLAB's built-in `fft`, so while it's in the folder, `task2_e2` and `task2_e3` (which call `fft(...)`) will fail with "Attempt to execute SCRIPT fft as a function". Renaming it to something like `plot_spectra.m` fixes this. We kept the original names here.

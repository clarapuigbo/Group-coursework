# Heart-Rate Estimation from Optical Sensor Data and Finger Video

Group coursework for **MPHY0058 – Introduction to Programming in Biomedical Engineering** (UCL, Biomedical Engineering).

## About the project

Heart rate can be measured with light. Each heartbeat briefly increases the amount of blood in the fingertip, and blood absorbs light, so the amount of light reaching a sensor or a camera changes slightly with every beat. This technique is called photoplethysmography (PPG). It is used in pulse oximeters and smartwatches, and it can also work with a smartphone camera and flash.

In this project we use Python to turn two PPG recordings into a heart-rate estimate. The heartbeat repeats at a roughly constant rate, so it appears as a strong peak at that frequency when the signal is analysed with the Fast Fourier Transform (FFT). Converting that frequency to beats per minute gives the heart rate: heart rate (bpm) = 60 × frequency (Hz).

- **Problem 1 – Optical sensor:** `heart_beat_signal.csv` contains about 30 s of reflected-light measurements (time in seconds and amplitude). We remove the mean, compute the FFT and take the strongest peak in the range of plausible heart rates (0.7–3.5 Hz).
- **Problem 2 – Finger video:** `video_of_finger.MOV` is a video of a fingertip over a phone camera (about 1 min). We compute the mean grayscale value of every frame to get a signal over time, remove the slow drift, band-pass filter it (0.7–3.0 Hz) and take the strongest FFT peak.

The report discusses the methods, the results, the sources of error and possible improvements.


## Repository contents

- **Jupyter Notebook:** the Python code for Problems 1 and 2
- **Report:** the scientific report (PDF)
- **`data/`:** the input data (see the note about the video below)

## How to run

1. Install the libraries:
   ```
   pip install numpy pandas matplotlib scipy opencv-python pyvideoreader jupyter
   ```
2. The input files are in the `data/` folder. If you clone from GitHub, copy `video_of_finger.MOV` into it first, because it is too large to be stored in the repository.
3. Open the notebook in VS Code or Jupyter and run all cells from top to bottom. Problem 1 does not need the video.

## Team

| Name | GitHub |
|---|---|
| Alba Mellado | albamellizq |
| Anna Alessio | aannaalessioo |
| Clara Puigbo | clarapuigbo |
| Neyla Kassis | neyla-kassis |
| Sarah Stephan | sarahgstephan-jpg |

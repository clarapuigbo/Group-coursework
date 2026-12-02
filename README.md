# Heart-Rate Estimation from Optical Sensor Data and Finger Video

Group coursework for **MPHY0058 – Introduction to Programming in Biomedical Engineering** (UCL, Biomedical Engineering).

## About the project

Each heartbeat changes the amount of blood in the fingertip, which slightly changes the amount of light that reaches an optical sensor or a camera. This technique is called photoplethysmography (PPG). In this project we use Python to turn two PPG recordings into a heart-rate estimate:

- **Problem 1 – Optical sensor:** `heart_beat_signal.csv` contains about 30 s of reflected-light measurements (time in seconds and amplitude). We remove the mean, compute the Fast Fourier Transform (FFT) and take the strongest peak between 0.7 and 3.5 Hz.
- **Problem 2 – Finger video:** `video_of_finger.MOV` is a video of a fingertip over a phone camera (about 1 min). We compute the mean grayscale value of every frame, detrend and band-pass filter the signal (0.7–3.0 Hz), then take the strongest FFT peak.

In both cases, heart rate (bpm) = 60 × peak frequency (Hz).

| | Estimated heart rate |
|---|---|
| Problem 1 (optical sensor) | 55.1 bpm |
| Problem 2 (finger video) | 71.9 bpm |

These come from two different recordings, so they are not expected to match. They have not been checked against a reference device such as an ECG. The full method, figures and discussion are in the report.

## Repository contents

- **Jupyter Notebook:** the Python code for Problems 1 and 2
- **Report:** the scientific report (PDF)
- **`data/`:** the input data (see the note about the video below)

## How to run

1. Install the libraries:
   ```
   pip install numpy pandas matplotlib scipy opencv-python pyvideoreader jupyter
   ```
2. Copy `video_of_finger.MOV` into the `data/` folder. It is too large to be stored in the repository.
3. Open the notebook in VS Code or Jupyter and run all cells from top to bottom. Problem 1 does not need the video.

## Team

| Name | GitHub |
|---|---|
| Alba Mellado | albamellizq |
| Anna Alessio | aannaalessioo |
| Clara Puigbo | clarapuigbo |
| Neyla Kassis | neyla-kassis |
| Sarah Stephan | sarahgstephan-jpg |

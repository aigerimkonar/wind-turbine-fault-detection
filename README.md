# Wind turbine bearing fault detection

The inputs are six-second vibration recordings from a wind turbine’s high-speed shaft bearing. Isolation Forest scores each recording for unusual vibration, and two consecutive threshold crossings flag a sustained change for inspection.

## Data

The [MathWorks dataset](https://github.com/mathworks/WindTurbineHighSpeedBearingPrognosis-Data) contains 50 recordings from one 2 MW turbine, collected between 7 March and 25 April 2013. The vibration channel was sampled at 97,656 Hz. The [data documentation](https://www.mathworks.com/help/wavelet/ug/detect-anomalies-using-wavelet-scattering-with-autoencoders.html) reports an inner-race fault during monitoring. It provides no fault labels per recording.

## Approach

Each recording yields three features: RMS, Pearson kurtosis and band power at 1–5 kHz. Isolation Forest uses all three features. The baseline uses RMS alone.

The first 15 recordings are the fit set and the next 10 set each method’s threshold at its score’s 90th percentile. The final 25 recordings are the test set for both methods. An episode starts on the second consecutive recording strictly above threshold.

## Held-out results

![First alerts on 25 held-out vibration recordings. Isolation Forest first alerted on 4 April and the RMS baseline on 6 April. Each method had three alert episodes.](alert-comparison.png)

| Method | First alert (UTC) | Alert episodes | Recordings above threshold |
| --- | --- | ---: | ---: |
| RMS baseline | 6 Apr 2013, 22:12 | 3 | 18 / 25 |
| Isolation Forest | 4 Apr 2013, 21:29 | 3 | 20 / 25 |

Isolation Forest alerted roughly two days earlier on this bearing. The 10-recording calibration set gives a coarse threshold estimate. The comparison measures warning timing and alert volume on one bearing. Lead time to failure, false alarms and missed faults require event timestamps or recording-level labels.

## Run

Use Python 3.12. From the repository root, save the [MathWorks ZIP](https://github.com/mathworks/WindTurbineHighSpeedBearingPrognosis-Data/archive/refs/heads/main.zip) as `WindTurbineHighSpeedBearingPrognosis-Data-main.zip`, or extract the `.mat` files into `wind_data/`.

```bash
python -m pip install -r requirements.txt
jupyter notebook wind_turbine_fault_detection.ipynb
```

Run all cells in [`wind_turbine_fault_detection.ipynb`](wind_turbine_fault_detection.ipynb). The notebook shows the score traces and generates `alert-comparison.png`. In Colab, upload the ZIP to session storage before running the notebook.

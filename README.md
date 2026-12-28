# Early Fault Detection in a Wind Turbine Bearing

Can vibration data flag a developing bearing problem earlier than a simple threshold? This case study compares Isolation Forest with an RMS baseline using 50 vibration recordings from a 2 MW wind turbine.

![First alert timeline. Isolation Forest first alerted on 4 April and the RMS baseline on 6 April. Both methods produced three alert episodes.](alert-comparison.png)

## Results

Isolation Forest raised its first alert about **two days earlier**. Both methods produced **three alert episodes** across 25 held-out recordings.

| Method | First alert (UTC) | Alert episodes | Recordings above threshold |
| --- | --- | ---: | ---: |
| Isolation Forest | 4 April 2013, 21:29 | 3 | 20 / 25 |
| RMS baseline | 6 April 2013, 22:12 | 3 | 18 / 25 |

An alert episode starts on the second consecutive recording above the threshold. Several consecutive exceedances can form one episode.

## Method

1. Extract RMS, kurtosis and 1–5 kHz band power from each vibration recording.
2. Fit Isolation Forest on the first 15 recordings. The RMS baseline uses vibration amplitude alone.
3. Set each method’s threshold at the 90th percentile of its scores on the next 10 recordings.
4. Evaluate both methods in time order on the final 25 recordings. The notebook plots the full score history and marks confirmed alerts.

## Reproduce the analysis

1. Open the [analysis notebook](wind_turbine_fault_detection.ipynb) in Jupyter or upload it to Google Colab.
2. Download the [MathWorks dataset ZIP](https://github.com/mathworks/WindTurbineHighSpeedBearingPrognosis-Data/archive/refs/heads/main.zip). In Jupyter, place it beside the notebook. In Colab, upload it through the **Files** panel. An extracted folder named `wind_data` also works.
3. Run all cells. The notebook prints the comparison table and saves the full monitoring timeline as `bearing_alert_timeline.png`.

For a local environment, install the dependencies and launch Jupyter from the repository directory.

```bash
python -m pip install -r requirements.txt
jupyter notebook wind_turbine_fault_detection.ipynb
```

## Scope

This is a retrospective case study of one bearing. The two-day difference compares the first alerts from the two methods. Estimating lead time to failure or a false-alarm rate would require confirmed event timestamps or labelled normal periods. Testing on independent machinery histories would help assess generalisation.

Data source and terms are available in the [MathWorks dataset repository](https://github.com/mathworks/WindTurbineHighSpeedBearingPrognosis-Data).

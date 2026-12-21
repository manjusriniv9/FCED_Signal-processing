# STFT settings and anomaly detection in valve sounds (MIMII)

This notebook studies how the STFT window function, window length and overlap affect anomaly detection in MIMII valve sounds. Fans are used as a comparison in Section 8.4.

## Files

| File | Content |
|---|---|
| `anomaly_detection.ipynb` | The full experiment |
| `requirements.txt` | Required Python packages |

## Dataset

[MIMII dataset](https://zenodo.org/records/3384388), 6 dB SNR versions:

| File | Use | Size (zipped) |
|---|---|---|
| `6_dB_valve.zip` | Main analysis | about 6.9 GB |
| `6_dB_fan.zip` | Comparison (Section 8.4) | about 10.2 GB |

The notebook downloads and extracts both files automatically. A machine type is skipped if its folder already exists. To use files that were downloaded by hand, extract them into `data/` so that the structure is:

```
data/
├── valve/id_00/normal/00000000.wav
├── valve/id_00/abnormal/...
└── fan/id_00/normal/...
```

The `data/` folder is created in the folder that the notebook is started from (`Path.cwd()`). To use another location, change `project_dir` in the `Config` class.

## Run

```
pip install -r requirements.txt
```

1. Open `anomaly_detection.ipynb`.
2. Set the switches in the second code cell:

| Switch | Default | Meaning |
|---|---|---|
| `FAST_TEST` | `True` | Small test run to check the code. **Set to `False` for the original experiment.** |
| `FORCE_RECOMPUTE` | `False` | `True` ignores the cache and calculates everything again |
| `USE_GOOGLE_DRIVE` | `False` | `True` stores the cache and results on Google Drive (Colab only) |

3. Run all cells from top to bottom.

`FAST_TEST = True` uses 20 clips per class, a smaller STFT grid, 3 splits and no bootstrap. Its results are not the presented results. The full data is still downloaded if it is missing.

## Output

| Folder | Content |
|---|---|
| `results/` | All tables as CSV, figures as PNG and the lists of selected clips (full run) |
| `results_fast_test/` | The same files for the fast test |
| `cache/` | Cached features and scores |

The cache is reused on later runs. If a feature or model function is edited, `FORCE_RECOMPUTE = True` should be set once, because the cache does not detect code changes.

On Colab, the local disk is cleared when the session ends. With `USE_GOOGLE_DRIVE = True`, the cache and results are kept on Drive. The data folder stays in the Colab session, so the data is downloaded again in a new session.

## Reproducibility

- The random seed is 42. It fixes the selection of clips, the 10 splits and the bootstrap.
- The clips are selected from the files in sorted order, so the same data gives the same sample.
- `results/valve_sample_manifest.csv` and `results/fan_sample_manifest.csv` list the selected clips. They can be used to check that a new run used the same sample. The notebook does not read them.
- Isolation Forest results can differ very slightly between library versions.
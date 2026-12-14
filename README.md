# STFT settings and valve anomaly detection (MIMII)

## Dataset
MIMII dataset, valve, 6 dB SNR: https://zenodo.org/record/3384388
Download `6_dB_valve.zip`, extract it, so that the path is `/valve/id_00/normal/...`.

## Run
pip install numpy scipy pandas matplotlib seaborn soundfile scikit-learn
Open notebooks/mimii_valve_stft_project.ipynb and run all cells.

#Set path to data
data = Path("../data/valve")

## Reproducibility

The random seed is set to 42. The file `valve_sample_manifest.csv` saves the recordings used in the experiment. The file can bed used to keep the sample consistent if the notebook is rerun.

Run the notebook from top to bottom.
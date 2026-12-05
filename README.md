# VIX frequency analysis

Looks for periodic patterns in the VIX volatility index with a Fourier transform.

## Data

`VIX_History.csv`: daily VIX values, one `date;value` row per day, from 01/1990 to 01/2025.

## Notebooks

- **`main.ipynb`**: loads the series, plots it and computes the raw FFT spectrum.
- **`FFT_lisse.ipynb`**: smooths the series with a Savitzky-Golay filter (7 points, degree 2), centres it and computes the normalised spectrum. It then isolates the two dominant frequencies (about 0.33 and 0.49 cycles/day, i.e. periods of about 3 and 2 trading days) and rebuilds the signal from them alone, for comparison with the original.

## Requirements

```bash
pip install pandas numpy matplotlib scipy jupyter
```

# Multimodal Medical Image Fusion

Combines two scans of the same area, such as a CT and an MRI, into a single image using the wavelet transform. CT shows bone clearly, MRI shows soft tissue and PET shows activity, so a fused image lets all of that be seen in one place.

![Input scans and fused results for four image sets](docs/images/fusion_results.png)

*Two input scans and the two fused results for four of the ten image sets in this repository.*

## How it works

1. Load both scans in grayscale and resize them to 512×512.
2. Break each scan into wavelet coefficients with the Haar (`db1`) wavelet. This separates the overall brightness (the LL band) from the edges and fine detail.
3. Merge the two sets of coefficients with a rule: `mean`, `max` or `min`. The LL band and the detail bands each get their own rule.
4. Apply the inverse transform and rescale the result to get the fused image.

There are two versions:

- **Wavelet** (`normal.py`) decomposes the scans over several levels and tries every pairing of different rules.
- **Local energy** (`localenergy.py`) uses one level and replaces each LL value with the energy of its eight neighbours before merging, which favours the scan with the stronger signal in each area.

## Results

`metric.py` scores each fused image. These are the averages over all ten sets, calculated from the metric files in `fusedimages/`:

| Method | LL rule | Detail rule | SSIM with inputs | Entropy | Standard deviation |
|---|---|---|---|---|---|
| Local energy | max | min | **0.718** | 4.118 | **68.756** |
| Wavelet | max or min | mean | 0.715 | 4.017 | 56.744 |
| Wavelet | max or mean | min | 0.396 | **4.537** | 35.023 |
| Wavelet | mean or min | max | 0.392 | 4.511 | 33.480 |

SSIM is averaged over the two input scans and measures how much of their structure is kept. Standard deviation reflects contrast. Local energy and the wavelet method with averaged detail keep the most structure, and local energy gives the most contrast.

## Image sets

| Sets | Scan types |
|---|---|
| 1 to 4 | CT and PET |
| 5 to 7 | CT and MRI |
| 8 to 10 | MRI T1 and MRI T2 |

## Repository

| Path | Contents |
|---|---|
| `Set1_10/` | The ten pairs of input scans |
| `normal.py` | Wavelet fusion |
| `localenergy.py` | Local energy fusion |
| `metric.py` | Entropy, cross entropy, SSIM and standard deviation |
| `fusedimages/`, `Results/` | Fused images and a metrics file for each set |

## Running it

```bash
pip install PyWavelets opencv-python numpy pandas scikit-image scikit-learn
python normal.py
python localenergy.py
python metric.py
```

Set `directory` at the top of each script to your copy of `Set1_10` first. `normal.py` creates a folder for each set inside `fusedimages/` and stops if one already exists, so move the existing results away before running it again. The scripts were written for older versions of NumPy and scikit-image and may need small changes on current ones.

## Built with

Python, PyWavelets, OpenCV, NumPy, scikit-image

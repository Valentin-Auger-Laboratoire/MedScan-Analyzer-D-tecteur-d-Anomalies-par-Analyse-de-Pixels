# MedScan Analyzer: anomaly detection by pixel analysis

**Try the demo:** https://valentin-auger-laboratoire.github.io/portfolio/demos/medscan/

![Healthy model, analysed slice, z-score map and detected anomalies](images/medscan.png)

> **Synthetic** images (ellipses and noise), no patient data. A study project, **not diagnostic software**.

## How it works
To spot an abnormal area on a slice, it is compared with what is expected in healthy subjects:
1. a **healthy model** is built from 20 slices without anomalies: for each pixel, the mean and standard deviation of the intensity are computed, after light smoothing;
2. in the image under study, each pixel gets a **z-score**: how many standard deviations it lies from the model;
3. pixels beyond the threshold (|z| > 5 by default) and inside the body (**Otsu** threshold) are cleaned by a **morphological opening**, then grouped into **connected regions**;
4. each region is described: area in pixels and in mm², centre, contrast, type (hyperintense or hypointense), peak z-score. Regions that are too small are rejected.

Everything is written with `numpy`, without any image-processing library: Otsu threshold, local mean using integral images, erosion and dilation, connected-component labelling with union-find.

## Usage
```bash
python analyse.py --seuil 5
```
Sample output (the report is in French):
```
2 anomalie(s) détectée(s) (seuil z = 5) :
  1. hyperintense centre (50, 45) · 179 px = 403 mm² · contraste +22 · z max 34.4
  2. hypointense  centre (80, 82) · 78 px = 176 mm² · contraste -19 · z max 31.3
Recouvrement avec la vérité (Dice) : 0.77
```
Two anomalies are found: a hyperintense one (179 px = 403 mm², contrast +22, peak z 34.4) and a hypointense one (78 px = 176 mm², contrast −19, peak z 31.3). The overlap with the ground truth (Dice) is 0.77. The annotated image is written to `images/resultat.png`.

## Files
| File | Content |
|---|---|
| `demo/` | web demo (copy of the one in the portfolio), with its tests: `node demo/tests/test.js` |
| `medscan/analyse.py` | Otsu, local mean, morphology, connected components, healthy model, detection, Dice |
| `medscan/fantome.py` | synthetic slices with or without lesions |
| `analyse.py` | demonstration and annotated image |
| `figures.py` | figure above (matplotlib) |
| `tests/test_analyse.py` | 34 checks: `python tests/test_analyse.py` |

The tests check each building block against a direct computation (Otsu against an exhaustive search, local mean against a loop), no false alarm on 8 unseen healthy subjects, the detection, location and type of 4 different lesions, and the detection limit: a low-contrast 1.5-pixel lesion is not detected.

## Limitations
- Synthetic images, perfectly aligned. With real images, they would first need to be **registered** to the model, and intensity variations corrected.
- Smoothing slightly widens the contours (by about 2 pixels), hence a Dice around 0.7–0.8.
- A fixed threshold on the z-score: no learning, and lesion shape is not taken into account.

Requires `numpy`, `Pillow` (and `matplotlib` for the figure). Written in 2026.

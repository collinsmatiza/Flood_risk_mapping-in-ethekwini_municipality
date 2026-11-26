# Machine-learning flood susceptibility mapping, eThekwini Municipality (South Africa)

Pixel-level flood susceptibility mapping for eThekwini (Durban) that compares four machine-learning classifiers on 12 terrain, hydrological, climatic and land-cover conditioning factors.

## What it does

1. **Inspects and stacks** 12 flood-conditioning rasters onto a common grid (one multi-band GeoTIFF, `float32`, nodata = −9999).
2. **Labels** a flood inventory: flooded and non-flooded points get a class column and are reprojected to UTM 36S (EPSG:32736).
3. **Extracts** the raster values at each inventory point to build the training table.
4. **Trains and compares** Random Forest, XGBoost, a feed-forward neural network (Keras) and k-nearest neighbours, using a stratified 70/30 split and standardised features.
5. **Evaluates** each model with accuracy, precision, recall, F1, ROC-AUC, specificity and pairwise AUC comparisons, then **maps susceptibility** across the municipality.

## Conditioning factors

Elevation, slope, curvature, terrain ruggedness index (TRI), topographic wetness index (TWI), stream power index (SPI), flow accumulation, distance to drainage, historical rainfall, soil, land cover, and SCS curve number.

## Results (held-out test set, n = 64)

| Model | Accuracy | F1 | ROC-AUC |
|---|---|---|---|
| XGBoost | 0.969 | 0.970 | 0.998 |
| Random Forest | 0.953 | 0.954 | 0.989 |
| Neural network | 0.953 | 0.954 | 0.978 |
| k-NN | 0.938 | 0.938 | 0.945 |

**Caveat:** the inventory is small (213 points; 149 train, 64 test), so these scores come from a single split and are optimistic. Spatial cross-validation would give a more conservative estimate.

## Repository contents

| File | Purpose |
|---|---|
| `floodrisk.ipynb` | The full workflow, from raster stacking to model comparison and susceptibility mapping |

The input rasters and the flood inventory are not included because of file size and data-sharing terms.

## How to run

```bash
conda create -n flood python=3.11 rasterio geopandas numpy pandas scikit-learn xgboost tensorflow matplotlib seaborn scipy
conda activate flood
jupyter lab floodrisk.ipynb
```

Set the paths at the top of each cell (currently local `Documents/flood mapping_ethekwini/` paths) to point to your own conditioning rasters (`em_*.tif`) and flood inventory shapefiles.

## Related publication

Matarira, D., Mutanga, O., & Matiza, C. (2026). Integrating deep learning and ensemble modelling for urban flood susceptibility mapping in eThekwini Municipality, South Africa. *South African Geographical Journal*. Published online 27 October 2026.

## Author

Collins Matiza, PhD · Climate Risk Lab, African Climate & Development Initiative, University of Cape Town · ORCID [0000-0001-9175-0218](https://orcid.org/0000-0001-9175-0218)

## Licence

CC0 1.0 Universal (see `LICENSE`).

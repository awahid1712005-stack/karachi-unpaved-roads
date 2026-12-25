# Spotting Unpaved Roads in Karachi with Machine Learning

Most minor roads in Karachi on OpenStreetMap (OSM) have no surface tag, so maps and routing tools cannot tell whether they are paved. This project predicts which untagged minor roads are most likely unpaved, using the road network itself and free satellite data, and ranks them so mappers can check the most likely ones first.

![Untagged roads ranked most likely unpaved](figures/ranked_map.png)

*Red: the 1% of untagged minor roads the final model ranks most likely unpaved. Blue: roads already tagged unpaved in OSM.*

## Results

| | Value |
|---|---|
| Road segments in Karachi Division (OSM snapshot of 12 Dec 2026) | 301,231 (24,451 km) |
| Labelled minor roads used for training and testing | 47,265 (3.8% unpaved) |
| Untagged minor roads ranked | 230,414 |
| AUPRC of the final model, tested on held-out 2 km areas | **0.746** (random ranking: 0.038, about 19x lift) |
| ROC AUC | 0.949 |
| Precision in the top 1% of the ranking (held-out tagged roads) | 0.977 |
| Precision in the top 5% | 0.558 |

![AUPRC and precision-recall by model](figures/headline_2km.png)

Precision figures are measured on tagged roads in held-out areas. They carry over to untagged roads only as far as untagged roads resemble tagged ones, and the model scores rank roads rather than give calibrated probabilities.

## Approach

1. **Road network and labels** ([notebook 1](notebooks/01_road_network_and_labels.ipynb)). Downloads the Karachi Division road network from OSM with OSMnx, maps raw `surface` tags to paved or unpaved, and checks there are enough unpaved labels spread across the city for area-based testing.
2. **Features** ([notebook 2](notebooks/02_road_and_satellite_features.ipynb)). Builds 178 features per road segment:
   - geometry: length, sinuosity, bearing, vertex count
   - network: node degree, dead ends, distance and junction steps to the main road network, road and intersection density within 500 m
   - satellite, sampled at each segment through Google Earth Engine: a dry-season Sentinel-2 composite with vegetation, built-up, water and bare-soil indices, VIIRS night lights, GHSL built-up surface, WorldPop population, SRTM elevation and slope, and Google's 64-band Satellite Embedding
   - averages of all of these over neighbouring segments
3. **Model, evaluation and ranking** ([notebook 3](notebooks/03_model_evaluation_and_ranking.ipynb)). Compares a road-type baseline, logistic regression, label propagation and LightGBM, with and without features from neighbours' known labels. Trains the final model on all labelled roads and ranks every untagged minor road.

## Testing that matches the real task

Untagged roads in Karachi are usually far from any road with a known surface: the median is 7 junction steps. Random or street-level splits put test roads right next to training roads and overstate accuracy. Here, test roads are held out in whole 2 km blocks, which reproduces the same 7-step median distance as the real untagged roads.

![Junction steps to the nearest known label](figures/hop_profiles.png)

Easier test designs would have overstated AUPRC by up to about 0.23:

![Comparison of test designs](figures/design_comparison.png)

## What drives the predictions

Removing satellite features costs the most (AUPRC 0.731 to 0.607), followed by network topology. In the final model, neighbourhood averages carry most of the gain.

![Feature group ablation](figures/ablation.png)

![Feature importance by group](figures/feature_importance.png)

## Label map

![Paved and unpaved labels in OSM](figures/label_map.png)

## Results files

All numbers and figures above come from the files in [`results/`](results):

| File | Contents |
|---|---|
| `headline_2km.csv` | AUPRC, ROC AUC, lift and top-1% / top-5% precision and recall for each model, tested on held-out 2 km areas |
| `cv_2km.csv`, `cv_500m.csv`, `cv_street.csv` | Per-fold results for the three test designs (2 km areas, 500 m gaps, street-level gaps) |
| `design_comparison.csv` | How much each easier test design overstates AUPRC |
| `hop_profiles.csv` | Junction steps from test roads (and real untagged roads) to the nearest known label |
| `ablation_2km.csv`, `ablation/` | AUPRC with each feature group removed, summary and per fold |
| `feature_importance.csv` | LightGBM feature importance |
| `karachi_headline_numbers.csv` | The summary figures in the results table above |
| `karachi_top1pct_map.html` | Interactive map of the top 1% most likely unpaved roads. Download it and open it in a browser |

The full ranking of all 230,414 untagged minor roads (`karachi_untagged_ranked.csv`, 56 MB, with
rank, OSM way ID, score, and links to each road on OpenStreetMap and satellite imagery) is attached to the
[v1.0 release](https://github.com/awahid1712005-stack/karachi-unpaved-roads/releases/tag/v1.0)
because it is too large for the repository.

## Running the notebooks

The notebooks run in Google Colab and read and write data in a Google Drive folder (`karachi_unpaved_roads/`). Run them in order. Notebook 2 needs a Google Earth Engine account: set `EE_PROJECT` to your own registered Earth Engine project ID. The Earth Engine export is split into 61 tasks of 5,000 segments.

Main libraries: OSMnx 2.0.7, GeoPandas, earthengine-api, LightGBM 4.6.0, scikit-learn, folium. See `requirements.txt`.

## Data sources

Road network © OpenStreetMap contributors (ODbL). Copernicus Sentinel-2, NOAA VIIRS, JRC GHSL, WorldPop, NASA SRTM and Google Satellite Embedding data, all accessed through Google Earth Engine.

## Author

Abdul Wahid, Electrical Engineering, NUST SEECS, Islamabad.

## License

Code and notebooks: MIT, see [LICENSE](LICENSE). The ranked road list and maps are derived from
OpenStreetMap data and are available under the Open Database License (ODbL).

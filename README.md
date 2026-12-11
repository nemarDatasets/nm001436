# Restoring rapid natural bimanual typing with a neuroprosthesis after paralysis

## What This Dataset Is

This BIDS `ieeg` derivative dataset contains preprocessed 100 Hz (`10 ms`) intracortical neural threshold crossings and spike-band power from participants `sub-T17` and `sub-T18`.

## Source & License

- **Dryad Upstream**: `10.5061/dryad.cz8w9gjjk` (Version `2`, https://datadryad.org/dataset/doi:10.5061/dryad.cz8w9gjjk) — **License: `CC0-1.0`**
- **Companion Paper**: Jude et al. (2026), *Nature Neuroscience*, `doi:10.1038/s41593-026-02218-y` (preprint `doi:10.1101/2025.04.01.25324990`)

## Converted vs. Omitted Files

- **Converted**: All `165` neural RedisMat blocks (`100 Hz`, `384` intracortical channels) for participants `sub-T17` and `sub-T18` exported as BrainVision `acq-tx` (`INT_16` threshold crossings) and `acq-sbp` (`IEEE_FLOAT_32` spike-band power) with task/trial `events.tsv` (**`25.8937` unique hours**).
- **Omitted**: `LanguageModels.zip` (`18.55 GB`), `*.tfrecord`, diagnostic `.png` plots, `.ipynb`, `microphone_data` clinical audio channels (omitted for participant voice privacy), and raw `Data.zip`/`.mat` files were omitted; session calendar dates were replaced by sequential session IDs (`acq_time=n/a`).

## Ethics

> Permission for this study was granted by the US Food and Drug Administration and the Institutional Review Boards of Massachusetts General Hospital (MGH), Brown University and the VA Providence Healthcare System. This pilot clinical trial was approved under an Investigational Device Exemption (IDE) by the US Food and Drug Administration (IDE G090003) (Caution-Investigational Device, Limited by Federal Law to Investigational Use).

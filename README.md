# PaveDistress

## Overview

PaveDistress is a task-specific package derived from the Mendeley Data dataset.

- Task: classification
- Images: 6032
- Annotations: 6032
- Classes: 5 (Background, Crack, Other, Patch, Pothole)
- Annotation format: image-level labels in class folders

This package contains 6,032 high-resolution pavement images (3854x2065, covering 3.9 m x 2.1 m at ~1 mm spatial resolution) captured by a specialized pavement inspection vehicle with a Basler raL2048-80km line-scan camera and infrared laser-assisted lighting along the Bayanhaote-Erkehashiha (Qingshui River to Minqin Highway) segment of the S315 highway in China (39.3282° N, 102.1145° E).

### Class Breakdown & Source Characteristics

- **Background**: 2,784 files (2,322 `.jpg`, 462 `.png`)
- **Crack**: 824 files across three source subfolders: `Longitudial crack` (539), `Map crack` (184), and `Transverse crack` (101)
- **Other**: 956 files (all `.jpg`; road structures such as manhole covers, road studs, expansion joints, guardrail posts, water stains, and uncertain images)
- **Patch**: 1,205 files (604 `.jpg`, 601 `.png`; repaired cracks and patched areas)
- **Pothole**: 263 files (138 `.jpg`, 125 `.png`)

All 1,596 `.png` files in the source deposit are JPEG-encoded bitstreams saved with a `.png` extension. Across the 6,032 files, there are 4,885 unique SHA-256 hashes (including 1,109 same-stem `.jpg`/`.png` byte-identical pairs within `Crack`, `Patch`, and `Pothole`, 1 duplicate copy file in `Background`, 25 cross-subfolder duplicates within `Crack`, and 12 cross-class duplicate groups).

## Source Dataset

- Name: PaveDistress: A comprehensive dataset of pavement distresses detection
- Dataset DOI: 10.17632/f46zt2g83x.1
- Dataset URL: https://data.mendeley.com/datasets/f46zt2g83x/1
- Related article DOI: 10.1016/j.dib.2024.111111
- Related article title: PaveDistress: A comprehensive dataset of pavement distresses detection
- Related article URL: https://doi.org/10.1016/j.dib.2024.111111

## Authors

- Zhen Liu (Department of Roadway Engineering, School of Transportation, Southeast University)
- Wenxiu Wu (Highway, Port and Transportation Management Center, Jinhua)
- Xingyu Gu (Department of Roadway Engineering, School of Transportation, Southeast University)
- Bingyan Cui (Department of Civil and Environmental Engineering, Rutgers, The State University of New Jersey)

## License

The source dataset on Mendeley Data is published under CC BY 4.0; the companion *Data in Brief* article is published under CC BY-NC 4.0.

## Repository Links

- Package repo: https://github.com/large-road-damage-datalake/pavedistress-classification
- Source dataset: https://data.mendeley.com/datasets/f46zt2g83x/1

## Package Contents

- METADATA.json
- stats/
- visualizations/
- ABSTRACT.md
- SUMMARY.md
- CITATION.bib
- CITATION.md
- DOWNLOAD.md
- LICENSE.md

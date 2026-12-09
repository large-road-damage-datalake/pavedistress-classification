# PaveDistress

## Overview

PaveDistress is a task-specific package derived from the Mendeley Data dataset.

- Task: classification
- Images: 6032
- Annotations: 6032
- Classes: 7 (Background, Longitudial crack, Transverse crack, Map crack, Other, Patch, Pothole)
- Annotation format: image-level labels in class folders

This package contains 6,032 high-resolution pavement images (3854x2065, covering 3.9 m x 2.1 m at ~1 mm spatial resolution) captured by a specialized pavement inspection vehicle with a Basler raL2048-80km line-scan camera and infrared laser-assisted lighting along the Bayanhaote-Erkehashiha (Qingshui River to Minqin Highway) segment of the S315 highway in China (39.3282° N, 102.1145° E).

### Class Breakdown

- **Background**: 2,784 files
- **Crack** (source folder, 824 files) is split into its three sub-folders, each kept as its own class:
  - **Longitudial crack**: 539 files (longitudinal cracks)
  - **Transverse crack**: 101 files
  - **Map crack**: 184 files (map, i.e. alligator, cracking)
- **Other**: 956 files (road structures such as manhole covers, road studs, expansion joints, guardrail posts, water stains, and uncertain images)
- **Patch**: 1,205 files (repaired cracks and patched areas)
- **Pothole**: 263 files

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

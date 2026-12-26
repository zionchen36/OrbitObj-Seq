# OrbitObj-Seq

Orbital Space Object Image Sequence Dataset for spacecraft detection, with bounding-box annotations in COCO format.

The dataset is available at [https://zenodo.org/records/24793236](https://zenodo.org/records/24793236).

| Item | Value |
|---|---|
| Version | v1.0 |
| Date | 2026-12-03 |
| Publisher | Ziang Chen |
| Affiliation | Beihang University |
| License | CC BY 4.0 |
| GitHub | https://github.com/zionchen36/OrbitObj-Seq |
| Zenodo | https://zenodo.org/records/24793236 |
| DOI | 10.5281/zenodo.24793236 |

The dataset contains 300 sequences and 30,000 JPEG images at 1024 × 1024 resolution, covering five spacecraft categories. Each sequence contains 100 frames at 1-second intervals, with one annotated object per frame. Sequences do not overlap across splits.

| Split | Sequences | Images |
|---|---:|---:|
| Train | 220 | 22,000 |
| Validation | 40 | 4,000 |
| Test | 40 | 4,000 |

```text
OrbitObj-Seq/
├── images/
│   ├── train/
│   ├── val/
│   └── test/
└── annotations/
    ├── instances_train.json
    ├── instances_val.json
    └── instances_test.json
```

Annotations use the COCO object-detection format: `images`, `annotations`, and `categories`. Bounding boxes are `[x, y, width, height]` in original-image pixels. Category IDs are 1–5. Each image `file_name` is relative to `images/`, for example `train/seq_001_frame_00.jpg`. Image names follow `seq_<sequence>_frame_<frame>.jpg`.

## Categories

The IDs below are the COCO `category_id` values; names match the annotation files.

| Category ID | Spacecraft model |
|---|---|
| 1 | CloudSat |
| 2 | Ice, Clouds, and Land Elevation Satellite-2 (ICESat-2) |
| 3 | Jason Continuity of Service (Sentinel-6) |
| 4 | Landsat 1, 2, and 3 |
| 5 | Landsat 4 and 5 |

## Asset sources

- Spacecraft models: [NASA 3D Resources](https://science.nasa.gov/3d-resources/).
- Earth surface imagery / textures: [NASA Worldview (NASA Earthdata)](https://worldview.earthdata.nasa.gov/).

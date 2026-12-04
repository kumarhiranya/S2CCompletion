# S2C-Completion: real-world object–CAD pairs from Scan2CAD

> [!IMPORTANT]
> **The code is at [github.com/kumarhiranya/caoa](https://github.com/kumarhiranya/caoa).** That repository holds
> CAOA's official implementation: training, evaluation, the S2C-C benchmark, the trained models and the data,
> including the S2C-Completion annotations. This repository keeps the annotation tool as it was used to make the
> annotations, and is no longer maintained.

**Hiranya Garbha Kumar, Minhas Kamal, Balakrishnan Prabhakaran** · University at Albany, SUNY

*International Conference on 3D Vision (3DV), 2026*

[![Code](https://img.shields.io/badge/code-kumarhiranya%2Fcaoa-181717?logo=github)](https://github.com/kumarhiranya/caoa)
[![Paper](https://img.shields.io/badge/DOI-10.1109%2F3DV69130.2026.00047-blue)](https://doi.org/10.1109/3DV69130.2026.00047)
[![arXiv](https://img.shields.io/badge/arXiv-2606.18429-b31b1b)](https://arxiv.org/abs/2606.18429)
[![Models and data](https://zenodo.org/badge/DOI/10.5281/zenodo.24121532.svg)](https://doi.org/10.5281/zenodo.24121532)

![CAOA overview](https://raw.githubusercontent.com/kumarhiranya/caoa/master/docs/assets/teaser.png)

**S2C-Completion (S2C-C)** was introduced with **CAOA: Completion-Assisted Object-CAD Alignment**. Scan2CAD aligns
ShapeNet CAD models to the objects of ScanNet v2 scans. S2C-C adds, for each aligned model, the ScanNet instance it is
aligned to. Each match gives a real-world pair: a partial, noisy scan of an object and a complete CAD model in a known
9-DoF pose. CAOA uses these pairs to benchmark single-object completion and CAD alignment.

- 1,506 ScanNet scenes and 14,225 Scan2CAD models. 11,152 models are matched to a ScanNet instance and 3,073 have no
  match (`-1`).
- CAOA uses the 8,527 matched pairs in its 8 evaluation classes, on ScanNet's official split: 6,663 train and
  1,864 val.

## Where to find what

| What | Where |
|---|---|
| CAOA code: completion (CAPCM), symmetry encoder (SEM), alignment (OCAM), CAD retrieval, the full pipeline, evaluation | [kumarhiranya/caoa](https://github.com/kumarhiranya/caoa) |
| Trained models and data | Zenodo, [doi:10.5281/zenodo.24121532](https://doi.org/10.5281/zenodo.24121532) (see caoa's README) |
| S2C-C annotations | built by caoa from Scan2CAD's annotations ([below](#getting-the-annotations)); also in this repository as `S2CCompletion_annotations.json` |
| Annotation tool | this repository ([below](#annotation-tool)) |
| Results, evaluation protocol | caoa's [`docs/RESULTS.md`](https://github.com/kumarhiranya/caoa/blob/master/docs/RESULTS.md) |

## Getting the annotations

The S2C-C annotations are Scan2CAD's `full_annotations.json` with one field added per aligned model,
`scannet_instance_id`. CAOA's data archive ships those ids, and caoa's
[`scripts/build_s2cc_annotations.py`](https://github.com/kumarhiranya/caoa/blob/master/scripts/build_s2cc_annotations.py)
merges them into Scan2CAD's file. Get `full_annotations.json` from [Scan2CAD](https://github.com/skanti/Scan2CAD)
under its terms, then:

```bash
git clone https://github.com/kumarhiranya/caoa.git && cd caoa
scripts/download.sh data      # caoa_data_v1.tar.zst from Zenodo (134 MB), SHA-256 checked, extracted into data/
uv run python scripts/build_s2cc_annotations.py --scan2cad <Scan2CAD>/full_annotations.json \
    --instance-ids data/s2cc/s2cc_instance_ids.json --out data/s2cc/scan2cad_v2_completion_annotations.json
```

The result is byte-identical to this repository's `S2CCompletion_annotations.json`.

## File format

The annotation file is a JSON dictionary keyed by ScanNet scene ID (e.g. `"scene0000_00"`). Every field except
`scannet_instance_id` is Scan2CAD's.

```
S2CCompletion_annotations.json
└── scene0000_00
    ├── id_scan              # ScanNet scene ID
    ├── id_alignment         # Scan2CAD alignment ID
    ├── trs                  # scan -> Scan2CAD world transformation
    │   ├── translation      # [x, y, z]
    │   ├── rotation         # [qw, qx, qy, qz] quaternion
    │   └── scale            # [sx, sy, sz]
    ├── n_aligned_models     # number of CAD models in this scene
    └── aligned_models       # one entry per CAD model
        └── [0..N]
            ├── id_cad            # ShapeNet model ID
            ├── catid_cad         # ShapeNet category ID
            ├── sym               # symmetry type (e.g. "__SYM_ROTATE_UP_2")
            ├── trs               # CAD -> world transformation (same format as the scene's)
            ├── bbox              # half-extents of the CAD's bounding box, in CAD coordinates
            ├── center            # centre of the CAD's bounding box, in CAD coordinates
            ├── keypoints_cad     # keypoints on the CAD model
            │   ├── n_keypoints
            │   └── position      # flattened list of 3D points [x0,y0,z0, x1,y1,z1, ...]
            ├── keypoints_scan    # corresponding keypoints on the scan
            │   ├── n_keypoints
            │   └── position
            └── scannet_instance_id   # S2C-Completion: the matched ScanNet instance (>= 0), or -1 if none
```

### Scene fields

| Field | Type | Description |
|---|---|---|
| `id_scan` | `string` | ScanNet scene ID (e.g. `"scene0000_00"`) |
| `id_alignment` | `string` | Scan2CAD alignment ID |
| `trs` | `object` | Transformation from the ScanNet scan to the Scan2CAD world frame |
| `n_aligned_models` | `int` | Number of aligned CAD models in the scene |
| `aligned_models` | `list` | One entry per CAD model (below) |

### Model fields

| Field | Type | Description |
|---|---|---|
| `id_cad` | `string` | ShapeNet model ID |
| `catid_cad` | `string` | ShapeNet category ID |
| `sym` | `string` | Rotational symmetry of the object |
| `trs` | `object` | Transformation from the CAD model to the world frame (translation, quaternion rotation, scale) |
| `bbox` | `[float]` | Half-extents of the CAD's bounding box, in CAD coordinates |
| `center` | `[float]` | Centre of the CAD's bounding box, in CAD coordinates |
| `keypoints_cad` | `object` | Sparse 3D keypoints on the CAD model |
| `keypoints_scan` | `object` | Corresponding keypoints on the scan |
| `scannet_instance_id` | `int` | **S2C-Completion:** the ScanNet instance the model is aligned to, in the numbering of the scene's `aggregation.json`; `-1` if none |

## Annotation tool

The scripts are kept as they were used to make the annotations, and are not maintained. They run inside the original
research codebase: they import helpers from `utils.general_utils` (not included), read ScanNet preprocessed into
`<scene>_inst_nostuff_v2.pth` files, and set their paths at the top of each script. They need ScanNet v2, ShapeNetCore
v2, Scan2CAD's annotations, and `open3d trimesh torch numpy tqdm`.

| Mode | Script | Strategy |
|---|---|---|
| Semi-automatic | `annotatator.py` | Overlap-based matching, with manual review of unclear cases |
| Manual | `object_completion_annotatator.py` | Pick among up to 6 colour-coded candidates |
| Merge | `combine_scene_annos.py` | Per-scene files into one annotation file |

### Semi-automatic (`annotatator.py`)

For each scene not yet annotated, the script:

1. Loads the scan, its instance labels, and the CAD models placed in the scene by Scan2CAD.
2. For each CAD model, takes the 5 nearest ScanNet instances of the matching category (by centre distance).
3. Computes the voxel overlap between the CAD's bounding box and each candidate, and decides:

   | Overlap | Action |
   |---|---|
   | ≥ 0.7 | accepted automatically |
   | < 0.05 | discarded (`-1`) |
   | 0.05–0.7 | manual review in an Open3D window: **W** accepts the candidate, **R** rejects it and shows the next |

The output is one JSON file per scene in `obj_completion_per_scene/`.

### Manual (`object_completion_annotatator.py`)

Same loading and alignment as above. For each CAD model, an Open3D window shows the CAD's bounding box in black and its
6 nearest ScanNet instances in colours. One key picks the match:

| Key | Colour |
|---|---|
| `1` | red |
| `2` | green |
| `3` | blue |
| `4` | orange |
| `5` | teal |
| `6` | pink |
| `R` | no match |

The output is the same: per-scene files in `obj_completion_per_scene/`. The 1,506 files of the release
(`s2c_v2_completion_<scene>.json`) are included.

### Merging (`combine_scene_annos.py`)

Merges the per-scene files into one annotation file.

## Citation

```bibtex
@inproceedings{kumar2026caoa,
  title={CAOA-Completion-Assisted Object-CAD Alignment},
  author={Kumar, Hiranya Garbha and Kamal, Minhas and Prabhakaran, Balakrishnan},
  booktitle={2026 International Conference on 3D Vision (3DV)},
  pages={427--436},
  year={2026},
  organization={IEEE},
  doi={10.1109/3DV69130.2026.00047}
}
```

## License

CC0 1.0 ([`LICENSE`](LICENSE)). ScanNet, ShapeNet and Scan2CAD remain under their own terms.

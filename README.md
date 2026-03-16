# IDM-VTON Colab Pipeline

This repository contains a single Google Colab notebook, `IDM_VTON_V2_Pipeline.ipynb`, that wraps the upstream IDM-VTON virtual try-on project in a guided end-to-end workflow.

It is not a standalone reimplementation of IDM-VTON. The notebook:

- installs pinned dependencies and compatibility patches
- mounts Google Drive for persistent storage
- clones the upstream `yisol/IDM-VTON` repo at runtime
- downloads preprocessing checkpoints and the main model weights
- loads the try-on pipeline, human parsing, and pose models
- validates inputs before inference
- preprocesses garments with background removal and CV-based reshaping
- builds a geometry-driven mask for virtual try-on
- runs multi-seed inference and saves the chosen result

The custom logic is oriented toward upper-body and long ethnic-wear categories such as kurtas, sherwanis, kurtis, salwar suits, and similar garments. Saree and lehenga support is heuristic, not a full draping pipeline.

## Repository Contents

```text
.
├── IDM_VTON_V2_Pipeline.ipynb
└── README.md
```

## What This Notebook Adds on Top of Upstream IDM-VTON

Compared with the base project, this notebook adds:

- Colab-first setup and Drive-backed persistence
- version pinning and runtime patching for package compatibility
- input validation and warnings for selected images
- dynamic face-label detection from human parsing output
- optional garment background removal with `rembg`
- garment shape analysis, recentering, and gentle width correction
- CV-driven mask generation based on body geometry and garment length
- fixed generic prompts instead of manual prompt engineering
- side-by-side seed comparison before saving a final result

## Runtime Requirements

This workflow is designed for Google Colab with a GPU runtime.

You should expect:

- internet access to clone GitHub repos and download model assets
- a mounted Google Drive account
- enough Drive storage for the upstream repo, checkpoints, and about 6 GB of model weights
- a reasonably large GPU runtime, since the notebook loads several SDXL components in FP16

The notebook installs its Python dependencies automatically in the first cell. Background removal is optional: the `rembg[gpu]` install line is currently commented out, and the notebook falls back to the original garment image if `rembg` is unavailable.

## External Dependencies Downloaded at Runtime

- Upstream code: `https://github.com/yisol/IDM-VTON`
- Model assets: `https://huggingface.co/yisol/IDM-VTON`

The notebook also uses tokenizers from `stabilityai/stable-diffusion-xl-base-1.0`.

## Drive Layout Created by the Notebook

After mounting Drive, the notebook creates this structure:

```text
/content/drive/MyDrive/IDM-VTON-Project/
├── IDM-VTON/
├── inputs/
│   ├── garment_images/
│   └── person_images/
├── model_weights/
│   └── idm-vton/
└── results/
```

These paths are defined in the notebook and can be changed by editing `PROJECT_DIR` and the derived variables in the Drive setup cell.

## Supported Garment Categories

The selection cell exposes these category values:

- `mens_kurta`
- `sherwani`
- `womens_kurti`
- `salwar_suit`
- `lehenga`
- `saree`
- `upper_top`

These categories influence internal garment-type heuristics during preprocessing.

## Notebook Flow

Run the notebook top to bottom in order.

1. Install dependencies and apply compatibility patches.
2. Mount Google Drive and create working folders.
3. Clone the upstream IDM-VTON repository if it is missing.
4. Download preprocessing checkpoints.
5. Download the main IDM-VTON model weights.
6. Load the try-on pipeline, OpenPose, and human parsing models on GPU.
7. Upload or select the person and garment images, then set `GARMENT_CATEGORY`.
8. Validate that the person image looks usable and the garment image is an isolated product shot.
9. Detect the likely face label from parsing output for safer mask construction.
10. Preprocess the garment image by removing background, cropping, recentering, and optionally narrowing it slightly to better match the person's body width.
11. Build a CV-driven inpainting mask from body geometry, pose, and garment length cues.
12. Run inference across multiple seeds: `21`, `42`, `88`, and `123`.
13. Choose the best result and save it to the Drive `results` folder.

## Key Parameters You Will Probably Edit

These are the main notebook controls that affect behavior:

- `PROJECT_DIR`: root folder in Google Drive.
- `GARMENT_CATEGORY`: category hint for preprocessing.
- `UPLOAD_MORE`: whether to open the Colab upload dialog in the current run.
- `CLEAR_OLD_PERSON_IMAGES` and `CLEAR_OLD_GARMENT_IMAGES`: whether to wipe previous uploaded images.
- `PERSON_FILENAME_OVERRIDE` and `GARMENT_FILENAME_OVERRIDE`: manual selection by file name.
- `RUN_MODE`: declared options are `single_pair`, `one_person_all_garments`, and `all_persons_all_garments`.
- `best_index`: selects which generated seed result becomes the saved output.
- `result_images = all_results[n][1]`: optional manual override cell after seed preview.

## Important Caveat About `RUN_MODE`

The notebook includes a helper cell that builds `processing_pairs`, but the later preprocessing and inference cells still operate on the single selected `person_path` and `garment_path`.

In practice, the current notebook executes one selected pair at a time unless you manually refactor the downstream cells to iterate over `processing_pairs`.

## Input Recommendations

For best results:

- use a single front-facing person image
- keep most of the torso visible; taller framing helps longer garments
- use a garment-only product image on a clean background
- avoid garment photos where a person or model is wearing the item
- prefer centered, well-lit images with limited background clutter

The notebook will explicitly stop if the garment image looks too much like a person photo rather than an isolated garment.
Person-image problems mainly surface as warnings, not a hard stop.

## How Inference Is Controlled

The notebook intentionally avoids prompt-heavy control. It uses fixed internal prompts:

- person prompt: realistic person photo
- negative prompt: low-quality or deformed outputs
- cloth prompt: product photo of a garment

Most of the behavior is driven by CV heuristics instead:

- garment length is auto-classified as `upper`, `mid`, or `long`
- mask coverage is built from human parsing, pose anchors, and garment silhouette
- inference steps and guidance are chosen from the auto garment type

That makes the workflow easier to operate, but also means quality depends heavily on input cleanliness.

## Outputs

During a run, the notebook shows:

- selected person and garment previews
- parsing-based validation previews
- detected face label preview
- garment preprocessing stages
- generated try-on mask
- inference results for several seeds

The final chosen image is saved as:

```text
<GARMENT_CATEGORY>_<timestamp>_result.png
```

inside the Drive `results` folder.

## Known Limitations

- This repo is notebook-only; there is no packaged CLI, API, or local app.
- First-time setup is heavy because it downloads the upstream repo and large model files.
- The workflow is tightly coupled to Google Colab and Google Drive.
- Batch-pair processing is not fully wired through the downstream inference cells.
- Saree and lehenga handling is still heuristic; there is no true drape simulation.
- Output quality will drop sharply if the garment image is not isolated cleanly.

## Good Fit / Bad Fit

Good fit:

- quick Colab experiments
- single-image try-on demos
- upper-body and long-tunic style garments
- testing curated garment product shots against curated person photos

Bad fit:

- production deployment without refactoring
- multi-image batch processing out of the box
- realistic saree draping
- unconstrained consumer uploads with messy backgrounds

## Credits

This notebook is built around the upstream IDM-VTON project and its published weights:

- GitHub: `yisol/IDM-VTON`
- Hugging Face: `yisol/IDM-VTON`

Most model architecture and try-on behavior come from that upstream project. This repository mainly provides a Colab workflow plus custom preprocessing, validation, and mask-generation logic.

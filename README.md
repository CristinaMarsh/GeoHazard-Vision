# GeoHazard-Vision
**Training-free landslide mapping with Gemini**

> This is an independent personal-interest project, developed out of curiosity and shared with the geoscience community. It is not an institutional or commercial project, and does not represent the views of any employer or affiliated organization. It is provided for experimentation and learning, not operational hazard assessment.

An experimental Colab toolkit for geoscientists to explore natural-language-driven landslide segmentation without task-specific training or a local GPU. This is an open-source utility and demonstration, not a research paper or a validated operational mapping system.

The aim of this experiment is not to develop a state-of-the-art landslide segmentation model, but to explore a more fundamental question: **To what extent can general-purpose multimodal foundation models visually understand geohazards without task-specific landslide training?**

![Three example images and segmentation comparisons](results/visual_baseline_comparison.png)

*HR-GLDD imagery and reference masks: Meena et al. (2022), CC BY 4.0; adapted by GeoHazard-Vision. Predictions from the recorded second API run.*

## Quick start
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CristinaMarsh/GeoHazard-Vision/blob/main/GeoHazard-Vision.ipynb)

1. Open [GeoHazard-Vision.ipynb](GeoHazard-Vision.ipynb) in [Google Colab](https://colab.research.google.com/) (upload the notebook or use Colab's GitHub tab).
2. Create a Gemini API key with billing enabled and add it to Colab Secrets as `GEMINI_API_KEY`. Allow notebook access. Never commit a key.
3. Run sections 1–3. CPU is sufficient. For the HR-GLDD demo, enable `RUN_DEMO` in section 2 and run sections 4–6. The full comparison requests nine images. Alternatively, enable `RUN_CUSTOM` and run section 7 to upload a custom image. All paid inference is opt-in.
4. Inspect masks and overlays and export the results. API use sends the selected image to Google and may incur charges. Reference masks are used locally for evaluation only.

## Demonstration
Three fixed positive 128×128 test images (#240, #30, #279) from HR-GLDD were evaluated against the original reference arrays. The model identifier used was `gemini-nano-banana-3`. P0 is the default task prompt; P1 adds geological descriptions and P2 restricts inference to observable evidence. The second recorded run used the Interactions API. Results are macro-averaged across the three examples.

| Method | IoU | Dice | Precision | Recall |
|---|---:|---:|---:|---:|
| Otsu | 0.3824 | 0.5077 | 0.4979 | 0.7871 |
| P0 | 0.5781 | 0.7301 | 0.7600 | 0.7130 |
| P1 | 0.4262 | 0.5962 | 0.7059 | 0.5783 |
| P2 | 0.5206 | 0.6808 | 0.7283 | 0.6654 |

![Baseline metrics](results/baseline_comparison.png)

The simple P0 instruction performed best on these examples. Otsu is a global grayscale threshold baseline, not a specialist landslide model. This tiny experiment is illustrative, not a representative estimate of accuracy or a demonstration of physical reasoning.

The recorded CSVs preserve both API runs. Only the second-run comparison figures are retained; the first-run raw masks were overwritten in the original session. The saved notebook outputs were used to recover these tables and figures, not new API calls.

## Experiment 02: Beijing 2023 rapid disaster impact assessment
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CristinaMarsh/GeoHazard-Vision/blob/main/Beijing-2023-Rapid-Response.ipynb)

An exploratory retrospective replay of the July 2023 extreme rainfall event, comparing post-event-only and paired Sentinel-2 observations using the same Gemini adapter. Optional reference evaluation uses the [RLBJ inventory](https://doi.org/10.1038/s41597-024-03901-0). The notebook now includes language-conditioned P0–P3 experiments: landslide candidates, general surface disturbance, multi-hazard candidates, and potential infrastructure impact. The updated notebook has not been rerun end-to-end.

**Preliminary exploratory run:** Sentinel-2, 10 m; pre-event 2023-07-16 and post-event 2023-08-15; one western Beijing tile. Values are transcribed from the recorded Colab console output, not recomputed from raw masks.

| Prompt | Candidate class | Predicted area (m²) |
|---|---|---:|
| P0 (paired) | Landslide | 46,500 |
| P1 | General surface disturbance | 264,700 |
| P2 | Landslide | 14,200 |
| P2 | Channel disturbance | 90,000 |
| P2 | Sediment deposition | 123,700 |
| P2 | Uncertain disturbance | 7,600 |
| P3 | Potential infrastructure impact | Not reported |

P3 was executed. Its displayed mask follows transport corridors and adjacent built-up areas, including some pre-existing infrastructure without clear visible damage. The result is a qualitative candidate screening demonstration; area and API latency were not provided.

P2 total: 235,500 m²; API inference: 56.14 s (one call); 288 valid pixels had unmatched colors. The masks have not been independently validated. Candidate classes are hypotheses, not confirmed physical processes or economic loss. The 15 August image was acquired 13 days after 2 August; API latency is not end-to-end disaster response time. High-resolution authorized imagery and independent asset data are needed for detailed infrastructure assessment.

## Limitations
- The test split had no all-background masks; negative-sample performance has not yet been evaluated.
- The model may miss deposits, confuse bright surfaces with landslides, or introduce plausible but inaccurate geometry. Resizing masks does not guarantee spatial registration.
- RGB channel ordering has not been independently verified; the demonstration uses channels 0, 1, 2 with per-band percentile stretching.
- Custom upload code is provided but was interrupted before completing a real custom-image inference in the source notebook. The cleaned release has not been executed end-to-end against the paid API.
- PNG outputs contain no geospatial coordinates. Do not use them for operational warnings, engineering decisions, or unreviewed hazard inventories.
- No model weights are included. Gemini is an external proprietary API; its model identifiers, charges and availability may change.

## Data, license and contributions
HR-GLDD: [dataset](https://doi.org/10.5281/zenodo.7189381), [paper](https://doi.org/10.5194/essd-15-3283-2023). See [DATA_LICENSE.md](DATA_LICENSE.md) for attribution. Software is MIT-licensed; see [LICENSE](LICENSE). Issues, corrections, additional model adapters and reproducible examples are welcome.

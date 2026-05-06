# AI City Challenge 2026 Track 3 — Dataset Viewer

A case-by-case web viewer for the **Anomalous Events in Transportation** track of the 2026 AI City Challenge — ships with a 512-video representative subset (64 per source) for browsing directly from GitHub Pages.

**Live site:** https://jxb1st.github.io/aicity-track3-viewer/

## What this is

Track 3 is a unified video VLM benchmark with **44,040 chain-of-thought annotations over 3,670 surveillance videos** drawn from 8 source datasets (SO-TAD, TAD-Benchmark, UCF Crime, HTV, TAD, Vad-R1, Barbados, Accident-Bench). The annotations follow the `tao-vl-reason-v1.0` envelope schema and cover ten task types per video:

| Task | Format |
|---|---|
| `bcq` | Yes/No (2 items per video) |
| `bcq_openended` | Yes/No + free-form reasoning (2 items per video) |
| `mcq` | 4-option (A/B/C/D) multiple choice |
| `mcq_openended` | Letter + explanation |
| `open_qa` | Free-form question / free-form answer |
| `scene_description` | Static description of location, weather, traffic, etc. |
| `video_summarization` | Free-form summary of what happened |
| `temporal_localization` | `{"start": "MM:SS", "end": "MM:SS"}` |
| `temporal_description` | Description of what happens in the localized interval |
| `causal_linkage` | Cause-and-effect explanation of the anomaly |

Each unique video carries 12 annotation items (2 × bcq, 2 × bcq_openended, 1 × each of the other 8 task types).

## Contents

- `index.html` — single-file viewer (CSS + JS inline)
- `data/samples.json` — 512 videos × 12 items = 6,144 annotation samples
- `data/full_stats.json` — aggregate counts over all 44,040 items / 3,670 videos / 8 sources
- `videos/` — 512 re-encoded 480p mp4s (libx264 CRF 23, AAC 64k mono, +faststart)

## Subset selection

Stratified by source: **K = 64 videos per source × 8 sources = 512 videos**, deterministically sampled with `random.Random(seed=0)`. Total payload after 480p re-encoding ≈ **840 MB**, within GitHub Pages' 1 GB soft quota. Annotations for each picked video are loaded verbatim from the official `train/<task>.json` envelopes — no rewrites.

| Source | Videos in subset | Videos in full set | % shown |
|---|---:|---:|---:|
| SO-TAD | 64 | 2,186 | 2.9 % |
| TAD-Benchmark | 64 | 366 | 17.5 % |
| UCF Crime | 64 | 334 | 19.2 % |
| HTV | 64 | 254 | 25.2 % |
| TAD | 64 | 191 | 33.5 % |
| Vad-R1 | 64 | 131 | 48.9 % |
| Barbados | 64 | 128 | 50.0 % |
| Accident-Bench | 64 | 80 | 80.0 % |

## Local preview

```bash
cd aicity-track3-viewer
python3 -m http.server 8000
# open http://localhost:8000/
```

(`fetch()` is blocked when opening `index.html` via `file://` — use any static server.)

## Re-staging the subset

```bash
# Tweak K_PER_SOURCE in tmp/aicity_viewer/build_subset.py if you want a different sample size, then:
python tmp/aicity_viewer/build_subset.py        # rebuilds samples.json + selected_videos.txt
python tmp/aicity_viewer/encode_videos.py       # re-encodes only new entries (idempotent)
```

The encoder uses `imageio-ffmpeg`'s bundled libx264; no system ffmpeg required.

## Sources

- Official challenge: https://www.aicitychallenge.org/2026-track3/
- Annotations on Hugging Face: https://huggingface.co/datasets/nvidia/PhysicalAI-Traffic-Anomaly-Reasoning
- Source-video provenance and download script: see `DOWNLOADING.md` in the HF repo

## License

- Annotations: **CC BY 4.0** (NVIDIA, 2026)
- Source videos: retain upstream licenses (UCF, Kaggle, etc.); the re-encoded subset here is a derivative for browser playback only and inherits the most restrictive parent license. Refer to each upstream dataset's terms before redistribution.

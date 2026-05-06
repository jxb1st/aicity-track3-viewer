# Deploy: AI City Track 3 Dataset Viewer

Two pushes — one for the new viewer repo, one for the panel update on `jxb1st.github.io`. Then enable Pages on the viewer repo.

## What's staged locally

```
/gpfs/projects/embodied3d/jianxu/vlm_pruning/github_pages/
├── jxb1st.github.io/                # panel update committed, NOT pushed
│   └── datasets/index.html          # adds the "AI City Track 3" card
└── aicity-track3-viewer/            # NEW repo, committed, NOT pushed
    ├── index.html                   # single-file viewer (CSS+JS inline)
    ├── data/
    │   ├── samples.json             # 512 videos × 12 items = 6,144 samples
    │   └── full_stats.json          # aggregate counts over all 44,040 items
    ├── videos/                      # 512 × 480p mp4, total ~830 MB
    ├── README.md
    ├── .gitignore
    └── selected_videos.txt          # plain list of (src, dst) pairs used by the encoder
```

Total payload: **842 MB** in 518 files. Comfortably under GitHub Pages' 1 GB soft quota.

## Step 1 — Create empty `aicity-track3-viewer` repo on GitHub

In the browser, at github.com/jxb1st: **New repository** → name exactly `aicity-track3-viewer` → public → **no README, no license, no .gitignore** (keep it empty).

## Step 2 — Push the viewer

```bash
cd /gpfs/projects/embodied3d/jianxu/vlm_pruning/github_pages/aicity-track3-viewer
git remote add origin https://github.com/jxb1st/aicity-track3-viewer.git
git push -u origin main
```

The first push transfers ~840 MB so it'll take a few minutes.

## Step 3 — Enable GitHub Pages

In **github.com/jxb1st/aicity-track3-viewer → Settings → Pages**:

- **Source:** Deploy from a branch
- **Branch:** `main` / `(root)`
- Save.

Wait ~1 minute for the first build. Live at:
**https://jxb1st.github.io/aicity-track3-viewer/**

## Step 4 — Push the panel update

```bash
cd /gpfs/projects/embodied3d/jianxu/vlm_pruning/github_pages/jxb1st.github.io
git log -1                             # check the new commit:
                                       #   "Add AI City Track 3 card to /datasets/ panel"
git push                               # assumes `origin main` is set
```

After ~30s the panel will show the new card at:
**https://jxb1st.github.io/datasets/**

## Step 5 — Smoke test

- Open https://jxb1st.github.io/datasets/ → click the **AI City Track 3** card (red `A3` icon)
- The viewer should load with a sample selected; video should start playing within a few seconds
- Try the source filter dropdown (cycles through all 8 sources)
- Try the `Sample` dropdown (lists all 64 picks for the active source)
- Arrow keys (← / →) navigate between samples
- Scroll to the stats panel at the bottom — full-dataset histograms should render

## Re-staging at a different size

If you want a bigger or smaller viewer subset later:

```bash
# Edit K_PER_SOURCE in tmp/aicity_viewer/build_subset.py
# Then:
python tmp/aicity_viewer/build_subset.py    # rebuilds samples.json + selected_videos.txt
python tmp/aicity_viewer/encode_videos.py   # encodes only newly-selected videos (idempotent)
# Optionally clean up orphaned mp4s no longer referenced:
python -c "
import json, pathlib
v = pathlib.Path('videos')
ref = {pathlib.Path(s['video_file']).name for s in json.load(open('data/samples.json'))}
for p in v.glob('*.mp4'):
    if p.name not in ref: p.unlink()
"
```

Then re-commit and push.

## Troubleshooting

- **Push hangs on GitHub size limits**: GitHub's hard limit is 5 GB; we're at 842 MB so we're fine. If you bump K and exceed 1 GB, GitHub will warn but still accept up to 5 GB.
- **Pages build "Page build failure"**: Pages deploy from `main` branch root. Make sure `index.html` is at the repo root (it is). If you see Jekyll errors, add a file named `.nojekyll` at the repo root.
- **Videos won't play in browser**: every mp4 here is libx264 + yuv420p + faststart, which works in Chrome / Firefox / Safari / Edge. If a video shows as broken, it's most likely the 100 MB GitHub file-size limit (none of ours are that big — max single file is ~13 MB).

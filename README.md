# Vision AI Project

Two Jupyter notebooks that show how to build computer vision apps with Python:

| Notebook | What it does |
|---|---|
| `notebooks/01_image_classification.ipynb` | Classify images with a pretrained ResNet50, optionally fine-tune on your own labeled images, then save and reload the model. |
| `notebooks/02_video_tracking_segmentation.ipynb` | Detect, segment and track people in a video using YOLO11 segmentation + ByteTrack. Outputs an annotated video, unique-person count and a crowd-size-over-time chart. |

## Quick start

```bash
git clone https://github.com/<your-username>/vision-ai-project.git
cd vision-ai-project
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

## Using your own data

- **Classification:** put images in `data/train/<class>/` and `data/val/<class>/`, then set `RUN_TRAINING = True` in notebook 01.
- **Video tracking:** put your video in `videos/` and set `VIDEO_IN` in notebook 02 (for example `videos/market.mp4`).

Data, videos and model weights are git-ignored because of their size.

## Tips

- A GPU speeds things up a lot, especially for video. CPU works but is slow.
- For crowded scenes, try `yolo11m-seg.pt` with `imgsz=1280`, and `botsort.yaml` as the tracker.

## Licence note

Notebook 02 depends on [Ultralytics](https://github.com/ultralytics/ultralytics), which is AGPL-3.0 licensed. Check its terms before choosing a licence for this repo or using it commercially.

<div align="center">

<img width="1157" height="289" alt="Screenshot 2026-12-11 112729" src="https://github.com/user-attachments/assets/f98ad5cd-c2a3-480c-9d7c-fe51a91abea9" />

<br/>

![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.3.1-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.9+-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-%3C2-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Conda](https://img.shields.io/badge/Conda-env-44A833?style=for-the-badge&logo=anaconda&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-included-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)
![CPU](https://img.shields.io/badge/Inference-CPU--only-lightgrey?style=for-the-badge)

**[Sample](#-sample-output) · [Tech stack](#-tech-stack) · [Workflow](#-workflow) · [How it works](#-how-it-works) · [Quick start](#-quick-start) · [Options](#-options) · [Troubleshooting](#-troubleshooting)**

</div>

---

## ✨ Overview

Footfall Counter counts people **entering** and **leaving** a space from a video file or a webcam. YOLO11 (or RT-DETR) finds the people, ByteTrack gives each person a stable ID, and a virtual line decides when someone has crossed, so every crossing is counted once per direction.

| | Feature |
|---|---|
| 🧍 | Detects people with a **YOLO11** or **RT-DETR** model |
| 🔗 | Tracks each person across frames with **ByteTrack** |
| ↔️ | Counts **entries and exits separately** |
| 📐 | Counting line can be **horizontal or at any angle** |
| 🎨 | Draws boxes, IDs, the line and running totals on the output video |
| 💻 | Runs on **CPU**, no GPU needed |
| 🎥 | Works with **video files and webcams** |

---

## 🖼️ Sample output

This is what each frame of the saved video looks like: green boxes with track IDs, the blue counting line, and the black ENTRY / EXIT panel in the top-left corner.

<div align="center">
<img width="1735" height="810" alt="Screenshot 2026-12-10 151005" src="https://github.com/user-attachments/assets/e3cfc6d7-2eaa-4a4c-b4f8-4abf0ab87cde" />
</div>

> The image above is an **illustrative mock-up** drawn to match the script's overlay, not a screenshot of real footage. Drop your own screenshot into `assets/` once you have run the counter on a real video.

---

## 🧰 Tech stack

<div align="center">
<img width="1160" height="499" alt="Screenshot 2026-12-11 112826" src="https://github.com/user-attachments/assets/66b75c52-3580-4504-8fae-776f47138a71" />
</div>

| Layer | Tool | Version | Used for |
|---|---|---|---|
| Language | Python | 3.10 | Everything |
| Deep learning | PyTorch + torchvision | 2.3.1 / 0.18.1 | CPU inference backend |
| Framework | Ultralytics | ≥ 8.2.0 | Loads YOLO11 / RT-DETR, runs `model.track()` |
| Detection | YOLO11 (`n/s/m/l/x`), RT-DETR (`rtdetr-l`) | - | Finds people (COCO class 0) |
| Tracking | ByteTrack + `lap` | lap ≥ 0.4.0 | Persistent person IDs |
| Video / UI | OpenCV | ≥ 4.9.0 | Read, draw, write video, preview windows |
| Maths | NumPy | < 2 | Box arrays (torch 2.3.1 needs NumPy 1.x) |
| Environment | Conda + FFmpeg | - | Reproducible setup and codecs |

---

## 🗺️ Workflow

<div align="center">
<img width="1164" height="392" alt="Screenshot 2026-12-11 113025" src="https://github.com/user-attachments/assets/ac6ffb91-3b70-4031-b2f1-38c2fe93c3b8" />

</div>

### 1️⃣ Set up

```bash
git clone https://github.com/HarisMajeed05/Footfall-counter-Yolo
cd Footfall-counter-Yolo
conda env create -f environment.yml
conda activate footfall-detection
```

Needs [Conda](https://docs.conda.io/en/latest/miniconda.html). No Conda? Make a Python 3.10 virtual environment and run `pip install -r requirements.txt`.

### 2️⃣ Add a video

Put a clip in `Test/`, for example `Test/input.mp4`. Any format OpenCV can open works. Skip this for a webcam.

### 3️⃣ Choose a counting line

| Option | How | When to use |
|---|---|---|
| **Default horizontal** | Nothing to do, adjust with `--line-ratio` (`0` top, `1` bottom) | Simple top-to-bottom flow |
| **Custom angle (video)** | `python tools/select_line.py --source Test/input.mp4` | Doors, corridors, diagonal paths |
| **Custom angle (webcam)** | Click two points in the live window at startup | Live camera |

Keys in `select_line.py`:

| Key | Action |
|---|---|
| Left click | Place a point (two make the line) |
| `u` | Undo last point |
| `s` | Save to `Line_Config/line.json` |
| `q` | Quit without saving |

Large videos are previewed scaled down, and your clicks are mapped back to full resolution when saving.

### 4️⃣ Run

```bash
# video with live preview
python footfall_counter.py --source Test/input.mp4 --model yolo11m --show

# video with a custom line, saved to a chosen file
python footfall_counter.py --source Test/input.mp4 --model yolo11m --show \
    --line-config Line_Config/line.json --output Output/result.mp4

# webcam
python footfall_counter.py --webcam 0 --model yolo11m
```

Weights download into `Models/` on first use (internet needed once). Press `q` in the preview to stop early.

### 5️⃣ Read the results

- 🎬 **Video:** `Output/<source-name>_output.mp4` (or your `--output`). Webcam runs save to `Output/webcam0_output.mp4`.
- 🧾 **Console:** progress every 30 frames, then a summary with frames processed, total detections, `ENTRY` and `EXIT`.
- ⚠️ **Warning:** if zero people were ever detected, the script prints a checklist of what to try.

---

## ⚙️ How it works

<div align="center">
<img width="1168" height="543" alt="Screenshot 2026-12-11 112711" src="https://github.com/user-attachments/assets/63c31f5e-79d3-4a13-a2c7-1c3c568d7719" />
</div>

On every frame the script calls:

```python
model.track(frame, conf=..., classes=[0], tracker="bytetrack.yaml",
            persist=True, device="cpu", imgsz=..., iou=..., max_det=...)
```

`classes=[0]` keeps only people, and `persist=True` keeps tracker state between frames so IDs carry over. Detections without a track ID yet are not drawn or counted.

### 📐 Counting logic

<div align="center">
<img width="1170" height="492" alt="Screenshot 2026-12-11 112743" src="https://github.com/user-attachments/assets/bde9a7e5-939f-4718-8456-5b4065442300" />
</div>

For a line from `p1` to `p2` and a box centre `(x, y)`:

```
s = (p2.x - p1.x) * (y - p1.y) - (p2.y - p1.y) * (x - p1.x)
```

The sign of `s` says which side of the line the person is on, at any angle. Per tracked ID the script remembers the previous `s`:

- `last < 0` and `s >= 0` and not already in `counted_entry` → **ENTRY +1**
- `last > 0` and `s <= 0` and not already in `counted_exit` → **EXIT +1**
- no history, or `s == 0` → nothing counted that frame

**Which way is "entry"?** On the default horizontal line, entry is **top to bottom** of the frame. On a custom line it depends on the order you clicked the points; swap `p1` and `p2` in the JSON to flip it.

### 📄 Line config format

The counter reads this format (coordinates are full-resolution pixels):

```json
{ "p1": [731, 1071], "p2": [1370, 57] }
```

`Line_Config/line.json` and the output of `select_line.py` use it. `Line_Config/line_config.json` uses a different `{"lines": [...]}` layout that the script does **not** read, so passing it to `--line-config` fails with `KeyError: 'p1'`.

---

## 📁 Project structure

```
Footfall-counter-Yolo/
├── 🐍 footfall_counter.py        main script: detect → track → count → annotate → save
├── 🧰 tools/
│   └── select_line.py            click two points, save a counting line as JSON
├── 📐 Line_Config/
│   ├── line.json                 line file the counter reads  {"p1", "p2"}
│   └── line_config.json          alternate layout, not read by the script
├── 🧠 Models/                    weights (.pt), auto-downloaded on first run
├── 🎞️ Test/                      your input videos
├── 🎬 Output/                    annotated output videos
├── 🖼️ assets/                    README images (SVG)
├── 📦 environment.yml            Conda environment
├── 📦 requirements.txt           pip packages
└── 📘 README.md
```

`Models/`, `Test/` and `Output/` only hold a `.gitkeep` in the repo. Weights, videos and outputs are git-ignored, so a fresh clone has no model and no test video.

---

## 🚀 Quick start

```bash
git clone https://github.com/HarisMajeed05/Footfall-counter-Yolo && cd Footfall-counter-Yolo
conda env create -f environment.yml && conda activate footfall-detection

# put your video at Test/input.mp4, then:
python tools/select_line.py --source Test/input.mp4
python footfall_counter.py --source Test/input.mp4 --model yolo11m --show --line-config Line_Config/line.json
# result: Output/input_output.mp4
```

---

## 🎛️ Options

| Flag | Default | Description |
|---|---|---|
| `--source` | none | Path to a video file |
| `--webcam` | none | Webcam index, used instead of `--source` (forces `--show`) |
| `--output` | `Output/<name>_output.mp4` | Output video path |
| `--model` | `yolo11m` | `yolo11n`, `yolo11s`, `yolo11m`, `yolo11l`, `yolo11x` or `rtdetr-l` (name only, `.pt` optional) |
| `--conf` | `0.3` | Detection confidence threshold |
| `--line-ratio` | `0.5` | Horizontal line position, `0` top to `1` bottom |
| `--line-config` | none | JSON with `p1` / `p2`, overrides `--line-ratio` |
| `--show` | off | Live preview window (`q` quits) |
| `--imgsz` | `1280` | Inference size, larger helps small or crowded people but is slower |
| `--iou` | `0.5` | NMS IoU threshold, lower it if overlapping people merge into one box |
| `--max-det` | `1000` | Maximum detections per frame |

`select_line.py` takes `--source` (required), `--out` (default `Line_Config/line.json`) and `--max-dim` (default `1000`).

### 🎚️ Tuning tips

- **Speed vs accuracy:** `yolo11n` is fastest, `yolo11x` most accurate. Large models at `--imgsz 1280` are slow on CPU, so start small to confirm everything works.
- **Crowds:** raise `--imgsz` for small people, keep `--max-det` high, and experiment with `--iou` on your own footage.
- **False boxes:** raise `--conf` (0.4–0.5). **Missed people:** lower it (0.2).
- **Line placement:** put it across a doorway or path where people are fully visible. The test uses the box **centre**, so avoid the very edge of the frame where people are cut off.

---

## 🩺 Troubleshooting

<details>
<summary><b>Zero detections, or boxes never appear</b></summary>

Run with `--show` and check that people are actually visible. Try `--conf 0.1` and `--model yolo11n`. Check the file with `ffprobe input.mp4`.
</details>

<details>
<summary><b>Boxes appear but counts stay at 0</b></summary>

The line is not where people cross, or nobody changes sides. Look at the blue line in the preview.
</details>

<details>
<summary><b>ENTRY and EXIT look swapped</b></summary>

Swap `p1` and `p2` in your line JSON, or redraw the line clicking the points in the opposite order.
</details>

<details>
<summary><b><code>cv2.imshow</code> error ("function is not implemented")</b></summary>

`opencv-python-headless` has no GUI support. If `--show`, `--webcam` or `select_line.py` fail with this error, run:

```bash
pip uninstall -y opencv-python-headless opencv-python
pip install opencv-python
```
</details>

<details>
<summary><b><code>KeyError: 'p1'</code></b></summary>

You passed `line_config.json`. Use `Line_Config/line.json`.
</details>

<details>
<summary><b>NumPy / torch import errors</b></summary>

Keep `numpy<2` installed alongside `torch==2.3.1`.
</details>

<details>
<summary><b>Model download fails</b></summary>

The first run needs internet to fetch weights. Download the `.pt` file manually and place it in `Models/`.
</details>

<details>
<summary><b>Output video will not play in some players</b></summary>

The file uses the `mp4v` codec. Re-encode it (FFmpeg is installed by the Conda env):

```bash
ffmpeg -i Output/result.mp4 -c:v libx264 Output/result_h264.mp4
```
</details>

<details>
<summary><b>Very slow processing</b></summary>

Inference is forced to CPU. Use a smaller model, lower `--imgsz`, or a shorter / lower-resolution clip.
</details>

---

## ⚠️ Known limitations

- **Re-counting is possible.** Counting an exit removes the ID from `counted_entry` (and vice versa), so someone jittering back and forth over the line can be counted repeatedly.
- **The line is infinite.** The side test uses the full mathematical line, so passing outside the drawn segment but on its extension still counts.
- **ID switches.** ByteTrack can lose or swap IDs in heavy occlusion, which can miss or double-count a crossing.
- **Centre point, not feet.** Tall or partly visible people near the frame edge shift the centre.
- **No data export.** Counts are printed and drawn on the video only, with no CSV or timestamped log.
- **One line only,** and every frame is processed at full inference size, which is accurate but slow on CPU.

Validate counts against a manually counted clip of your own footage before relying on them.

---

<div align="center">

Built with [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) · [OpenCV](https://opencv.org) · [PyTorch](https://pytorch.org)

</div>

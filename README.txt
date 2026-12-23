CV-103 — Optical flow in driving scenes
Student: Ghaith Jawad Aliwi Saleh Al-Rawi

1. Install Python 3.10+.
2. Download KITTI 2015 scene flow training data from:
https://www.cvlibs.net/datasets/kitti/eval_scene_flow.php?benchmark=flow
Extract the data_scene_flow archive. The training directory must contain image_2 and flow_occ.
3. Open a terminal in this folder and run:
   pip install -r requirements.txt
   python main.py --data /path/to/data_scene_flow
On Windows, use the actual path in double quotes.
4. The results folder contains summary.csv, per_pair.csv, metric plots and flow visualizations.
For a quick smoke run add --limit 1. Remove this option for the required 200 pairs.

Method: dense Farneback and pyramidal LK evaluated on a pixel grid. LK failures are assigned zero flow, not excluded; coverage is reported. Only valid ground-truth pixels contribute to metrics. Fl-all uses both >3 px and >5% relative error. Large motion means ground-truth magnitude >40 px; this is a motion proxy, not a direct depth measurement. Requested pyramid levels are 1, 3, 5; OpenCV may truncate levels based on image dimensions. No real KITTI measurements are included until execution.
